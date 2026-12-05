# GitHub sync

> **Release update under review:** Workwarrior's Issues hardening changes the
> routing, field mapping and failure safeguards described below. See the
> [Design section](../design/workwarrior/github-sync.md) for the proposed
> update; this historical overview describes the earlier implementation until
> the release lands and this page is reconciled.

**Kind:** overview. **Describes:** the implementation — `babbworks/workwarrior`
(master `25f67ed`, 2026-11-24) — and the standard's account of it
(`WORKWARRIOR-STANDARD.md` v0.1.0, Draft, §10/§16 as cited). **Home:**
`ww-standard` `overviews/github-sync.md`.

This overview condenses four documents totalling ~1,650 lines: the sync
guide (601), the configuration guide (385), the troubleshooting guide (567),
and `docs/github-sync.md` (98). It does not replace them — each section ends
by naming the guide that carries the detail. Where the documents disagree,
the disagreement is named in §8, not smoothed over.

## 1. Two engines, not one

Workwarrior ships two GitHub sync engines. They are complementary and run
simultaneously; confusing them is the most common misunderstanding in the
guides.

| Engine | Direction | Scope | Entry point |
|---|---|---|---|
| **Bugwarrior** | One-way pull | Issues from 20+ services (GitHub, GitLab, Jira, Trello, …) into TaskWarrior | `ww issues custom` to configure, `i pull` to pull |
| **ww github-sync** | Two-way | Individual linked tasks ↔ GitHub issues | `ww issues enable-sync` to link, `i sync` to sync |

Bugwarrior stamps the tasks it creates with `[github]` UDAs
(`githubissue`, `githuburl`, `githubrepo`, `githubauthor`). Github-sync
manages its own state file separately, per profile. The two engines do not
interfere. The usual combined workflow: configure Bugwarrior, pull all open
issues as tasks, then link the tasks you are actively working with
`enable-sync`, and keep them current with `i sync` while `i pull` refreshes
the rest.

## 2. Linking a task to an issue

Sync is opt-in per task. Nothing syncs until it is linked:

```bash
ww issues enable-sync <task-id> <issue-number> <owner/repo>
i enable-sync 1 42 myorg/myproject      # same, via the i shortcut
ww issues disable <task-id>              # Unlink (also: disable-sync)
```

Three directions once linked:

```bash
ww issues sync [<task-id>]       # Two-way: push and pull (also: i sync)
ww issues push [<task-id>]       # TaskWarrior → GitHub only
ww issues pull [<task-id>]       # GitHub → TaskWarrior only
ww issues status                 # Sync state for all linked tasks
```

With no task id, push/pull/sync act on all linked tasks. `ww issues` is
the dispatcher; `i` is the shell shortcut for the same commands
(`push`, `sync`, `enable-sync`/`enable`, `disable-sync`/`disable`,
`sync-status`/`status`).

## 3. What syncs

**Bidirectional** — five fields, both directions:

| TaskWarrior | GitHub issue |
|---|---|
| `description` | title |
| `status` | state (pending/started/waiting → OPEN, completed/deleted → CLOSED) |
| `priority` | labels (H → `priority:high`, M → `priority:medium`, L → `priority:low`) |
| `tags` | labels (system tags excluded; labels sanitized — spaces → hyphens, special characters removed, max 50 chars) |
| `annotations` | comments (prefixed `[tw]` on the GitHub side) |

**Pull-only** — GitHub → TaskWarrior, seven fields:

| GitHub | TaskWarrior |
|---|---|
| Issue number, URL, repository, author | UDAs `githubissue`, `githuburl`, `githubrepo`, `githubauthor` |
| Created date, closed date, updated date | `entry`, `end`, `modified` |

Titles truncate: `truncate_title` defaults to 256 characters and appends
`...` with a warning. That is expected behaviour, not an error — shorten
the description if the truncation matters.

**Loop prevention.** Annotations and comments carry prefixes so a synced
comment is never synced back as a new annotation: TaskWarrior annotations
arrive on GitHub prefixed `[tw]`, GitHub comments arrive in TaskWarrior
prefixed `[GitHub @username]`. If annotations ever duplicate, the cause is
a configuration problem (usually the prefixes), not normal operation — the
troubleshooting guide's procedure is: check the config, remove duplicates
manually, report with logs.

**Per-UDA permissions.** Individual fields can be excluded from sync with
sync-permission tokens, set through the profile UDA surface:

```bash
ww profile uda perm client nosync   # Exclude a field from GitHub sync
```

Tokens include `nosync`, `private`, `noai`. They are enforced by
`lib/sync-permissions.sh` and are the answer to "this field must never leave
TaskWarrior."

## 4. Conflict resolution

Last-write-wins, by timestamp comparison (`lib/conflict-resolver.sh`):
the more recently modified side wins; on exactly equal timestamps GitHub
wins the tiebreak. The losing side is overwritten — there is no merge of
field-level changes. Resolutions are logged to the error log.

The docs page states there is a configurable 60-second conflict window
inside which a conflict is reported rather than overwritten. That window
does not appear in the code searched for this overview (resolver, detector,
bidirectional sync, config template) — see §8. Until it is traced, treat
last-write-wins-by-timestamp as the implemented rule and the window as
unverified.

## 5. Config, state, logs — all per-profile

| What | Where |
|---|---|
| Config | `$WORKWARRIOR_BASE/.config/github-sync/config.sh` (template: `$WW_BASE/resources/config-files/github-sync-config.sh`) |
| Sync state | `$WORKWARRIOR_BASE/.task/github-sync/state.json` |
| Logs | `$WORKWARRIOR_BASE/.task/github-sync/sync.log` and `errors.log` (rotate at 10 MB by default) |

