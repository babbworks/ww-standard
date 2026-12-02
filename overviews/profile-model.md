# The profile model

**Kind:** overview. **Describes:** the implementation — `babbworks/workwarrior`
(master `25f67ed`, 2026-11-24) — and the standard's account of it
(`WORKWARRIOR-STANDARD.md` v0.1.0, Draft, §3–§5). **Home:**
`ww-standard` `overviews/profile-model.md`.

Where the documents disagree, the disagreement is named in §9, not smoothed
over.

## 1. The idea

A profile is a directory containing everything for one work context. One
profile per client, per job, per life — each with its own tasks, time,
journals, ledgers, urgency model, and configuration. Complete isolation is
the claim, and for the data it is true: no tool knows any other profile's data
exists. Switching profiles is instant, because switching is only environment
variable changes. Backup is tarring a directory; restore is untarring it and
activating it.

The claim has limits, and they matter: the stream clock, the actor roster,
and the group definitions are instance-level, not per-profile (§8). The
profile is the unit of *data* isolation, not the unit of everything.

## 2. What is inside a profile

```
profiles/<name>/
  .taskrc              TaskWarrior config (UDAs, reports, urgency coefficients, hooks)
  .task/               TaskWarrior database (taskchampion.sqlite3 + supporting files)
  .timewarrior/        TimeWarrior database (data/ + .timewarrior config)
  journals/            JRNL journal files
  ledgers/             Hledger ledger files
  jrnl.yaml            Journal name → file path mapping
  ledgers.yaml         Ledger name → file path mapping
  .config/             Per-profile service configs (bugwarrior, taskcheck)
  services/            Per-profile service overrides (shadow global services)
  actors.yaml          Per-profile actor overlay (optional)
  ai.yaml              Per-profile AI mode override (optional)
```

Not everything in that tree exists from birth. Creation
(`services/profile/create-ww-profile.sh`, via `ww profile create`) makes the
data directories (`.task/hooks`, `.timewarrior`, `journals`, `ledgers`),
writes `.taskrc` (from the shipped default, or copied from an existing
profile if you choose), writes the journal and ledger mappings, and installs
the TimeWarrior hook. The rest appears when first used: `.config/` when a
service needs it, `services/` when you place an override there, `actors.yaml`
when you set profile-level actor weights, `ai.yaml` when you override the
instance AI mode. The standard's §5 lists all of them in one structure block
as if they were all always present; the guide and the docs page list only the
always-present ones.

## 3. Activation

```bash
p-work             # Activate the 'work' profile
```

`p-<name>` is a shell alias injected into the shell rc file at profile
creation. Activating sets five environment variables, and every tool reads
them:

| Variable | Value |
|---|---|
| `WARRIOR_PROFILE` | Active profile name, e.g. `work` |
| `WORKWARRIOR_BASE` | Profile base directory, e.g. `~/ww/profiles/work` |
| `TASKRC` | Path to the profile `.taskrc` |
| `TASKDATA` | Path to the profile `.task/` |
| `TIMEWARRIORDB` | Path to the profile `.timewarrior/` |

The rule, stated in the standard and enforced by convention: nothing in the
system hardcodes paths. All path resolution goes through these variables. A
lib function or service that builds a path by concatenating
`~/ww/profiles/<name>/...` is a bug — it must use `$WORKWARRIOR_BASE`.

Because activation is only env vars, switching is instant and tools are
unaware of the switch: TaskWarrior, TimeWarrior, jrnl and hledger each simply
see different files. Some commands also accept targeting a profile without
activating it (`task --profile work list`, `j --profile work "Entry"`,
`l --global balance`).

## 4. Lifecycle

```bash
ww profile create <name>       # Create: dirs, .taskrc, hooks, p-<name> alias
ww profile list                # List all, with last-active timestamps
ww profile info <name>         # Details, resource inventory, sync state
ww profile delete <name>       # Delete, with safety backup first
ww profile backup <name>       # Archive to profiles/<name>-backup-<timestamp>.tar.gz
ww profile import <archive>    # Create a NEW profile from an archive
ww profile restore <archive>   # Replace an EXISTING profile from an archive
ww remove <name>               # Full removal (see §7)
```

Creation is interactive: it offers to copy `.taskrc`, `jrnl.yaml`, and the
ledger accounts from an existing profile, which is how a new profile inherits
another profile's UDA definitions, reports, and urgency coefficients.

## 5. Multiple named resources

One profile can hold many journals and many ledgers, each named, each mapped
in the profile's YAML:

```bash
ww journal add strategy
ww journal add engineering
ww journal add standup

j strategy "Board discussed the Q3 roadmap"
j engineering "Refactored the auth module — removed 200 lines"

ww ledger add business
ww ledger add personal

l business balance
l personal register
```

`ww journal add <name>` creates `journals/<name>.txt` and adds the mapping
to `jrnl.yaml`; `ww ledger add <name>` creates `ledgers/<name>.journal` and
maps it in `ledgers.yaml`. `remove` and `rename` update the file and the
mapping together. The browser UI shows a dropdown selector when multiple
resources exist, and switching resources updates the panel data immediately.

## 6. UDAs, urgency, density

TaskWarrior's User Defined Attributes are first-class. Profiles can carry
100+ UDAs, classified by source:

```bash
ww profile uda list            # All UDAs — badges [github] [extension] [custom]
ww profile uda add client      # Interactive creation wizard
ww profile uda group work      # Apply a UDA template group
ww profile uda perm client nosync   # Exclude a field from GitHub sync
```

