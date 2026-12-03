# weapons/gun — Gun (Bulk Task Series Generator)

**Type:** Extension weapon — thin wrapper around an external binary
**Source:** `weapons/gun/README.md`, `bin/ww` `cmd_gun()` (lines 5922–6004),
dispatch `bin/ww` line 7034
**Upstream:** [taskgun](https://github.com/hamzamohdzubair/taskgun) by
hamzamohdzubair · MIT License · Rust
**Dependencies:** The `taskgun` binary (installed separately), an active
profile (`TASKRC`/`TASKDATA`)
**Fragility:** MEDIUM — depends on an external binary the project does not
control; no `--dry-run` upstream
**Verified against:** workwarrior master `bef9068`

---

## Role

Generate deadline-spaced task series from a single command — book chapters,
lecture series, practice sets. Gun does no generation itself: it checks the
profile and the binary, then passes everything through to `taskgun create`
unchanged, with `TASKRC`/`TASKDATA` exported so the tasks land in the active
profile. It appears as `ww gun` so the user never needs taskgun's own
command syntax.

Registered in `weapons/README.md` as the one extension weapon (Gun) beside
the one native weapon (Sword). Bat, Fire, and Slingshot are listed there as
Planned with purposes TBD — they have no commands in `bin/ww`.

---

## Commands

### `ww gun install`

Installs `taskgun` if missing. Already installed → reports the version and
returns. Otherwise tries `cargo install taskgun`, then `brew install taskgun`
(if brew exists); with neither cargo nor brew it errors and points at
<https://rustup.rs/>.

### `ww gun create <project> -p <parts> -u <unit> [options]`

Requires an active profile (errors without one) and an installed `taskgun`
(errors with "run: ww gun install" without one). Then:

```
TASKRC="${TASKRC}" TASKDATA="${TASKDATA}" taskgun create "$@"
```

All flags pass through to taskgun unchanged. Run `taskgun create --help`
for the full flag reference.

| Flag | Meaning |
|------|---------|
| `-p <parts>` | Number of parts — or comma-separated per-chapter counts (`-p 3,4,2`) |
| `-u <unit>` | Unit name (Lecture, Chapter, Exercise, Section, …) |
| `--offset <dur>` | Start offset from now (`2d`, `1w`, `2h`, `30m`) |
| `--interval <dur>` | Interval between tasks (`1d`, `7d`, `1h`) |
| `--skip <preset>` | Skip rule: `weekend`, `bedtime`, or custom (`2200-0600`, `mon,wed`) |

Examples (from the help text in `cmd_gun`):

```
ww gun create ML_Course -p 10 -u Lecture --offset 2d --interval 1d
ww gun create CLRS -p 12 -u Chapter --offset 7d --interval 7d --skip weekend
ww gun create Exam_Prep -p 30 -u Lecture --offset 2h --interval 2h --skip bedtime
ww gun create Design_Patterns -p 3,4,2 -u Section --offset 3d --interval 3d
```

### `ww gun help`, bare `ww gun`

Prints the help text. A bare `ww gun` (no subcommand) shows help.

---

## Limitations

- **Project names with spaces are split by TaskWarrior — use underscores.**
  `Design_Patterns`, not `"Design Patterns"`. Stated in the README, the
  help text, and the code comment.
- **No `--dry-run`** (not implemented upstream). There is no way to preview
  a series before creating it.
- Full analysis: `dev/audits/gun-limitations.md` (exists in the checkout).

---

## Essay Cross-Check

The archived field note "Weapons: Gun, Sword, and the Philosophy of Task
Manipulation" (2026-04-23, `babb-home/workwarrior/field-notes/weapons.md`)
describes Gun accurately: a thin wrapper that respects the active profile,
passes arguments through, and appears as `ww gun`. One disagreement: the
essay names the current set as "Gun, Sword, Next, Schedule" and puts them
in "a weapons bar" in the browser sidebar. The registry
(`weapons/README.md`) lists only Gun and Sword as weapons; Next and
Schedule are ordinary commands (`cmd_next`, `cmd_schedule` in `bin/ww`),
not registry weapons, and the browser sidebar's Warlock section is served
by the separate Warlock service (`services/warlock/warlock.sh`).

---

## Task Card

TASK-EXT-GUN-001 (complete)
