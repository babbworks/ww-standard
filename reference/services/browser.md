# services/browser — Workwarrior Browser Service

**Type:** Service — Python 3 HTTP server plus a shell entry point
**Source:** `services/browser/server.py` (6,352 lines), `services/browser/browser.sh` (541 lines), `services/browser/static/app.js` (11,802 lines), `services/browser/static/index.html` (1,531 lines), `services/browser/static/style.css` (4,485 lines)
**Dependencies:** `python3` (stdlib only — see below), `curl` (health check, export), `lsof` (free-port scan)
**Fragility:** MEDIUM — user-facing entry point; binds localhost only
**Verified against:** workwarrior master `bef9068`

---

## Role

A local web UI over the active profile's data. The server reads the same
profile through the same environment variables as the CLI — it is a second
surface on the same data, not a second system. Design goal, from the service
README: a visual surface without a separate cloud account or a JavaScript
package install.

Python 3 **stdlib only**. `server.py` imports `argparse`, `http.server`,
`importlib.util`, `json`, `os`, `queue`, `re`, `signal`, `socket`,
`subprocess`, `sys`, `threading`, `time`, `typing`, `urllib.parse`, and
lazily imports two in-tree modules (`services/community/community_store.py`,
`lib/journal_scanner.py`). No third-party packages. `ThreadingHTTPServer`
is required so SSE connections (which hold the socket open) do not block
concurrent `POST /cmd` requests.

---

## Entry Point

`cmd_browser()` in `bin/ww` (line 6324) delegates to
`services/browser/browser.sh`. One interception first: `ww browser warlock`
is routed to `cmd_browser_warlock()` (`bin/ww` line 6312), which runs
`services/warlock/warlock.sh` — Warlock is a separate service, not a
browser panel.

### `ww browser [start] [--port N] [--no-open]`

```
ww browser                        Start on default port 7777, open a tab
ww browser --port 8080            Start on port 8080
ww browser --no-open              Start without opening a browser tab
ww browser stop                   Stop the running server
ww browser status                 Print running/not-running + port + PID
ww browser export [--path FILE]   Generate a self-contained offline HTML snapshot
```

Default port is 7777, overridable with `WW_BROWSER_PORT` or `--port`. When
no port is given explicitly, `browser.sh` scans upward from 7777 with `lsof`
until it finds a free one. State files in `$WW_BASE/.state/`: `browser.pid`,
`browser.port`. Start waits up to 10 seconds for `/health` to respond;
a stale PID file is cleaned up on the next status check.

---

## Endpoints

From `server.py` (`do_GET`/`do_POST`, line 1067 on) and the service README.
Version reported by `/health` is `1.0.0`.

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Liveness: `{"status":"ok","profile":"<active>","version":"1.0.0"}` |
| GET | `/events` | SSE stream: `connected`, ping every 15s, profile-change events |
| POST | `/cmd` | Run a `ww` subcommand; returns `{"ok","output","exit_code"}` |
| POST | `/cmd/ai` | Translate natural language to `ww` commands via the configured AI runtime |
| POST | `/profile` | Switch active profile |
| POST | `/resource` | Switch the active named resource (journal, ledger, tasklist, TimeWarrior instance) |
| GET | `/data/tasks` | Pending + active tasks for the active profile/tasklist |
| GET | `/data/time` | TimeWarrior intervals and totals |
| GET | `/data/journal` | Recent journal entries for the active journal |
| GET | `/data/lists` | Simple list items for the active named list |
| GET | `/data/ledger` | Account balances and recent transactions |
| GET | `/data/next` | Recommended next task (`task next export`) |
| GET | `/data/schedule` | Schedule service status |
| GET | `/data/ctrl` | Effective CTRL/AI settings + resolved active provider/model |
| GET | `/data/profile-resources` | All named resources + current selections |
| GET | `/data/all` | Aggregate snapshot, used by `export` |
| GET | `/data/community/list`, `/data/community/<name>` | Communities (global `.community` db); `?view=unified\|journal\|tasks\|comments` |
| GET | `/data/groups`, `/data/network`, `/data/models`, `/data/questions`, `/data/warrior`, `/data/stream`, `/data/sync`, `/data/servers`, `/data/projects`, `/data/tags`, `/data/udas`, `/data/accounts`, `/data/profiles`, `/data/cmd-log`, `/data/timew-tags`, `/data/nav-config`, `/data/task-meta` | Per-panel data feeds |
| POST | `/action` | Task/journal/ledger mutation; `community_add` snapshots a task or journal line into a global community |
| GET | `/export/snapshot` | Export endpoint (same data as `/data/all`) |
| GET | `/` | The web UI (`static/index.html`) |

---

## Panels

Counted from the nav in `static/index.html` (lines 39–65): 21 sections,
plus the CMD and CTRL buttons in the header.

Tasks, Times, Journals, Ledgers, Lists, Tags, Atts, Communities, Next,
Schedule, Sync, Servers, Groups, Models, Network, Export, Warlock,
Questions, Saves, Projects, Stream.

The service README's "15+ panels" is consistent with the counted 21. The
`fn-info-*` panels in the same file are per-section info popovers, not
navigation entries. The weapons bar the field notes describe is the
Warlock section, served by the separate Warlock service (see Entry Point).

---

## Heuristic Engine (lives here)

The natural-language rule engine is not a separate service: `HeuristicEngine`
in `server.py` (line 723) loads `$WW_BASE/config/cmd-heuristics.yaml` at
startup. Default threshold 0.8, overridable by a `threshold:` line in the
file. `match()` takes the highest-confidence rule at or above the threshold
and substitutes `$1`…`$n` capture groups into the action;
`match_compound()` splits input on `and|then|also|plus` and requires every
segment to match, otherwise the request falls through to the AI route
(`POST /cmd/ai`). If the yaml is missing, the rule list is empty and AI
handles everything — graceful degradation, no error.

The yaml itself is produced by `scripts/compile-heuristics.py`; see
`reference/scripts/compile-heuristics.md`.

---

## Export

`_browser_export()` in `browser.sh` fetches `/data/all` from the running
server with `curl`, inlines `static/app.js` and `static/style.css`, and
writes a single self-contained HTML file, default
`./ww-export-<profile>-<date>.html`. The server must be running; export
refuses otherwise.

---

## Design Principles

1. **Stdlib only.** No npm, no cloud account, no package install.
2. **Same data, same variables.** The browser reads the active profile
   through `TASKRC`/`TASKDATA`/etc., exactly as the CLI does.
3. **Localhost only.** The server binds a local port; nothing here is a
   hosted service.
4. **Heuristics before AI.** The compiled rules run first; the AI route
   is the fallback, gated by the CTRL settings (see
   `reference/services/ctrl.md`).
