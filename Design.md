> The builders' spec for zox: what it does and why, in more depth than the [user docs](https://zox.sh/). It moved here from the development repository on 2026-12-17. Commit IDs in it refer to that repository's history, which is not public. Work in progress is tracked in [issues](https://github.com/andweng/zox/issues).

# `zox` — Design Specification (v1.2)

**Status:** Draft / RFC v1.2 (changes from v1.1 are listed in §9)  
**Target Ecosystem:** Python (implemented in Rust)  
**Primary Dependencies:** User-installed `uv` binary

---

## 1. Executive Summary & Positioning

`zox` is a Rust-native Python task and test runner that **resolves configuration into an inspectable execution plan before running anything**, with native structural matrix selection, predictable parallel execution, and first-class `uv` environment management.

### Core Design Principles

1. **Inspectable Plan Before Execution:** Configuration evaluation has **no execution side effects** and is **deterministic for a captured set of inputs** (host OS/arch, environment variables with secrets redacted, and CLI arguments). The plan you inspect with `zox graph` is the exact plan that runs.
2. **Single Static Binary:** `zox` requires no Python runtime to parse configuration files: the whole plan resolves in milliseconds, before `uv` touches any Python interpreter.
3. **Declarative Configuration, Ordinary Programs:** Projects declare tasks in TOML, in `pyproject.toml` or a standalone `zox.toml`. Typed task options and `when`/`unless` conditions cover the choices that noxfiles script, such as named task options, CI-only flags, and per-device extras (§4.3). Logic that has to run, such as parsing a tool's output or writing files, stays in ordinary Python scripts that tasks run in `zox`-managed environments (§4.4). Everything compiles into one Rust `TaskGraph` IR.
4. **Correctness-First `uv` Environments:** `zox` delegates Python discovery, resolution, and installation to the user's installed `uv` binary. In v1, tasks use **isolated per-task virtualenvs** backed by `uv`'s global hardlink/reflink cache. Every run reconciles each environment with one idempotent `uv` call, so `uv` decides what is stale; `zox` never skips provisioning on a request-hash match.
5. **Trustworthy Execution (No Task Result Caching in v1):** Environment directories are reused across runs, but they are always reconciled and task commands always execute, to avoid false-positive cache hits.

### Benchmarking Target

Because `tox-uv` and `nox --default-venv-backend uv` already leverage `uv`, `zox` will be benchmarked against both on cold setup, warm setup, orchestration overhead, and real-world heavy dependency matrices (such as `aria-ml/dataeval`'s CI matrix).

---

## 2. High-Level Architecture

```text
zox.toml or pyproject.toml      ──► Unified TaskGraph IR (Rust) ──► Validator, Slicer & Build Planner
(tasks, options, conditions)           (with Input Provenance)                    │
                                                                                  ▼
                                                                      Tokio CPU-Budget Scheduler
                                                                       ├── uv (Manifest + Envs)
                                                                       └── Process Groups / Disk Logs
                                                                                  │
                                                                                  ▼
                                                                      Plain / CI Prefix Stream (M1)
                                                                      Inline Live TUI          (M3)
```

---

## 3. Unified Intermediate Representation (Rust IR)

The TOML config, with its matrix expansions, options, and conditions, and the wheel-build dependencies it implies resolve into a flat, inspectable `TaskGraph`. This powers `zox list` and `zox graph --format json|dot`.

```rust
use indexmap::IndexMap;
use serde::{Deserialize, Serialize};
use std::collections::BTreeMap;
use std::num::NonZeroUsize;
use std::path::PathBuf;

/// The resolved, flat execution graph produced from the TOML config.
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct TaskGraph {
    /// Captured inputs used during config evaluation.
    pub provenance: InputProvenance,
    /// Explicit wheel build nodes synthesized for tasks with `package = "wheel"` or `"sdist"`.
    pub builds: IndexMap<String, BuildNode>,
    /// Executable task nodes keyed by stable canonical `id`.
    pub tasks: IndexMap<String, TaskSpec>,
}

/// Every input config evaluation read. Environment variable values are never stored.
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct InputProvenance {
    pub os: String,
    pub arch: String,
    pub cpus: usize,
    pub posargs: Vec<String>,
    /// Each environment variable an option default or an `env.*` condition read (§4.3):
    /// key -> SHA-256 of the value, or `None` if unset.
    pub env: BTreeMap<String, Option<String>>,
    /// Each file an option default read: project-relative path -> SHA-256, or `None` if missing.
    pub files: BTreeMap<PathBuf, Option<String>>,
}

/// One wheel build per distinct (`python` request, `depends_on`, `sdist`) among `wheel`- and
/// `sdist`-mode tasks (§5.4).
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct BuildNode {
    /// `zox-wheel[python=<request>]`, or `zox-wheel` when the request is `None`, plus an
    /// `after=<hash>` parameter when the consumers have prerequisites and `via=sdist` for
    /// `sdist`-mode consumers. A request that is not a valid matrix value (e.g. `>=3.11,<3.13`)
    /// appears as `python-sha=<hash>` instead; `python` below keeps it verbatim.
    pub id: String,
    pub python: Option<String>,
    /// The consumers' prerequisites: the build reads the checkout only after they finish.
    pub depends_on: Vec<DependencyRef>,
    /// Builds the sdist, then the wheel from that sdist, instead of the wheel from the checkout.
    pub sdist: bool,
}

/// A `depends_on` entry after placeholder resolution.
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum DependencyRef {
    /// An exact task ID, e.g. `lint` or `test[python=3.12]`.
    Task(String),
    /// A family name: fan-in on every cell (§6.2).
    Family(String),
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TaskSpec {
    /// Stable canonical ID: `family` or `family[k1=v1,k2=v2]` (params sorted by key).
    /// Family names, matrix keys, and matrix values may not contain `,` `[` `]` `=` `"` `\`
    /// or control characters, so every ID prints as one quoted line (DOT cannot quote a
    /// trailing `\`); the family name `zox-wheel` is reserved for build nodes.
    /// On disk the ID becomes a slug (§5.2).
    pub id: String,
    /// Logical task family name (e.g., `"test"`, `"lint"`).
    pub family: String,
    /// If false, skipped when running `zox` with no arguments (e.g., docs, release).
    pub default: bool,
    /// If true, task runs solo, owns stdin, and disables the TUI (e.g., docs-serve).
    pub interactive: bool,
    /// Matrix coordinates for structural CLI filtering (`-m python=3.12`).
    pub params: BTreeMap<String, String>,
    /// Resolved option values (§4.3), each with where it came from.
    pub options: BTreeMap<String, OptionValue>,
    /// CPU budget requested from the scheduler; injected into argv as `{cpus}`.
    pub cpus: CpuBudget,
    /// Passed verbatim to `uv` (e.g., "3.12", "3.13t", "pypy3.11"). `None` = `uv`'s default
    /// discovery (`.python-version`, `requires-python`). A `python` matrix key binds this field.
    pub python: Option<String>,
    pub package: PackageMode,
    pub env_spec: EnvSpec,
    /// Environment variables set for every command; overrides the inherited host environment (§5.5).
    pub env: BTreeMap<String, String>,
    /// DAG edges (task IDs, family names, or parameterized refs like `build[python={matrix.python}]`).
    pub depends_on: Vec<DependencyRef>,
    /// Optional synthesized wheel build node ID (populated when `package` is `Wheel` or `Sdist`).
    pub build_dep: Option<String>,
    /// Sequential commands executed inside this task's environment.
    pub commands: Vec<CommandSpec>,
    /// Working directory for every command: relative to the project root, or absolute.
    /// Default: project root.
    pub cwd: Option<PathBuf>,
    /// File and span provenance for diagnostics.
    pub source: ConfigSource,
}

/// A task option's resolved value (§4.3); a flag's is `true` or `false`.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct OptionValue {
    pub value: String,
    /// `cli`, `env:NAME`, `file:PATH`, or `default`.
    pub source: String,
}

/// TOML spelling: an integer, the string `"auto"`, or an `{opt.NAME}` that resolves to one.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum CpuBudget {
    Fixed(NonZeroUsize), // Default: Fixed(1); 0 is a config error. Clamped to the pool size.
    Auto,         // Reserves the whole pool; `{cpus}` = pool size (§6.3)
}

