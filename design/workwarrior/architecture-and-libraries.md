---
---
Workwarrior has two ways in: shell functions that point five existing tools at one profile's data, and a single `ww` command that routes every other operation to a small script. Under both sits a set of shared libraries that own one thing each — profiles, paths, logging, registries — and a contract that tools read environment variables instead of building paths themselves. This section is the map of those pieces and the contract between them. It matters because every other section assumes this shape: change the dispatcher or the libraries and everything above them moves.
{: .plain}

### Two ways in

Typing `p-work` activates the `work` profile: five environment variables are exported, and all subsequent tool calls use that profile's data. Typing `task add "Ship API" due:friday` then writes to the work profile's TaskWarrior database. Typing `task start` on that task starts TimeWarrior tracking through the installed on-modify hook (`services/profile/on-modify.timewarrior`, the upstream TimeWarrior hook: a task gaining a `start` attribute calls `timew start`, losing one calls `timew stop`). Typing `ww browser` starts a Python web server on localhost port 7777 that reads the same profile data through the same variables. The tools never know Workwarrior exists; activation is only pointing. (That hook is a real TaskWarrior hook — not to be confused with the stream hook, which is a sourced helper in the shell wrapper; see stream-and-ledger.)

The dispatcher is the other way in. `ww <command> [args]` validates that a profile is active — or that the command is on an allow-list — parses the first argument as the service category, finds the service script, and executes it with the remaining arguments. The allow-list itself is covered in the-command-line; what matters here is that there are exactly two control paths, and the shell path never goes through the dispatcher.

### The dispatcher

