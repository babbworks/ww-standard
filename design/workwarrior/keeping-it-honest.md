---
---
Workwarrior distrusts itself on purpose: the most dangerous files are named in a register, every script must follow the same coding rules or fail a gate, tests run on every push, and every dependency is listed with its role and upstream. This section is the four mechanisms that keep the system honest. It matters because the system edits your tasks, time, and money — a silent error there is worse than a loud one.
{: .plain}

### The fragility register

The fragility register classifies files by how dangerous a change to them is, and what a change requires.
{: #fragility data-kind="definition" data-name="Fragility classification"}

| Classification | Files | Constraints |
|----------------|-------|-------------|
| HIGH FRAGILITY | `lib/github-api.sh`, `lib/github-sync-state.sh`, `lib/sync-pull.sh`, `lib/sync-push.sh`, `lib/sync-bidirectional.sh`, `lib/field-mapper.sh`, `lib/sync-detector.sh`, `lib/conflict-resolver.sh`, `lib/annotation-sync.sh`, `services/custom/github-sync.sh` | Extended risk brief required. Verifier sign-off before merge. Integration tests required. |
| SERIALIZED | `bin/ww`, `lib/shell-integration.sh` | One writer at a time. Changes affect all users immediately. |
| NEVER COMMIT | `profiles/*/.task/taskchampion.sqlite3`, `profiles/*/.config/`, `profiles/*/list/`, `*.sqlite3` | User data. Gitignored. Never in version control. |

All ten sync engine files are HIGH FRAGILITY: they touch the one place where local data meets someone else's server, and a mistake there is a silent overwrite. The dispatcher and the shell integration are SERIALIZED, not because they are fragile in the same way, but because every user runs them on every command — a change lands everywhere at once. And the NEVER COMMIT rows are not code at all: they are user data, gitignored, and the register exists to make sure no one commits them by accident. The register is a statement about where care is owed, and it is the first thing a change to any listed file should be checked against.

### Coding standards

Every script in the project must follow these rules. Violations are Gate B failures.
{: #gate-b data-kind="logic" data-name="Gate B failure"}

- **Bash, not sh.** `#!/usr/bin/env bash` on every script. `#!/bin/sh` is not acceptable.
- **`set -euo pipefail`** is the second line. No exceptions: `-e` exits on error, `-u` exits on undefined variable, `-o pipefail` propagates pipe failure.
- **Error propagation via return codes**, not exit traps or `exit 1` in lib functions.
- **Logging via the log functions in `lib/core-utils.sh`**. Never `echo` for user-facing messages in lib or services. (The standard attributes these to `lib/logging.sh`; in the implementation they live in `core-utils.sh`, and `logging.sh` is the GitHub sync logger.)
- **Absolute paths always.** Use `$WORKWARRIOR_BASE/...`, never relative paths.
- **Quote all variable expansions:** `"$var"` not `$var`. `"${array[@]}"` not `${array[@]}`.
- **Functions in snake_case.** No camelCase. No kebab-case.
- **All local variables declared with `local`.**
- **No `cd` in lib functions.** Use full paths.
- **Exit codes:** 0 = success, 1 = user error, 2 = system/internal error.

Variable naming follows scope: global environment variables in `UPPER_SNAKE_CASE`, local function variables in `lower_snake_case` with `local`, function names in `lower_snake_case`. The function template is a guard on required arguments (`local arg1="${1:?function_name requires arg1}"`), a default for optional ones (`local arg2="${2:-default_value}"`), the implementation, then `echo "$result"` and `return 0`. The rules are written to be checkable by reading: a script either starts with the shebang and `set -euo pipefail`, or it does not.

### Testing

CI is enabled via `.github/workflows/ci.yml`, and four jobs run on every push and pull request: `smoke` (basic install and dispatcher sanity checks), `bats-core` (13 BATS test suites covering lib and services), `identity-gate` (runs `dev/scripts/check-identity-leak.sh`, blocking merge if identity data leaks into committed files), and `index-check` (validating the service index and file references).

There are 65 BATS test files in `dev/tests/` at workwarrior master `25f67ed` (80 files in the directory counting non-BATS files), run with `bats dev/tests/` or per file. The standard's §22 says 100+; that count is stale. BATS (Bash Automated Testing System) provides shell-native test assertions, and each test file covers one service or lib component. The identity leak gate scans committed files for personal identity data — emails, names, tokens — that should not appear in the public repository, and it can be invoked locally as well as in CI. Python tests (`python3 -m pytest services/browser/`) cover the browser server and heuristic engine: HTTP endpoint behaviour, heuristic rule matching, compound command splitting, AI fallback routing, and SSE event emission.

The test policy is: CI runs on every push and pull request; every implementation task (Gate C) requires test execution before merge; sync engine changes require integration tests against a test GitHub repository; shell function changes require BATS suite updates. The policy names the two places where testing is not optional — the sync engine and the shell functions — which are also the two places the fragility register marks as most dangerous.

### Dependencies

Every dependency is listed with its type, its role, and its upstream — so that a reader can tell what the system stands on and where to look when one of them changes.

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

Two rows list no upstream: taskcheck and TWDensity show "—" where the others name one. That is a gap in the table, not a statement that they have no upstream. The table also states no version floors; the floors live in the toolchain table and in the version enforcement libraries, not here.

### Open questions

#### What are gates A, B, and C, and who runs them?
{: #what-are-gates-a-b-and-c-and-who-runs-them data-state="open" data-from="gate-b"}

The coding standards say violations are Gate B failures, and the test policy says every implementation task (Gate C) requires test execution before merge. Gates A and B are never defined in these sections, and no gatekeeper is named for any of them. A gate that is only a name in a sentence is a gate that cannot be failed in practice.

#### Who is the verifier for HIGH FRAGILITY changes?
{: #who-is-the-verifier-for-high-fragility-changes data-state="open" data-from="fragility"}

A change to a HIGH FRAGILITY file requires an extended risk brief, verifier sign-off before merge, and integration tests. The brief's shape is not given, the verifier is not named, and where the brief lives is not stated. If the verifier is the change's author, the sign-off is a formality; if it is someone else, the someone else should be named.

#### Which dependencies have enforced floors, and which are advisory?
{: #which-dependencies-have-enforced-floors-and-which-are-advisory data-state="open" data-from="fragility"}

The dependency table names roles and upstreams but no version floors. Floors exist elsewhere — Hledger's 1.52 floor is enforced by a library — but the table does not say which rows have one. A reader cannot tell from this section whether installing an older TaskWarrior or an older Python is a supported configuration or a refused one.
