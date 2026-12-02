# Workwarrior Technical Standard

**Version:** 0.2  
**Status:** Draft  
**Maintainer:** Babb (ww@babb.tel)  
**Repository:** https://github.com/babbworks/ww-standard  
**Supersedes:** 0.1.0 (see `spec/versions/index.json`)

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Directory Structure](#3-directory-structure)
4. [Environment Variables](#4-environment-variables)
5. [Profile Model](#5-profile-model)
6. [Shell Bootstrap](#6-shell-bootstrap)
7. [CLI Dispatcher](#7-cli-dispatcher)
8. [Core Libraries](#8-core-libraries)
9. [Service Architecture](#9-service-architecture)
10. [Service Registry](#10-service-registry)
11. [Browser UI](#11-browser-ui)
12. [Heuristic Engine](#12-heuristic-engine)
13. [AI Integration](#13-ai-integration)
14. [GitHub Sync Engine](#14-github-sync-engine)
15. [Weapons System](#15-weapons-system)
16. [UDA System](#16-uda-system)
17. [Extensions](#17-extensions)
18. [Questions System](#18-questions-system)
19. [Export System](#19-export-system)
20. [Fragility Register](#20-fragility-register)
21. [Shell Coding Standards](#21-shell-coding-standards)
22. [Testing](#22-testing)
23. [Install Policy](#23-install-policy)
24. [Dependency Table](#24-dependency-table)
25. [Stream Engine](#25-stream-engine)
26. [Ledger Systems Accounting](#26-ledger-systems-accounting)

---

## 1. Overview

Workwarrior is a profile-based shell productivity system that wraps five open-source tools — TaskWarrior, TimeWarrior, JRNL, Hledger, and Bugwarrior — into a single unified command surface. The system provides:

- **Profile isolation** — each profile is an independent directory containing all tool data for one work context
- **Unified CLI** — a single `ww` dispatcher routes all commands to service scripts
- **Natural language input** — 627 compiled heuristic regex rules translate plain English to tool commands before optionally falling back to a local or remote LLM
- **Browser UI** — a locally-served web interface (Python 3 stdlib only) with 15+ panels, real-time SSE updates, and a unified command input
- **GitHub sync** — two complementary engines for pulling issues from 20+ services and bidirectional sync between individual tasks and GitHub issues
- **Extensible service architecture** — new services are executable scripts in `services/<category>/`, discovered at runtime with no registration step
- **Stream engine** — an append-only event log (`stream.log`) recording all time-binding operations; the system's clock. Capture → record → interpret, one direction (see §25).
- **Install modes and instances (v0.2)** — one installation is an instance; presets `basic`, `direct`, `multi`, `hidden`, `isolated`, `hardened` control how `ww` is wired and whether a registry routes between instances (see §23).
- **Design vision** — see `docs/design-vision.md` (adopted 2026-12-02, D-C6, as a direction document; the spec gains only a pointer to it).

**Entry point:** `bin/ww` (main CLI dispatcher)  
**Shell bootstrap:** `bin/ww-init.sh` (sourced by `.bashrc`/`.zshrc` at shell start)  
**Canonical install path:** `~/ww`

---

## 2. Architecture

```
User types: p-work
  → lib/shell-integration.sh sets TASKRC, TASKDATA, TIMEWARRIORDB, etc.
  → all tools now operate on the work profile's data

User types: task add "Ship API" due:friday
  → TaskWarrior writes to profiles/work/.task/
  → on-modify hook starts TimeWarrior tracking

User types: ww browser
  → Python3 HTTP server starts on localhost:7777
  → serves static UI + REST API + SSE events
  → reads profile data via same env vars

User types in browser CMD: "add task review code and start tracking"
  → HeuristicEngine matches against 627 rules
  → splits compound command on "and"
  → executes: task add review code + timew start review code
```

### Data Flow Summary

```
Shell init
  ww-init.sh sourced
    → shell-integration.sh defines p-<name> aliases and shell functions
    → ww alias registered

Profile activation (p-work)
  → use_task_profile("work") called
  → 5 env vars exported
  → all subsequent tool calls use profile data

ww <command> [args]
  → bin/ww validates profile active (or allow-listed command)
  → discovers service script in services/<command>/
  → profile-level service checked first (overrides global)
  → executes service with remaining args

ww browser
  → services/browser/server.py starts ThreadingHTTPServer on :7777
  → SSE channel open for real-time profile events
  → REST API handles panel data and CMD execution
  → CMD input → HeuristicEngine → 627 rules → AI fallback → ww subcommand execution
```

---

## 3. Directory Structure

```
bin/
  ww                          Main CLI dispatcher (all ww commands route here)
  ww-init.sh                  Shell bootstrap (sourced at shell start)
  profile                     Profile activation helper
  custom                      Custom service launcher
  export                      Export launcher
  x                           Delete launcher

lib/                          Core bash libraries (sourced, not executed directly)
  core-utils.sh               WW_BASE resolution, profile validation, last-profile state
  profile-manager.sh          Profile lifecycle: create, delete, backup, import, restore
  shell-integration.sh        Shell function injection, alias management, rc file writes
  logging.sh                  log_info/log_success/log_warning/log_error/log_step
  github-api.sh               GitHub REST API via gh CLI
  github-sync-state.sh        Sync state persistence (JSON in .task/github-sync/)
  sync-pull.sh                GitHub → TaskWarrior pull
  sync-push.sh                TaskWarrior → GitHub push
  sync-bidirectional.sh       Orchestrates pull+push with conflict resolution
  sync-detector.sh            Change detection (task side + GitHub side)
  field-mapper.sh             Field mapping between TaskWarrior and GitHub formats
  conflict-resolver.sh        Last-write-wins conflict resolution by timestamp
  annotation-sync.sh          TaskWarrior annotations ↔ GitHub comments sync
  sync-permissions.sh         Per-UDA sync permission tokens
  config-loader.sh            Profile config loading (jrnl.yaml, ledgers.yaml, bugwarrior)
  config-utils.sh             YAML parsing utilities
  taskwarrior-api.sh          tw_get_task, tw_update_task, tw_get_field wrappers
  bugwarrior-integration.sh   Bugwarrior config and pull helpers
  dependency-installer.sh     Platform-aware tool installer with version cards
  installer-utils.sh          Install path resolution, shell RC block management
  export-utils.sh             Profile data export (JSON, CSV, markdown)
  delete-utils.sh             Profile deletion with backup safety
  profile-stats.sh            Profile statistics and reporting
  shortcode-registry.sh       Shortcut/alias registry read/write
  error-handler.sh            GitHub error classification
  actor-registry.sh           Single owner of actors.yaml (identity, display, weight)
  unit-registry.sh            Single owner of units.yaml (dimensions, equivalences, precision)
  ledger-dispatch.sh          Shared dispatcher (reserved words + hledger passthrough + -L selector + write-back refusal)
  ledger-config.sh            Single owner of ledgers.yaml (CRUD, resolve, default)
  deps-state.sh               Toolchain stamp (.state/deps.json, floor guard)
  deps-manifest.sh            Single owner of dependencies.yaml (version comparison, platform assets)
  instance-registry.sh        Instance roster (~/.config/ww/registry/)
  hledger-version.sh          Version floor enforcement

services/                     Service scripts (executable, discovered at runtime)
  profile/
    create-ww-profile.sh      Full profile creation (dirs, taskrc, hooks, aliases)
    manage-profiles.sh        list/info/delete/backup/import/restore
    profile-tool.sh           Profile info display
    urgency.sh                ww profile urgency — urgency coefficient management
    subservices/
      profile-uda.sh          ww profile uda — full UDA management surface
      profile-density.sh      ww profile density — TWDensity integration
      uda-manager.sh          Interactive UDA CRUD
  custom/
    configure-journals.sh     ww custom journals
    configure-ledgers.sh      ww custom ledgers
    configure-tasks.sh        ww custom tasks
    configure-times.sh        ww custom times
    configure-issues.sh       ww custom issues / ww issues custom
    github-sync.sh            ww issues push/pull/sync/enable/disable/status
  questions/
    q.sh                      Main questions dispatcher
    handlers/                 Per-service question handlers
    templates/                YAML question templates
  extensions/
    extensions.sh             ww extensions taskwarrior list/search/info
    taskwarrior.py            Extension data fetcher
  find/
    find.sh                   ww find dispatcher
    find.py                   Python search implementation
  groups/
    groups.sh                 ww group list/show/create/add/remove/delete
  models/
    models.sh                 ww model list/providers/add/set-default
  export/
    export.sh                 ww export (JSON, CSV, markdown)
  browser/
    server.py                 Python3 HTTP server — 15+ panels, SSE, CMD, heuristic engine
    static/app.js             Browser UI — sidebar, task editor, all panels
    static/index.html         HTML shell — dark terminal aesthetic
    static/style.css          Styles
  cmd/
    cmd.log                   JSONL log of all CMD submissions
  ctrl/
    ctrl.sh                   ww ctrl status/ai-mode/prompt-ww/prompt-ai
  x-delete/
    x.sh                      ww x — profile/data deletion with safety backups
  stream/
    stream.sh                 Main stream dispatcher (punch, board, reconcile, ingest)
    attention.py              Attention queue — weighted valuation, ranked list
    sync-to-journal.py        Derived journal regeneration from stream
    hooks/                    TimeWarrior hook (live card reader pattern)
    lenses/                   board.sh, pacioli.sh, cooper.sh, etc.
    lib/                      Stream engine support libraries
  warrior/
    warrior.sh                Community list/export/show, profiles, cross-profile read
  saves/
    saves.sh                  Knowledge base — status, search, add, run, inbox (was bookbuilder)
  network/
    network.sh                Network status, check, help
  projects/
    projects.sh               Project list, show, describe, help
  servers/                    Server management
  scripts/                    Utility scripts

weapons/
  gun/                        taskgun passthrough — bulk task series generator
  sword/                      Task splitting into sequential subtasks with dependencies

scripts/
  compile-heuristics.py       Heuristic compilation
  scan-taskwarrior-extensions.py  Extension registry scanner

functions/                    Shell helper functions (sourced at init)
  journals/                   Journal helpers
  ledgers/                    Ledger helpers
  tasks/                      TaskWarrior helpers and extensions
  times/                      TimeWarrior helpers
  issues/                     Issue tracking helpers

tools/
  list/list.py                List management tool (ww list)

config/
  ai.yaml                     AI mode, access points, preferred provider
  cmd-heuristics.yaml         Compiled NL→command rules (627 rules)
  cmd-heuristics-corpus.yaml  Synthetic corpus for heuristic validation
  models.yaml                 LLM provider/model registry
  ctrl.yaml                   CTRL service settings
  groups.yaml                 Profile group definitions
  shortcuts.yaml              Shortcut definitions
  units.yaml                  Unit registry — shared vocabulary of dimensions and equivalences
  actors.yaml                 Actor registry — operational roster (identity, display, weight)
  dependencies.yaml           Dependency manifest — version specs, platform assets

dev/                          Development workspace (ships with install — SHIP-001)
  tasks/                      Task board
  tests/                      100+ BATS test files
  specs/                      Specification documents
  schemas/                    Data schemas
  scripts/                    Dev scripts (check-identity-leak.sh, etc.)

resources/
  agent-templates/            Agent role definitions and session-init templates
    roles/                    Role definitions
    session-init/             Session initialization templates

profiles/                     User profiles (created at runtime, gitignored)
  <name>/
    .taskrc                   TaskWarrior config (UDAs, reports, urgency)
    .task/                    TaskWarrior database
    .timewarrior/             TimeWarrior database
    journals/                 Journal files
    ledgers/                  Hledger ledger files
    jrnl.yaml                 Journal name → file mapping
    ledgers.yaml              Ledger name → file mapping
    .config/                  Service configs (bugwarrior)

system/                       Control plane (not shipped to users)
  CLAUDE.md                   Primary agent context document
  TASKS.md                    Canonical task board
  fragility-register.md       File fragility classifications
  gates/                      Gate contract templates
  roles/                      Agent role definitions
  plans/                      Planning documents
  specs/                      Specification documents
  audits/                     Audit outputs
  workflows/                  Process workflows
```

---

## 4. Environment Variables

Set automatically by `use_task_profile()` when a profile is activated via `p-<name>`:

| Variable | Value | Used By |
|----------|-------|---------|
| `WARRIOR_PROFILE` | Active profile name (e.g. `work`) | All ww scripts |
| `WORKWARRIOR_BASE` | Profile base directory (`~/ww/profiles/work`) | All ww scripts |
| `TASKRC` | Path to profile `.taskrc` | TaskWarrior |
| `TASKDATA` | Path to profile `.task/` | TaskWarrior |
| `TIMEWARRIORDB` | Path to profile `.timewarrior/` | TimeWarrior |

**Rule:** Nothing in the system hardcodes paths. All path resolution goes through these variables. A lib function or service that constructs a path by concatenating `~/ww/profiles/<name>/...` is a bug — it must use `$WORKWARRIOR_BASE`.

---

## 5. Profile Model

### Structure

```
profiles/<name>/
  .taskrc              TaskWarrior config (UDAs, reports, urgency coefficients, hooks)
  .task/               TaskWarrior database (taskchampion.sqlite3 + supporting files)
  .timewarrior/        TimeWarrior database (data/ + .timewarrior config)
  journals/            JRNL journal files
  ledgers/             Hledger ledger files
  jrnl.yaml            Journal name → file path mapping
  ledgers.yaml         Ledger name → file path mapping
  .config/             Per-profile service configs — on first use
    bugwarrior/        Bugwarrior config (bugwarriorrc or bugwarrior.toml)
    taskcheck/         Taskcheck config
  services/            Per-profile service overrides (shadow global services) — on first use
  actors.yaml          Per-profile actor overlay (optional) — on first use
  ai.yaml              Per-profile AI mode override (optional) — on first use
```

Creation (`ww profile create`) makes the data directories (`.task/hooks`,
`.timewarrior`, `journals`, `ledgers`), writes `.taskrc` (from the shipped
default, or copied from an existing profile if you choose), writes the
journal and ledger mappings, and installs the TimeWarrior hook. The entries
marked "on first use" do not exist until something needs them. Creation is
interactive: it offers to copy `.taskrc`, `jrnl.yaml`, and the ledger
accounts from an existing profile.

### Activation

Activation sets five environment variables (`WARRIOR_PROFILE`,
`WORKWARRIOR_BASE`, `TASKRC`, `TASKDATA`, `TIMEWARRIORDB`); every tool
reads them. Nothing in the system hardcodes paths. A lib function or
service that builds a path by concatenating `~/ww/profiles/<name>/...` is
a bug — it must use `$WORKWARRIOR_BASE`.

### Lifecycle

```bash
ww profile create <name>       # Creates directory structure, writes .taskrc, injects hooks, creates p-<name> alias
ww profile list                # Lists all profiles with last-active timestamps
ww profile info <name>         # Shows profile details, resource inventory, sync state
ww profile delete <name>       # Marks deleted, creates safety backup
ww profile backup <name>       # Archives to profiles/<name>-backup-<timestamp>.tar.gz
ww profile import <archive>    # Creates new profile from archive
ww profile restore <archive>   # Replaces existing profile from archive
ww remove <name>               # Full removal: scrubs aliases, removes config references, optionally deletes or archives
```

### Multiple Named Resources

A profile can have multiple named journals and ledgers:

```bash
ww journal add <name>          # Creates journals/<name>.txt and adds mapping to jrnl.yaml
ww journal list                # Lists all journals in active profile
ww journal remove <name>       # Removes journal file and mapping
ww journal rename <old> <new>  # Renames journal file and updates mapping

ww ledger add <name>           # Creates ledgers/<name>.journal and adds mapping to ledgers.yaml
ww ledger list                 # Lists all ledgers in active profile
```

### Profile Groups

```bash
ww group create <name>                    # Create a named group
ww group add <group> <profile>            # Add profile to group
ww group list                             # List all groups
ww group show <name>                      # Show group membership
ww group remove <group> <profile>         # Remove profile from group
```

Groups enable batch operations: `ww export --group work` exports all profiles in the `work` group.

Groups are instance-level, defined in `config/groups.yaml`
(`$WW_BASE/config/groups.yaml`), not per-profile.

### Backup/Restore Policy

Profile backup creates a `.tar.gz` archive of the entire profile directory. The archive is self-contained — `ww profile import <archive>` reconstructs the profile including all data, config, and resource mappings.

Safety backups are created automatically before `profile delete` and `ww remove`. The backup path is displayed on screen before deletion proceeds.

### The limits of isolation

Tasks, time, journals, and ledgers are fully isolated per profile. Three things are shared across profiles, by design: (1) the stream clock — `stream.log` is one log per installation, shared by every profile, each event carrying its profile in `ctx.prof` (see §25); (2) the instance registries — `config/actors.yaml`, `config/units.yaml`, `config/groups.yaml`, and the compiled heuristic rules live at the instance level, with per-profile overlays where stated; (3) cross-profile reads — the warrior/community service reads across profiles deliberately. The profile is the unit of *data* isolation, not the unit of everything.

---

## 6. Shell Bootstrap

### bin/ww-init.sh

Sourced by the user's `.bashrc` or `.zshrc` at shell start. Responsibilities:

1. Sources `lib/shell-integration.sh`
2. Calls `ensure_shell_functions()` to verify injection is up to date
3. Restores the last active profile if `WARRIOR_PROFILE` is unset

### Shell Functions Injected

| Function | Description |
|----------|-------------|
| `task [args]` | TaskWarrior with active profile's TASKRC and TASKDATA |
| `timew [args]` | TimeWarrior with active profile's TIMEWARRIORDB |
| `j [name] "text"` | JRNL entry — optional journal name, falls back to default |
| `l [name] <cmd>` | Hledger command — optional ledger name, falls back to default |
| `i [args]` | Bugwarrior pull shorthand |
| `q <template>` | Questions template runner |
| `list [args]` | Quick task list (ww list passthrough) |
| `search <term>` | Cross-profile search |
| `p-<name>` | Activate named profile — created per profile |

### RC File Management

`shell-integration.sh` manages a `# WW ALIASES` section in all detected shell rc files (`.bashrc`, `.zshrc`). Profile aliases are written to this section. `remove_profile_aliases()` removes only the entries for the specified profile. The section is idempotent — re-running never duplicates entries.

---

## 7. CLI Dispatcher

### bin/ww

The main entry point for all `ww` commands. Responsibilities: (1) sources all `lib/*.sh` files; (2) checks profile active state (or allow-listed command flag); (3) parses the first argument as the service category; (4) discovers the service script, checking `$WORKWARRIOR_BASE/services/<category>/` first, then `services/<category>/`; (5) validates known subcommands at the routing level for security-sensitive services; (6) executes the service with the remaining arguments. No line count is stated for `bin/ww` in this standard: counts rot, and the dispatcher has grown past every count the standard has previously stated.

### Service Discovery

The dispatcher scans for executables matching the service category. Profile-level services shadow global services of the same name. If no match is found, the dispatcher prints a list of available services and exits 1.

### Allow-Listed Commands

Some commands run without an active profile: `profile create`, `profile list`, `deps install`, `deps check`, `help`, `version`. All others require `WARRIOR_PROFILE` to be set.

### Security Constraint

For the browser CMD endpoint, `ALLOWED_SUBCOMMANDS` is a frozenset of valid service names. POST /cmd requests must have a first token matching this set. No `sh -c`, no eval. Unknown subcommands return HTTP 400.

---

## 8. Core Libraries

### lib/core-utils.sh

- `resolve_ww_base()` — resolves `WORKWARRIOR_BASE` from `WARRIOR_PROFILE` if not set
- `validate_profile_active()` — exits 1 with message if no profile is active
- `get_last_profile()` / `set_last_profile()` — persists last-used profile name to `~/.ww_last_profile`
- `profile_exists(name)` — returns 0 if profile directory exists

### lib/profile-manager.sh

- `create_profile(name)` — full profile creation: mkdir structure, write `.taskrc` template, inject TaskWarrior hooks, create `jrnl.yaml` and `ledgers.yaml`, write bugwarrior config template, call `create_profile_aliases()`
- `delete_profile(name)` — creates safety backup, removes profile directory
- `backup_profile(name)` — archives to `profiles/<name>-backup-<timestamp>.tar.gz`
- `import_profile(archive)` — extracts archive to `profiles/`, creates aliases
- `restore_profile(archive)` — replaces existing profile directory from archive

### lib/shell-integration.sh

See [Section 6](#6-shell-bootstrap).

- `use_task_profile(name)` — core activation: exports 5 env vars, sets last profile
- `create_profile_aliases(name)` — writes `p-<name>` to all rc files
- `remove_profile_aliases(name)` — removes all aliases for profile from rc files
- `get_ww_rc_files()` — returns list of shell rc files to write to
- `add_alias_to_section(name, value, [file])` — idempotent alias injection
- `ensure_shell_functions()` — verifies `ww-init.sh` source line present in all rc files

Re-source guard: `[[ -n "${SHELL_INTEGRATION_LOADED:-}" ]] && return 0`. Never `readonly` — normal user re-sourcing must not error.

### lib/logging.sh

All user-facing output goes through these functions. Never use raw `echo` in lib or services.

| Function | Output | Exit |
|----------|--------|------|
| `log_info "msg"` | `[INFO] msg` to stdout | — |
| `log_success "msg"` | `[✓] msg` to stdout | — |
| `log_warning "msg"` | `[WARN] msg` to stderr | — |
| `log_error "msg"` | `[ERROR] msg` to stderr | — |
| `log_step "msg"` | `[→] msg` to stdout | — |

### lib/taskwarrior-api.sh

Wrappers for TaskWarrior operations that avoid direct `task` calls in lib functions (keeping testability):

- `tw_get_task(uuid)` — returns task JSON
- `tw_update_task(uuid, mods)` — applies modifications
- `tw_get_field(uuid, field)` — returns single field value

### lib/config-utils.sh

YAML parsing utilities for jrnl.yaml, ledgers.yaml, and ai.yaml:

- `yaml_get(file, key)` — reads a single scalar value
- `yaml_get_mapping(file)` — returns key:value pairs from a mapping
- `yaml_set(file, key, value)` — writes or updates a value

### lib/config-loader.sh

Loads and validates GitHub sync configuration from bugwarrior config:

- `init_github_sync_config()` — main entry point, locates config, loads, validates
- `load_github_sync_config(config_path)` — exports `GITHUB_LOGIN`, `GITHUB_USERNAME`, `GITHUB_TOKEN`, `GITHUB_PROJECT_TEMPLATE`
- `validate_github_sync_config()` — checks required fields, returns 1 with specific error if missing
- Oracle token pattern: `@oracle:eval:gh auth token` — evaluated at load time via `gh auth token`

### lib/actor-registry.sh

Single owner of `config/actors.yaml`. Manages the operational roster:

- Identity resolution (actor ID → display name, weight)
- Actor CRUD operations
- Weight assignment for attention queue valuation

### lib/unit-registry.sh

Single owner of `config/units.yaml`. Manages the shared vocabulary of measurable quantities:

- Dimension definitions (time, money, energy, etc.)
- Equivalence declarations between units
- Precision rules per unit type

### lib/ledger-dispatch.sh

Shared dispatcher for all ledger operations:

- Reserved word handling (attention, sync, etc.)
- Hledger passthrough for unrecognized commands
- `-L <name>` selector for multi-ledger targeting
- Write-back refusal enforcement (print --auto output MUST NEVER write back)

### lib/ledger-config.sh

Single owner of `ledgers.yaml`:

- CRUD operations for ledger definitions
- Ledger name resolution (shortname → file path)
- Default ledger selection

### lib/deps-state.sh

Toolchain stamp management:

- Reads/writes `.state/deps.json` — records installed versions and check timestamps
- Floor guard — refuses to proceed if a dependency is below minimum version

### lib/deps-manifest.sh

Single owner of `config/dependencies.yaml`:

- Version comparison logic (semver)
- Platform-specific asset resolution
- Dependency card definitions (name, min version, install method, verify command)

### lib/instance-registry.sh

Instance roster at `~/.config/ww/registry/`:

- Tracks multiple ww installations on one machine
- Instance discovery and path resolution
- Registration and deregistration

### lib/hledger-version.sh

Version floor enforcement for hledger:

- Detects installed hledger version
- Compares against minimum required (1.30)
- Blocks ledger operations if version floor is not met

---

## 9. Service Architecture

Formal cause (architectural principle): **Composable Local Service Architecture**.

### Contract

Every service script must:

1. Start with `#!/usr/bin/env bash` and `set -euo pipefail`
2. Respond to `--help` / `-h` with a one-line description and usage example
3. Use exit codes: `0` success, `1` user error, `2` system/internal error
4. Log via `lib/logging.sh` functions — never raw `echo` for user-facing messages
5. Not write to profile directories directly — call lib functions
6. Be discoverable: placed at `services/<category>/` with executable permission

### Minimal Service Template

```bash
#!/usr/bin/env bash
set -euo pipefail

source "$WORKWARRIOR_BASE/lib/logging.sh"

USAGE="ww myservice — one-line description
Usage: ww myservice <subcommand> [args]
"

case "${1:-}" in
  --help|-h)  echo "$USAGE"; exit 0 ;;
  list)       # implementation ;;
  info)
    [[ -z "${2:-}" ]] && { log_error "info requires a name"; exit 1; }
    # implementation ;;
  *)
    log_error "Unknown subcommand: '${1:-}'"
    echo "$USAGE"
    exit 1
    ;;
esac
```

### Profile-Level Service Override

Services at `profiles/<name>/services/<category>/` shadow global services. The dispatcher checks the profile path first. This enables per-profile service customizations without modifying global services.

### Service Tiers

| Tier | Description | Use Case |
|------|-------------|----------|
| 1 — Simple | Single-file, direct tool calls | Single-tool wrappers, simple data reads |
| 2 — Compound | Multiple subcommands, uses lib functions | Lifecycle services (create/list/delete/backup) |
| 3 — Complex | State management, external APIs, background processes | GitHub sync, browser server |

---

## 10. Service Registry

| Domain | Commands | Description |
|--------|----------|-------------|
| `ww profile` | create, list, info, delete, backup, import, restore, uda, urgency, density | Profile lifecycle and configuration |
| `ww journal` | add, list, remove, rename | Named journal management |
| `ww ledger` | add, list, remove, rename, attention | Named ledger management + attention queue |
| `ww group` | list, create, show, add, remove, delete | Profile groups for batch operations |
| `ww model` | list, providers, show, add-provider, remove-provider, add-model, set-default, env, check | LLM provider and model registry |
| `ww ctrl` | status, ai-on, ai-off, ai-status, ai-mode, prompt-ww, prompt-ai | AI mode, prompt settings, UI config |
| `ww find` | `<term>` with filters | Cross-profile search across tasks, time, journals, ledgers |
| `ww issues` | sync, push, pull, status, enable, disable, custom, uda | GitHub two-way sync + Bugwarrior pull |
| `ww custom` | journals, ledgers, tasks, times, issues | Interactive configuration wizards |
| `ww extensions` | taskwarrior list/search/info/refresh | Extension registry |
| `ww export` | JSON, CSV, markdown | Profile data export |
| `ww questions` | list, new, delete, `<template>` | Template-based capture workflows |
| `ww browser` | start, stop, status, export | Locally-served web UI |
| `ww remove` | `<profile>`, --keep, --all, --archive-all, --delete-all | Profile removal with scrubbing |
| `ww shortcut` | list, info, add, remove | Shortcut/alias reference |
| `ww deps` | install, check | Dependency management |
| `ww compile-heuristics` | --verbose, --digest | Recompile NL→command rules |
| `ww gun` | `<args>` | Bulk task series (wraps taskgun) |
| `ww sword` | `<task>` -p N [--interval Nd] | Task splitting with dependency chains |
| `ww next` | — | CFS-inspired next-task recommendation |
| `ww schedule` | — | Auto-scheduler (wraps taskcheck) |
| `ww mcp` | install, status | MCP server for AI agent access |
| `ww tui` | install | taskwarrior-tui installer |
| `ww list` | — | List management tool |
| `ww stream` | punch, board, reconcile, ingest, hooks | Append-only event log engine |
| `ww warrior` | community list/export/show, profiles, read task/journal | Cross-profile community operations |
| `ww saves` | status, search, add, run, inbox | Knowledge base (was bookbuilder) |
| `ww network` | status, check, help | Network diagnostics |
| `ww projects` | list, show, describe, help | Project management |

---

## 11. Browser UI

### Overview

`ww browser` starts a locally-served web interface on `http://localhost:7777`. No npm, no build step, no cloud, no accounts. Python 3 stdlib only.

```bash
ww browser                     # Start on port 7777, open browser
ww browser --port 9090         # Custom port
ww browser --no-open           # Start without opening browser
ww browser stop                # Stop server
ww browser status              # Show running state
```

### Server Implementation

- **`services/browser/server.py`** — single Python file implementing `ThreadingHTTPServer`
- Static files served from `services/browser/static/` on each request (no caching — changes visible on refresh)
- `ThreadingHTTPServer` handles SSE connections (which hold sockets open) without blocking concurrent POST requests
- SSE endpoint: `GET /events` — streams profile change events as `text/event-stream`

### REST API

| Method | Path | Description |
|--------|------|-------------|
| GET | /health | Liveness check with profile name and version |
| GET | /data/tasks | Pending tasks for active profile |
| GET | /data/time | Time intervals and totals |
| GET | /data/journal | Recent journal entries (active journal) |
| GET | /data/ledger | Account balances and recent transactions |
| GET | /data/ctrl | AI settings and resolved provider |
| GET | /data/models | LLM provider registry |
| GET | /data/profile | Active profile info and resource lists |
| GET | /data/groups | Profile group definitions |
| GET | /data/sync | GitHub sync state for active profile |
| GET | /data/questions | Available question templates |
| POST | /cmd | Execute a ww subcommand |
| POST | /profile/switch | Switch active profile |
| GET | /events | SSE stream |

### Security Model

`ALLOWED_SUBCOMMANDS` frozenset: every POST /cmd request is validated — the first token must appear in the frozenset. Unknown subcommands return HTTP 400. No `sh -c`, no eval.

This bounds the attack surface: XSS in the UI can only invoke known ww subcommands. Known ww subcommands cannot exec arbitrary shell commands.

### Panels

| Panel | Data | Actions |
|-------|------|---------|
| Tasks | Full task list with UDAs | Inline edit, start/stop/done, add, annotate |
| Time | Today's total, weekly breakdown, recent intervals | Start, stop |
| Journals | Entry list with expand/collapse | New entry, journal selector dropdown |
| Ledgers | Account balances, recent transactions, income statement | New transaction, ledger selector |
| CMD | Natural language + direct command input | Route indicator ⚡/⚙ |
| CTRL | AI mode toggle | off / local-only / local+remote |
| Models | LLM provider and model registry | Add provider, set default |
| Groups | Profile group management | Create, add member |
| Sync | GitHub sync dashboard | Sync, push, status |
| Questions | Template browser | Run template |
| Profile | Profile info and resource management | Switch profile, resource list |
| Weapons bar | Gun, Sword, Next, Schedule icons | Opens weapon panel |

### CMD Input Routing

```
Input received
  → Compound check: contains "and"/"then"/"also"/"plus"?
    → Yes: split into segments
  → Each segment:
    → HeuristicEngine.match(segment, threshold=0.8)
    → If match: execute
    → If no match: AI fallback if configured
    → If no AI: return error with suggestion
  → Collect results, return to UI
```

---

## 12. Heuristic Engine

### Overview

627 compiled regex rules across 19 command domains. No network. No latency. Loaded at server startup from `config/cmd-heuristics.yaml`.

### Pipeline

1. **Compound split** — input containing "and", "then", "also", "plus" is split into segments
2. **Rule evaluation** — each segment tested against all 627 rules, highest confidence wins
3. **Threshold check** — match must exceed 0.8 confidence to accept
4. **AI fallback** — if no rule matches, input goes to configured LLM (if enabled)
5. **Execution** — matched commands executed against active profile

### Rule Structure

Each rule contains:
- `pattern` — compiled regex
- `action_template` — output command template with capture group references
- `confidence` — score (0.0–1.0)
- `domain` — one of 19 command domains

### Confidence Levels by Phrasing Variation

| Variation | Confidence | Example |
|-----------|-----------|---------|
| Passthrough | 1.0 | `task add review budget` |
| Imperative | 0.95 | `add a task to review the budget` |
| Declarative | 0.90 | `I need a task for reviewing the budget` |
| Interrogative | 0.90 | `can you create a task to review the budget` |
| Shorthand | 0.90 | `task: review budget due friday` |
| Verbose | 0.85 | `I would like to add a new task for reviewing the budget` |

### Command Domains

task · time · journal · ledger · profile · group · model · ctrl · service · issues · find · schedule · gun · next · mcp · browser · extensions · custom · shortcut

### Date Expression Normalization

| Input | Output |
|-------|--------|
| "tomorrow" | `due:tomorrow` |
| "next week" | `due:1w` |
| "friday" | `due:friday` |
| "end of month" | `due:eom` |
| "in 3 days" | `due:3d` |

### Compiler

`scripts/compile-heuristics.py` generates `config/cmd-heuristics.yaml`:

```bash
ww compile-heuristics              # Standard run
ww compile-heuristics --verbose    # Every rule with test results
ww compile-heuristics --digest     # + CMD log analysis → new rules from AI hits
```

Compiler reads: `bin/ww` case branches, `config/shortcuts.yaml`, `config/command-syntax.yaml`, and optionally `services/cmd/cmd.log`.

Steps:
1. Scan command sources for command definitions
2. Generate regex patterns for each phrasing variation
3. Validate against synthetic corpus (`config/cmd-heuristics-corpus.yaml`)
4. Resolve conflicts (higher-confidence rule wins)
5. Fill coverage gaps
6. Write output

### Self-Improvement Loop

Every CMD submission is logged to `services/cmd/cmd.log` as JSONL: `{input, route, output, success, timestamp}`.

`--digest` flag reads this log, finds successful AI translations that had no heuristic match, generates new rules from those translations. Run `ww compile-heuristics --digest` regularly to expand heuristic coverage from real usage.

---

## 13. AI Integration

### Configuration

```yaml
# config/ai.yaml
mode: off                    # off | local-only | local+remote
preferred_provider: ollama
access_points:
  cmd_ai: true               # Enable AI in CMD service
```

Per-profile override: `profiles/<name>/ai.yaml` with same structure. Profile config takes precedence over global.

### Modes

| Mode | Behavior |
|------|---------|
| `off` | Heuristics only. No AI calls. Unmatched inputs return error. |
| `local-only` | Heuristics first, then ollama if no match. No data leaves machine. |
| `local+remote` | Heuristics → local LLM → remote provider fallback chain. |

### Provider Registry

```yaml
# config/models.yaml
providers:
  - name: ollama
    type: ollama
    base_url: http://localhost:11434
  - name: openai
    type: openai
    api_key_env: OPENAI_API_KEY
models:
  default: llama3.2
  fallback_chain: [llama3.2, gpt-4o-mini]
```

CLI management:
```bash
ww model add-provider ollama ollama http://localhost:11434
ww model add-provider openai openai
ww model set-default llama3.2
ww model list
ww model check          # Test connectivity to all configured providers
```

### Runtime Control

```bash
ww ctrl ai-on           # Enable (uses mode from config)
ww ctrl ai-off          # Disable
ww ctrl ai-status       # Show resolved state (global + profile + effective)
ww ctrl ai-mode local-only  # Set mode
```

Browser CTRL panel mirrors all CLI controls. Changes take effect immediately — no restart required.

---

## 14. GitHub Sync Engine

### Two Engines

**Bugwarrior** — one-way pull from 20+ services into TaskWarrior.  
**ww github-sync** — two-way bidirectional sync between individual tasks and GitHub issues.

These are complementary. Use both simultaneously.

### Bugwarrior

Pulls issues from: GitHub, GitLab, Jira, Trello, Bitbucket, Taiga, Pagure, and 13+ more.

```bash
ww issues custom          # Interactive configuration wizard (per-profile)
i pull                    # Pull from all configured services
i status                  # Show sync state
```

Configuration stored in `profiles/<name>/.config/bugwarrior/bugwarriorrc`.

Injected UDAs on created tasks: `githubissue`, `githuburl`, `githubrepo`, `githubauthor` — classified as `[github]` source in the UDA registry.

### ww github-sync

Two-way sync between individual TaskWarrior tasks and GitHub issues.

```bash
ww issues enable-sync <task_id> <issue_num> <org/repo>  # Link task to issue
ww issues disable-sync <task_id>                        # Unlink
ww issues sync                                          # Two-way sync all linked tasks
ww issues push                                          # Push local changes to GitHub only
ww issues pull                                          # Pull GitHub changes only
ww issues status                                        # Show sync state for all linked tasks
```

`enable` is the alias of `enable-sync`; `disable` is the alias of `disable-sync`.

### Field Mapping

**Bidirectional (both directions):**

| TaskWarrior | GitHub Issue |
|-------------|-------------|
| `description` | title (truncated to 256 chars on push) |
| `status` | state (pending/started → OPEN, completed/deleted → CLOSED) |
| `priority` | labels (H → priority:high, M → priority:medium, L → priority:low) |
| `tags` | labels (system tags excluded) |
| `annotations` | comments (with the prefixes in the Annotation/Comment Sync paragraph below) |

**Pull-only (GitHub → TaskWarrior):**

| GitHub Issue | TaskWarrior UDA |
|-------------|-----------------|
| Issue number | `githubissue` |
| Issue URL | `githuburl` |
| Repository | `githubrepo` |
| Author | `githubauthor` |
| `createdAt` | `entry` (first sync only) |
| `closedAt` | `end` (if status → completed) |
| `updatedAt` | `modified` |

### Sync State and Config

Sync state is per-profile, in `$WORKWARRIOR_BASE/.task/github-sync/state.json` (one file, not per-task, not in `.config/ww-sync/`). Config is per-profile in `$WORKWARRIOR_BASE/.config/github-sync/config.sh` (template: `$WW_BASE/resources/config-files/github-sync-config.sh`). Logs are `$WORKWARRIOR_BASE/.task/github-sync/sync.log` and `errors.log` (rotate at 10 MB by default).

### Sync Engine Files

All 10 files classified HIGH FRAGILITY. Changes require extended risk brief.

| File | Role |
|------|------|
| `lib/github-api.sh` | GitHub REST API via gh CLI: get/update/label/comment |
| `lib/github-sync-state.sh` | Sync state persistence — JSON in `.task/github-sync/` |
| `lib/sync-detector.sh` | Change detection — compares current state to last sync state |
| `lib/sync-pull.sh` | GitHub → TaskWarrior pull with orphan detection |
| `lib/sync-push.sh` | TaskWarrior → GitHub push with label management |
| `lib/sync-bidirectional.sh` | Orchestrates pull+push |
| `lib/field-mapper.sh` | Field mapping between TW and GitHub formats |
| `lib/conflict-resolver.sh` | Last-write-wins by timestamp (see Conflict Resolution) |
| `lib/annotation-sync.sh` | TW annotations ↔ GitHub comments |
| `services/custom/github-sync.sh` | Service entry point and CLI dispatch |

### Conflict Resolution

Last-write-wins by timestamp comparison (`lib/conflict-resolver.sh`). The more recently modified side wins and the losing side is overwritten; there is no merge of field-level changes. On exactly equal timestamps GitHub wins the tiebreak. Resolutions are logged to the error log. There is no conflict window in the implementation: no window constant, no window comparison, and no reporting of in-window conflicts. If a window is wanted, it is a code change, not a documentation change (see D-C7 in the enrichment decisions log).

### Orphan Detection

If a linked GitHub issue is deleted, `sync_pull_issue()` receives `[not-found]` from the API. Rather than hard-erroring, it logs a warning and skips the task. The user is prompted to run `ww issues disable <uuid>` to clean up the link.

### Annotation/Comment Sync

TaskWarrior annotations are pushed as GitHub comments prefixed `[TaskWarrior] ` (the default `GITHUB_ANNOTATION_PREFIX`, set in the sync config; `lib/field-mapper.sh: add_taskwarrior_prefix`). GitHub comments carrying that prefix are skipped on pull, preventing sync loops. Other GitHub comments are pulled as TaskWarrior annotations prefixed `[GitHub @username] ` (`add_github_prefix`). There is no `[tw]` prefix anywhere in the sync code.

### Oracle Token Pattern

Bugwarrior config stores: `github.token = @oracle:eval:gh auth token`

The oracle directive is evaluated at load time via `gh auth token`. The actual token is never written to the config file. `lib/config-loader.sh` detects and evaluates this pattern.

---

## 15. Weapons System

Weapons are service-level tools that manipulate profile data in special ways — creating, slicing, and packaging tasks. They appear as a weapons bar in the browser sidebar.

### Sword

Native to ww. Splits a single task into N sequential subtasks with dependency chains.

```bash
ww sword <task_id> -p <N>                   # Split into N parts
ww sword <task_id> -p <N> --interval <Nd>   # N-day intervals between parts
ww sword <task_id> -p <N> --prefix "Phase"  # Custom prefix
```

Each subtask receives:
- Description: "Part N of: {original description}"
- Parent task's project and tags
- Due date: offset by N × interval from now
- Dependency: on previous subtask in the chain

Parent task is archived after split. The chain is strictly sequential — a subtask cannot be completed until all its dependencies are complete.

### Gun

Wraps [taskgun](https://github.com/hamzamohdzubair/taskgun) (Rust). Bulk task series generator.

```bash
ww gun <args>   # Arguments passed through to taskgun
```

Respects active profile (reads TASKRC/TASKDATA from env). Returns taskgun output with error handling.

### Next

Wraps the `next` binary. CFS-inspired next-task recommendation.

```bash
ww next         # Recommends single optimal next task
```

Factors: TaskWarrior urgency score, deadline proximity, context signals.

### Schedule

Wraps [taskcheck](https://github.com/taskcheck/taskcheck). Auto-scheduler for time blocks.

```bash
ww schedule
```

### Planned Weapons

| Weapon | Status |
|--------|--------|
| Bat | Planned |
| Fire | Planned |
| Slingshot | Planned |

### Weapon Constraints

All weapons:
- Read TASKRC/TASKDATA from environment (profile isolation respected)
- Work via `POST /cmd` in the browser UI
- Never modify data outside active profile scope
- Respond to `--help`

---

## 16. UDA System

### Overview

TaskWarrior User Defined Attributes are first-class in Workwarrior. A profile can carry 100+ UDAs. The browser UI renders all UDAs in the task inline editor dynamically.

### UDA Types

| Type | TaskWarrior declaration | Use |
|------|------------------------|-----|
| string | `uda.<name>.type=string` | Text values |
| numeric | `uda.<name>.type=numeric` | Numbers, billable hours |
| date | `uda.<name>.type=date` | Dates |
| duration | `uda.<name>.type=duration` | Estimated time |

### Source Classification

| Badge | Source |
|-------|--------|
| `[github]` | Injected by Bugwarrior from issue tracking services |
| `[extension:<name>]` | Added by TaskWarrior extensions or hooks |
| `[custom]` | Defined by user via `ww profile uda add` |

Extension-classified UDAs are protected from accidental deletion.

| Extension | UDAs | Badge |
|-----------|------|-------|
| TWDensity | `density`, `densitywindow` | `[extension:twdensity]` |
| taskcheck | `estimated`, `time_map` | `[extension:taskcheck]` |

### Management

```bash
ww profile uda list                         # All UDAs with source badges
ww profile uda add <name>                   # Interactive UDA creation wizard
ww profile uda remove <name>               # Remove (blocked for extension UDAs)
ww profile uda group <name>                # Apply UDA template group
ww profile uda perm <name> nosync          # Set sync permission token
ww profile uda perm <name> private         # Mark as private (no AI access)
ww profile uda perm <name> noai            # Exclude from AI context
```

### Sync Permissions

Permission tokens stored in `profiles/<name>/.config/ww-sync-permissions.yaml`:

| Token | Effect |
|-------|--------|
| `nosync` | Excluded from github-sync push |
| `private` | Excluded from AI context |
| `noai` | Excluded from AI context |
| `readonly` | Pull-only, never pushed |

### Urgency Tuning

```bash
ww profile urgency    # Interactive urgency coefficient tuner
```

Tunable coefficients: `urgency.due.coefficient`, `urgency.priority.coefficient`, `urgency.age.coefficient`, `urgency.project.coefficient`, `urgency.tags.coefficient`, per-UDA urgency weights.

Results written to profile's `.taskrc`. Per-profile tuning means different contexts can have different priority models.

### Density Scoring

```bash
ww profile density    # TWDensity integration — due-date density scoring
```

TWDensity extension injects `density` and `densitywindow` UDAs. Higher density = more tasks due in the window = higher urgency.

---

## 17. Extensions

### TaskWarrior Extensions Registry

```bash
ww extensions taskwarrior list              # Browse community extensions
ww extensions taskwarrior search <term>     # Search by name or tag
ww extensions taskwarrior info <name>       # Show details
ww extensions taskwarrior refresh           # Update registry from upstream
```

Registry populated by `scripts/scan-taskwarrior-extensions.py` — scans the TaskWarrior community extension list and indexes metadata.

### Hook Events

| Event | When |
|-------|------|
| `on-launch` | Every `task` invocation |
| `on-add` | New task creation |
| `on-modify` | Task field change |
| `on-exit` | After `task` command exits |

Workwarrior's own integration uses `on-modify` to auto-start TimeWarrior when `task start` is called.

### TimeWarrior Extensions

Python scripts that run against TimeWarrior data. Custom reports, summaries, integrations. Installed to `~/.timewarrior/extensions/`.

---

## 18. Questions System

Template-based structured capture workflows. A question template is a YAML file defining a series of prompts that write to tasks, journal, or ledger.

```bash
q <template>            # Run a template (interactive prompts)
ww questions list       # List available templates
ww questions new        # Create a new template interactively
ww questions delete     # Remove a template
```

Templates in `services/questions/templates/`. Per-profile templates in `profiles/<name>/templates/` shadow global templates.

### Template Structure

```yaml
name: standup
description: Daily standup notes
prompts:
  - field: yesterday
    label: "What did you do yesterday?"
    target: journal
    journal: standup
  - field: today
    label: "What will you do today?"
    target: task
    project: standup
  - field: blockers
    label: "Any blockers?"
    target: journal
    journal: standup
```

---

## 19. Export System

```bash
ww export json          # Full profile export as JSON
ww export csv           # Tasks as CSV
ww export markdown      # Tasks as Markdown table
ww export --group <g>   # Export all profiles in group
```

Export scopes: tasks only, time only, journals only, ledgers only, or all resources.

Implemented in `lib/export-utils.sh`. Output to stdout by default; `--output <path>` writes to file.

---

## 20. Fragility Register

| Classification | Files | Constraints |
|----------------|-------|-------------|
| HIGH FRAGILITY | `lib/github-api.sh`, `lib/github-sync-state.sh`, `lib/sync-pull.sh`, `lib/sync-push.sh`, `lib/sync-bidirectional.sh`, `lib/field-mapper.sh`, `lib/sync-detector.sh`, `lib/conflict-resolver.sh`, `lib/annotation-sync.sh`, `services/custom/github-sync.sh` | Extended risk brief required. Verifier sign-off before merge. Integration tests required. |
| SERIALIZED | `bin/ww`, `lib/shell-integration.sh` | One writer at a time. Changes affect all users immediately. |
| NEVER COMMIT | `profiles/*/.task/taskchampion.sqlite3`, `profiles/*/.config/`, `profiles/*/list/`, `*.sqlite3` | User data. Gitignored. Never in version control. |

---

## 21. Shell Coding Standards

Every script in the project must follow these rules. Violations are Gate B failures.

```bash
#!/usr/bin/env bash
set -euo pipefail
```

- **Bash, not sh.** `#!/usr/bin/env bash` on every script. `#!/bin/sh` is not acceptable.
- **`set -euo pipefail`** is the second line. No exceptions.
  - `-e`: exit on error
  - `-u`: exit on undefined variable
  - `-o pipefail`: pipe failure propagates
- **Error propagation via return codes**, not exit traps or `exit 1` in lib functions.
- **Logging via `lib/logging.sh`** functions. Never `echo` for user-facing messages in lib or services.
- **Absolute paths always.** Use `$WORKWARRIOR_BASE/...`, never relative paths.
- **Quote all variable expansions:** `"$var"` not `$var`. `"${array[@]}"` not `${array[@]}`.
- **Functions in snake_case.** No camelCase. No kebab-case.
- **All local variables declared with `local`.**
- **No `cd` in lib functions.** Use full paths.
- **Exit codes:** 0 = success, 1 = user error, 2 = system/internal error.

### Variable Naming

| Scope | Convention |
|-------|-----------|
| Global env vars | `UPPER_SNAKE_CASE` |
| Local function vars | `lower_snake_case` with `local` |
| Function names | `lower_snake_case` |

### Function Template

```bash
function_name() {
  local arg1="${1:?function_name requires arg1}"
  local arg2="${2:-default_value}"
  local result

  # implementation

  echo "$result"
  return 0
}
```

---

## 22. Testing

### CI Pipeline

CI enabled via `.github/workflows/ci.yml`. Four jobs run on every push and PR:

| Job | Description |
|-----|-------------|
| `smoke` | Basic install and dispatcher sanity checks |
| `bats-core` | 13 BATS test suites covering lib and services |
| `identity-gate` | Runs `dev/scripts/check-identity-leak.sh` — blocks merge if identity data leaks into committed files |
| `index-check` | Validates service index and file references |

### BATS Tests

100+ BATS test files in `dev/tests/`:

```bash
bats dev/tests/                          # All BATS test suites
bats dev/tests/test-models-service.bats  # Specific suite
bats dev/tests/test-profile-manager.bats
bats dev/tests/test-shell-integration.bats
bats dev/tests/test-github-sync.bats
```

BATS (Bash Automated Testing System) provides shell-native test assertions. Each test file covers one service or lib component.

### Identity Leak Gate

`dev/scripts/check-identity-leak.sh` scans committed files for personal identity data (emails, names, tokens) that should not appear in the public repository. Runs as a CI gate and can be invoked locally.

### Python Tests (pytest)

```bash
python3 -m pytest services/browser/  # Browser server and heuristic engine
```

Tests cover: HTTP endpoint behavior, heuristic rule matching, compound command splitting, AI fallback routing, SSE event emission.

### Test Policy

- CI runs on every push and pull request.
- Every implementation task (Gate C) requires test execution before merge.
- Sync engine changes require integration tests against a test GitHub repository.
- Shell function changes require BATS suite updates.

---

## 23. Install Policy

### Core Toolchain

`ww deps install` is the canonical install path.

| Tool | Minimum Version | Package |
|------|----------------|---------|
| TaskWarrior | 3.0.0 | `task` |
| TimeWarrior | 1.4.0 | `timew` |
| JRNL | 4.0.0 | `jrnl` (via pipx) |
| Hledger | 1.30 | `hledger` |
| Bugwarrior | 1.22.0 | `bugwarrior` (via pipx) |
| GitHub CLI | 2.0.0 | `gh` |
| Python 3 | 3.9 | `python3` |
| pipx | any | `pipx` |

### Platform Matrix

| Platform | Manager | Auto-install |
|----------|---------|-------------|
| macOS | brew | Yes |
| Debian/Ubuntu | apt | No (emits command) |
| Fedora/RHEL | dnf | No (emits command) |
| Arch/Manjaro | pacman | No (emits command) |
| Other | — | Emits manual URLs |

### Install Steps

```bash
git clone <repo-url> ~/ww
cd ~/ww
./install.sh
source ~/.bashrc   # or source ~/.zshrc
ww deps check
ww profile create work
p-work
```

#### Install modes (v0.2)

One installation of Workwarrior is an **instance**: one path, its own
profiles. A profile lives inside an instance (see §5). v0.2 adds optional
multi-instance orchestration around the default single-install path, keeping
`ww` as the stable control plane.

| Preset | `ww` wiring | Registry | Use when |
|---|---|---|---|
| `basic` (default) | Shell block + companion activation function (no launcher, no dispatcher) | no | Simplest setup, single install |
| `direct` | Launcher at `~/.local/bin/ww` + activation function | no | Explicit binary, no dispatcher overhead |
| `multi` | Bootstrap dispatcher | yes | Multiple installs, instance routing |
| `hidden` | Bootstrap dispatcher | yes | Secondary install, excluded from default listing |
| `isolated` | Launcher at `~/.local/bin/ww` + activation function | no | Install now, register manually later |
| `hardened` | Bootstrap dispatcher | yes | Multi, plus mandatory security unlock |

The preset named `plain` in the v0.2 release notes was renamed to `basic`
in the installer, which still accepts `plain` with a warning. Choose once
at install time; reinstall with `--force` to change it.
`--cmd <name>` installs under a custom launcher name. Supported shells are
bash and zsh; fish and Windows-native workflows are not v0.2 targets.

**Registry and states.** Registered instances are JSON manifests in
`~/.config/ww/registry/*.json` (id, install path, visibility, preset,
`lock_required`). `~/.config/ww/last-instance` holds the last-used instance;
`~/.config/ww/runtime.conf` holds the runtime policy. States:
`visible-registered` (listed by default), `hidden-registered` (excluded
from default listing; `ww instance list --all` to see), and
`unregistered-isolated` (install exists, no registry entry).

**Bootstrap resolution** (multi/hardened mode): `WW_ACTIVE_INSTANCE`, then
explicit `WW_BASE`, then `last-instance` if `resume_last=on`, then the
default install fallback. Hidden last-instance restore requires
`allow_hidden_last=on` (`ww config set resume-last|allow-hidden-last
on|off`; `ww config show`).

**Security.** Lock policy is per-instance (`lock_required`: `true` for
hardened installs). Non-hardened instances bypass unlock; hardened
instances enforce it (`ww security status|set-backend|set-secret`,
`ww unlock <instance>`, `ww security lock <instance>`). Backends: macOS
Keychain; Linux libsecret preferred, `pass` fallback, `keyctl` session-token
cache.

**Selection and aliases.** `ww use <instance>` prints shell exports for
activation; `ww use <instance> <cmd>` executes in that instance. A bare
`ww <instance>` attempts instance lookup and unlock when the word is not a
normal subcommand. `ww instance aliases sync|clear` generates bare aliases
from visible registry entries (opt-in).

**Migration.** Installing over an older Workwarrior detects legacy managed
shell blocks, writes backups (`*.ww-migrate.<timestamp>`), removes the old
blocks, and applies the new mode wiring. Rollback is manual: restore the
backup rc file, remove new bootstrap/launcher lines if needed, re-run
install with the desired preset.

### What Ships

- `dev/` now ships with install (SHIP-001) — includes task board, tests, specs, schemas, and dev scripts
- `resources/agent-templates/` ships with install — role definitions and session-init templates available to all users

### Hledger Binary Install

`ww deps install hledger` fetches the static hledger binary for the current platform and installs it to `~/.local/bin`. No system package manager required. Version floor enforcement via `lib/hledger-version.sh`.

### Optional Extensions

```bash
ww tui install     # taskwarrior-tui (full-screen TUI)
ww mcp install     # MCP server (AI agent access)
```

MCP install requires `uv` (Python package manager). Auto-installed on macOS via brew.

---

## 24. Dependency Table

| Dependency | Type | Role | Upstream |
|------------|------|------|----------|
| TaskWarrior | Core tool | Task management, UDAs, hooks | taskwarrior.org |
| TimeWarrior | Core tool | Time tracking | timewarrior.net |
| JRNL | Core tool | Journal entries | jrnl.sh |
| Hledger | Core tool | Double-entry accounting | hledger.org |
| Bugwarrior | Core tool | Issue pull from 20+ services | github.com/GothenburgBitFactory/bugwarrior |
| GitHub CLI (gh) | Required | GitHub sync authentication and API | cli.github.com |
| Python 3 (≥3.9) | Required | Browser UI server | python.org |
| pipx | Required | JRNL and Bugwarrior isolation | pypa.github.io/pipx |
| taskgun | Weapon | Bulk task series (Gun weapon) | github.com/hamzamohdzubair/taskgun |
| taskcheck | Weapon | Auto-scheduler (Schedule weapon) | — |
| taskwarrior-tui | Optional | Full-screen TUI | github.com/kdheepak/taskwarrior-tui |
| taskwarrior-mcp | Optional | MCP server for AI agents | github.com/hnsstrk/taskwarrior-mcp |
| ollama | Optional AI | Local LLM provider | ollama.ai |
| TWDensity | Optional extension | Due-date density scoring | — |

---

## 25. Stream Engine

The stream engine is an append-only event log recording all time-binding
operations. It implements **capture → record → interpret** — one direction,
never backwards. Raw events are immutable once written; interpretation
happens downstream via lenses and derived journals.

**The log.** One log per installation, shared by every profile:
`$WW_BASE/stream/stream.log`. Each event carries its profile in `ctx.prof`.
One event is one line, five fields, frozen:

```text
<unix_ts> <OP> <action> <object> <ctx_json>
```

```text
1752300142 B start lathe-01 {"actor":"human:op-03","proj":"line-a"}
```

`unix_ts` is integer seconds; the log is sorted by it. `OP` is one
character (see below). `action` is a verb with no spaces (`start`, `stop`,
`add`, `done`, `delete`, `modify`, `write`, `post`, `track`, `fail`,
`reset`, `schema`). `object` is what was acted upon. `ctx_json` is a JSON
object and the only extension point: new dimensions go in `ctx`, never as
a positional field. Readers must tolerate unknown `ctx` keys.

The log has no header. The schema version is an ordinary `S` event:
`<ts> S schema v1 {"schema":"v1","prev":"v0"}`. A log with no `S schema`
event is v0. v1 is a strict superset of v0; no migration of existing logs
is required or permitted. v1 adds two `ctx` keys: `actor` and `reconciled`.

**Op codes** (named for the lineage: Bundy, Dey, Hollerith):

| OP | Domain | Meaning |
|---|---|---|
| `T` | Task | TaskWarrior lifecycle |
| `B` | Bundy | Punch — interval start/stop. The clock. |
| `F` | Frick | State transition |
| `D` | Dey | Behavioural signal |
| `H` | Hollerith | Positional/encoded record (legacy header; excluded from lenses) |
| `S` | System | Stream's own lifecycle (`reset`, `schema`; excluded from lenses) |
| `A` | Annotation | Free-text attachment |

Unknown op codes must be skipped, not rejected.

**Actor and object.** v1 adds `ctx.actor`: identity and object are a pair.
Actor IDs are `<kind>:<local-id>`, kind one of `human`, `agent`,
`machine`, resolved against the actor registry. Rule: **actors punch;
objects get punched onto.** A machine an operator works is an object; a
machine running unattended is an actor. The same machine may appear in
either slot in different events.

**Capture.** `ww stream punch in|out --actor <kind>:<local-id> --object
<obj> [--proj P] [--tags ...] [--at <time>] [--reason ...]` (reason only
on punch out; actor required, registry-checked). The TimeWarrior hook
(`services/stream/hooks/timew-stream-hook.sh`) is a sourced helper called
from the `timew()` shell wrapper — every `timew start`/`stop` emits a `B`
event in real time, failing soft. Task hooks (`ww stream hooks install`)
feed task lifecycle events the same way. Ingest backfills from the tools'
own data: `ww stream ingest [--source tasks|timew|jrnl|ledger|all]
[--from <date>]`; adapters in `services/stream/lib/adapters.sh`;
deduplication on `ts + op + action + object` (`ctx` is not in the key);
appended in timestamp order; idempotent.

**Record.** The log is never edited in place. Corrections are entries:
a punch-out that never happened is closed by appending a `B stop` carrying
`ctx.reconciled` (`by` actor, required; `at` timestamp; `reason`, required).
Nothing may auto-close a punch silently — closure is an act, attributable
to an actor. `ww stream reconcile --stale <seconds> --reason <text>
[--at <time>] [--confirm]` is a dry run without `--confirm`; with it, it
appends the closing events. The one destructive operation is `ww stream
reset --confirm`, which truncates `stream.log` (recording an `S reset`
event first, then clearing it with the log).

**Interpret.** Lenses are read-only interpreters in
`services/stream/lenses/`; they read `stream.log` and never write to it.
`S` and `H` events are excluded from lens input. The nine lenses: `board`
(who is IN), `bundy` (interval accumulation + ASCII timeline),
`burroughs` (raw chronological log), `frick` (state transitions),
`felt` (activity density), `dey` (behavioural signal),
`hollerith` (time-bucket × object matrix), `pacioli` (running balance per
object), `cooper` (polar projection of the Dey signal). `ww stream view
[--lens NAME] [--format text|json]`; `ww stream replay` adds `--from` /
`--to`; `ww stream sessions [--gap SECS]` (default 300) detects session
boundaries. The board (`ww stream board`) is the board lens with actor,
project, staleness, and format filters.

---

## 26. Ledger Systems Accounting

### Thesis

Double-entry bookkeeping is a conservation law for ANY measurable quantity — not just money. Every posting that debits one account must credit another by the same amount. This invariant applies to time, attention, energy, or any unit in the registry. If debits ≠ credits, something was lost or fabricated.

### Unit Registry

`config/units.yaml` — the shared vocabulary of measurable dimensions:

```yaml
dimensions:
  time:
    base_unit: h
    units: [h, min, d]
    precision: 2
  money:
    base_unit: USD
    units: [USD, EUR]
    precision: 2
  energy:
    base_unit: pt
    units: [pt]
    precision: 0
```

Managed exclusively by `lib/unit-registry.sh`. All ledger operations reference units from this registry.

### Actor Registry

`config/actors.yaml` — the operational roster:

```yaml
actors:
  - id: morgen
    display: "Morgen"
    weight: 1.0
  - id: bot-ci
    display: "CI Bot"
    weight: 0.0
```

Managed exclusively by `lib/actor-registry.sh`. Actors are the subjects who bind time and accumulate attention. A profile may carry an overlay at `profiles/<name>/actors.yaml` that overrides weights for that profile. The attention queue reads the profile overlay first and falls back to the instance file (weight 1.0 for all active actors).

### Punch Posting Shape

When a punch interval is converted to a ledger posting, it takes this double-entry form:

```
2024-01-15 Punch: morgen on project-alpha
    actors:morgen              -2.5 h
    time:project:project-alpha  2.5 h
```

The actor's account is debited (they spent time), the project's account is credited (it received time). Conservation holds: total hours in the system = 0.

### Derived Journal

The stream-to-journal sync (`services/stream/sync-to-journal.py`) **regenerates** the journal from `stream.log` on every run. It never appends incrementally. The derived journal is a projection — if it gets corrupted or out of sync, delete it and regenerate.

```bash
ww stream reconcile    # Verify stream integrity
# sync-to-journal.py regenerates ledger entries from stream.log
```

### Attention Queue

```bash
ww ledger attention    # Weighted valuation — ranked list of where attention is going
```

The attention queue answers "which machines need attention now?" and "which task next?" as the same query. The mechanism (`services/stream/attention.py`): read actor weights (profile overlay, then instance file), generate `P` price directives into a temporary weights journal, and run `hledger balance -X att -S` against the combined data. The coefficients are data, not code — dated, diffable, inspectable. A mode *is* a price table: the same records under different coefficients produce different priority orders.

### Auto-Rules

Opt-in automation for routine postings:

```bash
ww ledger <cmd> --auto    # Enable auto-rule for this operation
```

Auto-rules are strictly opt-in. Write-back refusal is enforced at the dispatcher level (`lib/ledger-dispatch.sh`): no auto-generated output may write back to the stream or source data.

### The Hazard

**`print --auto` output MUST NEVER write back.**

If the output of an auto-rule (or any print/report command with `--auto`) is piped back into the ledger or stream as new input, it creates a feedback loop that double-counts every transaction. The dispatcher detects and refuses this pattern. This is not a style preference — it is a conservation law violation.

---

*Workwarrior Technical Standard v0.2 — Babb — ww@babb.tel*
