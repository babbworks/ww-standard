---
---
A service is an executable script in `services/<category>/`, found when you call it — there is no registration step and no central list to update. An extension is a community add-on for TaskWarrior or TimeWarrior that the system indexes and, in some cases, protects. This section is the contract a new service must keep, the three tiers services fall into, and how extensions plug in. It matters because the whole system grows by adding files, not by editing a core.
{: .plain}

### Formal cause

Formal cause (architectural principle): **Composable Local Service Architecture**. A service is an executable script in `services/<category>/`, discovered at runtime. The architecture is the contract below plus the discovery rule; there is no framework a service must inherit from and no registry it must join.
{: #service data-kind="definition" data-name="Service"}

### The contract

Every service script must:

1. Start with `#!/usr/bin/env bash` and `set -euo pipefail`
2. Respond to `--help` / `-h` with a one-line description and usage example
3. Use exit codes: `0` success, `1` user error, `2` system/internal error
4. Log via the log functions in `lib/core-utils.sh` (`log_info`, `log_success`, `log_warning`, `log_error`, `log_step`) — never raw `echo` for user-facing messages. (The standard's §9 attributes these to `lib/logging.sh`; in the implementation they live in `core-utils.sh`, and `logging.sh` is the GitHub sync logger.)
5. Not write to profile directories directly — call lib functions
6. Be discoverable: placed at `services/<category>/` with executable permission

The minimal template is a case dispatch over the first argument: `--help` prints usage and exits 0, each subcommand is a branch, and the default branch logs "Unknown subcommand", prints usage, and exits 1. A subcommand that needs an argument checks for it first and exits 1 with an error if it is missing. Nothing in the template is optional: a service without `--help`, without the exit-code discipline, or with raw `echo` output is not following the contract, however well it works.

### Shadowing and tiers

Services at `profiles/<name>/services/<category>/` shadow global services. The dispatcher checks the profile path first. This enables per-profile service customizations without modifying global services. Shadowing is a pure override: the profile service replaces the global one for that profile, and nothing in the architecture section says how the operator learns a shadow exists.

Services fall into three tiers. The tier describes complexity, not importance.
{: #tier data-kind="definition" data-name="Service tier" data-from="service"}

| Tier | Description | Use case |
|------|-------------|----------|
| 1 — Simple | Single-file, direct tool calls | Single-tool wrappers, simple data reads |
| 2 — Compound | Multiple subcommands, uses lib functions | Lifecycle services (create/list/delete/backup) |
| 3 — Complex | State management, external APIs, background processes | GitHub sync, browser server |

### The registry

The service registry is the table of domains and their commands: profile lifecycle and configuration; journals, ledgers, groups, and models; `find` for cross-profile search; `issues` for GitHub sync; `custom` wizards; `extensions` for the TaskWarrior registry; `export` for JSON, CSV, and markdown; `questions` for template capture; `browser` for the local web UI; `remove` for profile removal with scrubbing; `shortcut` for the alias reference; `deps` for dependency management; and the weapons (`gun`, `sword`, `next`, `schedule`), `stream`, `warrior` for cross-profile community operations, `saves` for the knowledge base, `network`, `projects`, `compile-heuristics`, `mcp`, `tui`, and `list`. The full table is in the standard's §10; what the design needs is the shape: every domain is a category directory, every command is a script or a dispatcher branch, and the registry is read from the filesystem at call time, not from a manifest.

### Extensions

An extension is a community TaskWarrior or TimeWarrior add-on that Workwarrior indexes. The TaskWarrior extension registry is browsed with `ww extensions taskwarrior list|search|info`, and refreshed from upstream with `ww extensions taskwarrior refresh`. The registry is populated by `scripts/scan-taskwarrior-extensions.py`, which scans the TaskWarrior community extension list and indexes metadata.
{: #extension data-kind="definition" data-name="Extension"}

Extensions that add UDAs are registered and appear in `ww profile uda list` with `[extension:<name>]` badges, protected from accidental deletion: TWDensity injects `density` and `densitywindow`; taskcheck injects `estimated` and `time_map`.

A hook event is a point in a tool's lifecycle where Workwarrior can run code.
{: #hook-event data-kind="definition" data-name="Hook event" data-from="extension"}

| Event | When |
|-------|------|
| `on-launch` | Every `task` invocation |
| `on-add` | New task creation |
| `on-modify` | Task field change |
| `on-exit` | After `task` command exits |

Workwarrior's own integration uses `on-modify` to auto-start TimeWarrior when `task start` is called. TimeWarrior extensions are Python scripts that run against TimeWarrior data — custom reports, summaries, integrations — installed to `~/.timewarrior/extensions/`.

### The index is older than the stream

The technical overview is the system's own map of itself, and it predates the stream service: it was written 2026-04-12, and its header says so. Its directory map was updated to add `services/stream/` (D-C8, 2026-12-02), and five links in its related-pages section pointed to reference pages that do not exist anywhere — browser, ctrl, compile-heuristics, gun, sword — so the links were dropped rather than kept as dead ends. The pages remain to be written as a separate job; see open-directions. Its command surface table omits `ww stream`, and its `bin/ww` count (2,686 lines) is stale: the v0.2 synthesis measured 7,236 lines at workwarrior master `25f67ed`. The overview is still useful as a map, but it is a map with a known date on it, and the stream is the proof that it goes stale.

### Open questions

#### What decides a service's tier, and does the tier change anything?
{: #what-decides-a-services-tier-and-does-the-tier-change-anything data-state="open" data-from="tier"}

The three tiers are described by complexity, but the standard does not say who assigns a tier or whether the tier changes review, testing, or the contract. If the tier is descriptive only, a tier-3 service and a tier-1 service are held to the same bar; if it is normative, the bar should be written down per tier.

#### Can a profile service shadow a library function, or only a service?
{: #can-a-profile-service-shadow-a-library-function-or-only-a-service data-state="open" data-from="service"}

Shadowing is stated for services: a profile service replaces the global service of the same name. Libraries are sourced, not discovered, so the same mechanism does not apply — but nothing says whether a profile can override library behaviour at all, and if not, where per-profile behaviour that needs library changes is supposed to live.

#### Which hooks does the system install itself?
{: #which-hooks-does-the-system-install-itself data-state="open" data-from="hook-event"}

`on-modify` is used to auto-start TimeWarrior. The four hook events are named, but the standard does not list which hooks Workwarrior itself installs, in which profiles, or whether a profile can override them. A user who adds their own `on-modify` hook is writing into a space the system already occupies, without a statement of how the two coexist.

#### What is the extension registry's upstream, and what happens with a broken entry?
{: #what-is-the-extension-registrys-upstream-and-what-happens-with-a-broken-entry data-state="open" data-from="extension"}

`ww extensions taskwarrior refresh` updates the registry "from upstream", and the scanner reads "the TaskWarrior community extension list". Neither the standard nor the overview names the upstream location, and neither says what happens when an entry is broken, malicious, or simply gone. The registry is a trust boundary with no stated policy.
