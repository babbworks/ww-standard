# weapons/sword — Sword (Task Splitting)

**Type:** Native weapon — ww-native, no external binary
**Source:** `weapons/sword/README.md`, `bin/ww` `cmd_sword()` (lines
5791–5921), dispatch `bin/ww` line 7037
**Dependencies:** An active profile (`TASKRC`/`TASKDATA`), the `task` CLI,
`python3` (JSON parsing of `task export` output)
**Fragility:** LOW — pure TaskWarrior operations; each subtask is an ordinary
`task add`
**Verified against:** workwarrior master `bef9068`

---

## Role

Split a single task into N sequential subtasks with a dependency chain.
Sword is the native counterpart to Gun: where Gun generates a series from
nothing, Sword takes one existing task and slices it. The user then edits
each subtask's description to be specific — Sword creates the structure,
not the content.

Registered in `weapons/README.md` as the one native weapon (Sword) beside
the one extension weapon (Gun). Bat, Fire, and Slingshot are listed there
as Planned with purposes TBD — they have no commands in `bin/ww`.

---

## Commands

### `ww sword <task-id> -p <parts> [--interval <dur>] [--prefix <text>]`

```
ww sword 5 -p 3                    # Split task 5 into 3 parts
ww sword 5 -p 4 --interval 2d      # 2-day intervals between parts
ww sword 12 -p 2 --prefix "Phase"  # Custom prefix
```

| Flag | Meaning | Default |
|------|---------|---------|
| `-p <parts>` | Number of subtasks to create | required |
| `--interval <dur>` | Due-date offset between parts | `1d` |
| `--prefix <text>` | Prefix for subtask descriptions | `Part` |

### `ww sword install`

No-op: "Sword is ww-native — no installation needed."

### `ww sword help`, bare `ww sword`

Prints the help text. A bare `ww sword` (no subcommand) shows help.

---

## How Splitting Works

Verified from `cmd_sword()`:

1. **Preconditions.** No task-id or no `-p` → usage error. No
   `TASKRC`/`TASKDATA` (no active profile) → "activate one first".
2. **Read the original.** `task rc.confirmation=no <id> export`, parsed
   with `python3` for `description`, `project`, and `tags`. Empty result
   → "Task $task_id not found".
3. **Create N subtasks.** Subtask *i* gets the description
   `"<prefix> <i> of: <original description>"`, inherits the parent's
   project and tags, gets due date `due:<i><interval>` (i.e. N × interval
   from now), and — for *i* > 1 — `depends:<previous subtask id>`.
   Each is an ordinary `task add` with `rc.confirmation=no`.
4. **Report.** New IDs are extracted from TaskWarrior's `Created task N`
   output, falling back to `task +LATEST ids`. The command prints each
   created subtask and ends with `Created N subtasks: <ids>`.

The dependency chain is the key: TaskWarrior's dependency model prevents a
task from being completed while its dependencies are uncompleted, so "Part
3 of: Ship API" cannot be marked done until "Part 2 of: Ship API" is done.
That is the intended behaviour for a task with genuinely ordered phases.

**Argument parsing is permissive.** The flag loop shifts past anything it
does not recognise, so unknown flags are silently dropped rather than
erroring. Keep this in mind when reading the next section.

---

## AI Mode — Not Built

The README describes an **AI mode (future, `--ai` flag)**: Sword would send
the task description to the configured LLM and ask it to suggest N logical
subtask descriptions, using the same provider resolution as CMD AI
(`config/models.yaml`). The access point exists in configuration:
`config/ai.yaml` carries `sword_ai: false`, and
`_read_ai_config()` in `services/browser/server.py` reads it into a defaults
dict.

**It is not implemented.** `cmd_sword()` parses only `-p`, `--interval`,
and `--prefix`; `--ai` is not among them, so it would be silently dropped
by the argument loop. No code path in `bin/ww` or `server.py` acts on the
`sword_ai` value. The README labels the mode "future" and the label is
correct — do not present it as available.

---

## Essay Cross-Check

The archived field note "Weapons: Gun, Sword, and the Philosophy of Task
Manipulation" (2026-04-23, `babb-home/workwarrior/field-notes/weapons.md`)
describes Sword accurately: native, one task into N sequential subtasks,
dependency chains, the user editing each part's description afterwards.
One disagreement, shared with Gun: the essay names the current set as
"Gun, Sword, Next, Schedule" in "a weapons bar". The registry
(`weapons/README.md`) lists only Gun and Sword as weapons; Next and
Schedule are ordinary commands (`cmd_next`, `cmd_schedule` in `bin/ww`),
not registry weapons.

---

## Task Card

TASK-EXT-SWORD-002 (complete)
