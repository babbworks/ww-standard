---
---
Workwarrior syncs tasks with GitHub through two engines that do different jobs: one pulls issues in from many services, the other keeps individual tasks and issues in step both ways. Nothing syncs until you link a task to an issue. This section is the two engines, what moves between them, and how conflicts are settled. It matters because sync is the one place where local data meets someone else's server, and the failure modes are silent overwrites.
{: .plain}

### Two engines, not one

Workwarrior ships two GitHub sync engines. They are complementary and run simultaneously; confusing them is the most common misunderstanding in the guides.
{: #engine data-kind="definition" data-name="Sync engine"}

| Engine | Direction | Scope | Entry point |
|---|---|---|---|
| **Bugwarrior** | One-way pull | Issues from 20+ services (GitHub, GitLab, Jira, Trello, …) into TaskWarrior | `ww issues custom` to configure, `i pull` to pull |
| **ww github-sync** | Two-way | Individual linked tasks ↔ GitHub issues | `ww issues enable-sync` to link, `i sync` to sync |

Bugwarrior stamps the tasks it creates with `[github]` UDAs (`githubissue`, `githuburl`, `githubrepo`, `githubauthor`). Github-sync manages its own state file separately, per profile. The two engines do not interfere. The usual combined workflow is: configure Bugwarrior, pull all open issues as tasks, then link the tasks you are actively working with `enable-sync`, and keep them current with `i sync` while `i pull` refreshes the rest.

### Linking

Sync is opt-in per task. Nothing syncs until it is linked.
{: #link data-kind="definition" data-name="Link" data-from="engine"}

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

With no task id, push, pull, and sync act on all linked tasks. `enable` is the alias of `enable-sync`; `disable` is the alias of `disable-sync`. The sync guide's quick start uses a bare `github-sync enable` command; no such command exists — the real forms are `ww issues enable-sync` and `i enable-sync`, verified in `bin/ww` and `lib/shell-integration.sh`.

### What syncs

**Bidirectional** — five fields, both directions:

| TaskWarrior | GitHub issue |
|---|---|
| `description` | title (truncated to 256 characters on push) |
| `status` | state (pending/started → OPEN, completed/deleted → CLOSED) |
| `priority` | labels (H → `priority:high`, M → `priority:medium`, L → `priority:low`) |
| `tags` | labels (system tags excluded) |
| `annotations` | comments (with the prefixes in the annotation paragraph below) |

**Pull-only** — GitHub → TaskWarrior, seven fields: issue number, URL, repository, and author become the UDAs `githubissue`, `githuburl`, `githubrepo`, `githubauthor`; `createdAt`, `closedAt`, and `updatedAt` become `entry`, `end`, and `modified` (with `entry` set on first sync only, and `end` set if the status becomes completed). Titles truncate: the default is 256 characters with `...` appended and a warning. That is expected behaviour, not an error — shorten the description if the truncation matters.

### Conflict resolution

Last-write-wins, by timestamp comparison (`lib/conflict-resolver.sh`): the more recently modified side wins; on exactly equal timestamps GitHub wins the tiebreak. The losing side is overwritten — there is no merge of field-level changes. Resolutions are logged to the error log.
{: #conflict-resolution data-kind="logic" data-name="Conflict resolution" data-from="link"}

The docs page states there is a configurable 60-second conflict window inside which a conflict is reported rather than overwritten. That window does not exist in the implementation: a repo-wide search found no window constant, no window comparison, and no reporting of in-window conflicts anywhere in the sync code. If a window is wanted, it is a code change, not a documentation change. The decision (D-C7) is a doc fix, marked for revisit when the Issues work is addressed: if that work adds a window, the standard and the overview change with it.

A second disagreement in the same area: the configuration guide says the conflict strategy options are "last_write_wins (only option currently)", while the config template lists `last_write_wins`, `github_wins`, `task_wins`, and `manual` (manual marked future). One of the two is stale; the template is the code-adjacent source, so the guide is the likelier stale one.

### Annotations and comments

TaskWarrior annotations are pushed as GitHub comments prefixed `[TaskWarrior] ` (the default `GITHUB_ANNOTATION_PREFIX`, set in the sync config; `lib/field-mapper.sh: add_taskwarrior_prefix`). GitHub comments carrying that prefix are skipped on pull, preventing sync loops. Other GitHub comments are pulled as TaskWarrior annotations prefixed `[GitHub @username] ` (`add_github_prefix`). There is no `[tw]` prefix anywhere in the sync code — the overview's field-mapping table still shows `[tw]`, which is the stale form and should not be quoted.

If a linked GitHub issue is deleted, `sync_pull_issue()` receives `[not-found]` from the API. Rather than hard-erroring, it logs a warning and skips the task. The user is prompted to run `ww issues disable <uuid>` to clean up the link.

### Config, state, logs — all per-profile

| What | Where |
|---|---|
| Config | `$WORKWARRIOR_BASE/.config/github-sync/config.sh` (template: `$WW_BASE/resources/config-files/github-sync-config.sh`) |
| Sync state | `$WORKWARRIOR_BASE/.task/github-sync/state.json` (one file, not per-task, not in `.config/ww-sync/`) |
| Logs | `$WORKWARRIOR_BASE/.task/github-sync/sync.log` and `errors.log` (rotate at 10 MB by default) |

Each profile has independent sync state: the same task id in two profiles is two different sync relationships. The config controls the default repository, the fields to sync, excluded tags and labels, the annotation prefixes, log level and rotation, rate-limit delay, retry counts, and debug mode. Environment variables override the file for a single command (`GITHUB_SYNC_DEFAULT_REPO`, and others). Configuration is reloaded on every sync command, so editing the file and running a sync is enough; deleting the file recreates it from the template on the next sync.

Per-UDA permissions let individual fields stay out of sync: `ww profile uda perm <field> nosync` excludes a field from GitHub sync, and the tokens include `nosync`, `private`, and `noai`, enforced by `lib/sync-permissions.sh`. They are the answer to "this field must never leave TaskWarrior."

### Authentication

Sync uses the GitHub CLI (`gh`) for authentication — no token is stored by Workwarrior itself. The bugwarrior config references the token through the oracle pattern, never written to disk.
{: #oracle-token data-kind="definition" data-name="Oracle token" data-from="link"}

```
github.token = @oracle:eval:gh auth token
```

The oracle directive is evaluated at load time via `gh auth token`. Prerequisites: `gh` installed and authenticated (`gh auth login`, `gh auth status`), with the `repo` scope and write access to the repository. Repositories may be public or private.

### Open questions

#### One task, multiple issues — and is task deletion symmetric with issue deletion?
{: #one-task-multiple-issues-and-is-task-deletion-symmetric-with-issue-deletion data-state="open" data-from="link"}

The guide's FAQ answers both: whether one task can link to several issues, and what happens when a task (rather than an issue) is deleted. The overview deliberately did not restate those answers without re-verifying them against the code, and the verify pass has not happened. Until it does, the FAQ is a claim about the guide, not about the code.

#### Is the orphan asymmetry intended?
{: #is-the-orphan-asymmetry-intended data-state="open" data-from="conflict-resolution"}

Deletion of a linked issue logs a warning and skips; the operator cleans up with `ww issues disable <uuid>`. Deletion of the task is the mirror case, and the guide's FAQ addresses it — with the same verify-pass caveat as above. If the two directions genuinely behave differently, that asymmetry should be stated as a design choice, not left as an accident of two code paths.

#### Is sync-on-modification still a future feature?
{: #is-sync-on-modification-still-a-future-feature data-state="open" data-from="engine"}

The configuration guide marks auto-sync on task modification as a "(future feature)". Whether it is still future in the v0.2 code was not checked in this work. Either the guide is stale and sync-on-modification exists, or the feature is still missing and the guide is the only record of the intent.

#### Which source is right about conflict strategy options?
{: #which-source-is-right-about-conflict-strategy-options data-state="open" data-from="conflict-resolution"}

The configuration guide says `last_write_wins` is the only option; the config template lists four. The overview leans toward the guide being stale, because the template sits next to the code. A lean is not a verification: the resolver itself should be read to settle which strategies it implements.