`bin/ww` is the main entry point for all `ww` commands.
{: #dispatcher data-kind="definition" data-name="Dispatcher"}

A service is an executable script in `services/<category>/`, discovered at runtime. The dispatcher checks the profile's own services first, then the global ones, so a profile-level service shadows a global service of the same name.
{: #service data-kind="definition" data-name="Service" data-from="dispatcher"}

The dispatcher's responsibilities, in order: source all `lib/*.sh` files; check profile active state or an allow-listed command; parse the first argument as the service category; discover the service script, checking `$WORKWARRIOR_BASE/services/<category>/` first, then `services/<category>/`; validate known subcommands at the routing level for security-sensitive services; execute the service with the remaining arguments. If no service matches, the dispatcher prints a list of available services and exits 1. There is no registration step and no central list to update: adding a service is adding an executable file in the right directory.

### The libraries

A library is a bash file in `lib/` that is sourced, never executed directly. Libraries are where shared behaviour lives, so services stay small.
{: #library data-kind="definition" data-name="Library"}

| Group | Libraries | Owns |
|---|---|---|
| Activation and paths | `core-utils.sh`, `shell-integration.sh` | Resolving `WORKWARRIOR_BASE`, validating the active profile, remembering the last profile, injecting shell functions and aliases, managing the rc files |
| Profile lifecycle | `profile-manager.sh` | Creating, deleting, backing up, importing, and restoring profiles |
| Output | `core-utils.sh` | `log_info`, `log_success`, `log_warning`, `log_error`, `log_step`. All user-facing output goes through these; never raw `echo` in lib or services |
| Tool access | `taskwarrior-api.sh` | Wrappers (`tw_get_task`, `tw_update_task`, `tw_get_field`) that avoid direct `task` calls in lib functions, keeping them testable |
| Configuration | `config-utils.sh`, `config-loader.sh` | YAML parsing; loading and validating GitHub sync configuration from the bugwarrior config, including the oracle token pattern (`@oracle:eval:gh auth token`, evaluated at load time so the token is never written to a file) |
| Registries | `actor-registry.sh`, `unit-registry.sh`, `ledger-config.sh`, `deps-manifest.sh` | Exactly one file each: `config/actors.yaml`, `config/units.yaml`, `ledgers.yaml` (at the profile base, `$WORKWARRIOR_BASE/ledgers.yaml`), `config/dependencies.yaml` |
| Ledger dispatch | `ledger-dispatch.sh` | Reserved words, Hledger passthrough for unrecognized commands, the `-L <name>` selector, and write-back refusal |
| Installation state | `deps-state.sh`, `instance-registry.sh`, `hledger-version.sh` | The toolchain stamp (`.state/deps.json`, with a floor guard), the instance roster (`~/.config/ww/registry/`), and the Hledger version floor (1.52) |

The registry libraries follow one pattern: a single owner per file. `actor-registry.sh` is the single owner of `actors.yaml`, `unit-registry.sh` of `units.yaml`, `ledger-config.sh` of `ledgers.yaml`, `deps-manifest.sh` of `dependencies.yaml`. No other code reads or writes those files directly.
{: #single-owner data-kind="logic" data-name="Single owner per registry" data-from="library"}

Two details in the libraries are load-bearing. `shell-integration.sh` carries a re-source guard — `[[ -n "${SHELL_INTEGRATION_LOADED:-}" ]] && return 0` — and is never `readonly`, so normal user re-sourcing must not error. And `core-utils.sh` fixes the output contract: `log_info` prints `ℹ`, `log_success` `✓`, `log_warning` `⚠`, `log_error` `✗` to stderr, `log_step` `🔧`. A service that prints with raw `echo` is not following the contract, and the standard treats that as a defect, not a style choice.

Two disagreements between the standard's §8 and the implementation are named here, not smoothed over. The standard attributes the five log functions to `lib/logging.sh` with `[INFO]`-style markers; in the implementation the functions live in `lib/core-utils.sh` with the glyph markers above, and `lib/logging.sh` is the GitHub sync logger (sync log, error log, `[SYNC]`/`[ERROR]`/`[CONFLICT]`/`[START]` markers). And the standard states the Hledger floor as 1.30 in §8 and in §23's toolchain table; the enforced floor is 1.52 (`config/dependencies.yaml`, read by the installer), and §23's table disagrees with the manifest on two more rows — TaskWarrior 3.0.0 against 2.6.0, Bugwarrior 1.22.0 against 1.8.0 — while GitHub CLI has no manifest entry at all. The installer enforces the manifest, so the manifest's numbers are the ones that bite.

### The shared substrate

Activation exports five variables, and every tool and service reads them: `WARRIOR_PROFILE` (the active profile name), `WORKWARRIOR_BASE` (the profile base directory), `TASKRC`, `TASKDATA`, and `TIMEWARRIORDB`. That is the whole addressing scheme. The full statement of the rule — nothing hardcodes paths, and a lib function or service that builds a path by concatenating `~/ww/profiles/<name>/...` is a bug — is in where-things-live; the architectural point here is that the dispatcher and the libraries have no other way to find data. Remove the variables and there is no system, only files.

How `ww` itself is wired depends on the install mode; the modes and their wiring are covered in profiles-and-installation, not here. What this section fixes is the shape above it: two ways in, one dispatcher, libraries with single owners, and five variables as the only address.

### Open questions

#### When a profile service shadows a global one, how does the operator know which ran?
{: #when-a-profile-service-shadows-a-global-one-how-does-the-operator-know-which-ran data-state="open" data-from="service"}

Shadowing is stated as a lookup order: profile first, then global. Nothing in the architecture section says how the operator discovers that a shadow exists, or which implementation handled a given command. Candidates are a routing trace, a `ww service info` that names the resolved path, or nothing — shadowing as a silent override. Silence is the cheapest and the hardest to debug.

#### Is single-owner the rule for every new shared file, or an accident of four registries?
{: #is-single-owner-the-rule-for-every-new-shared-file-or-an-accident-of-four-registries data-state="open" data-from="single-owner"}

Actors, units, ledgers, and dependencies each have exactly one owning library. Other shared state — the compiled heuristic rules, the group definitions, the sync state — is not covered by the same statement. If the pattern is the rule, a new shared file needs a named owner library at birth; if it is an accident, the next shared file will grow whatever accessors its first consumer writes.

#### The no-hardcoded-paths rule: convention or gate?
{: #the-no-hardcoded-paths-rule-convention-or-gate data-state="open" data-from="library"}

The rule is stated as a rule, but the architecture and library sections name no check that enforces it. The test suites and the identity gate cover other things. Either the rule is enforced by review alone, in which case it will be broken quietly, or it belongs in a check — a grep over lib and services for path concatenation — that does not yet exist.
