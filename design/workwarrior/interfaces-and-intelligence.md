---
---
Besides the shell, there are three ways to talk to Workwarrior: a web interface served from your own machine, plain English matched against fixed rules before any AI is involved, and an optional AI that only runs when you enable it. This section is the three interfaces and the order they are tried in. It matters because each one has a different trust boundary: the browser can only run known commands, the rules never leave the machine, and the AI is off unless you turn it on.
{: .plain}

### The browser

`ww browser` starts a locally-served web interface on `http://localhost:7777`. No npm, no build step, no cloud, no accounts. Python 3 stdlib only.
{: #browser data-kind="definition" data-name="Browser UI"}

```bash
ww browser                     # Start on port 7777, open browser
ww browser --port 9090         # Custom port
ww browser --no-open           # Start without opening browser
ww browser stop                # Stop server
ww browser status              # Show running state
```

The server is a single Python file (`services/browser/server.py`) implementing `ThreadingHTTPServer`. Static files are served from `services/browser/static/` on each request, with no caching, so changes are visible on refresh. The threading server handles SSE connections, which hold sockets open, without blocking concurrent POST requests. The SSE endpoint is `GET /events`, streaming profile change events as `text/event-stream`.

The REST API covers liveness (`GET /health`, with profile name and version), data (`/data/tasks`, `/data/time`, `/data/journal`, `/data/ledger`, `/data/ctrl`, `/data/models`, `/data/profile`, `/data/groups`, `/data/sync`, `/data/questions`), execution (`POST /cmd`), profile switching (`POST /profile/switch`), and events (`GET /events`). The panels number fifteen or more and include Tasks, Time, Journals, Ledgers, CMD, CTRL, Models, Groups, Sync, Questions, Profile, and a weapons bar with Gun, Sword, Next, and Schedule. The CMD panel takes natural language and direct commands, with a route indicator showing whether the heuristic engine or the AI handled the input.

The security model is a frozenset. For the browser CMD endpoint, `ALLOWED_SUBCOMMANDS` is a frozenset of valid service names: every POST /cmd request is validated, and the first token must appear in the set. No `sh -c`, no eval. Unknown subcommands return HTTP 400. This bounds the attack surface: cross-site scripting in the UI can only invoke known `ww` subcommands, and known `ww` subcommands cannot exec arbitrary shell commands.

CMD input is routed in order. First a compound check: input containing "and", "then", "also", or "plus" is split into segments. Each segment is matched by the heuristic engine with a threshold of 0.8; if it matches, it executes. If no rule matches, the AI fallback runs if configured. If there is no AI, the input returns an error with a suggestion.

### The heuristic engine

A heuristic rule is a compiled regular expression that translates plain English into a tool command, with a confidence score and a command domain.
{: #heuristic-rule data-kind="definition" data-name="Heuristic rule"}

627 compiled regex rules across 19 command domains. No network. No latency. Loaded at server startup from `config/cmd-heuristics.yaml`. The pipeline is: compound split, rule evaluation (each segment tested against all 627 rules, highest confidence wins), threshold check (the match must exceed 0.8 confidence to accept), AI fallback if no rule matches, then execution against the active profile.

Confidence follows phrasing variation: passthrough at 1.0 (`task add review budget`), imperative at 0.95, declarative and interrogative and shorthand at 0.90, verbose at 0.85. The 19 domains are task, time, journal, ledger, profile, group, model, ctrl, service, issues, find, schedule, gun, next, mcp, browser, extensions, custom, and shortcut. Date expressions are normalised before matching: "tomorrow" becomes `due:tomorrow`, "next week" becomes `due:1w`, "friday" becomes `due:friday`, "end of month" becomes `due:eom`, "in 3 days" becomes `due:3d`.

The compiler (`scripts/compile-heuristics.py`) generates `config/cmd-heuristics.yaml`: `ww compile-heuristics` for the standard run, `--verbose` for every rule with test results, `--digest` to add CMD log analysis. It scans command sources for command definitions, generates regex patterns for each phrasing variation, validates against the synthetic corpus (`config/cmd-heuristics-corpus.yaml`), resolves conflicts with higher confidence winning, fills coverage gaps, and writes the output. Every CMD submission is logged to `services/cmd/cmd.log` as JSONL — `{input, route, output, success, timestamp}` — and the `--digest` flag reads this log, finds successful AI translations that had no heuristic match, and generates new rules from those translations. Run `ww compile-heuristics --digest` regularly to expand heuristic coverage from real usage.

### AI, off unless you turn it on

The AI fallback is a chain, and it is off by default.
{: #ai-fallback data-kind="logic" data-name="AI fallback" data-from="heuristic-rule"}

```yaml
# config/ai.yaml
mode: off                    # off | local-only | local+remote
preferred_provider: ollama
access_points:
  cmd_ai: true               # Enable AI in CMD service
```

| Mode | Behaviour |
|------|---------|
| `off` | Heuristics only. No AI calls. Unmatched inputs return error. |
| `local-only` | Heuristics first, then ollama if no match. No data leaves machine. |
| `local+remote` | Heuristics → local LLM → remote provider fallback chain. |

A mode is one of the three AI settings: off, local-only, or local+remote.
{: #mode data-kind="definition" data-name="AI mode" data-from="ai-fallback"}

The provider registry (`config/models.yaml`) names providers and models, with a default model and a fallback chain. The CLI manages it: `ww model add-provider ollama ollama http://localhost:11434`, `ww model set-default llama3.2`, `ww model list`, `ww model check` to test connectivity to all configured providers. Runtime control is `ww ctrl ai-on`, `ww ctrl ai-off`, `ww ctrl ai-status` (showing the resolved state: global, profile, and effective), and `ww ctrl ai-mode local-only`. The browser CTRL panel mirrors all CLI controls, and changes take effect immediately — no restart required. A per-profile override (`profiles/<name>/ai.yaml`, same structure) takes precedence over the global config.

### The index is older than the stream

The technical overview is the system's own map of itself, written 2026-04-12, and it predates the stream service — its header says so. Its command surface table omits `ww stream`, and its `bin/ww` count (2,686 lines) is stale: the v0.2 synthesis measured 7,236 lines at workwarrior master `25f67ed`. The overview is still useful as a map of the browser, the heuristic engine, and the shell functions, but it is a map with a known date on it.

### Open questions

#### Why 0.8, and is the threshold tunable?
{: #why-08-and-is-the-threshold-tunable data-state="open" data-from="heuristic-rule"}

A match must exceed 0.8 confidence to be accepted. The standard states the value and the consequence — below it, the input falls to AI or to an error — but not why 0.8, and not whether the threshold is a constant, a configuration value, or per-domain. If it is tunable, the tuning surface should be named; if it is a constant, the constant should be justified by the corpus results.

#### What validates a rule learned by --digest?
{: #what-validates-a-rule-learned-by-digest data-state="open" data-from="heuristic-rule"}

The compiler validates generated rules against the synthetic corpus and resolves conflicts by confidence. The `--digest` path generates new rules from successful AI translations in the CMD log — real usage, not the corpus. What validates a learned rule before it ships? A rule learned from a mistaken AI translation would be compiled into the same file as a rule written from the command sources, with no stated distinction between the two provenances.

#### Is the browser's authority the same as the shell's?
{: #is-the-browsers-authority-the-same-as-the-shells data-state="open" data-from="browser"}

The frozenset bounds cross-site scripting to known `ww` subcommands, and known subcommands cannot exec arbitrary shell commands. But known subcommands include destructive ones — `ww remove`, `profile delete` — which the shell runs with the user's full authority. Nothing in the browser section says whether POST /cmd carries the same authority as the shell, or whether any command is excluded from the browser even though it is in the frozenset.