`[github]` marks bugwarrior-injected UDAs, `[extension]` tool-added ones,
`[custom]` user-defined ones. Sync permissions are per-UDA tokens
(`nosync`, `private`, `noai`, …), enforced by `lib/sync-permissions.sh`.

Urgency is per-profile too — different profiles can have completely
different urgency models:

```bash
ww profile urgency             # Interactive coefficient tuner
ww profile density             # Due-date density scoring (TWDensity)
```

The tuner adjusts how TaskWarrior's urgency algorithm weights due date,
priority, age, project, tags, and custom UDAs for this profile.

## 7. Groups, backup, removal

**Groups** are instance-level, not per-profile: `config/groups.yaml`
(`$WW_BASE/config/groups.yaml`) names groups of profiles for batch
operations.

```bash
ww group create clients
ww group add clients acme
ww group add clients globex

ww export --group clients      # Export all client profiles
ww profile backup --group clients
```

**Backup** is a self-contained `.tar.gz` of the entire profile directory —
data, config, and resource mappings together. `import` reconstructs a new
profile from one; `restore` replaces an existing profile from one. Safety
backups are created automatically before `profile delete` and before
`ww remove`, and the backup path is displayed on screen before deletion
proceeds.

**Removal** goes further than deletion. `ww remove <name>` scrubs the profile
from all config references, removes aliases from shell rc files, and
optionally deletes or archives the data directory:

```bash
ww remove <name>               # Prompted: archive, delete, or skip
ww remove --keep work          # Remove all EXCEPT work
ww remove --archive-all        # Archive everything
ww remove --dry-run            # Preview without changes
```

## 8. The limits of isolation

Three things are shared across profiles, by design:

1. **The stream clock.** `stream.log` lives at `$WW_BASE/stream/stream.log`
   — one log per installation, shared by every profile. Each event records
   the active profile in `ctx.prof`, but the file is not per-profile. See the
   B1 stream-pipeline overview.
2. **The instance registries.** `config/actors.yaml` (the actor roster),
   `config/units.yaml` (units of measure), `config/groups.yaml`, and the
   compiled heuristic rules live at the instance level. A profile may
   *overlay* actors.yaml with its own weights, but the roster itself is
   shared.
3. **Cross-profile reads.** The warrior/community service reads across
   profiles deliberately (cross-profile view and export). Isolation is the
   default; it is not a sandbox.

The honest statement is: tasks, time, journals, and ledgers are fully
isolated per profile; identity, groups, and the clock are instance-level.
Anything that claims otherwise is describing the data, not the system.

## 9. Where the documents disagree

| # | Disagreement | Resolution |
|---|---|---|
| 1 | The standard's §5 structure block lists `services/`, `ai.yaml` (and `.config/` contents) alongside the always-present files; the guide (`guides/profiles/profiles.md`) and the docs page (`docs/profiles.md`) list only the always-present ones | Doc fix — §5 should mark which entries are created at birth and which appear on first use (§2 does this now) |
| 2 | The standard's §3 directory listing and §5 structure differ in detail (§3 shows `dev/`, `system/`, `resources/` control-plane trees and a `functions/` tree; §5 does not) | Doc fix — the two listings describe different scopes (whole install vs one profile) but nothing says so |
| 3 | `docs/profiles.md` and the guide both say `ww profile delete` "creates safety backup first"; the standard's §5 says delete "marks deleted, creates safety backup" | Unverified wording — "marks deleted" implies a marker the code was not checked for in this piece; flag for the verify pass |
| 4 | The standard's §3 lists `services/profile/` subservices including `uda-manager.sh`; the guide's UDA section does not mention it | Minor — check whether the file still exists before citing it |

## 10. Open questions

1. **Profile vs instance for the stream.** The stream log is shared, but
   `ww stream board`, `sessions`, and the lenses read it as one log. Should a
   profile-scoped view be the default, with the instance view opt-in — or is
   the shared clock the point?
2. **Actor overlay semantics.** A profile `actors.yaml` overlays weights; does
   it also overlay membership (who counts as an actor in this profile), and
   what happens to events recorded under an actor the profile does not know?
3. **Delete vs remove.** Two deletion paths (`profile delete` and `ww remove`)
   with different scrubbing behaviour. Is `profile delete` a soft delete with
   a marker, or just the older name for the same thing?

## 11. Commands (verified against the current CLI surface)

```bash
p-<name>                       # Activate a profile
ww profile create/list/info/delete/backup/import/restore
ww profile uda list/add/remove/group/perm
ww profile urgency             # Interactive urgency coefficient tuner
ww profile density             # Due-date density scoring
ww journal add/list/remove/rename
ww ledger add/list/remove/rename
ww group create/add/list/show/remove
ww export [--group <name>]
ww remove <name> [--keep|--all|--archive-all|--delete-all|--dry-run]
```

---

*Sources: `babbworks/workwarrior` master `25f67ed` — `README.md` (Profiles),
`services/profile/create-ww-profile.sh`, `lib/profile-manager.sh`
(function inventory), `lib/core-utils.sh` (profile service dispatch, shadow
lookup at `$WORKWARRIOR_BASE/services/$category`), `services/groups/groups.sh`
(`config/groups.yaml`), `services/stream/stream.sh` + `dev/schemas/stream-event-v1.md`
(stream log location, `ctx.prof`); `babbworks/ww-standard` main `4298848` —
`WORKWARRIOR-STANDARD.md` §3–§5, `docs/profiles.md`, `guides/profiles/profiles.md`.
Verified by reading the code at `25f67ed`, not by running the commands
against a live instance.*
