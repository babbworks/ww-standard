---
---
Workwarrior connects external issues to tasks in two ways: Bugwarrior imports issues into the active profile, and a separate GitHub sync links individual tasks and issues in both directions. Import does not create a two-way link. This section explains what moves, how conflicts are settled, and what happens when a sync fails.
{: .plain}

### Two engines, not one

Workwarrior ships two GitHub sync engines. They are complementary and run simultaneously; confusing them is the most common misunderstanding in the guides.
{: #engine data-kind="definition" data-name="Sync engine"}

| Engine | Direction | Scope | Entry point |
|---|---|---|---|
| **Bugwarrior** | One-way pull | Issues from 20+ services (GitHub, GitLab, Jira, Trello, …) into TaskWarrior | `ww issues custom` to configure, `i pull` to pull |
| **ww github-sync** | Two-way | Individual linked tasks ↔ GitHub issues | `ww issues enable-sync` to link, `i sync` to sync |

Bugwarrior and GitHub sync use profile-scoped configuration and data. An import is one-way; a two-way relationship is a separate, explicit choice. Overlapping mappings require care: shared fields do not by themselves establish ownership or make the two operations transactional.

### Linking

Two-way GitHub sync is opt-in per task. Bugwarrior import is configured and run separately.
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
ww issues pull                   # Bugwarrior import into the active profile
ww issues status                 # Sync state for all linked tasks
```

With no task id, push and sync act on linked tasks; `ww issues pull` invokes Bugwarrior. `enable` is the alias of `enable-sync`; `disable` is the alias of `disable-sync`.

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

The sync engine supports last-write-wins. Unsupported strategies are rejected rather than silently treated as last-write-wins. This resolves the earlier disagreement between the guide and configuration template. There is no field-by-field merge: independent edits can be lost when one whole direction wins.

### Partial failures and state

Sync reports failed required writes and keeps the last successful comparison baseline when an operation fails. It uses stable comment identities to reduce duplicate effects on retry, and serializes changes to the shared profile state file. A remote write can still succeed before a later step fails: the baseline is not a transaction or a durable per-effect review queue. Changing the configured body or label mappings requires an explicit rebaseline before sync continues.

The updated paths have focused automated coverage. A prior disposable-repository live run passed, but the later hardening and a configured Bugwarrior provider import still need live verification.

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

GitHub sync uses the GitHub CLI (`gh`) for authentication. Bugwarrior can reference its token through the oracle pattern; a token entered directly is stored in the private profile configuration instead.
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