#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum PackageMode {
    #[default]
    None,
    Editable,
    Wheel,
    Sdist,
}

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct EnvSpec {
    /// Default: `Locked`.
    pub mode: EnvMode,
    /// PEP 735 `[dependency-groups]`. Default groups are NOT installed unless explicitly listed.
    pub groups: Vec<String>,
    /// Project `[project.optional-dependencies]`.
    pub extras: Vec<String>,
    /// Ad-hoc PEP 508 requirements (valid in `Resolved` mode; rejected in `Locked`/`Frozen`).
    pub packages: Vec<String>,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum EnvMode {
    /// `uv sync --locked`: validates lockfile freshness; fails if out of date.
    Locked,
    /// `uv sync --frozen`: uses lockfile without freshness validation.
    Frozen,
    /// Independent resolution per task cell (`uv pip install --exact`, §5.3).
    /// TOML: `env_mode = "resolved"` plus `resolution = "..."`; a `resolution` matrix key binds it.
    Resolved { resolution: ResolutionStrategy },
}

#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum ResolutionStrategy {
    #[default]
    Highest,
    LowestDirect,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CommandSpec {
    /// Tokens supporting the placeholders listed under Canonical Schema Conventions.
    /// Executed without a shell: no globbing, no `$VAR` expansion.
    pub argv: Vec<String>,
    pub success_codes: Vec<i32>, // Default: [0]
    pub env: BTreeMap<String, String>,
    /// Overrides the task `cwd` for this command: relative to the project root, or absolute.
    pub cwd: Option<PathBuf>,
    /// If true, a failing exit code is logged as a warning and the task continues. Default: false.
    pub allow_failure: bool,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ConfigSource {
    pub kind: SourceKind,
    pub file: PathBuf,
    pub line: usize,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum SourceKind {
    Toml,
}
```

### Canonical Schema Conventions

* **Consistent Field Naming:** Across TOML and the IR, `groups` (PEP 735), `extras` (optional-dependencies), and `packages` (ad-hoc PEP 508 specs) use identical names. The overloaded `deps` name is removed.
* **Bare-List Commands:** A bare list `["ruff", "check", "."]` in TOML automatically deserializes into `CommandSpec { argv: [...], success_codes: [0], env: {}, cwd: None, allow_failure: false }`.
* **Placeholders:** `{matrix.KEY}`, `{opt.NAME}`, and `{root}` are valid in `argv`, `env` values, `cwd`, `packages`, `extras`, `groups`, `python`, and `depends_on`, and `{opt.NAME}` also in `cpus`; `{cpus}` only in `argv` and `env` values; `{posargs}` only as a whole `argv` token. `{{` and `}}` are literal braces; an unknown placeholder is a config error. Arguments after `--` and option values are never parsed for placeholders: they are inserted unexpanded, so `zox run test -- -k "case[{a}]"` reaches pytest unchanged.

  | Placeholder | Resolved | Value |
  | :--- | :--- | :--- |
  | `{posargs}` | plan time | Arguments after `--`, spliced as separate tokens; must be a whole `argv` token. With no posargs, `["pytest", "{posargs}"]` resolves to `["pytest"]`. |
  | `{matrix.KEY}` | plan time | The cell's value for matrix parameter `KEY`. |
  | `{opt.NAME}` | plan time | The task's resolved value for option `NAME` (§4.3); a flag's is `true` or `false`. |
  | `{root}` | plan time | Absolute path of the directory holding `pyproject.toml`. |
  | `{cpus}` | dispatch | CPUs the scheduler allocated to the task (§6.3). |

* **Posargs Ownership:** Arguments after `--` reach only the selected roots: the targets named on the command line, or the default set when none is named, in each of their selected cells. Tasks pulled in through `depends_on` never see them. A root whose commands have no `{posargs}` ignores them.
* **Reserved Matrix Keys:** A `python` or `resolution` matrix key binds the task field of the same name unless the task sets that field explicitly.
* **Canonical Matrix Cell IDs:** Matrix cells are deterministically named `family[k1=v1,k2=v2]` with parameter keys sorted alphabetically (e.g., `test[django=5.0,python=3.12]`).

---

## 4. Configuration Model

### 4.1 Config Files & Resolution

The config lives in `zox.toml` beside `pyproject.toml`, with the same schema minus the `tool.zox.` prefix (`[tasks.lint]`), or in `[tool.zox]` inside `pyproject.toml`. The two are alternatives, not layers: a project that has both is rejected (exit 2) rather than one being silently ignored, as `ruff.toml`, `uv.toml`, and `tox.toml` would. `zox.toml` lets a project keep its task config out of `pyproject.toml`, or try `zox` without editing it. The project root is the nearest directory at or above the working directory whose `pyproject.toml` has a `[tool.zox]` table or a `zox.toml` beside it.

Resolution runs in this order, all before anything is provisioned:

1. Parse the config, and expand each family's matrix and `exclude` into cells.
2. Evaluate each cell's `default` membership (§4.3), which reads only `matrix.*`, `env.*`, and `host.*`.
3. Select the roots: the named targets, filtered by `-m`, or the default set when none is named. Each root takes its command-line options and the posargs (§3).
4. Walk the dependency closure from the roots. For each task reached, resolve its options (a root's from the command line, then defaults; any other task's from defaults), evaluate its conditions, and queue the `depends_on` entries that survive. A task reached both as a root and as a prerequisite is one node with the root's options and posargs: what the command line says wins.
5. Substitute placeholders, synthesize wheel build nodes, and validate the graph.

Every family is checked when the config is parsed, whatever a run selects: its placeholders, its conditions, and each dependency name that does not read an option, so a typo in an unselected task still fails every command. What depends on the run is checked only for the tasks the plan reaches: values from the command line, env vars, and files; dependency cycles; and commands left empty without posargs (§6.2).

The result is the `TaskGraph` that `zox graph` prints and `zox run` executes.

### 4.2 Declarative TOML (`zox.toml` or `pyproject.toml`)

General expression languages (like CEL) are intentionally omitted: matrix filtering uses a declarative `exclude` table, and conditions (§4.3) are tables of values to match, not expressions. Logic beyond that lives in scripts (§4.4).

```toml
[tool.zox.tasks.lint]
env_mode = "resolved"
packages = ["ruff"]
commands = [["ruff", "check", "."]]

[tool.zox.tasks.test]
package = "editable"
env_mode = "resolved"
cpus = "auto"
matrix = { python = ["3.11", "3.12", "3.13", "3.13t"], django = ["4.2", "5.0"], resolution = ["highest", "lowest-direct"] }
exclude = [
  { python = "3.11", django = "5.0" },
]
groups = ["test"]
packages = ["django~={matrix.django}.0"]
depends_on = ["lint"]
commands = [
  { argv = ["pytest", "-n", "{cpus}", "{posargs}"], success_codes = [0, 5] }
]

[tool.zox.tasks.docs]
default = false
env_mode = "locked"
groups = ["docs"]
commands = [["sphinx-build", "docs", "docs/_build"]]

[tool.zox.tasks.docs-serve]
default = false
interactive = true
env_mode = "locked"
groups = ["docs"]
commands = [["sphinx-autobuild", "docs", "docs/_build"]]
```

### 4.3 Task Options & Conditions

Options and conditions cover what noxfiles most often script: named options parsed out of posargs, flags that change in CI or on one OS, extras chosen per device, and default arguments (§4.4 has the survey). Both are tables, resolved before provisioning (§4.1), and neither runs anything.

#### Options

A task declares the options it takes. They belong to its family and apply to every selected cell.

| Field | Meaning |
| :--- | :--- |
| `type` | `flag`, `str`, `int`, or `choice`. Default: `choice` when `choices` is set, else `str`. |
| `choices` | The allowed values of a `choice` option. |
| `default` | A literal, a source, or a list of them tried in order. Sources: `{ env = "NAME" }` and `{ file = "PATH" }` (a project-relative path; its content is trimmed). An env var that is unset or empty, or a file that is missing or empty, falls through to the next entry, as Python's `os.environ.get(NAME) or default` does; conditions, by contrast, test presence (below). Required for every type but `flag`, which defaults to `false`; an env source sets a flag when the variable is set and non-empty, and a `file` source when the file exists, without reading it, so a directory works as a marker. A literal default is never expanded, like every option value: its braces, as in JSON, are kept as written, but one that names a placeholder such as `{root}` is an error, since it could only be a mistake; write the placeholder where the option is read, as `"{root}/{opt.out}"`. |
| `help` | One line, shown by `zox run TASK --help` and `zox list`. |

* **Names:** lowercase letters, digits, and `-`, starting with a letter. `help` and names starting with `no-` are reserved; using one is a config error.
* **Command line:** options follow their target: `zox run docs --device cu126 --skip test --clear-cache -- -k slow`. A value is given as `--name value` or `--name=value`; a flag as `--name` or `--no-name`, which help shows as `--[no-]name`; `--help` or `-h` after a target prints that task's options. `zox`'s own long flags (`--parallel`, `--fail-fast`, `--verbose`, `--format`) come before the first target, and every `--name` after a target, up to the next target or `--`, belongs to that target. So `zox graph --format json docs --format html` is unambiguous, and a flag `zox` adds later cannot break a project's options. Short flags such as `-m` may appear anywhere, since task options are long-only. A prerequisite pulled in through `depends_on` keeps its defaults, so a `docs` option never configures `lint` (§4.1 covers a task that is both). Naming a family twice with different option values is a plan error. Within one target, a repeated option keeps its last value, as in argparse, and a value that begins with `-` must be written `--name=value`.
* **Validation fails closed:** an unknown option, a value outside `choices`, a non-integer `int`, or a `file` source that leaves the project root rejects the plan (exit `2`), naming the task, the option, and where the value came from. A bad value read from an env var or a file is an error too, never a silent fall-through to the next source.
* **Provenance:** the plan records each option's value and source (`TaskSpec.options`), and the SHA-256 of every env var and file a default read (§3).
* **Options and matrices:** a matrix lists the environments a family runs across; an option is one choice per run. An option does not change a task's ID, so a run with another `--device` reconciles the same venv, and its environment ID records the change (§5.2).

#### Conditions

`when` and `unless` are tables of values to match:

| Key | Matches |
| :--- | :--- |
| `opt.NAME` | The task's resolved option value; `true` or `false` for a flag. |
| `matrix.KEY` | The cell's value for matrix key `KEY`. |
| `env.NAME` | `true`: set, even to an empty value, as Python's `NAME in os.environ` tests; `false`: unset; a string: set to exactly that value. |
| `host.os`, `host.arch` | `linux`, `macos`, `windows`; `x86_64`, `aarch64`, … (as in `InputProvenance`). |
| `posargs` | `true` when the task receives arguments after `--` (§3). |

A list of values matches any one of them, so `env.NAME = [false, ""]` means "unset or empty", Python's `not os.environ.get(NAME)`. An element with `when` is kept only if every key matches; an element with `unless` is dropped if every key matches; an element with both needs both. So `unless` is the exact negation of `when`, and a condition table always means "all of these hold": an exclusion on several keys is written positively, as `when = { opt.skip = false, opt.clean = false }`. An unknown key, option, or matrix key is a config error, and so is a value that cannot match its key: a flag takes `true` or `false`, an `int` option an integer, a `str` option a string, a `choice` option one of its choices, `matrix.KEY` one of that key's values, and `host.os` and `host.arch` a value Rust's `std::env::consts` can report, so `darwin` or `arm64` is caught rather than never matching. Conditions attach to:

* **Commands:** `{ argv = [...], when = {...}, unless = {...} }`. A dropped command is absent from the plan.
* **List items:** in `argv`, `extras`, `groups`, and `packages`, an item `{ add = [...], when = {...}, unless = {...} }` splices its values in place, or nothing. With `else = [...]`, it splices those values instead when its condition drops it, so two opposite conditions are never written twice. `else` is allowed only on list items: a dropped command or dependency has nothing to replace it, and a dropped env entry already means "keep the value below".
* **Dependencies:** a `depends_on` entry `{ task = "lint", when = {...}, unless = {...} }`. A dropped entry is not an edge.
* **Env values:** in the project `[env]`, a task's `env`, or a command's `env`, a value `{ value = "...", when = {...}, unless = {...} }`. A dropped entry leaves the inherited value in place (§5.5), which is how "set unless the host already did" is written: `unless = { env.NAME = true }` keeps a host value even when it is empty, as `os.environ.setdefault` does.
* **Default membership:** `default` accepts a table of the same form as `when`, e.g. `default = { matrix.python = "3.11" }`, so a bare `zox` runs one cell. `opt.*` and `posargs` keys are not allowed there.

Conditions choose among values written in the config; they never compute new ones. There is no `or` across keys, no arithmetic, and no string functions: a choice that needs more is a script (§4.4).

#### Project-Wide `[env]`

A top-level `[env]` table (`[tool.zox.env]` in `pyproject.toml`) applies to every task, below the task's own `env` (§5.5). Since it is not one task's, its conditions may test only `env.*` and `host.*`, and its values may use only the `{root}` and `{cpus}` placeholders.

#### Example (from the `dataeval` port, §8.1)

```toml
[env]  # every task; a task's own env still wins
NUMBA_CACHE_DIR = { value = "{root}/.numba-cache", unless = { env.NUMBA_CACHE_DIR = true } }

[tasks.lint]
groups = ["lint"]
options.check = { type = "flag", default = { env = "CI" }, help = "Check formatting instead of fixing it" }
commands = [["ruff", "format", "--preview", { add = ["--check"], when = { opt.check = true }, else = ["."] }]]

[tasks.test]
package = "editable"
matrix = { python = ["3.11", "3.12", "3.13", "3.14"] }
default = { matrix.python = "3.11" }
depends_on = [{ task = "lint", when = { env.CI = [false, ""] } }]  # CI unset or empty, as `check` reads it
options.clear-cache = { type = "flag", help = "Delete the Numba cache first" }
options.workers = { type = "int", default = [{ env = "TEST_WORKERS" }, 4], help = "pytest-xdist workers" }
cpus = "{opt.workers}"
commands = [
  { argv = ["sh", "-c", "rm -rf \"$NUMBA_CACHE_DIR\""], when = { opt.clear-cache = true } },
  ["pytest", "-n", "{cpus}", "{posargs}"],
]

[tasks.doctest]
package = "editable"
commands = [["pytest", "--doctest-modules", "{posargs}",
             { add = ["src/dataeval", "docs/tests"], unless = { posargs = true } }]]

[tasks.docs]
default = false
package = "editable"
options.skip = { type = "flag", help = "Build without executing notebooks" }
extras = ["{opt.device}", "opencv", { add = ["onnx"], when = { opt.device = "cpu" }, else = ["onnx-{opt.device}"] }]
commands = [
  { argv = ["bash", "docs/fetch-docs-cache.sh"], when = { opt.skip = false, env.DOCS_CACHE_RESTORED = [false, ""] } },
  { argv = ["sphinx-build", "-b", "html", ".", "../../output/docs/html"], cwd = "docs/source", env = { NB_EXECUTION_MODE_OVERRIDE = { value = "off", when = { opt.skip = true } } } },
]

[tasks.docs.options.device]  # too long for one line in pyproject.toml (TOML 1.0)
choices = ["cpu", "cu126", "cu130"]
default = [{ env = "DATAEVAL_NOX_UV_EXTRAS_OVERRIDE" }, { file = ".cuda-version" }, "cpu"]
```

`zox`'s parser accepts TOML 1.1, where an inline table may span lines, so that layout is fine in a `zox.toml` that only `zox` reads. It is never fine in `pyproject.toml`, which other tools parse with TOML 1.0 parsers: Python 3.12's `tomllib` rejects it. A project whose own tools read `zox.toml` keeps it TOML 1.0 too: `dataeval`'s docs cache key reads it with `tomllib` (§8.1). The spec's examples keep inline tables on one line, so they paste into either file.

### 4.4 Scripts, and Why No Embedded Language

Programs stay ordinary programs. A task runs a script like any other command: `["python", "scripts/export_deps.py", "{posargs}"]` runs in the task's venv, with its log, report entry, and process-group teardown (§6.3). A script keeps its own `argparse` and receives the arguments after `--` unchanged, without declaring them as options, and one script with subcommands can serve several tasks. Scripts find a per-task temp dir in `ZOX_TMPDIR` (§5.5). `zox graph` shows a script task's invocation, arguments, environment request, and prerequisites, but not what the script does inside, just as it cannot show pytest's.

**Why options and conditions rather than an embedded language.** A survey of 19 noxfiles, `dataeval`'s and 18 from public projects including `pip`, `urllib3`, `cryptography`, `pybind11`, PyO3, and `scikit-build-core` (counted by text pattern, so approximate):

| What the noxfile's Python does | Files | Covered by |
| :--- | ---: | :--- |
| Passes arguments through to a task | 18 | `{posargs}` |
| Runs real programs: subprocess, JSON, regex, temp dirs, written files, git, downloads | 14 | scripts |
| Chooses arguments conditionally (`x if cond else y`) | 11 | conditions |
| Parses posargs into named options (8 with `argparse`) | 9 | options |
| Branches on CI / on the OS | 7 / 7 | `env.*` / `host.*` conditions |
| Supplies default arguments when posargs are empty | 7 | `unless = { posargs = true }` |
| Orders sessions with `requires=` | 0 | `depends_on` |

Starlark (`zox.star`, planned in v1.2) would have covered the middle rows, but it cannot run programs or write files, so the heaviest logic would have stayed in scripts anyway; its `read_file()` survives as the `file` option source. It also has a cost: `starlark` 0.14.3 brings 152 crates where all of `zox` uses 52, and turns a 0.44 MB hello-world binary into 11.75 MB (default release profile, unstripped; `zox` is 3.4 MB). Starlark, and a Python config file that generates the plan, are deferred: they return only if both M2 ports (§8) hit the same need that options, conditions, and scripts handle badly.

**Not added, with the evidence:** a temp-dir placeholder (5 of 19 call `session.create_tmp()`; scripts have `ZOX_TMPDIR`); glob expansion in `argv` (it would expand at run time, so `zox graph` could not show the arguments; tools and `sh -c` expand their own); portable file deletion (`rm -rf` works while `zox` is Unix-only); skipping a whole task at run time (2 of 19); a matrix derived from `requires-python` (1 of 19); and named condition rules (a `rules` table whose names `when` refers to): after `else`, only one condition in the `dataeval` example has more than one key, and none repeats, while names would add a second place to look, scoping, and errors for unknown or unused names. They return if a port writes the same multi-key condition three or more times.

---

## 5. Native `uv` Environment & Manifest Model

### 5.1 `uv` Discovery

* Resolves `uv` from `PATH`, overridable via `ZOX_UV_BIN`, to an absolute path at startup: `uv` runs from the project root, so a relative `ZOX_UV_BIN` or `PATH` entry is anchored to the directory `zox` was started in.
* Checks the minimum supported `uv` version, **0.8.0** (the oldest release with every flag in §5.3; `uv venv --clear` arrived in 0.8.0), on startup and exits with install instructions if `uv` is missing or older.

### 5.2 Per-Task Isolated Virtualenvs & Materialized Manifests

In v1, `zox` creates **one isolated virtualenv per task ID** (`.zox/envs/<slug>/`), relying on `uv`'s global hardlink/reflink cache for near-instant installs. Cross-task venv pooling is deferred until benchmarked on cross-filesystem setups.

**The `.zox/` directory.** When `zox` creates `.zox/`, it writes `.zox/.gitignore` containing `*`, as `uv` does for `.venv`, so `git`, `ruff`, and `typos` skip it without project configuration. Every path `zox` hands to `uv` or to a command (venv, `PATH` entry, `UV_PROJECT_ENVIRONMENT`, `ZOX_TMPDIR`, wheel) is absolute, so a command `cwd` cannot change what it points to.

**On-disk names.** Directories and log files use a slug of the task ID, never the ID itself, because `[` and `]` are glob metacharacters and matrix values can hold path separators. The slug replaces every character outside `[A-Za-z0-9._-]` with `-`, collapses runs of `-`, keeps the first 100 characters, trims trailing `-`, and appends `-` plus the first 8 hex digits of the ID's SHA-256: `test[python=3.12]` → `test-python-3.12-1a2b3c4d`. The cap keeps a name with its suffix (`.lock`, `.log`) within the filesystem's 255-byte limit however long the ID is. The CLI, log prefixes, and reports keep the canonical ID.

**Reconcile, don't skip.** Every run reconciles each task venv with one idempotent `uv` call (§5.3). `uv` already detects a changed lockfile, changed sources or index settings, and a rebuilt project, and makes no changes when nothing differs. A second staleness check in `zox` would duplicate that logic and could only be less correct.

After provisioning, `zox` writes a **Materialized Environment Manifest** (`.zox/envs/<slug>/zox-manifest.json`) recording:

* The environment request (mode, groups, extras, packages, python request, resolution).
* The interpreter as the venv's `pyvenv.cfg` records it: `home`, `implementation`, and `version_info`. The interpreter is pinned to its **minor** version by design: for a `uv`-managed Python, `home` is the minor-version link and `version_info` is `3.X`, so a patch upgrade keeps the venv and its environment ID.
* The `uv` version.
* The installed inventory, `name==version` for each `*.dist-info` in the venv's `site-packages`, followed by its PEP 610 `direct_url.json` when present (source path or URL, VCS commit, editable flag), so a same-version package from another source changes the environment ID. It is read from disk, so no process runs after provisioning. In `wheel` mode the manifest also records the installed wheel's SHA-256, since a rebuilt wheel keeps its path.

`zox` deletes and recreates the venv when the python request changes or its interpreter's `home` no longer exists (for example, that Python was uninstalled). With no `python` request, `uv` picks the interpreter (`.python-version`, `requires-python`); if provisioning switched it to another implementation or minor version, `uv venv --allow-existing` would keep the old venv's scripts, so `zox` deletes the venv and provisions it once more. The manifest's SHA-256 is the environment ID in the run report, so a lockfile update or a rebuilt same-version wheel produces a new ID. The manifest never gates reuse.

**Kept manifests.** After writing a venv's manifest, `zox` also keeps it at `.zox/manifests/<env_id>.json`. The file holds the manifest's compact JSON, the exact bytes the environment ID hashes, so its SHA-256 is its name. A file that already exists is left alone; a new one is written under a temporary name and renamed, so a concurrent run never reads part of one. Failing to keep a manifest fails the task's provisioning, so every environment ID in a report names a kept manifest, even after that task's venv has changed.

> `ponytail:` kept manifests, like run logs, are never deleted. Add pruning when `.zox/` grows enough to matter.

**Source-tree lock.** Provisioning steps run in parallel, as task commands do. A provisioning step is a task's `uv` calls or a wheel build node. Concurrent builds of one source tree race on build outputs (for example, `hatch-vcs` writing `_version.py`), so every step that may run the project's build backend holds the source-tree lock: within a run, a wheel build node exclusively and a task's provisioning shared. Sharing is safe because uv serializes, and caches, the editable builds its syncs run; it does not serialize `uv build`. (An in-tree backend that logged its calls showed both on uv 0.8.0, 0.12.6, and 0.13.14: five concurrent editable syncs ran the backend once, while concurrent `uv build`s overlapped each other and the syncs.) That serialization lives in uv's cache: with the cache off (`UV_NO_CACHE`, `--no-cache`, or `no-cache = true`), every call gets a fresh temporary cache and concurrent editable syncs overlap. So the first task that installs the project runs `uv cache dir` twice, each in its own process group, torn down like a command's when it exits or the run is cancelled (§6.3); if the answers differ, or the probe fails, the run's provisioning that installs the project takes the tree lock exclusively, and the run says why. Between runs the lock is always exclusive, because two runs may use different caches: a run holds `.zox/tree.lock` while any of its steps holds the tree, so concurrent runs take turns provisioning while their commands still run in parallel. The project is built and installed only through `package`, never by a task command.

A step that waits for the source-tree lock held by another `zox` process says so in its log and on the terminal; this run's own steps take turns silently. A wheel build waits until every task already dispatched has had its turn at the lock: their provisioning usually takes milliseconds when nothing changed, while the build holds the tree alone for seconds. A task also holds `.zox/locks/<slug>.lock` from before provisioning until its last command exits, because its venv and `ZOX_TMPDIR` are shared by every run: a second `zox` running the same task waits, and says so, rather than reprovisioning the venv under the first. Different tasks in concurrent runs still run in parallel. The task lock is always taken before the source-tree lock, so two runs cannot deadlock. Deleting a venv runs off the scheduler thread, so a large one does not stall other tasks' output or `Ctrl+C`.

> `ponytail:` one `uv` call per task per run, even when its environment is current. Add a manifest fast path if warm runs show uv's no-op syncs dominate.

### 5.3 Explicit Environment Modes & `uv` Commands

Default dependency groups are **never** installed implicitly (`--no-default-groups`), preventing utility tasks like `docs` from inheriting `dev`.

| Mode | Behavior | Exact `uv` Invocation |
| :--- | :--- | :--- |
| **`locked`** (default) | Validates `uv.lock` freshness; rejects ad-hoc `packages`. Supports `[tool.uv] conflicts` groups/extras natively. | `UV_PROJECT_ENVIRONMENT=<venv> uv sync --locked --no-default-groups [--python <spec>] [--no-install-project] [--group ...] [--extra ...]` |
| **`frozen`** | Uses `uv.lock` without freshness check; rejects ad-hoc `packages`. | `UV_PROJECT_ENVIRONMENT=<venv> uv sync --frozen --no-default-groups [--python <spec>] [--no-install-project] [--group ...] [--extra ...]` |
| **`resolved`** | Resolves this cell's requirements from scratch on every run and syncs the venv to exactly that set. Supports `resolution = "lowest-direct"`. | `uv venv --allow-existing <venv> [--python <spec>]` → `uv pip install --python <venv> --exact --upgrade --resolution <strategy> [-r pyproject.toml --extra ...] [--group ...] [<packages>...] [<project>]` |

`locked` and `frozen` need `uv.lock`; without one, planning fails with a diagnostic telling the user to run `uv lock`. Only selected tasks are checked, so a project without a lockfile can still list its tasks and run the ones that do not need it. Empty environments (below) never read `uv.lock`, in any mode.

**`--upgrade` is required:** without it, `uv pip install` prefers versions already in the venv. Verified with `uv` 0.12.6: a venv holding `iniconfig==2.0.0` kept it under `--exact --resolution lowest-direct "iniconfig>=1.0"`, and adding `--upgrade` selected `1.0.0`. A minimum-dependency cell would otherwise silently test higher versions left over from an earlier run.

`zox` passes `--quiet` to `uv venv`, whose only other output is an activation hint that does not apply to task venvs.

**Empty environments:** a `package = "none"` task with no `groups` (and, in `resolved` mode, no `packages`) gets `uv venv --clear <venv> [--python <spec>]` on every run and no install step. `uv sync` without `--only-group` would install the project, and `uv pip install` with no inputs exits with an error. Recreating an empty venv takes milliseconds and is that environment's reconcile step.

**Why not `uv pip compile` + `uv pip sync`:** a compiled requirements file loses the index each `[tool.uv.sources]` entry pinned, so a pin from an `explicit = true` index cannot be synced (`--emit-index-url` emits only the default index). Verified on dataeval with `uv` 0.12.6: `torch==2.2.0+cpu` compiles and then fails to sync. `uv pip install --exact` reads `pyproject.toml` directly and honors `[tool.uv]` sources, indexes, and `constraint-dependencies` in one step.

**`package` × `env_mode`:**

| `package` | `locked` / `frozen` | `resolved` |
| :--- | :--- | :--- |
| `none` | `--only-group <g>` per group, replacing `--group`/`--no-install-project`: only the groups are installed, not the project's dependencies. `extras` is a config error. | No `-r pyproject.toml`: only `groups` and `packages` are installed. `extras` is a config error. |
| `editable` | `uv sync` default (editable project) | `-r pyproject.toml --extra ...` plus `-e .` |
| `wheel`, `sdist` | `--no-install-project`, then `uv pip install --python <venv> --no-deps --reinstall-package <name> <wheel>` | `-r pyproject.toml --extra ...` plus `<wheel>`, with `--reinstall-package <name>` |

`--reinstall-package` is always passed in `wheel` and `sdist` modes because a rebuilt wheel can keep its version number.

### 5.4 Opt-In Package Installation

* **`none` (default):** Only the listed `groups` (and `packages` in `resolved` mode): neither the project nor its dependencies. A tool-only task such as `lint` never pulls in the project's dependency tree.
* **`editable`:** Installs the current project in editable mode.
* **`wheel`:**
  * **One Build per Python Request:** Whether a build backend produces a pure-Python or a platform wheel is unknown until it runs, so the plan has one `BuildNode` per distinct `python` request among `wheel`-mode tasks, and each such task depends on its node. A build node inherits its consumers' `depends_on`, so it reads the checkout only after their prerequisites (such as a fixer like `lint`) finish; tasks share a node only when their `python` request and `depends_on` both match, which also keeps one wheel task depending on another from forming a cycle. A node empties `.zox/wheels/<run_id>/<slug>/`, then runs `uv build --wheel [--python <spec>] --out-dir <that dir>`, so exactly one wheel is present. The directory belongs to one run, so a concurrent `zox` building the same node cannot replace a wheel this run has yet to install; the run removes it when it ends, and only warns if it cannot. The node hashes its wheel once, for every task that installs it.

    > `ponytail:` a pure-Python project builds an identical wheel once per Python. Share one build across requests if build time shows up in benchmarks.
  * **Host `PYTHONPATH` Dropped:** Removes inherited `PYTHONPATH` (§5.5), so a host path cannot shadow the installed wheel. `python` still puts its working directory on `sys.path`, so a `python -c` child can import test helpers from the root, as under `nox`. A `src/` layout keeps the checkout's own package off that path, and `wheel` mode assumes one. M1 also set `PYTHONSAFEPATH=1`; that guarded nothing in a `src/` layout and broke `dataeval`'s first `deps` run (§8.1), so it is gone.
* **`sdist`:** As `wheel`, but the build node runs plain `uv build`, which builds the sdist and then the wheel from that sdist, and its ID carries `via=sdist`. A file the sdist leaves out is then missing from the installed package, as it would be for a user installing from the sdist, so the tests catch it; `pip`'s `test` session installs pip from its sdist for this reason (§8.3). `wheel` and `sdist` tasks never share a build.

### 5.5 Command Environment

Each command runs with:

* **The host environment, inherited in full**, as `nox` does. Precedence, lowest to highest: host, project `[env]`, task `env`, command `env`. An entry dropped by its condition (§4.3) leaves the value below it in place.
* **The task venv activated:** `VIRTUAL_ENV=<venv>`, `<venv>/bin` (`Scripts` on Windows) prepended to `PATH`, and `UV_PROJECT_ENVIRONMENT=<venv>`, so `uv pip install` or `uv sync` run inside a task targets that task's venv.
* **`ZOX_TMPDIR`** set to the task's temp dir (§6.3).
* **Inherited `PYTHONPATH` removed** in `wheel` and `sdist` modes, unless the task or command `env` sets it (§5.4).
* **Color requested** when `zox`'s own output is colored (§6.4): `FORCE_COLOR=1`, `CLICOLOR_FORCE=1`, and `PY_COLORS=1`, each unless the task's environment already sets it, so tools color their output into the pipe as they would on a terminal. Logs keep the escape codes; the TUI strips them from its tails and keeps them in failure output.
* **The terminal's width** when `zox`'s stdout is a terminal it would draw on, with a `TERM` that is set and not `dumb` and no `CI` (§6.4): `COLUMNS` set to the columns a line of output gets there, the width `zox` draws at (one less than the terminal's) less the live block's two-column indent of its tails, or plain mode's `[id]` prefix, and at least 40, unless the task's environment already sets it. It is read as each command starts, so a resize reaches the next command, and logs keep the width the command had. An `interactive` task has the terminal itself and gets none. In a pipe or in CI, tools keep their own default, 80 columns for Python's: they write into `zox`'s pipe and cannot see a terminal.

Executables are looked up on that `PATH`. Tools outside the venv (`git`, `bash`, `rm`) run without an opt-in flag.

`zox`'s own `uv` calls (§5.3) run without the host variables that override a choice `zox` makes with a flag or `UV_PROJECT_ENVIRONMENT`: `UV_LOCKED`, `UV_FROZEN`, `UV_PYTHON`, `UV_NO_GROUP`, `UV_NO_DEV`, `UV_NO_EDITABLE`, `UV_NO_INSTALL_PROJECT`, `UV_NO_INSTALL_WORKSPACE`, `UV_PROJECT`, `UV_WORKING_DIR`, and `VIRTUAL_ENV`. A host `UV_LOCKED=1` turns `uv sync --frozen` into a hard error, and `UV_NO_GROUP=test` makes `uv sync --only-group test` install nothing and succeed, so the task would run the host's tools from `PATH`; an activated venv's `VIRTUAL_ENV` only adds a warning to every `uv sync` (all verified with `uv` 0.12.6). Task commands still see those variables.

---

## 6. Selection, Execution & Output Contracts

### 6.1 CLI Interface

Matrix selection uses **explicit structural parameterization** (`-m key=val`):

```bash
zox                                         # Run all tasks where default = true
zox list                                    # List tasks in declaration order, with default status
zox run test                                # Run all matrix combinations of family 'test'
zox run test -m python=3.12 -m django=5.0   # Parameterized matrix slicing
zox run 'test[python=3.12]'                 # An exact task ID, as printed in log prefixes
zox run lint test -m python=3.13 -- -k "test_auth" -x
zox run docs --device cu126 --skip          # Task options follow their target (§4.3)
zox run docs --help                         # A task's options
zox run test --clear-cache -- -k auth       # Posargs reach named targets, never prerequisites
zox run --parallel 4 --fail-fast            # At most N tasks at once (N >= 1) & early abort
zox run --verbose                           # Stream prefixed logs
zox run --tail 3                            # Output lines under each running task (default 5, 0 for none)
zox graph --format dot                      # Dump resolved TaskGraph IR (dot | json)
zox graph test -m python=3.12               # Same selection as `run`: the exact plan it would execute
```

Targets match a family name or an exact task ID. Options after a target bind to that target, and `zox`'s own long flags come before the first target (§4.3); `zox list` shows each task's options, under the first line of its family. It lists tasks in declaration order, not plan order: once conditions can drop dependencies, plan order depends on the host and the options. `zox graph` takes the same targets, options, and `-m` filters as `zox run`, which replaces a separate `--dry-run` flag.

### 6.2 Selection & Dependency Rules

| Case | Contract |
| :--- | :--- |
| Select `test` with `-m python=3.12` | Filter requested `test` roots, then pull in their required `depends_on` closure. |
| Repeated `-m` | Values for the same key are ORed; different keys are ANDed (`-m python=3.11 -m python=3.12 -m django=5.0`). |
| `-m python=3.14` with no target | Each default cell moves to the cell with the filtered values, keeping its other values, so a bare `zox -m python=3.14` runs the default set on 3.14; a default family with no such cell is an error, as a named target would be. |
| Selected root lacks the `-m` key | `-m` filters only tasks that have that parameter, so `zox run lint test -m python=3.13` still runs `lint`. |
| `-m` key on no selected root | Reject the plan (exit `2`), so a typo such as `-m pyhton=3.12` cannot silently select every cell. |
| Options after a target | Bind to that family's selected cells; prerequisites keep their defaults, and a task that is both a root and a prerequisite takes the root's options (§4.1). An unknown option, an invalid value, or a family named twice with different values rejects the plan (exit `2`); a `zox` long flag written after a target is reported as that target's unknown option, with a hint to move it before the first target. |
| Arguments after `--` | Reach the selected roots only (§3); tasks pulled in through `depends_on` never see them. |
| Selected command empty after posargs | Reject the plan (exit `2`) naming the task, e.g. `[["{posargs}"]]` run without arguments after `--`. Unselected tasks are not checked. |
| Dependency lacks matching param | Preserve it (`-m python=3.12` does **not** drop `lint`). |
| Dependency names a matrix family | Defaults to **fan-in** (wait for all cells). Optional explicit matching: `build[python={matrix.python}]`, where placeholders resolve against the dependent's own cell. |
| Conditional dependency | A `depends_on` entry dropped by its condition (§4.3) is not an edge; `zox graph` shows the plan without it. |
| Required dependency excluded or missing | Reject the plan (exit `2`); **never** silently drop an edge. |
| Explicit selection matches nothing | Return a clear diagnostic and nonzero exit code. |
| Dependency fails | Mark dependents as `blocked`; independent tasks continue unless `--fail-fast` is set. |
| Exit code | `0` only if every selected task passed; otherwise `1`. Config and plan errors exit `2` before anything runs. A run stopped by `SIGINT`, `SIGTERM`, or `SIGHUP` writes its report, then ends by that signal (shells see `130`, `143`, or `129`), because a shell stops a script on `Ctrl+C` only if the child died by `SIGINT`. |

### 6.3 Scheduler, CPU Budgeting & Cancellation

* **CPU-Budget Scheduler:** Rather than scheduling naive task slots, the `tokio` scheduler manages a pool of `host.cpus`. Tasks with `cpus = N` reserve `min(N, pool)` units; `cpus = "auto"` reserves the whole pool. The reservation is injected into `argv` as `{cpus}`, so its value depends only on `host.cpus` and the plan, both of which `plan.json` records.
* **Task Limit:** `--parallel N` caps how many nodes (tasks and wheel builds) run at once, and changes no reservation: `zox run --parallel 1` runs one task at a time, and a `test` with `cpus = 4` still gets `-n 4`.
* **Dispatch Order:** Ready tasks dispatch in plan order. A task that does not fit in the free CPUs waits, and later tasks wait behind it (no backfill), so `auto` tasks cannot starve.
* **No Memory Budget:** The scheduler budgets CPUs only. Tasks that each need gigabytes (pyright, `pytest -n`) can exhaust memory when they run together.

  > `ponytail:` CPU-only budget. Add a `memory` budget if a project runs out of memory; `dataeval` peaked at 6.3 GiB (§8.1). Until then use `--parallel 1`.
* **Interactive Tasks:** Any task with `interactive = true` runs solo, inherits stdin/stdout/stderr directly, and disables the TUI.
* **Task Temp Dirs:** Each task receives an isolated `ZOX_TMPDIR` at `<root>/.zox/tmp/<slug>/` to reduce parallel checkout collisions.
* **Command Processes:** A non-interactive command gets stdin from `/dev/null` and its own process group; when its main process exits, anything left in that group is torn down like a cancelled task (below), so nothing outlives it. Output is read in lines of at most 64 KiB (never splitting a UTF-8 character), and for at most one second after teardown, after which any unterminated output already read is still logged, so a process that left the group (`setsid`) cannot hold the task open. `zox` looks the program up on the command's `PATH` itself, so a typo reports `command not found` even when an unsearchable `PATH` entry makes `execvp` report `EACCES`.
* **Fail-Fast & Teardown:** Each task runs in its own process group (`setpgid` on Unix, Job Objects on Windows). On `Ctrl+C`, `SIGTERM`, `SIGHUP`, or `--fail-fast`, `zox` stops starting new tasks, sends `SIGTERM` to each active task's process group and `SIGKILL` once the 5-second grace period ends, unless the whole group exited first, so a worker's cleanup is not cut short when its parent exits (Job Object termination on Windows). An interactive task shares `zox`'s process group and already received the terminal's `Ctrl+C`: it gets the grace period to exit, then `SIGTERM` and `SIGKILL` sent to its pid alone, and reports interrupted tasks as **`cancelled`** (distinct from `failed`). A second stop signal skips what is left of the grace period and sends `SIGKILL` at once; a `--fail-fast` stop does not count as the first, so a task's cleanup keeps its grace until the user asks twice. Because each task has its own process group, a harness that signals only `zox` (`timeout`, `docker stop`, CI cancellation) reaches the tasks only through this teardown. For the same reason the terminal's `Ctrl+Z` stops only `zox`'s own group, so `zox` stops each running command's process group with `SIGSTOP` before it stops itself, and continues them with `SIGCONT` when it is resumed, by `fg` or `bg`. A node that fails inside `zox` (a panic) kills what is left of its command's process group and fails, and the run goes on to its report.
* **Durable Logs & Reports:** Full stdout/stderr streams to disk under `.zox/logs/<run_id>/<slug>.log` (in-memory ring buffers for the TUI arrive in M3, §6.4). The run ID is the start time in seconds and `zox`'s pid, with `-2`, `-3`, … added when another run, such as one in a container sharing the checkout, already took that directory; a run that ends before writing its plan leaves none. Each command and `uv` call begins with its command line, quoted as a shell would take it (`$ uv sync --locked --only-group lint`), in the log and wherever its output reaches the terminal, so a log reads as the run did. A log write that fails (a full disk, a file size limit) is reported once on the terminal and fails the task, while its output keeps flowing to the terminal (in the TUI, as plain prefixed lines, §6.4), and `report.json` records the error as the task's `log_error`. Every run emits a machine-readable JSON report (`.zox/logs/<run_id>/report.json`) containing task outcomes (a blocked task's with the prerequisite that blocked it, `blocked_by`, §6.4), timings, exit codes (a failed `uv` call's included), and materialized environment IDs, with the run's own `seconds` and, when it stopped with work left to run, `stop`, what stopped it: `{"reason": "fail_fast", "task": "lint"}` or `{"reason": "signal", "signal": 2}`. Each task's timing splits into `provision_seconds` (its `uv` calls, after any lock wait) and `command_seconds` (one per command that ran), so the rest of `seconds` is lock waits and `zox` itself; the run ends with a table of every task's outcome and time, then a line counting outcomes with the run's time and one naming the report's path (§6.4). Paths on the terminal are relative to the directory `zox` ran in, with `../` when it ran in a subdirectory of the project, so they can be copied as printed. Before any task starts, `zox run` also writes the plan it executes to `.zox/logs/<run_id>/plan.json`, the JSON `zox graph` prints for the same command. The plan's provenance records only the SHA-256 of each environment variable a condition or an option default read. The hash is unsalted: it hides a long random value, but anyone with the plan can recover a short or guessable one (a PIN, `true`) by hashing candidates, so a condition should not test such a secret. A value that reaches a task through an option is resolved into the plan wherever the task uses it: the option's value, `argv`, and `env` entries, as `zox graph` shows them. Variables a task only inherits are not recorded, so a secret that must stay off disk should reach the task that way, not through an option or a templated `env` entry. Terminal output is written by a thread of its own, so a stdout nobody reads (a full pipe, a paused terminal) cannot stall `Ctrl+C` or teardown: up to 16 MiB waits for it, past that lines are left out of the terminal, never the logs, and counted, and after a cancellation `zox` waits at most one second for stdout before exiting.

### 6.4 Output Modes

* **Plain / CI Prefix Stream (Milestone 1 & `--verbose` / Non-TTY):** Streams aligned, color-coded prefixed lines (`[test[python=3.12]] ...`), emitting native CI log-group markers (`::group::` on GitHub Actions) when detected. On a terminal a prefix shows the ID as the live block's ID column shortens it (Fitting the screen, below); a pipe or CI keeps the whole ID. Each command's output follows its command line (`[lint] $ ruff check .`), with `$` dim and the command cyan, so in a CI log, as in nox's, what ran stands apart from what it printed. Each task's last line stands apart too, in the live block's glyph and colors: its outcome and time (`[lint] ✓ passed (0.5s)`, `[doctest] ✗ failed (4.0s)`), or the prerequisite that blocked it, in red (`[docs] ⊘ blocked by doctest`). The run ends with the TUI's end table (The end of the run, below), at the terminal's width, or in a pipe or CI at 80 columns with whole IDs, wider only for an ID longer than 39 columns.
* **Inline TUI (Milestone 3, Default on a Terminal):** A live block at the bottom of the terminal, as `uv` and `cargo` draw theirs, drawn with plain escape codes: `ratatui`'s inline viewport keeps the height it was created with, and this block grows and shrinks (Fitting the screen, below). It never takes over the screen and reads no keys, so the scrollback keeps the whole run. It changes one terminal setting: echo is off while it draws, so keys typed during a run, an Enter included, cannot shift the block; they still reach the shell afterwards. Color is understated and mostly marks failure: green `✓`, red `✗`, yellow `⊘`, dim for cancelled, and cyan for the running spinner and program. A failed row's ID is bold red, with a faint red rule to its time and its log path in dim red; a blocked task's culprit is red; output tails and times are dim, and a passed task's ID is plain. M3's visual pass (§7) checks them. At 80 columns, during a `dataeval` run:

  ```text
  $ zox run
  ✗ doctest            exit 1 ─────────────────────────────────────────────── 0:18
  ⋮ 20 earlier lines, in full when the run ends
  FAILED src/dataeval/core/_bias.py::dataeval.core._bias.balance
  ======================== 1 failed, 212 passed in 17.41s ========================
  ⠹ test[python=3.12]  running pytest                                         0:31
    tests/core/test_bias.py::test_parity PASSED                             [ 42%]
    tests/core/test_bias.py::test_ranks PASSED                              [ 43%]
    tests/core/test_bias.py::test_mutual_info PASSED                        [ 43%]
    tests/core/test_drift.py::test_ks_test PASSED                           [ 44%]
    tests/core/test_drift.py::test_mmd PASSED                               [ 44%]
  ⠹ test[python=3.13]  provisioning (uv sync)                                 0:12
    Using CPython 3.13.7
    Creating virtual environment at: .zox/envs/3f9c1a2e
    Resolved 187 packages in 6ms


  ⠹ type[python=3.13]  waiting for lock (another zox)                         0:04





  2 passed · 1 failed · 3 running · 3 queued                 0:42 · ctrl+c to stop
  ```

  * **Live block:** one row per node in progress (tasks and builds): its glyph (a spinner), ID, stage, and elapsed time, and under it the last 5 lines of its output (`--tail N`, `0` for none), rows it keeps from its start, blank until output arrives, so the block holds its height while tasks hand over. The stages are `waiting for lock` (held by another `zox`), `provisioning` (its `uv` calls), `building`, and `running <program>`, with `k/n` when the task has several commands, so a command that prints nothing never looks like setup. Below the rows, one summary line counts outcomes and running and queued tasks, leaving out zeros, and shows the run's elapsed time and `ctrl+c to stop`. Queued tasks appear only in that count. The block redraws only on change, the spinner's frames included, at most 30 times a second.
  * **One task at a time:** when the scheduler can never run two of the plan's nodes at once (`--parallel 1`; one task and the builds it needs; tasks that each reserve the whole pool, as `cpus = "auto"` does; or any plan on one CPU), each node's output streams above the block whole, as running the tool directly would show it, in place of a tail. A header names each node as it starts (`▸ lint`, the marker cyan and the ID bold); each command and `uv` call follows its command line (`$` dim, the command cyan); and the tool's lines keep their colors, unprefixed. The block keeps only the running row and the summary line. A failure's output is then already on screen, so its row joins the block with nothing under it, and the end of the run shows it only in the end table. A failed log write changes only its rows (`log write failed`, `log incomplete`), since the output already streams.
  * **Finished nodes, in bubbling order:** a passed node leaves the block, and the summary line counts it; only the end table lists it, so no pass is shown twice. Failures and skipped tasks join the top of the block: first each failed task's row (`✗`, with its exit code), then each skipped task's, cancelled or blocked with the prerequisite that did not pass (`⊘ docs  blocked by lint`). Under a failed row is the command or `uv` call that failed, its command line and then its output, without a prefix, so a tool's lines, made to the terminal's width (§5.5), still fit it. While the run lasts the block must fit the screen, since a terminal cannot move lines once they scroll into its scrollback, so a failure shows as much of the end of its output as fits, after `⋮ N earlier lines, in full when the run ends`.
  * **The end of the run:** the block is replaced by each failure's row and full output, replayed from its log through the terminal writer of §6.3, so that writer's 16 MiB limit and one-second wait after a cancellation still hold: lines past the limit are left out of the terminal, never the log, and counted. Then, after a blank line and a dim rule, comes the end table, as plain mode ends too: one row per task, its glyph, ID, outcome (`passed`, `failed (exit 1)`, `blocked (by lint)`, `cancelled`), and time; passes first, then skipped tasks, then failures, each with its log's path on a dim line under it (`└─ log: .zox/logs/…`), so what failed and where to look sit just above the counts, on screen without scrolling up. A blank line, then `Summary:` counts outcomes with the run's time (`2 passed, 1 failed, 1 blocked (total 0:08)`) and `Report:` gives the report's path, both aligned with the outcomes. Passed tasks print no output.
  * **A failed log write:** a task whose log write fails (§6.3) can no longer be replayed from its log, and its tail keeps only its last lines, so from then on its output prints above the block in plain mode's prefixed form through the terminal writer of §6.3, beginning with what its log already holds. Its row shows `log write failed` until it ends; its failure entry shows the error in place of its output (`log incomplete: No space left on device; output above`); its log line in the end table ends with `(incomplete)`; and `report.json` records the error.
  * **Fitting the screen:** the ID column fits the plan's longest ID, up to a third of the width and at least 8 columns; a longer ID is shortened in the middle with `…`, so the task name and its last matrix value stay visible. IDs that would shorten alike, as matrix IDs that differ only in a middle value do, each keep the values that differ, whole (`test[…GPU]`, `test[…3.12,django=4.2]`), or failing that their place in the plan (`#3`). The folded rows, the end table, a blocked task's culprit, and plain mode's prefixes on a terminal use the same labels; lines printed above the block take them at the terminal's width as it is then. Output lines in the block are cut at the width, never wrapped. The block never passes the terminal's height less one line. Failed and skipped rows take at most half of it: past that, skipped tasks fold into one `⊘ N skipped: …` row, then the oldest failures into one `✗ N more failed: …` row, the newest failures keeping their own rows; the end of the run still lists every failure in full. The running rows take the rest: their tails shrink to 1 line and then to none, and running nodes that still do not fit become one `+N more running` row. Failures' output shares what is left, a line at a time, newest failure first; a failure with room for one line shows its output's last line. A stage that does not fit is shortened (`run pytest`, `uv sync`, `waiting for lock`), then cut with `…`; below 40 columns rows drop their elapsed time. The block reflows on resize. It is not pinned: when fewer nodes run, it shrinks and its bottom moves up, since a terminal cannot bring lines back from its scrollback. The cursor waits on the empty line below the block.
  * **Stopping:** `Ctrl+C` stays the terminal's `SIGINT`, since the TUI leaves the terminal's signal keys on, and takes §6.3's path unchanged, as `SIGTERM` and `SIGHUP` do: the first stops new tasks and starts the grace period, the second kills at once, the report is written, and `zox` ends by the signal (§6.2). From the first, and from a `--fail-fast` stop, running rows show `stopping`, and a line above the summary says why (`stopping after Ctrl+C`, `stopping after lint failed (--fail-fast)`); with no room for that line, the summary line starts with `stopping`. After a `--fail-fast` stop the summary leaves out `ctrl+c again to kill`, since that stop does not count as the user's first (§6.3). On every exit, a panic included, the block is erased and the run's closing lines printed in its place, and the terminal's echo and cursor are restored as `zox` found them; `Ctrl+Z` restores both before `zox` stops. On `SIGCONT` the block comes back only in the foreground (`fg`); resumed in the background (`bg`), `zox` changes no terminal setting, since changing one from the background stops a process with `SIGTTOU`, and writes the plain prefix stream until it is back in the foreground. Only `SIGKILL`, which no program can catch, leaves echo off, until the shell or `stty sane` turns it back on.
* **Mode Selection:** The TUI draws only when stdout is a terminal that `zox`'s process group holds in the foreground (`zox run &` does not), `TERM` is set and is not `dumb`, `CI` is unset or empty (some CI runners give jobs a pseudo-terminal), `--verbose` is not given, and no selected task is `interactive` (§6.3). Otherwise the output is the plain prefix stream. Color follows the same rules in both modes: off when `NO_COLOR` is set and non-empty; otherwise on when stdout is a terminal, or when `FORCE_COLOR` is set and non-empty or `CLICOLOR_FORCE` is set and not `0`, as `uv` and nox read them, so a CI job that sets `FORCE_COLOR` (dataeval's does) gets a colored log. Forced color never draws the TUI. stdin plays no part, since the TUI reads no keys.
* **Blocked Tasks:** In both modes and in `report.json` (`blocked_by`), a blocked task names the prerequisite that did not pass, the one whose failure or cancellation blocked it, not an intermediate blocked task.

**Look and feel:** The look and feel is part of the deliverable. Both modes are held to five pillars: clean, simple, instantly understandable, responsive, and intuitive. Milestone 3 turns them into acceptance criteria (§7).

**Deferred from Milestone 1:**

* `--verbose` is accepted and has no effect: plain mode always streams every line, so there are no in-memory ring buffers yet. Ring buffers and collapsed output arrive with the M3 TUI.
* CI log-group markers (`::group::`) are not emitted: GitHub needs a group's lines to be contiguous, and parallel prefixed output interleaves them. Revisit for `--parallel 1` or in M3.
* Windows (Job Objects, `Scripts/`).

---

## 7. Rust Crate Layout & Milestones

### Crate Layout

One package: a library plus the `zox` binary. Modules take the place of crates; split one out only when it needs its own release cadence or compile-time isolation.

```text
zox/
├── Cargo.toml                  # Single package: library + binary `zox`
├── src/
│   ├── main.rs                 # clap CLI: run (default), list, graph; per-target options; error → exit 2
│   ├── lib.rs                  # Module list; integration tests import the library
│   ├── ir.rs                   # Unified TaskGraph IR, slugs, dependency edges, topological order
│   ├── template.rs             # Placeholders: {matrix.KEY}, {opt.NAME}, {root}, {posargs}, {cpus}
│   ├── config.rs               # zox.toml or [tool.zox]: schema, matrix/exclude, validation, per-cell resolution, build nodes
│   ├── select.rs               # Targets, -m filters, the walk from roots through the dependency closure
│   ├── options.rs              # Task options: declarations, values from the CLI, env, files, literals; help lines
│   ├── cond.rs                 # when/unless conditions, gated items, host facts recorded as provenance
│   ├── uv.rs                   # uv discovery, locked/frozen/resolved modes, manifests, wheel builds
│   ├── proc.rs                 # One process: its group, line pumping, cancellation
│   ├── output.rs               # Terminal writers: the plain / CI prefix stream (M1), the TUI's frames (M3)
│   ├── sched.rs                # CPU budget, plan-order dispatch, blocked/cancelled bookkeeping
│   ├── exec.rs                 # Runs a plan: provisioning, commands, logs, JSON report
│   ├── tui.rs                  # Inline live TUI (M3): the block's state and layout
│   └── term.rs                 # The terminal (M3): size, foreground, echo and cursor, Ctrl+Z
└── tests/                      # Binary-level tests against real uv
```

| Component | Dependencies | Responsibility |
| :--- | :--- | :--- |
| **CLI** | `clap` (derive) | Subcommands, `-m key=val` parsing, per-target options, `--` posargs |
| **Config** | `toml`, `serde` | TOML parsing, options, conditions, declarative matrix `exclude` |
| **Async / DAG** | `tokio`, `indexmap` | CPU-budget scheduler; topological sort and cycle detection are a short hand-written DFS |
| **TUI / Logging** | `libc` (termios, window size, signals), `unicode-width` | Inline TUI written as escape codes, & CI prefix streaming |
| **System / Locking** | `std::fs::File::lock` (Rust 1.89+), `nix` / `windows-sys` | Manifest file locks, cgroup CPU detection, process groups |

### Implementation Milestones

1. **Milestone 1 — Core Engine & Correctness:** IR, TOML config, `zox graph`, `uv` environments (`locked`/`frozen`/`resolved` + materialized manifests + wheel build nodes + checkout import guard), CPU-budget parallel execution with plain prefixed output, cancellation, and JSON run reports.
2. **Milestone 2 — Task Options, Conditions & Real-World Ports:** typed task options, `when`/`unless` conditions, the project `[env]` table, and posargs ownership (§3, §4.3, §6); port `aria-ml/dataeval`'s and `pypa/pip`'s noxfiles to TOML plus ordinary scripts; benchmark against `tox-uv` and `nox --default-venv-backend uv`; and reach the decision gate's verdict (§8).
3. **Milestone 3 — Interactive TUI & Look and Feel:** `tui` module inline live TUI with automatic fallback to plain output (§6.4), and a visual pass over both output modes against the pillars of §6.4. A pseudo-terminal harness in `bench/` measures each criterion on the `dataeval` port. Acceptance:
   * **Speed:** the dataeval benchmark (`bench/dataeval.py`), re-run under a pseudo-terminal so the TUI renders, keeps its wall times within run-to-run noise of plain mode's, cold and warm, serial and parallel.
   * **Startup:** the median of 20 runs, warm file cache, from starting `zox run` to reading the live block's first byte from the pseudo-terminal, is at most 50 ms. No `uv` call is waited on.
   * **Stopping:** `stopping` reaches the screen within 33 ms of the `Ctrl+C` byte at the 99th percentile of 50 trials, each taken during the heavy-output workload; the redraw it triggers does not wait for the frame limit.
   * **Heavy output:** the reference workload is 8 tasks at once, each printing lines of 120 bytes at 10,000 lines a second for 30 seconds (36 MB a task). Each task's time stays within run-to-run noise of the same run with `--verbose` and stdout sent to `/dev/null`, the block redraws at most 30 times a second, and `zox`'s memory does not grow with output: its peak resident size over 120 seconds of the workload is within 10% of its peak over 30.
   * **Visual pass:** colors, glyphs, and layout are designed for both modes, plain and CI output included (alignment, colors, the closing summary line), match §6.4's mockup and fitting rules, and are checked at 80 and 50 columns, with IDs longer than half the width, with more running tasks than rows, with more failed tasks than rows, with a task whose log write fails partway (its whole output must still reach the terminal), with one task at a time (`zox run lint`, and `--parallel 1` over several tasks), in a CI log with `FORCE_COLOR` set, on light and dark backgrounds, and with `NO_COLOR` set.
   * **Exit:** after a pass, a failure, `Ctrl+C`, `SIGTERM`, and a panic, the closing lines are the last thing on the screen, the cursor sits below them, and the terminal is as `zox` found it. A run started with `&`, or stopped with `Ctrl+Z` and resumed with `bg`, runs to its end without being stopped, and `fg` brings the block back.

   **M3 results (2026-12-13).** Measured by `bench/tui.py` on 32 CPUs (AMD Ryzen 9 9950X3D, WSL2, Linux 6.18) and an 80×24 pseudo-terminal, with `zox` at `645978b` plus the frame tick below, uv 0.12.6 (for Speed, `bench/dataeval.py`'s 0.13.14), and `dataeval` at `710f5612`:

   | Criterion | Measured | Limit |
   |---|---|---|
   | Startup, median of 20 runs, each `uv` call made 200 ms slow | 2.7 ms (2.5–3.2) | 50 ms |
   | Stopping, 99th percentile of 50 trials | 1.3 ms | 33 ms |
   | Stopping, median: the redraw does not wait for a frame | 0.4 ms | 8.3 ms, a quarter frame (one that waited: about 16.7 ms) |
   | Heavy output: the slowest task's time, live against `--verbose > /dev/null` | 30.027 s against 30.027 s, 0.3 ms apart | the `--verbose` runs' spread, 2.8 ms |
   | Heavy output: redraws in the busiest second | 30 | 30 |
   | Heavy output: peak memory over 120 s against over 30 s | 5.5 MiB against 5.5 MiB | within 10% |
   | Speed, serial cold: pty against file | 16.80 s against 16.70 s | the file runs' spread, 0.25 s |
   | Speed, serial warm | 3.58 s against 3.61 s | 0.28 s |
   | Speed, parallel cold | 5.67 s against 5.70 s | 0.37 s |
   | Speed, parallel warm | 2.99 s against 3.00 s | 0.17 s |

   Each comparison is of medians of 7 runs a side, within the range of the plain side's runs, so a slow or erratic side under test cannot widen its own tolerance; a heavy-output run's time is its slowest task's `seconds` in `report.json`. Every heavy-output and stopping run is first checked to have done the work (its exit, all 8 tasks' outcomes, and each log's size), and every Speed run to exit 0 with all of `bench/dataeval.py`'s fingerprints, each on the pseudo-terminal having drawn the block. Cold parallel runs take about 5.7 s here, against 3.1 s in §8's first results, with this build and the `zox` installed on 2026-12-10 alike: the machine's state, not M3. The first heavy-output runs counted 31 redraws in a second: the frame tick was 33 ms, a little under a thirtieth of a second, and is now 33.334 ms. `bench/tui.py exit` and `jobs` check the Exit criterion's cases (38 checks, all passing); the panic case is checked by `tests/tui.rs`, since a release build cannot be made to panic on demand.

4. **Milestone 4 — `zox import tox` (tox2zox):** reads `tox config --format json`, in which tox has already resolved its factor conditionals and substitutions, and writes `zox.toml`, listing any setting it cannot translate rather than dropping it. Starts only if the decision gate (§8.4) passes.

---

## 8. M2 Acceptance: Ports, Benchmarks & Decision Gate

M2 is done when:

1. `dataeval`'s and `pip`'s noxfiles are ported to TOML plus ordinary scripts (§8.1, §8.3), with each port's TOML and script lines counted against the noxfile it replaces.
2. Each `dataeval` CI job's command, run with `zox` on a `dataeval` branch, builds the same environments as `nox` does, by the fingerprints of §8.2. `dataeval` is public and `zox` is not yet installable from a public source, so switching `dataeval`'s CI waits for that.
3. The benchmarks of §8.2 are recorded.
4. The decision gate (§8.4) has a verdict.

### 8.1 Session Mapping

All tasks use `env_mode = "locked"` unless noted. The test, type, and verify matrices span `PYTHON_VERSIONS = ["3.11", "3.12", "3.13", "3.14"]`. Test and type set `default = { matrix.python = "3.14" }`, so a bare `zox` runs one Python as `nox` did: sessions without `python=` ran on `nox`'s own interpreter (3.14 in §8.2), and `PYTHON_DEFAULT` (3.11) applied only to `dev`; CI selects its cell with `-m python=$PYTHON_VERSION`. The default set matches `nox.options.sessions`: test, type, deps, lint, doctest, check.

Locally, `lint` rewrites files (`ruff check --fix`, `ruff format .`), so every task that reads the code (test, type, deps, doctest, verify, docs) sets `depends_on = [{ task = "lint", when = { env.CI = [false, ""] } }]`: `CI` unset or empty, the same test `lint`'s `check` flag makes, so a `lint` that formats always runs first. Locally the code is settled before anything reads it, and a `lint` that applied fixes blocks those tasks until the next run. In CI each job runs one task, and `lint` has its own job.

| `nox` session | `zox` task | Port notes |
| :--- | :--- | :--- |
| `test` | `test[python=…]` | `editable`; groups `test-onnx`; extras `cpu`, `opencv`, `ontology`, `onnx`. Option `workers` (`int`; default `TEST_WORKERS`, then 4) feeds `cpus = "{opt.workers}"`, which the pool clamps (§6.3). Set `COVERAGE_FILE=output/.coverage.{matrix.python}` in place of the trailing `mv`, so parallel cells don't collide on `.coverage`; `--no-cov` passes through `{posargs}` to pytest-cov. Its `env` gives each xdist worker one thread (below). Flag `clear-cache` adds a leading `rm -rf "$NUMBA_CACHE_DIR"`, in place of the `clear-cache` posarg. `TEST_WORKERS=0` is an error (`cpus` is at least 1), where `nox` ran `-n0`; pass `-- -n 0` to turn xdist off. |
| `verify` | `verify[python=…]` (`default = false`) | `wheel`; groups `verify`; extras `cpu`, `onnx`, `opencv`. The wheel build runs `hatch-vcs`, which replaces `nox`'s forced `uv pip install -e . --no-deps`; the suite checks the installed package's `__version__` and metadata, which a wheel install provides. Cells share `output/verification_report.json`, so the task sets `cpus = "auto"`: each cell reserves the whole pool, and the cells run one at a time. |
| `type` | `type[python=…]` | `editable`; groups `type`; extras `cpu`, `opencv`, `ontology`, `onnx`; `env = {"NODE_OPTIONS": "--max-old-space-size=2176"}`. The type-completeness gate moves into a new `dataeval` script, since it parses pyright's JSON output. |
| `deps` | `deps` | `resolved`, `resolution = "lowest-direct"`, `python = "3.11"`, `wheel`; extras `cpu`; `packages = ["pytest>=7.3.1", "pytest-xdist>=3.6.1"]`. `nox` installed both in a second, highest-resolution step; one lowest-direct resolve needs their floors stated, or it resolves the oldest releases ever published. Option `workers` and `cpus` as `test`, with one thread per worker; both tools run it on xdist, as `test` does. |
| `lint` | `lint` | `none`; groups `lint`. Flag `check` (default: `CI` set and non-empty) runs `ruff format --check` in place of `ruff format .`. |
| `doctest` | `doctest` | `editable`; groups `test-onnx`; extras `cpu`, `opencv`, `onnx`; `cpus = "auto"`, since its examples train torch models, whose threads stall beside other tasks (§8.2). Posargs replace the default targets `src/dataeval` and `docs/tests` (`unless = { posargs = true }`). |
| `docs` | `docs` (`default = false`) | `editable`; groups `docs`; extras device, matching `onnx` extra, `opencv`. Option `python` (default `DOCS_PYTHON_VERSION`, then `3.11`) sets `python = "{opt.python}"`, as CI ran `nox -P "$DOCS_PYTHON_VERSION"`. Option `device` (`choice` of `cpu`, `cu126`, `cu130`; default `DATAEVAL_NOX_UV_EXTRAS_OVERRIDE`, then `.cuda-version`, then `cpu`) picks the device extra and its `onnx` extra by condition (§4.3); an unknown device is an error that names the option before anything installs. `nox` fell back to `cpu` only for an unknown `.cuda-version`, and passed an unknown override to uv, which failed on the missing extra. Commands after the `chdir` use command `cwd = "docs/source"`. Flags `skip`, `clean`, and `charts` replace the posargs words; chart generation uses `allow_failure = true`; the cache fetch runs `when = { opt.skip = false, opt.clean = false, env.DOCS_CACHE_RESTORED = [false, ""] }` (unset or empty, as `nox` tested it). `IPYTHONDIR = "{root}/docs/source/.ipython"`. |
| `lock` | `lock` (`default = false`) | `frozen` (`nox-uv` ran an unlocked `uv sync`); `python = "3.11"`; `none`; groups `lock`. Stays `frozen`, not `resolved`, so its `uv export` and `p2c` versions match `check`'s; a resolved env would float to newer tools and write files `check` rejects. `dataeval` commits `uv.lock`; a checkout without one runs `uv lock` once. Flag `upgrade` adds `--upgrade` to `uv lock`; the dependency-file export is a `dataeval` script shared with `check`. |
| `check` | `check` | `python = "3.11"`; `none`; groups `lock`. Runs `uv lock --check`, the export script, and `git diff --exit-code` on the exported files. |
| `docsync` | `docsync` (`default = false`) | `none`; groups `docsync`. The orphan adopt/prune logic globs the filesystem, so it moves into a `dataeval` script; `adopt` and `prune` stay that script's own arguments, passed after `--`. |
| `dev` | not ported | It manages `.venv` itself and prompts for input. Replaced by the documented one-liner `uv sync -p <python> --extra <device> --extra <onnx extra>`. |

Logic that ran in-process in the noxfile moves into `dataeval/scripts/`: the type-completeness gate, dependency-file export (`uv export` per device plus the prepended `--extra-index-url` line, shared by `lock` and `check`), and docsync orphan handling. Project-wide variables (`NUMBA_CACHE_DIR`, `NUMBA_ENABLE_CACHING`, `UV_VENV_CLEAR`) go in the project `[env]` table, each with `unless = { env.NAME = true }` to keep the noxfile's `setdefault` behavior (§4.3). The table also sizes thread pools to each task's reservation, `OMP_NUM_THREADS`, `MKL_NUM_THREADS`, `OPENBLAS_NUM_THREADS` and `NUMBA_NUM_THREADS` set to `{cpus}` unless set on the host, where `nox` left them at one thread per CPU of the machine; `test` and `deps` set them to 1, one per worker.

`docs/notebook_cache_inputs.py` parses and hashes `noxfile.py` (minus the sessions the docs job never runs) as an input to the notebook cache key. The port adds `zox.toml` beside it, with a digest that must be machine-independent: a resolved plan embeds `{root}` and host provenance, so hashing `zox graph` output would invalidate the cache on every machine. `zox_digest` hashes the parsed project `[env]` table and `[tasks.docs]` instead, so edits to other tasks, comments and formatting keep the cache, and a `zox.toml` that does not parse forces a clean build, as a `noxfile.py` that does not parse does.

**Port status (2026-12-11).** The port is on the local `dataeval` branch `devops/zox-port` at `91b0ca3`, and is not pushed. It is checked by `bench/dataeval_ci.py`, which runs each CI job's real `zox` command and `nox --install-only` on the same commit, one job at a time, and compares the two environments' Python version and installed distributions. Tools: zox 0.1.0 (`16423f6`), nox 2026.10.20 with nox-uv 0.8.2, uv 0.12.6. All 17 jobs passed under `zox` at `2040769`. Later commits rewrite the `docs` commands as TOML 1.0 tables (identical plan), make an empty `CI` wait for `lint`, drop the `deps` `PYTHONPATH` workaround once `zox` dropped `PYTHONSAFEPATH` (§5.4), note the docs digest's scope, and run `deps` on xdist; the jobs they touch (`docs`, `lint`, `doctest`, `deps`, `verify`) passed again. The 3.14 default cells and the thread variables came after; CI names its cells, and environment variables change no installed distribution, so no job was rerun for them:

* `lint` (3 distributions), `check` (15), `doctest` (50), `docs` (170; Python 3.13, `cu130`, `--skip`): same environment.
* `test`, `type`, `verify` on 3.11–3.14 (52, 49, 43): same environment in every cell.
* `deps`: same apart from the differences by design. `nox` adds pytest and pytest-xdist at their highest versions in a second step (pytest 9.2.0 and pytest-xdist 3.9.0, with pygments, which only pytest requires), and uv from its `base` group. `zox` resolves them at their floors, 7.3.1 and 3.6.1, in its one lowest-direct resolve.

The port is `zox.toml` plus three scripts (`export_dependencies.py`, `type_completeness.py`, `docsync.py`): 369 lines, 303 of them neither blank nor comment, against `noxfile.py`'s 571 and 431.

Local memory (PSS of the whole process tree, sampled twice a second; §8.2): on 32 CPUs a bare `zox` finishes in 89 s and peaks at 8.4 GiB, with pyright, `test`'s and `deps`' workers, and `doctest` running together. `zox run --parallel 1` runs one task at a time, as `nox -r` did, and takes 224 s with a 3.9 GiB peak: `test` alone, still at `-n 4` (§6.3). With fewer CPUs the pool holds fewer tasks, and the peak falls with it (4.6 GiB on 8 CPUs). The bare run stays the default; on a machine with 8 GB of memory or less, use `zox run --parallel 1`.

### 8.2 Benchmarks

`bench/dataeval.py` generates `zox.toml`, a `tox.toml` (tox-uv), and a noxfile from one task table, dataeval's default set of 12 environments, so the three tools build the same environments. It runs every tool on one `uv` binary (tox-uv's), pins the latest releases, and records their versions. Each task's command prints its Python version and a hash of its installed distributions. A run counts only if it reports all 12 cells; `bench/dataeval.py check` requires that of every run in the batch, parallel runs included, and one fingerprint per cell across all of them. The dataeval clone, tools, logs, and results live under `target/bench/`.

uv's cache is always warm: no run times a download.

| Scenario | Measures |
| :--- | :--- |
| **Cold** | Each tool's env directory is deleted before the run. |
| **Warm** | The envs exist and nothing changed. |
| **Serial and parallel** | Each scenario both ways: `zox run --parallel 1` / `zox run`; `tox run` / `tox run-parallel -p auto --parallel-live` (so passing envs' output, and their fingerprints, show); `nox -r` / `nox -r -j auto`, with every nox session `allow_parallel`. |

Still to add: repeated rounds of the 32-CPU real-command runs below, and the M3 TUI under a pseudo-terminal (§7).

Plan only (2026-12-11, on the `dataeval` port; median of 15 after one warm-up, each tool's entry point called directly): `zox graph` 1.6 ms, `zox list` 1.4 ms, `nox -l` 68 ms, `tox -l` 160 ms (with `bench/dataeval-tox.toml`).

First results (2026-12-10; 32 CPUs; uv 0.13.14, tox 4.68.3 with tox-uv 1.38.0, nox 2026.10.20; median of 5; all 60 runs validated):

| | Cold serial | Cold parallel | Warm serial | Warm parallel |
| :--- | ---: | ---: | ---: | ---: |
| zox | 16.7 s | 3.1 s | 3.6 s | 3.0 s |
| tox | 19.9 s | 4.4 s | 4.4 s | 3.8 s |
| nox | 20.2 s | 4.4 s | 4.4 s | 3.3 s |

Before the source-tree lock (§5.2), zox's cold parallel run took 16.3 s. Its warm floor is the `deps` wheel build (2.7 s), which zox repeats on every run so the task tests the current source.

Real commands, indicative (2026-12-11): one round of each default run, one at a time, on the port at `e5fd142` (§8.1), whose `deps` runs on four pytest-xdist workers under both tools, with the environments already built; uv 0.12.6, nox 2026.10.20 with nox-uv 0.8.2. nox runs `test`, `type`, `lint` and `doctest` on its own interpreter, here 3.14, so the port's default cells for `test` and `type` are 3.14, and `zox` runs `lint check deps doctest test type -m python=3.14`, the plan a bare `zox` makes there. Peak is the PSS of the whole process tree, sampled twice a second. Every run passed all its sessions and left the checkout unchanged.

| | Serial | Parallel |
| :--- | ---: | ---: |
| zox | 224 s, 3.9 GiB (`--parallel 1`) | 89 s, 8.4 GiB |
| nox | 227 s, 3.9 GiB (`-r`) | 90 s, 8.6 GiB (`-r -j auto --allow-parallel`) |
| tox | 238 s, 4.0 GiB (`run`) | not run |

On 32 idle CPUs the tools tie: their pytest runs agree within 3.5 s, either way, and the parallel runs are bound by `test` (84–85 s of pytest). `report.json`'s per-phase times (§6.3) leave about 0.5 s of the parallel run outside its tasks, besides the 0.8 s `test` waits for `lint` by design: planning takes under 10 ms (`nox -l`: 80–150 ms), an up-to-date venv's provisioning 20 ms, and around a short pytest run each tool adds the same 3 s of interpreter start-up. The round before this one measured `zox` 7 s slower in parallel: its `deps` wheel build took the source-tree lock (§5.2) first, and `test`, `type` and `doctest` waited 4.2 s for their 20 ms of provisioning; builds now let dispatched tasks provision first. Earlier rounds compared `nox`'s 3.14 sessions against `zox`'s 3.11 cells and are discarded.

CPU-limited, indicative (2026-12-11): the same default runs in parallel under `taskset`, on 8 CPUs (4 cores) and on 4 (2 cores), one at a time. tox 4.68.3 with tox-uv-bare 1.38.0 on the same uv runs the six-environment `bench/dataeval-tox.toml` of `535e9ca`, which installs exactly the packages of nox's; the full port (§8.4) has replaced it since. The port at `91b0ca3` sizes each task's thread pools (`OMP_NUM_THREADS`, `MKL_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, `NUMBA_NUM_THREADS`) to its `{cpus}` through its top-level `[env]`, one thread per xdist worker in `test` and `deps`, and gives `doctest` the whole pool (`cpus = "auto"`). Each tool ran two rounds, shown as ranges. Every run passed all its sessions.

| CPUs | nox (`-r -j auto --allow-parallel`) | tox (`p -p auto`) | zox |
| :--- | ---: | ---: | ---: |
| 8 | 171–172 s, 9.0–9.4 GiB | 164–167 s, 8.8–8.9 GiB | 169–176 s, 4.6–4.7 GiB |
| 4 | 367–513 s, 8.8–9.0 GiB | 370–477 s, 8.7 GiB | 233–332 s, 3.9–4.0 GiB |

nox starts every session whatever the CPU count (`-j auto` reads `os.cpu_count()`, which ignores the mask), and tox up to one environment per CPU (`os.process_cpu_count()`). Neither knows a session runs four xdist workers, so the long sessions share the CPUs at once and their memory is resident together. `zox` runs only what its pool holds: on 4 CPUs `test`, `deps` and `doctest` each take the whole pool, so the run is nearly serial, and it is still the fastest, at under half the memory. On 8 it is within 7% of the fastest, at half the memory. On 4 CPUs every tool's time swung by 30–40% between rounds (`zox`'s `test`, alone on the pool, took 92 s and then 187 s; this machine is a WSL2 guest whose cores Windows shares), but `zox`'s slower round still beat both others' faster one.

The reservations are bookkeeping, not pinning, so they hold only as far as each task's threads follow `{cpus}`. Before the port sized its thread pools, `zox` took 238 s on 8 CPUs and 338 s on 4: `doctest`, declared one CPU, trains torch models on as many threads as it sees CPUs. With `cpus = 4` and its threads sized, it still took 133 s beside `test` (28 s alone), since OpenMP threads stall on a busy machine (192 s on 8 CPUs; on 4, where 4 is the whole pool, the table's 233 s), hence the whole pool. `zox` does not set the thread variables itself; the port's `[env]` does, with existing placeholders.

### 8.3 Second Port: `pip`

`dataeval` alone would let the design fit one project. `pip`'s `noxfile.py` (500 lines, 11 sessions) is ported too, locally and never sent upstream. It exercises what `dataeval` does not: an eight-cell test matrix including `3.14t` and `pypy3`, a `docs`/`docs-live` pair, `vendoring`, and the `prepare-release`, `build-release`, and `upload-release` programs, which should stay scripts. Its mapping table is written when the port starts, in the form of §8.1.

pip has no `uv.lock`, so every task is `env_mode = "resolved"`, as `nox`'s installs were. Only `lint` is a default, as `nox.options.sessions = ["lint"]` made it. uv does all the installing, so the pip under test never installs anything, which `tools/protected_pip.py` ensured under `nox`; the port deletes that script with `noxfile.py`.

| `nox` session | `zox` task | Port notes |
| :--- | :--- | :--- |
| `test` | `test[python=…]` (`default = false`) | Cells 3.10–3.15, `3.14t`, `pypy3`. `sdist` (§5.4): the build node runs `uv build`, and the task installs the wheel built from the sdist. That replaces `nox`'s protected-pip `build --sdist` and install, its pip uninstall workaround, and the `sys.argv` check for `--no-install`. Groups `test`. `cpus = "auto"`: pytest-xdist takes every CPU (`-n {cpus}` unless posargs replace it), and the cells share `tests/data/common_wheels`, which holds one Python's wheels at a time, so they run one at a time. The first command is `tools/common_wheels.py`; `LC_CTYPE=en_US.UTF-8` is on the pytest command. |
| `common-wheels` | `common-wheels` (`default = false`) | An empty environment running `tools/common_wheels.py`, which keeps `nox`'s staleness check (missing, older than `pyproject.toml`, or a `--dry-run` install from it fails) and builds with `uv tool run --python <this interpreter> --from "pip>=26.2.2" pip wheel`: a pinned pip apart from the one under test, as the protected pip was. `cpus = "auto"`, for the shared directory. |
| `coverage` | `coverage` (`default = false`) | `wheel` (`nox` installed `.`); groups `test`; common wheels, `mkdir -p .coverage-output`, then pytest with `COVERAGE_OUTPUT_DIR` and `COVERAGE_PROCESS_START` as `{root}` paths. `cpus = "auto"`, for the shared directory. |
| `typecheck` | `typecheck` (`default = false`) | `none`; groups `typecheck`; packages `mypy`. Posargs replace the targets `src/pip tests tools`; `noxfile.py` is gone. |
| `docs` | `docs` (`default = false`) | `editable`; groups `docs`. `rm -rf docs/build`, then the html and man `sphinx-build`s with `--jobs {cpus}` and `cpus = "auto"`. |
| `docs-live` | `docs-live` (`default = false`) | `editable`; groups `docs`; packages `sphinx-autobuild`; `interactive = true` (a server, until `Ctrl+C`); arguments after `--` reach sphinx-autobuild. |
| `lint` | `lint` | `none`; packages `pre-commit`. Posargs replace `--show-diff-on-failure`; `--all-files` stays. |
| `vendoring` | `vendoring` (`default = false`) | `none`; packages `vendoring~=1.4.0` and `certifi>=2026.10.23`, the floor `tools/constraints.txt` set. The argument parsing and upgrade loop move unchanged into `tools/vendoring.py`, run as `python -m tools.vendoring` with the arguments after `--`. |
| `prepare-release`, `build-release`, `upload-release` | same names (`default = false`) | `none`; packages `packaging`, plus `towncrier` or `twine` and the certifi floor. The session bodies move into `tools/release/__main__.py` (`python -m tools.release prepare\|build\|upload <version>`), and the helpers in `tools/release` take plain arguments in place of a `nox.Session`. `prepare-release` (a prompt to review NEWS) and `upload-release` (twine's credential prompt) are `interactive`. |

**Port status (2026-12-11).** The port is a local branch of `pip` at `16e24ad`, saved as `bench/pip-zox.patch`, and is not sent upstream. It is `zox.toml` plus three scripts (`common_wheels.py`, `vendoring.py`, `release/__main__.py`): 368 lines, 277 of them neither blank nor comment, against `noxfile.py`'s 500 and 342 and `protected_pip.py`'s 52 and 41; `tools/release/__init__.py` shrinks by 17 lines. Every task ran locally:

* `lint`, `docs`, `common-wheels`, `vendoring` (no diff after the sync), and `prepare-release` with `build-release` for `99.9`, as CI runs them, pass; `upload-release` stops at its version check before twine runs. `docs-live` serves and stops on `SIGINT`.
* `typecheck` fails with 284 mypy errors in 33 files, as `nox`'s does at `16e24ad`.
* `build-release` needs a Python whose bundled pip reads `pylock.toml`: 3.14.7 (pip 26.2.1) passes, and 3.14.2 (pip 25.3) fails in `build-project.py` under `nox` too.
* `test`: the unit tests pass on 3.10–3.15 and `3.14t`. One run of the 3.11, 3.12, and 3.13 cells took them one at a time, each rebuilding the common wheels for its Python. The functional tests pass on 3.14 (1243 passed, 60 skipped, 20 xfailed, 2 xpassed; 2 min 13 s on 8 workers). `pypy3` fails here at startup, because this machine has no `en_US.UTF-8` locale, which `nox` would set too; with `C.UTF-8`, 5 of its unit tests fail on PyPy's own behaviour (`fromisoformat` accepts what CPython rejects). pip's CI does not run `pypy3`, and these were not checked under `nox`.

What pip needed from `zox` that `dataeval` did not: the `sdist` mode, `interactive` tasks, and `cpus = "auto"` to keep tasks that share a directory apart. It used no options and no conditions beyond `posargs`. CI's second `test` call (`--no-install` under `nox`) rebuilds the sdist under `zox`, about 1.5 s.

### 8.4 Decision Gate

M2 ends with a verdict on whether `zox` should continue, judged by whether its results hold up rather than by the verdict expected. The criteria are fixed before the measurements:

* **Baselines:** `nox` serially and with `-j auto`, and `tox` 4 with `tox-uv`'s lock runner, `tox.toml`, and `run-parallel`, building the same environments (the §8.2 fingerprints) with the same `uv`, a warm cache, and the same worker budgets.
* **Measurements:** cold and warm whole runs, serial and parallel; peak memory; and the processes left after a CI-style `SIGTERM` during `pytest -n 4`.
* **Operator questions,** each answered with every tool: what will this command run; what environment did that run use; why was this task blocked; what is still running after I cancel; and, in a CI log where one runner ran every task, why did `test[python=3.12]` fail?
* **Where `zox` answers them:** "what will this command run" is `zox graph`, and after a run its `plan.json`; "what environment did that run use" is each task's `env_id` in `report.json`, which names `.zox/manifests/<env_id>.json` (§5.2).
* **Setup burden:** config, scripts, and CI glue counted together for each tool.
* **Continue** if `zox` is clearly ahead on at least two of: the plan as data before anything runs (`zox graph`), a per-task record of the environment used (environment IDs in `report.json`), one CPU budget passed into tasks (`{cpus}`), clean stopping, and readable parallel output in CI, with whole-run time within about 10% of the best competitor.
* **Stop and adopt `tox-uv`** if it answers the operator questions about as well with similar glue, and `zox` is not clearly ahead on the CPU budget or on clean stopping.

**Measured on `dataeval` (2026-12-11).** Stopping: `bench/dataeval_stop.py` starts each tool's `test` (Python 3.14, four xdist workers), waits until the workers have run for 5 s, sends `SIGTERM` to the tool's own process, as `kill`, `timeout` or a CI runner does, and lists which of its descendants are still alive.

| | The tool | Alive after 2 s | Alive after 30 s |
| :--- | :--- | ---: | ---: |
| nox | dies at once, by the signal | 5 of 5 | 5 of 5: pytest and its four workers run on |
| tox | dies at once, by the signal | 5 of 5 | 0: pytest died at its next write to the pipe tox had read (9.2 s later in a second run) |
| zox | ends by the signal after 0.1 s (§6.3) | 0 | 0 |

A runner that removes its container kills what is left anyway. On a shell runner or a developer's machine, `nox` leaves the whole test run going, and `tox` leaves it until its next line of output, so a quiet command outlives it.

The operator questions, answered on the port and on a three-task project where `a` fails and `b` depends on it:

| Question | zox | nox | tox |
| :--- | :--- | :--- | :--- |
| What will this command run? | `zox graph`: the whole plan as JSON, the selected tasks after conditions with each one's `argv`, `env`, Python, CPUs and dependencies; `plan.json` after a run | `nox -l` (`--json` too): session names, descriptions, Pythons and tags; commands exist only as the noxfile runs | `tox config -e ENV`: one environment's resolved commands and `set_env`, as text; not which environments a run selects, their order, or their CPUs |
| What environment did that run use? | Every run: each task's `env_id` in `report.json`, naming `.zox/manifests/<env_id>.json` | `--report` records names, results, and durations, no environment | `--result-json`, when asked for, records each environment's Python and installed packages |
| Why was this task blocked? | `blocked`, on the terminal and in `report.json` | With `requires=`: "aborted: Prerequisite session a was not successful" (`dataeval`'s noxfile uses none) | `depends` only orders: `b` ran, and passed, after `a` failed |
| What is still running after I cancel? | Nothing (above) | pytest and its workers | pytest, until its next output |
| Why did `test[python=3.12]` fail, in a CI log of every task? | Each line as it happens, prefixed with its task; a failure line naming the command and its exit code; one log per task | `-j` prints each session's output as one block, headed by its result, when it ends | `p` prints only the failing environments' output, after the summary |

**Setup burden on `dataeval`.** `bench/dataeval-tox.toml` ports every `nox` session but `dev` to tox 4.68.3 with tox-uv-bare 1.38.0, calling the `zox` port's three scripts. `bench/dataeval_ci.py --tools tox` runs each of the 17 CI jobs under it as under `zox`: every job builds the same environment as `nox`'s, `deps` included, since tox runs `nox`'s two install steps. That needs `uv_python_preference = "managed"`, `uv`'s own default and the one `nox-uv` and `zox` use; tox-uv's default, `system`, took 3.12.12 and 3.13.11 from `PATH` where the others took `uv`'s 3.12.16 and 3.13.7, with the same packages. Lines, then lines neither blank nor comment:

| | Config | Scripts | Together |
| :--- | ---: | ---: | ---: |
| nox | `noxfile.py`: 571 / 431 | none | 571 / 431 |
| tox | `dataeval-tox.toml`: 163 / 140 | the `zox` port's: 172 / 138 | 335 / 278 |
| zox | `zox.toml`: 197 / 165 | 172 / 138 | 369 / 303 |

tox's file is the shortest because each conditional fits on one line (tox reads TOML 1.0, with no multi-line inline tables), and because it does without what has no tox form: option help, the clamp of `TEST_WORKERS` to the CPUs, and thread pools sized to `{cpus}`, which `nox` lacked too. CI glue is an install line and a command line per job with every tool; what changes is what the command must say. Under `nox` and `zox`, `docs` reads its device from `DATAEVAL_NOX_UV_EXTRAS_OVERRIDE` or `.cuda-version` and takes `--skip` and `--clean` as words (`zox run docs --clean`). tox conditions read only environment variables and factors, so the device becomes part of the environment name, which CI must spell (`tox -e docs-cu130`), and the words become variables (`DOCS_CLEAN=1`; `CLEAR_CACHE=1` for `test`). A test cell is `-e test -P 3.12` under `nox`, `test -m python=3.12` under `zox`, and `-e test-py312` under tox.

On `pip` (§8.3), the `zox` port is 368 lines against `nox`'s 552, counting `protected_pip.py`, which only `nox` needed. pip's CI is a GitHub workflow calling `python -m nox -s test-3.12 -- …`; under `zox` each such line becomes `zox run test -m python=3.12 -- …`.

The time condition is met: the synthetic §8.2 runs put `zox` fastest in all four scenarios, and on `dataeval`'s real commands it ties `nox` and `tox` on 32 and 8 CPUs and is fastest on 4, at about half their memory once CPUs are limited.

**Verdict (2026-12-11): continue.** `zox` is clearly ahead on four of the five: the plan as data (`zox graph`, `plan.json`), a record of each task's environment (`env_id` in every `report.json`), one CPU budget passed into tasks (`{cpus}`), and clean stopping. Its live, prefixed output also leads in CI, ahead of the M3 TUI. The stop condition does not hold. tox-uv answers the environment question only when asked, with similar glue, and has neither a CPU budget nor a clean stop, though its config is the shortest and, with `uv_python_preference = "managed"`, it builds `nox`'s environments exactly. Neither port needed what options, conditions, and scripts handle badly, so Starlark stays deferred (§4.4). The maintainer greenlit `zox` on this verdict.

---

## 9. Changes from v1.1

Each change is marked with its source: the maintainer (**M**), Claude (**C**), Codex's review (**X**), or Gemini's review (**G**). **C**, **X**, and **G** changes are pending maintainer review.

* **C** — `locked`/`frozen` pass `--python <spec>`; v1.1 had no way to pick the interpreter in those modes.
* **C** — `resolved` uses `uv pip install --exact` in place of `uv pip compile` + `uv pip sync`, which loses explicit-index sources (§5.3).
* **C** — `package = "none"` installs only the listed groups in every mode (`--only-group` in `locked`/`frozen`); v1.1's `--no-install-project` installed the project's whole dependency tree.
* **C** — Manifests no longer gate reuse: every run reconciles with `uv`, and the manifest records interpreter identity for recreation and the run report. Provisioning is serialized (§5.2).
* **X** — `resolved` passes `--upgrade` so installed versions never act as resolution preferences (§5.3).
* **X** — Empty environments use `uv venv --clear`; locked/frozen without `uv.lock` is a plan error (§5.3).
* **X** — The manifest records the installed inventory and wheel SHA-256, so the environment ID changes when the materialized environment does (§5.2).
* **X** — Wheel build nodes take the provisioning lock; the project is built and installed only through `package` (§5.2).
* **X** — `cmd()` exposes `cwd` and `allow_failure`; dependency refs use `{matrix.KEY}` (§4.3, §6.2).
* **C** — Kept `lock` frozen rather than resolved, against Codex's suggestion: tool versions must match `check`'s (§8.1).
* **G** — Removed task `setup` (added after Codex's review); `verify` uses `wheel` mode, whose build runs `hatch-vcs` (§8.1).
* **G** — On-disk names use a slug plus hash of the task ID; `,` `[` `]` `=` are forbidden in families and matrix keys and values (§3, §5.2).
* **G** — `.zox/.gitignore` is written automatically; every path handed to `uv` or a command is absolute (§5.2).
* **G** — `zox`'s `uv` calls drop host `UV_LOCKED`, `UV_FROZEN`, `UV_PYTHON`; `wheel` mode drops inherited `PYTHONPATH` (§5.5).
* **G** — Wheel builds: one node per `python` request, output dir emptied first; the `find_spec` check is cut (§5.4).
* **G** — Arguments after `--` are never parsed for placeholders (§3).
* **G** — Defined `InputProvenance` (env values stored only as SHA-256), `BuildNode`, `DependencyRef`, and `tasks.get()`; `read_file()` is confined to the project root (§3, §4.3).
* **G** — A missing or excluded dependency rejects the plan; `cpus` and `--parallel` must be at least 1; `{cpus}` is limited to `argv` and `env`; `override` replaces TOML tasks only; TOML `include` and `--dry-run` are cut; targets accept exact task IDs, and `zox graph` takes `run`'s selection (§3, §4, §6).
* **G** — `fs2` and `petgraph` replaced by `std::fs::File::lock` and a hand-written DFS (§7).
* **G** — dataeval port: `verify` is not a default task, code-reading tasks wait for `lint` locally, `docs` takes `DOCS_PYTHON_VERSION`, and `notebook_cache_inputs.py` needs a new digest (§8.1).
* **C** — Kept `uv venv --clear` for empty environments against Gemini's review: it costs milliseconds and is their reconcile step. Empty environments are exempt from the `uv.lock` requirement, so `uv lock --check` is unnecessary (§5.3).
* **M** — One crate with modules replaces the six-crate workspace, as Gemini's review recommended (§7).
* **M** — Claude builds; Codex and Gemini review each staged change before it is committed and pushed.
* **C** — Added placeholders `{matrix.KEY}` and `{root}`, global posargs, and reserved matrix keys `python` and `resolution` (§3).
* **C** — Added command `cwd` and `allow_failure`, and `read_file()` in Starlark.
* **C** — Removed `pass_env` and `allow_externals`: commands inherit the host environment and may call any executable on `PATH`, matching `nox` (§5.5).
* **C** — Defined `cpus` clamping, `auto` as the whole pool, no-backfill dispatch, `-m` OR/AND semantics, and exit codes (§6).
* **C** — Added the `dataeval` port mapping and benchmark scenarios (§8).
* **M** — Gaps found against `dataeval` are resolved in this spec before implementation begins.
* **C** — Wheel build node IDs are `zox-wheel[python=<request>]`, and the family name `zox-wheel` is reserved, so build nodes cannot collide with a user task family such as `build` (§3).
* **X** — Build nodes inherit their consumers' `depends_on` and are shared only between tasks with equal prerequisites (§3, §5.4). Commands with no executable are plan errors.
* **C** — A `-m` key that no selected root has, and a selected command left empty by posargs splicing, reject the plan (§6.2).
* **X** — IDs may not contain `"`, `\`, or control characters, so `zox graph --format dot` round-trips every ID through Graphviz (§3). Build IDs hash a `python` request that is not ID-safe.
* **M** — Minimum `uv` is 0.8.0, the first with `uv venv --clear`; `resolved` envs run `uv venv --allow-existing` every run. Every §5.3 invocation was run against `uv` 0.8.0 and 0.12.6 (§5.1, §5.3).
* **X** — `resolved` installs always pass `--resolution`, so a host `UV_RESOLUTION` or `[tool.uv] resolution` cannot change the versions a cell tests; the `uv` binary is resolved to an absolute path (§5.1, §5.3).
* **C** — Commands get a null stdin, leftover processes in a command's group are killed when it exits, and program lookup reports `command not found` reliably (§6.3).
* **X** — Teardown waits for the whole process group, not just its leader; interactive tasks are stopped by pid after the grace period; output reading is bounded in line length and after teardown (§6.3).
* **M** — The manifest's interpreter comes from `pyvenv.cfg` (`home`, `implementation`, `version_info`) and is pinned to the minor version: a patch upgrade keeps the venv and its environment ID. The request also records `package` (§5.2).
* **X** — The inventory is read from `*.dist-info` (with each package's `direct_url.json`) instead of `uv pip freeze`, and an implicit interpreter change to another minor or implementation recreates the venv (§5.2).
* **M** — `zox run` writes one log per plan node, builds included, and `report.json` lists every node in plan order with its outcome, duration, last exit code (a failed `uv` call's, or 127 when the program was not found), and environment ID. `--verbose`, CI log groups, and ring buffers are deferred (§6.4).
* **X** — Terminal writes moved off the runtime thread with a 16 MiB backlog, so an unread stdout cannot block cancellation; `uv` failures keep their exit code in the report (§6.3).
* **M** — `SIGTERM` and `SIGHUP` cancel a run like `Ctrl+C`, and a second signal kills at once without the grace period, so a harness stopping `zox` leaves no orphaned task processes (§6.3).
* **M** — The TOML tier may live in a standalone `zox.toml` beside `pyproject.toml` (schema without the `tool.zox.` prefix) as an alternative to `[tool.zox]`; having both is an error (§4.1).
* **X** — Final M1 review: a signal-stopped run ends by that signal so calling scripts stop (§6.2); only a second stop signal escalates to `SIGKILL`, not a fail-fast stop followed by one signal (§6.3); `uv.lock` is required only by selected tasks (§5.3); an interactive task killed by the terminal's `SIGINT` is `cancelled`; `list`/`graph` tolerate a closed stdout; a wait on another `zox`'s provisioning lock is announced, venv deletion runs off the scheduler thread, and a run ends with an outcome summary and the report path (§5.2, §6.3).
* **X** — Second M1 review (Codex): a signal during the final terminal drain still ends the run by that signal (§6.2); a task holds a per-task lock through its commands, and wheels are built into a per-run directory, so concurrent runs cannot reprovision a venv or replace a wheel in use (§5.2, §5.4); a failed log write fails the task (§6.3).
* **X** — M2 benchmark (dataeval, warm uv cache): the global provisioning lock made a cold parallel run 3.6× slower than tox and nox, which sync concurrently. Replaced by a shared/exclusive source-tree lock (§5.2), after an instrumented build backend showed uv serializes concurrent editable builds of one tree but not concurrent `uv build`s.
* **M** — Starlark (`zox.star`) leaves M2 and is deferred, with a Python config generator, until both M2 ports hit a need that options, conditions, and scripts handle badly; programs stay ordinary scripts (§1, §4.4). Evidence: a survey of 19 noxfiles and the measured cost of `starlark-rust`.
* **M** — Task options: typed, owned by their task family, and written after their target on the command line; prerequisites keep their defaults (§4.3, §6.1, §6.2).
* **M** — Conditions: `when`/`unless` tables on commands, list items, dependencies, env values, and `default`, resolved before provisioning; no expression language (§4.3).
* **M** — M2 is options, conditions, and the `dataeval` and `pip` ports; `zox import tox` is M4 (§7, §8).
* **C** — Arguments after `--` reach only the selected roots, replacing global posargs (§3, §6.2). A project-wide `[env]` table sits below task `env` (§5.5). Option values fail closed, including bad values read from env vars and files; `{matrix.KEY}` and `{opt.NAME}` are also valid in `extras` and `groups` (§3, §4.3).
* **C** — M2's CI acceptance runs each `dataeval` CI job's command with `zox` on a branch and compares environment fingerprints; switching `dataeval`'s CI waits until `zox` is publicly installable. A decision gate, with continue and stop criteria fixed before the measurements, closes M2 (§8).
* **X** — Review of the M2 draft (Codex): resolution is a traversal from `default` membership through the roots to the dependency closure, and a task that is both a root and a prerequisite takes the root's options and posargs (§4.1); `zox`'s long flags come before the first target, so a task option such as `--format` cannot collide with `zox graph --format` (§4.3, §6); `env.NAME = true` tests presence, so `unless = { env.NAME = true }` keeps an empty host value as `setdefault` does (§4.3).
* **M** — Condition syntax review: `unless` is the exact negation of `when`, so a condition table always means "all of these hold"; list items take `else`; the project `[env]` tests only `env.*` and `host.*`; `zox.toml` may use TOML 1.1's multi-line inline tables, `pyproject.toml` never; named condition rules are deferred (§4.3, §4.4).
* **X** — Run records (Codex's review after M2 part 1, accepted by the maintainer): every manifest is kept under its environment ID, and each run saves its plan beside its report, so an earlier run's environment and invocations can still be explained (§5.2, §6.3, §8.4).
* **M** — `package = "sdist"` installs the wheel built from the project's sdist, for the `pip` port, whose tests install pip from its sdist so that a file the sdist leaves out fails them (§5.3, §5.4).
* **M** — M2's decision gate: continue. The maintainer greenlit `zox` (§8.4).
* **M** — The look and feel is part of the deliverable, held to five pillars: clean, simple, instantly understandable, responsive, and intuitive. M3 adds a visual pass over both output modes, plain and CI output included, and acceptance criteria for startup, stopping, heavy output, and exit (§6.4, §7).
* **M** — The TUI is inline, a live block at the bottom of the terminal as in `uv` and `cargo`, not full-screen: it reads no keys, each finished task prints one permanent line above the block, and a failed task's output follows at once (§6.4).
* **X** — Second review of the look-and-feel spec (Codex): the TUI draws only while `zox` holds the terminal's foreground, checked again on every `SIGCONT`, since changing terminal settings from the background stops a process with `SIGTTOU`; failed rows are bounded too, the oldest folding into one `✗ N more failed` row (§6.4, §7).
* **X** — Third review of the look-and-feel spec (Codex): a task whose log write fails cannot be replayed from its log, so it streams its output above the TUI's block in plain form, starting with what its log holds, and `report.json` records `log_error` (§6.3, §6.4, §7).
* **M** — Bubbling order: passes print above the run's failures, which stay at the bottom with the end of their output, then skipped tasks; when the run ends, failures print in full, then a recap of what failed with each log's path (§6.4).
* **M** — From the simulated run, the look: 5-line tails (`--tail N`), a spinner, no rule above the block, understated color mostly on failures, and tools asked to color their output when `zox`'s is colored (§5.5, §6.1, §6.4).
* **M** — Settled by trying a simulated run: a failed task's output stays inline, limited to the command that failed and unprefixed; running nodes keep their tail rows from the start; the block is not pinned; and echo is off while the block is drawn, so neither typed keys nor the terminal's `^C` can shift it (§6.4).
* **X** — Review of the look-and-feel criteria (Codex): the TUI counts `blocked`, and a blocked task names the prerequisite that did not pass, in `report.json` too (`blocked_by`); `Ctrl+C` stays a signal and takes §6.3's teardown; failure output is replayed through the bounded terminal writer; mode selection, an 80-column mockup, fitting rules, and how each criterion is measured are now fixed (§6.3, §6.4, §7).
* **C** — The TUI is drawn with escape codes, not `ratatui`: `ratatui` 0.30's inline viewport keeps the height it was created with, which is the pinned block the maintainer rejected, while the spike's drawer needs only `libc`, already a dependency; `crossterm` and `owo-colors` go with it (§6.4, §7).
* **X** — Review of the M3 plan (Codex): column widths come from `unicode-width`, since a hand-written table of wide characters misjudges emoji such as 🚀, and a block line that wraps leaves stale rows on screen (§7).
* **M** — Running one task at a time streams its whole output above the block, as running the tool directly would, rather than a tail; and in both modes, as in a nox log on GitLab, each command line is colored apart from the output it prints (§6.4).
* **C** — The stream's look, tried in the spike: a `▸ id` header, the command line as `$` and the command in cyan, as the running row shows its program; command lines in the logs too, so a replayed failure starts with what failed; a streamed failure shows only in the recap at the end, since its output is already above; and `FORCE_COLOR` and `CLICOLOR_FORCE` turn on `zox`'s own color, as `uv` and nox already honor them (§6.3, §6.4).
* **X** — Review of the stream amendment (Codex): a run streams whenever the scheduler can never run two of its nodes at once, so tasks that each reserve the whole pool (`cpus = "auto"`), and any plan on one CPU, stream as `--parallel 1` and a chain do (§6.4).
* **C** — M3's measurements are `bench/tui.py startup|stop|flood|speed`, recorded in §7. They read "each task's time" as a run's slowest task, "run-to-run noise" as the range of the plain side's 7 runs, "no `uv` call is waited on" as startup with every `uv` call made 200 ms slow, and "does not wait for the frame limit" as a median stopping time under a quarter frame. The frame tick is 33.334 ms, since 33 ms let 31 frames into one second, past §6.4's limit of 30 (§7).
* **M** — The M3 visual pass, tried in the maintainer's terminal: every mode ends with one table, set apart by a dim rule, that lists each task's outcome and time, a failure's log path on a line of its own under its row, then `Summary:` with the counts and the run's time and `Report:` with the report's path on a line of its own, so nothing wraps at 80 columns. A passed task leaves the live block without a line of its own, so the table is the only place a pass is listed. Plain mode's line that ends each task takes the live block's glyph and colors, so a pass or failure stands out in a prefixed stream without changing its look (§6.3, §6.4).
* **M** — Output takes the terminal's width: on a terminal, tasks get `COLUMNS` for the width a line of their output has, so pytest's and other tools' lines span the pane, as they do under nox, and plain mode's end table spans it, as the live block's does. A pipe or a CI log keeps 80 columns (§5.5, §6.4).
* **C** — Internals review after M3's visual pass (Claude): `zox`'s `uv` calls drop every host variable that overrides one of its flags, not only `UV_LOCKED`, `UV_FROZEN`, and `UV_PYTHON` (§5.5); `Ctrl+Z` stops and resumes the tasks' process groups with `zox`, and a node that panics fails without orphaning its command (§6.3); run IDs cannot collide across PID namespaces, a wheel is hashed once by its build node, and a failure to remove the run's wheels is a warning (§5.4, §6.3); the provenance's unsalted env hashes are documented as reversible for short values (§6.3).
* **M** — Kept from a review of the `improve/terminal-ui` branch: IDs shorten to a third of the width, and IDs that would shorten alike keep the values that differ, in the live block, the end table, and plain mode's prefixes on a terminal, while a pipe or CI keeps whole IDs, in its end table too; a narrow row shortens its stage before dropping it; the end table lists failures last, just above the counts; a stopping run says why on the board, and `report.json` records it as `stop`, with the run's `seconds`; paths are shown relative to where `zox` ran, from a subdirectory too (§6.3, §6.4). Not taken: replacing a failure's full output at the end with an excerpt, folding the end table's rows, and a CI pseudo-terminal's width in place of 80 columns.