Each profile has independent sync state: the same task id in two profiles
is two different sync relationships. The config controls the default
repository, the fields to sync, excluded tags and labels, the annotation
prefixes, log level and rotation, rate-limit delay, retry counts, and debug
mode. Environment variables override the file for a single command
(`GITHUB_SYNC_DEFAULT_REPO`, and others — see the configuration guide).
Configuration is reloaded on every sync command, so editing the file and
running a sync is enough; deleting the file recreates it from the template
on the next sync.

## 6. Authentication

Sync uses the GitHub CLI (`gh`) for authentication — no token is stored by
Workwarrior itself. The bugwarrior config references the token through the
oracle pattern, never written to disk:

```
github.token = @oracle:eval:gh auth token
```

Prerequisites: `gh` installed and authenticated (`gh auth login`, `gh auth
status`), with the `repo` scope and write access to the repository.
Repositories may be public or private.

## 7. Where the detail lives

- **Workflows** (task-first, issue-first, batch sync, conflict handling):
  the sync guide, §Workflows.
- **Configuration examples** (single repo, excluded tags/labels, custom
  prefixes, debug mode, conservative rate limiting, selective fields):
  the configuration guide, §Configuration Examples.
- **Diagnostics and repair** (quick diagnostics, the twelve common
  problems, debug mode, manual state inspection and repair, dry-run):
  the troubleshooting guide.
- **FAQ** (one task to multiple issues, deletion, closing, private repos,
  bugwarrior, stopping sync, cross-profile repos, system tags, undo):
  the sync guide, §FAQ. The overview does not repeat FAQ answers.

## 8. Where the documents disagree

| # | Disagreement | Resolution |
|---|---|---|
| 1 | The sync guide's quick start uses a bare `github-sync enable 1 42 myorg/myproject` command. No such command exists — the real forms are `ww issues enable-sync` and `i enable-sync` (verified in `bin/ww` and `lib/shell-integration.sh`) | Doc fix in the guide |
| 2 | The docs page states a configurable 60-second conflict window; no window constant or window logic was found in `lib/conflict-resolver.sh`, `lib/sync-detector.sh`, `lib/sync-bidirectional.sh`, or the config template | **Verified in thread C (2026-12-02):** a repo-wide search found no window logic anywhere in the implementation at master `25f67ed` — the draft states the timestamp rule only. Revisit when the Issues work is addressed (D-C7): if that work adds a window, this row and §14 of the synthesis change with it. |
| 3 | The configuration guide says the conflict strategy options are "last_write_wins (only option currently)". The config template lists `last_write_wins`, `github_wins`, `task_wins`, and `manual` (manual marked future) | One of the two is stale; the template is the code-adjacent source, so the guide is the likelier stale one |
| 4 | The configuration guide marks auto-sync on task modification as a "(future feature)". Whether it is still future in the v0.2 code was not checked in this piece | Open — see §9 |
| 5 | The standard's §16 implies task annotations are accessible via task commands; the divergence log (`workwarrior/dev/docs/standard-divergences.md`) already records that `task <id> annotations` does not exist and the read path is `task <id> export` → JSON | Already logged as a doc fix; this overview does not re-litigate it |

## 9. Open questions

1. **The conflict window.** Is there a window, and if so where is it
   implemented — or is the docs page describing an earlier design?
   **Answered in thread C (2026-12-02):** no window logic exists in the
   implementation at master `25f67ed`. Revisit only when the Issues work
   is addressed (D-C7).
2. **Auto-sync.** Is sync-on-modification still a future feature, or did it
   land without the guide being updated?
3. **One task, multiple issues.** The guide's FAQ answers it; the overview
   deliberately does not restate FAQ answers without re-verifying them
   against the code. A verify pass over the FAQ is a small, well-bounded
   follow-up.
4. **Orphaned links.** If a linked issue is deleted on GitHub, sync logs a
   warning and skips; the operator cleans up with `ww issues disable
   <uuid>`. Should deletion of the task do something symmetric, or is the
   asymmetry intended? The guide's FAQ addresses task deletion; same
   verify-pass caveat as (3).

## 10. Commands (verified against `bin/ww` and `lib/shell-integration.sh`)

```bash
ww issues custom               # Configure Bugwarrior services (per-profile)
i pull / i status              # Bugwarrior pull; show what was pulled
ww issues enable-sync <task> <issue> <repo>   # Link (alias: enable)
ww issues disable <task>       # Unlink (alias: disable-sync)
ww issues sync [task]          # Two-way, all linked tasks if no id
ww issues push [task]          # TaskWarrior → GitHub only
ww issues pull [task]          # GitHub → TaskWarrior only
ww issues status               # Sync state for all linked tasks
ww profile uda perm <field> nosync|private|noai
```

---

*Sources: `babbworks/ww-standard` main `4298848` —
`guides/github/github-sync-guide.md` (601 lines),
`guides/github/github-sync-configuration.md` (385),
`guides/github/github-sync-troubleshooting.md` (567),
`docs/github-sync.md` (98); `babbworks/workwarrior` master `25f67ed` —
`services/custom/github-sync.sh`, `lib/{github-api,github-sync-state,sync-pull,sync-push,sync-bidirectional,sync-detector,field-mapper,conflict-resolver,annotation-sync,sync-permissions,config-loader,logging}.sh`,
`lib/shell-integration.sh` (the `i` router), `bin/ww` (the `issues`
dispatcher), `resources/config-files/github-sync-config.sh`,
`dev/docs/standard-divergences.md`. Verified by reading the code at
`25f67ed`, not by running a sync.*
