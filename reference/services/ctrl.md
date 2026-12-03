# services/ctrl — CTRL Control Plane

**Type:** Executed service script (bash)
**Source:** `services/ctrl/ctrl.sh` (361 lines), `config/ctrl.yaml`
**Dependencies:** `lib/core-utils.sh` (the `log_*` functions — they live in
`core-utils.sh`, not `lib/logging.sh`), `config/ai.yaml`,
`config/models.yaml` (read-only)
**Fragility:** MEDIUM — writes user configuration with `sed`/`awk` in place
**Verified against:** workwarrior master `bef9068`

---

## Role

The control plane for AI mode and for the command-line and browser-UI
indicators. It owns three files under `$WW_BASE/config/` and nothing else:
it reads and writes `ai.yaml` and `ctrl.yaml`, and reads `models.yaml` to
resolve the default model's provider. It never touches profile data.

`ww ctrl` dispatches through `cmd_ctrl()` (`bin/ww` line 2720) to
`services/ctrl/ctrl.sh`. The default action is `status` (no argument
needed). The browser reads the effective settings through
`GET /data/ctrl` (see `reference/services/browser.md`).

---

## Configuration Files

| File | Owned by | Contents |
|------|----------|----------|
| `config/ai.yaml` | ctrl (writes) | `mode`, `access_points`, `preferred_provider` |
| `config/ctrl.yaml` | ctrl (writes) | `command_line` (show_ww, show_ai), `ui` (show_active_model) |
| `config/models.yaml` | models service (read-only here) | `models:` with `default:` and per-model `provider:` |

`config/ai.yaml` in the repository ships as:

```yaml
mode: off
access_points:
  cmd_ai: true
  sword_ai: false    # Sword --ai flag for semantic task splitting
  questions_ai: false
  saves_ai: true
preferred_provider: ollama
```

**Divergence, named not smoothed over:** if `ai.yaml` is missing,
`ensure_ai_config()` in `ctrl.sh` creates it with different defaults —
`mode: local-only` and `saves_ai: false`. So a fresh install ships with AI
off (the repo file), but a deleted-and-recreated `ai.yaml` comes back
local-only. The `sword_ai` access point is also carried here and read by
`_read_ai_config()` in `services/browser/server.py`, but no code path acts
on it — see `reference/weapons/sword.md`.

`config/ctrl.yaml` ships as:

```yaml
command_line:
  show_ww: true
  show_ai: true
ui:
  show_active_model: true
```

---

## Subcommands

The technical overview's map lists five (`status`, `ai-mode`, `ai-cmd`,
`prompt-ww`, `prompt-ai`); the script implements ten, including `help`.

| Subcommand | Effect |
|------------|--------|
| `status` (default), `list` | Print current settings (human text, or JSON when `WW_OUTPUT_MODE=json`) |
| `ai-mode <off\|local-only\|local+remote>` | Set `mode:` in `ai.yaml` (`sed` replace; invalid value is an error) |
| `ai-cmd <on\|off>` | Set `access_points.cmd_ai` in `ai.yaml` |
| `ai-on` | Convenience: mode `local-only` + `cmd_ai` on, then probe ollama |
| `ai-off` | Convenience: mode `off` + `cmd_ai` off |
| `ai-status` | AI status + ollama probe + per-profile override (see below) |
| `prompt-ww <on\|off>` | Set `command_line.show_ww` in `ctrl.yaml` |
| `prompt-ai <on\|off>` | Set `command_line.show_ai` in `ctrl.yaml` |
| `ui-model-indicator <on\|off>` | Set `ui.show_active_model` in `ctrl.yaml` |
| `help` | Print usage |

Values are accepted as `on|off` (also `true|false|1|0`); anything else is
an error. Writes go through a `.tmp` file and `mv`, never an in-place edit
that can leave a half-written file — except `set_ai_mode`, which uses
`sed -i.bak` and removes the backup.

---

## Functions

| Function | Purpose |
|----------|---------|
| `ensure_ai_config` | Create `ai.yaml` with defaults if missing |
| `ensure_ctrl_config` | Create `ctrl.yaml` with defaults if missing |
| `read_ai_mode` | `awk` the `mode:` line from `ai.yaml` |
| `read_ai_cmd_enabled` | `awk` `access_points.cmd_ai` from `ai.yaml` |
| `read_preferred_provider` | `awk` `preferred_provider:` from `ai.yaml` |
| `read_default_model`, `read_default_model_provider` | `awk` the default model and its provider from `models.yaml` |
| `read_ctrl_bool` | `awk` one boolean from a section of `ctrl.yaml` |
| `set_ai_mode`, `set_ai_cmd`, `set_ctrl_bool` | Validated writers for the three files |
| `_probe_ollama` | `curl` `http://localhost:11434/api/tags` (1s timeout); counts models with `python3`; sets `WW_OLLAMA_AVAILABLE=1` on success |
| `_show_ai_status` | Mode, `cmd_ai`, preferred provider, profile override, ollama probe |
| `show_status` | Full settings report (text or JSON) |
| `show_help`, `main` | Usage text; action dispatch |

`ai-status` also reports a per-profile override: if
`$WORKWARRIOR_BASE/ai.yaml` exists, its `mode:` is shown as the profile
override; otherwise the report says "none (using global)".

---

## Design Principles

1. **Three files, nothing else.** CTRL is a settings writer, not a service
   with state of its own.
2. **Defaults are data.** Every default lives in the YAML files (or in the
   `ensure_*` templates that create them), never hard-coded at the call site.
3. **Fail loud on bad values.** An invalid mode or a non-boolean is an
   error, not a silent default.
