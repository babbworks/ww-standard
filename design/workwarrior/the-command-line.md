---
---
Every Workwarrior operation goes through one command, `ww`, which routes the first word you type to the script that implements it. Shell functions like `task`, `j`, and `p-work` are shortcuts that point the underlying tools at the active profile. This section is the routing: how a command is found, what runs without a profile, and what the browser is allowed to run. It matters because the dispatcher is the security boundary — if it routes wrong, everything downstream runs wrong.
{: .plain}

### The dispatcher

`bin/ww` is the main entry point for all `ww` commands. It sources all `lib/*.sh` files, checks profile active state (or an allow-listed command flag), parses the first argument as the service category, discovers the service script, validates known subcommands at the routing level for security-sensitive services, and executes the service with the remaining arguments.
{: #dispatcher data-kind="definition" data-name="Dispatcher"}

Service discovery checks the profile first, then the global services: a service at `$WORKWARRIOR_BASE/services/<category>/` shadows a global service of the same name. The dispatcher scans for executables matching the service category. If no match is found, it prints a list of available services and exits 1. There is no registration step: adding a service is adding an executable file in the right directory.
{: #service-discovery data-kind="logic" data-name="Service discovery" data-from="dispatcher"}

### What runs without a profile

Some commands run without an active profile: `profile create`, `profile list`, `deps install`, `deps check`, `help`, `version`. All others require `WARRIOR_PROFILE` to be set.
{: #allow-list data-kind="definition" data-name="Allow-listed commands" data-from="dispatcher"}

The list is the whole statement in the standard: it names the commands, not the criterion behind them. Whether a command belongs on the list because it creates the preconditions for a profile, because it inspects the installation rather than profile data, or for some other reason is not stated — see the open questions.

### The command model

`ww` is the control plane command in all modes. In `basic` mode, `ww` is a direct launcher for one install. In `multi`/`hardened`, `ww` also manages instances, policies, and unlock flow. The modes themselves — how `ww` is wired at install time — are covered in profiles-and-installation; what matters here is that the command surface does not change between modes, only what `ww` does before it routes.

Instance commands, security commands, and runtime policy commands all route through the same dispatcher: `ww instance list|register|hide|unhide|detach|where`, `ww instance aliases sync|clear`, `ww use <instance>` (which prints shell exports for session activation, or executes immediately with a subcommand), `ww security status|set-backend|set-secret`, `ww unlock <instance>`, `ww security lock <instance>`, and `ww config show|set`. A bare `ww <instance>` attempts instance lookup and unlock when the word is not a normal `ww` subcommand — the fast-path unlock trigger.

### Shell functions and shortcuts

After profile activation, the shell offers functions injected by `ww-init.sh`:

| Function | What it does |
|----------|-------------|
| `p-<name>` | Activate a profile |
| `task [args]` | TaskWarrior with profile isolation |
| `timew [args]` | TimeWarrior with profile isolation |
| `j [journal] "entry"` | Write to journal |
| `l [args]` | Hledger with profile ledger |
| `i [args]` | Issue sync (bugwarrior + github-sync) |
| `q [args]` | Questions service |
| `list [args]` | List management |
| `search [args]` | Cross-profile search |

Some commands support targeting a profile without activating it: `j --profile work "Entry"` writes to work's journal directly, `l --global balance` uses the global ledger, `task --profile work list` lists work's tasks. And some commands work without the `ww` prefix at all: `extensions taskwarrior list`, `models`, `groups`, `journals`, `ledgers`, `find`, `services`, `tasks`, `times`.

### The browser's share of the command line

For the browser CMD endpoint, `ALLOWED_SUBCOMMANDS` is a frozenset of valid service names. POST /cmd requests must have a first token matching this set. No `sh -c`, no eval. Unknown subcommands return HTTP 400. This bounds the attack surface: cross-site scripting in the UI can only invoke known `ww` subcommands, and known `ww` subcommands cannot exec arbitrary shell commands. The rest of the browser — its panels, its routing of natural language through the heuristic engine, and its AI fallback — is covered in interfaces-and-intelligence.

### The count that rots

No line count is stated for `bin/ww` in the standard: counts rot, and the dispatcher has grown past every count the standard has previously stated. That refusal is the honest position, and it is worth recording what it refuses. The technical overview, written 2026-04-12, says 2,686 lines. A measurement taken for the v0.2 synthesis found 7,236 lines at workwarrior master `25f67ed`. Either number without a commit attached is stale the moment it is written; the standard's choice is to state no number at all.

### Open questions

#### Which services are security-sensitive, and what does routing-level validation check?
{: #which-services-are-security-sensitive-and-what-does-routing-level-validation-check data-state="open" data-from="dispatcher"}

The dispatcher "validates known subcommands at the routing level for security-sensitive services", but the standard does not name the services or say what validation consists of — a fixed list of subcommands, an argument check, or something else. Without the set, a new service author cannot tell whether their service needs the treatment.

#### What puts a command on the allow-list?
{: #what-puts-a-command-on-the-allow-list data-state="open" data-from="allow-list"}

Six commands run without a profile. The list reads as a mix — profile creation and listing, dependency installation and checking, help, version — but the criterion is unstated. If the criterion is "creates the preconditions for a profile", then `ww instance list` arguably belongs too; if it is "inspects the installation, not profile data", then `profile list` arguably does not. The next command proposed for the list will need the rule, not the precedent.

#### What happens when an instance name collides with a service name?
{: #what-happens-when-an-instance-name-collides-with-a-service-name data-state="open" data-from="service-discovery"}

A bare `ww <word>` that is not a normal subcommand attempts instance lookup and unlock. The fast path is stated; the collision is not. If an instance is registered under a name that is also a service — `ww stream`, say — which wins, the service or the instance? The answer decides whether instance names are a namespace users must keep clear of service names.
