---
---
A profile is one work context in its own directory; an instance is one installation of Workwarrior, with its own profiles. You install once, create a profile for each context, and switch between them with a short alias — switching is instant because it only changes five environment variables. This section covers the path from a bare machine to a working `ww`: installing, creating and managing profiles, and the limits of what isolation actually covers.
{: .plain}

### What a profile is

A profile is a directory containing everything for one work context — tasks, time, journals, ledgers, urgency model, configuration — one per client, per job, per life. Complete isolation is the claim, and for the data it is true: no tool knows any other profile's data exists.
{: #profile data-kind="definition" data-name="Profile"}

An instance is one installation of Workwarrior: one path, its own profiles. v0.2 adds optional multi-instance orchestration around the default single-install path.
{: #instance data-kind="definition" data-name="Instance" data-from="profile"}

Creation (`ww profile create`) makes the data directories (`.task/hooks`, `.timewarrior`, `journals`, `ledgers`), writes `.taskrc` (from the shipped default, or copied from an existing profile), writes the journal and ledger mappings, and installs the TimeWarrior hook. Entries marked "on first use" do not exist until something needs them: `.config/` when a service needs it, `services/` when you place an override there, `actors.yaml` when you set profile-level actor weights, `ai.yaml` when you override the instance AI mode. Creation is interactive: it offers to copy `.taskrc`, `jrnl.yaml`, and the ledger accounts from an existing profile.

### Activation

Activating a profile sets five environment variables (`WARRIOR_PROFILE`, `WORKWARRIOR_BASE`, `TASKRC`, `TASKDATA`, `TIMEWARRIORDB`); every tool reads them.
{: #activation data-kind="definition" data-name="Activation" data-from="profile"}

Activation is the `p-<name>` alias, injected into the shell rc file at profile creation. Because activation is only environment variable changes, switching is instant and tools are unaware of the switch. Some commands accept targeting a profile without activating it (`task --profile work list`). Nothing hardcodes paths: a lib function or service that builds a path by concatenating `~/ww/profiles/<name>/...` is a bug — it must use `$WORKWARRIOR_BASE`.

### Lifecycle

```bash
ww profile create <name>       # Create: dirs, .taskrc, hooks, p-<name> alias
ww profile list                # List all, with last-active timestamps
ww profile info <name>         # Details, resource inventory, sync state
ww profile delete <name>       # Marks deleted, creates safety backup
ww profile backup <name>       # Archive to profiles/<name>-backup-<timestamp>.tar.gz
ww profile import <archive>    # New profile from archive
ww profile restore <archive>   # Replace existing profile from archive
ww remove <name>               # Full removal: scrub aliases and config references, optionally delete or archive
```

A backup is a self-contained `.tar.gz` of the whole profile directory. `import` reconstructs a new profile from one; `restore` replaces an existing profile. Safety backups are created automatically before deletion, and the path is displayed first. `ww remove` goes further than `profile delete`: it scrubs the profile from all config references, removes aliases from shell rc files, and optionally deletes or archives the data directory. Whether `profile delete` is a soft delete with a marker or the older name for the same thing is open — see below.

A profile can hold multiple named journals and ledgers, each mapped in the profile's YAML: `ww journal add <name>` creates `journals/<name>.txt` and maps it in `jrnl.yaml`; `ww ledger add <name>` creates `ledgers/<name>.journal` and maps it in `ledgers.yaml`. `remove` and `rename` update file and mapping together.

### Groups are instance-level

```bash
ww group create <name>                    # Create group
ww group add <group> <profile>            # Add profile
ww group list                             # List groups
ww group show <name>                      # Show membership
ww group remove <group> <profile>         # Remove profile
```

Groups enable batch operations (`ww export --group work` exports every profile in the group) and are instance-level, defined in `config/groups.yaml`.

### The limits of isolation

Tasks, time, journals, and ledgers are fully isolated per profile. Three things are shared across profiles, by design: (1) the stream clock — one `stream.log` per installation, each event carrying its profile in `ctx.prof`; (2) the instance registries — `config/actors.yaml`, `config/units.yaml`, `config/groups.yaml`, and the compiled heuristic rules, with per-profile overlays where stated; (3) cross-profile reads — the warrior/community service reads across profiles deliberately. The profile is the unit of *data* isolation, not the unit of everything. The stream view question is decided: the instance view is the default and the profile view is a filter.

### Shell bootstrap

`bin/ww-init.sh` is sourced by `.bashrc` or `.zshrc` at shell start. It sources `lib/shell-integration.sh`, calls `ensure_shell_functions()` to verify injection is up to date, and restores the last active profile if `WARRIOR_PROFILE` is unset. The injected functions are `task`, `timew`, `j`, `l`, `i`, `q`, `list`, `search`, and `p-<name>` per profile. `shell-integration.sh` manages a `# WW ALIASES` section in all detected rc files; `remove_profile_aliases()` removes only the entries for the specified profile, and the section is idempotent — re-running never duplicates entries.

### Installing

`ww deps install` is the canonical install path. The toolchain floors the installer enforces, from `config/dependencies.yaml`: TaskWarrior 2.6.0, TimeWarrior 1.4.0, JRNL 4.0, Hledger 1.52, Bugwarrior 1.8.0, Python 3 (3.9), pipx. On macOS the installer uses brew automatically; on Debian, Fedora, and Arch it emits the command; elsewhere it emits manual URLs. The steps: clone into `~/ww`, run `./install.sh`, source the rc file, run `ww deps check`, then `ww profile create work` and `p-work`. The Start page's install path lands on `ww profile create`.

The standard's §23 toolchain table disagrees with the manifest on three rows — TaskWarrior 3.0.0 against 2.6.0, Hledger 1.30 against 1.52, Bugwarrior 1.22.0 against 1.8.0 — and GitHub CLI (2.0.0 in the table) has no manifest entry at all. The installer reads its floors from the manifest, so the manifest's numbers are the enforced ones and the table is the stale one.

A preset is the install-time choice of how `ww` is wired and whether a registry routes between instances; choose once, `--force` to change.
{: #preset data-kind="definition" data-name="Preset" data-from="instance"}

| Preset | `ww` wiring | Registry | Use when |
|---|---|---|---|
| `basic` (default) | Shell block + companion activation function (no launcher, no dispatcher) | no | Single install |
| `direct` | Launcher at `~/.local/bin/ww` + activation function | no | Explicit binary |
| `multi` | Bootstrap dispatcher | yes | Multiple installs |
| `hidden` | Bootstrap dispatcher | yes | Secondary install |
| `isolated` | Launcher at `~/.local/bin/ww` + activation function | no | Register later |
| `hardened` | Bootstrap dispatcher | yes | Multi + mandatory unlock |

The release notes list `plain`, `multi`, `isolated`, `hardened`, with `plain` the default; the installer renamed `plain` to `basic`, still accepts it with a warning, and accepts six presets — `direct` and `hidden` are missing from the notes. The correction stands: `plain` stays an undocumented accepted-with-warning alias. And `hidden` means two things: a `hidden` preset (a secondary install, excluded from default listing) and a `hidden-registered` instance state.

Registered instances are JSON manifests in `~/.config/ww/registry/*.json`; `~/.config/ww/last-instance` holds the last-used instance, `~/.config/ww/runtime.conf` the runtime policy. States: `visible-registered` (listed by default), `hidden-registered` (excluded from default listing; `ww instance list --all` to see), `unregistered-isolated` (install exists, no registry entry).
{: #registry data-kind="definition" data-name="Instance registry" data-from="preset"}

In multi/hardened mode `ww` resolves the instance in order: `WW_ACTIVE_INSTANCE`, explicit `WW_BASE`, `last-instance` if `resume_last=on`, then the default install fallback. Hidden last-instance restore requires `allow_hidden_last=on`. Lock policy is per-instance (`lock_required`: `true` for hardened installs); non-hardened bypass unlock, hardened enforce it. Backends: macOS Keychain; Linux prefers libsecret, `pass` fallback, `keyctl` session-token cache. `ww use <instance>` prints shell exports for activation, or executes with a subcommand; a bare `ww <instance>` attempts instance lookup and unlock when the word is not a normal subcommand.

Installing over an older Workwarrior detects legacy managed shell blocks, writes backups (`*.ww-migrate.<timestamp>`), removes the old blocks, and applies the new wiring. Rollback is manual: restore the backup rc file, remove new bootstrap or launcher lines, re-run install with the desired preset.

### Open questions

#### Is `profile delete` a soft delete, or the older name for `ww remove`?
{: #is-profile-delete-a-soft-delete-or-the-older-name-for-ww-remove data-state="open" data-from="profile"}

Two deletion paths exist with different scrubbing behaviour. The standard says `profile delete` "marks deleted, creates safety backup", but "marks" was not verified against the code. Either there is a marker and the standard should say where it lives, or there is not and the wording should say so.

#### Does a profile actor overlay change membership, or only weights?
{: #does-a-profile-actor-overlay-change-membership-or-only-weights data-state="open" data-from="instance"}

A profile may carry `actors.yaml` as an overlay overriding weights; the attention queue reads the overlay first. What is not stated is whether the overlay also changes membership — who counts as an actor in this profile — and what happens to events under an actor the profile does not know.

#### How is a hidden hardened instance discovered?
{: #how-is-a-hidden-hardened-instance-discovered data-state="open" data-from="registry"}

The install playbook registers a hidden hardened instance and unlocks it. Hidden means excluded from the default listing; hardened means unlock is mandatory. Is there a supported path for a second user or agent to discover it, or is undiscoverability the point?
