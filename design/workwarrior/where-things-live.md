---
---
Workwarrior is one installation directory with a fixed shape, plus one directory per profile holding that context's data. Five environment variables say which profile is active, and every tool and script reads them instead of building paths itself. This section is the map: what lives where, and what the map guarantees. It matters because backup, restore, and debugging all start here — if you know where a thing lives, you know what to copy, what to delete, and what never to touch.
{: .plain}

### The installation tree

The installation is one directory, canonically `~/ww`, with a fixed shape. An installation is the unit that is installed, registered, hidden, and unlocked; a profile lives inside one.
{: #installation data-kind="definition" data-name="Installation"}

| Directory | Contents |
|---|---|
| `bin/` | `ww` (the dispatcher), `ww-init.sh` (shell bootstrap), and the `profile`, `custom`, `export`, `x` launchers |
| `lib/` | Core bash libraries, sourced, never executed directly |
| `services/` | Service scripts, executable, discovered at runtime by category |
| `weapons/` | `gun/` and `sword/` — task series generation and task splitting |
| `scripts/` | Build and utility scripts, including `compile-heuristics.py` and `scan-taskwarrior-extensions.py` |
| `functions/` | Shell helper functions, sourced at init, grouped by tool: journals, ledgers, tasks, times, issues |
| `tools/` | Standalone tools, such as `list/list.py` |
| `config/` | Global YAML configuration: `ai.yaml`, `cmd-heuristics.yaml`, `models.yaml`, `ctrl.yaml`, `groups.yaml`, `shortcuts.yaml`, `units.yaml`, `actors.yaml`, `dependencies.yaml` |
| `dev/` | Development workspace — task board, tests, specs, schemas, dev scripts. Ships with the install (SHIP-001) |
| `resources/` | Default templates for new profiles and agent role definitions with session-init templates |
| `profiles/` | User profiles, created at runtime, gitignored |
| `system/` | Control plane — agent context, task board, fragility register, gates, roles, plans, specs, audits, workflows. Not shipped to users |

The boundary between what ships and what does not is stated per directory: `dev/` ships, `system/` does not. The rule behind the boundary is not stated anywhere in the directory listing. That is an open question below, not a detail to guess at.

### The profile tree

A profile is one directory under `profiles/`, containing everything for one work context.
{: #profile-directory data-kind="definition" data-name="Profile directory" data-from="installation"}

| Entry | Contents |
|---|---|
| `.taskrc` | TaskWarrior config: UDAs, reports, urgency coefficients, hooks |
| `.task/` | TaskWarrior database (`taskchampion.sqlite3` and supporting files) |
| `.timewarrior/` | TimeWarrior database (`data/` and its config) |
| `journals/` | JRNL journal files |
| `ledgers/` | Hledger ledger files |
| `jrnl.yaml` | Journal name → file path mapping |
| `ledgers.yaml` | Ledger name → file path mapping |
| `.config/` | Per-profile service configs, such as bugwarrior and taskcheck |

Which of these exist from birth and which appear on first use is a creation question, covered in profiles-and-installation. What this section fixes is the shape: the profile tree is the unit of data isolation, and the installation tree is shared by every profile in it.

### The five variables

Activation sets five environment variables, and every tool reads them. They are the only addressing in the system.
{: #environment-variables data-kind="definition" data-name="Environment variables"}

| Variable | Value |
|---|---|
| `WARRIOR_PROFILE` | Active profile name, for example `work` |
| `WORKWARRIOR_BASE` | Profile base directory, for example `~/ww/profiles/work` |
| `TASKRC` | Path to the profile `.taskrc` |
| `TASKDATA` | Path to the profile `.task/` |
| `TIMEWARRIORDB` | Path to the profile `.timewarrior/` |

They are set automatically by `use_task_profile()` when a profile is activated with `p-<name>`. Because activation is only environment variable changes, switching profiles is instant, and the tools are unaware of the switch: TaskWarrior, TimeWarrior, JRNL, and Hledger each simply see different files.

### The rule

Nothing in the system hardcodes paths. All path resolution goes through these variables.
{: #no-hardcoded-paths data-kind="logic" data-name="No hardcoded paths" data-from="environment-variables"}

A lib function or service that constructs a path by concatenating `~/ww/profiles/<name>/...` is a bug — it must use `$WORKWARRIOR_BASE`. The rule is stated twice in the standard, in the environment section and in the profile model, which is how seriously it is taken. It is also what makes the profile tree portable: move the installation, and the variables move with it; nothing inside the tree names its own location.

### Open questions

#### What decides what ships and what does not?
{: #what-decides-what-ships-and-what-does-not data-state="open" data-from="installation"}

`dev/` ships with the install and `system/` does not, but the directory listing states the outcome per directory, not the rule. Candidates are a manifest, a convention recorded in the install script, or a per-directory decision made once and never revisited. Until the rule is written down, adding a directory leaves its shipped status ambiguous.

#### What happens when the variables are absent?
{: #what-happens-when-the-variables-are-absent data-state="open" data-from="environment-variables"}

The environment section says the variables are set on activation. It does not say what a tool does when they are absent — whether it fails loudly, falls back to a default profile, or reads the wrong data silently. The dispatcher has an allow-list for commands that run without a profile, but that is a routing answer, not an answer for the tools themselves.

#### What distinguishes a function from a service?
{: #what-distinguishes-a-function-from-a-service data-state="open" data-from="installation"}

The installation tree holds both a `functions/` tree (sourced helpers grouped by tool) and a `services/` tree (discovered scripts grouped by category). The listing does not state the distinction: when does shared behaviour belong in a sourced function, and when in a service a user can invoke? The two trees will drift apart in purpose unless the boundary is written down.
