# Stream pipeline: capture → record → interpret

**Kind:** overview. **Describes:** the implementation — `babbworks/workwarrior`
(master `25f67ed`, 2026-11-24) and its normative event contract
(`dev/schemas/stream-event-v1.md`). **Home:** `ww-standard`
`overviews/stream-pipeline.md`.

Where the standard (`WORKWARRIOR-STANDARD.md` v0.1.0, Draft) disagrees with the
implementation, the disagreement is named in §8, not smoothed over. The
standard is the older document here; the code and the schema doc have moved
past it.

## 1. The claim

Workwarrior is a profile-based productivity system, but its clock is not
TaskWarrior or TimeWarrior. Stream is the system's clock: one append-only log
per installation, shared by every profile. Actors punch in and out; the log
records who did what, when, on which object. Everything else — the board, the
ledgers, the attention queue — is a projection of that log.

The pipeline has one direction and it is the whole design:

```
capture → record → interpret
```

Raw events are immutable once written. Interpretation happens downstream, in
lenses and derived journals that can be regenerated at any time from the log.
Nothing flows backwards: interpretation never mutates the record. The
implementation names its substrate "Pacioli (append-only) + Hollerith
(positional encoding)" — the ledger and the punched card.

## 2. The three stages

| Stage | What happens | Where |
|---|---|---|
| Capture | An event is produced: a punch, a hook firing, an ingest adapter reading another tool's data | `ww stream` commands, `services/stream/hooks/`, `services/stream/lib/adapters.sh`, task hooks |
| Record | The event is appended to `stream.log`, in timestamp order, exactly once | `$WW_BASE/stream/stream.log` |
| Interpret | Lenses project the log into views; the journal and the attention queue are derived from it | `services/stream/lenses/`, `services/stream/sync-to-journal.py`, `services/stream/attention.py` |

Capture and record are the only write paths. There are two: `ww stream emit`
(and the punch/reconcile commands built on it) and `ww stream ingest`. Both
stamp the log's schema marker before writing anything new.

## 3. The log

The log is `$WW_BASE/stream/stream.log` — one log per installation, shared by
every profile. Each event carries the profile it was recorded under in its
context (`ctx.prof`), but the file itself is not per-profile.

One event is one line, five fields, frozen:

```
<unix_ts> <OP> <action> <object> <ctx_json>
```

```
1752300142 B start lathe-01 {"actor":"human:op-03","proj":"line-a"}
```

| Field | Notes |
|---|---|
| `unix_ts` | Integer seconds. The log is sorted by this field, appended in order. |
| `OP` | One character — see §4. |
| `action` | Verb, no spaces: `start`, `stop`, `add`, `done`, `delete`, `modify`, `write`, `post`, `track`, `fail`, `reset`, `schema`. |
| `object` | What was acted upon. Task UUID, ledger account, machine ID, file. |
| `ctx_json` | JSON object, the remainder of the line. The only extension point. |

The five-field shape is frozen for arithmetic reasons, not preference: every
consumer parses with `split(None, 4)`, so a sixth positional field would be
swallowed into `ctx_json` and corrupt the JSON parse, and inserting a field
before `ctx` would shift every historical line's indices. New dimensions go
in `ctx`. Readers must tolerate unknown `ctx` keys.

The log has no header line — a comment would be garbage to the positional
parser. The schema version is itself an event:

```
1752300000 S schema v1 {"schema":"v1","prev":"v0"}
```

A log with no `S schema` event is v0. v1 is a strict superset of v0: every v0
event is a valid v1 event, and no migration of existing logs is required or
permitted. v1 adds two `ctx` keys: `actor` (who performed the action — see
below) and `reconciled` (on correcting events — see §6).

### Actor and object — a pair, not one slot

v0 had no actor: the `object` field recorded what was acted upon and nothing
recorded who acted, so identity was smuggled into object names by convention.
v1 adds `ctx.actor`, and identity and object become a pair: operator 3 *on*
lathe-01; agent claude-07 *on* the ledger refactor.

Actor IDs are `<kind>:<local-id>`, kind one of `human`, `agent`, `machine`,
resolved against the actor registry (`config/actors.yaml` at the instance
level, with a per-profile overlay — see §7). The rule the schema doc states:

> **Actors punch. Objects get punched onto.**

A machine an operator is working is an object (`actor: human:op-03`,
`object: lathe-01`). A machine running unattended is an actor
(`actor: machine:lathe-01`, `object: workorder-8891`). The same machine may
appear in either slot in different events. This is intentional and correct.

## 4. Op codes

Named for the lineage the service is built on — Bundy's 1888 time recorder,
the Dey Time Register, Hollerith's punched cards. Lenses are named the same
way and project the log through the corresponding view.

| OP | Domain | Meaning |
|---|---|---|
| `T` | Task | TaskWarrior lifecycle |
| `B` | Bundy | Punch — interval start/stop. The clock. |
| `F` | Frick | State transition |
| `D` | Dey | Behavioural signal |
| `H` | Hollerith | Positional/encoded record (legacy header; excluded from lenses) |
| `S` | System | Stream's own lifecycle (`reset`, `schema`; excluded from lenses) |
| `A` | Annotation | Free-text attachment |

Unknown op codes must be skipped, not rejected. A lens filtering for `B`
ignores the rest; that is what makes new op codes additive.

## 5. Capture

**Punch.** The current command is:

```bash
ww stream punch in  --actor human:op-03 --object lathe-01 [--proj line-a] [--tags t1 t2] [--at <time>]
ww stream punch out --actor human:op-03 --object lathe-01 [--reason "shift boundary"] [--by human:morgen]
```

Actor is required and must exist in the registry; `--reason` is only valid on
punch out; `--at` sets the asserted timestamp (field 1). Each punch is a
single append to `stream.log`.

**TimeWarrior, live.** The hook at `services/stream/hooks/timew-stream-hook.sh`
is a sourced helper, called from the `timew()` shell wrapper in
`lib/shell-integration.sh` — not a TimeWarrior on-modify hook file. Every
`timew start` and `timew stop` in the active profile emits a corresponding `B`
event in real time, and it fails soft: it never breaks `timew`. TimeWarrior
becomes a card reader, not a store — the intervals it records also exist in
`stream.log`.

**Task hooks.** `ww stream hooks install` installs task hook scripts into a
profile; task lifecycle events (add, done, modify, delete) then flow into the
log the same way.

**Ingest.** Backfill from the tools' own data:

```bash
ww stream ingest --source timew     # TimeWarrior intervals as B events
ww stream ingest --source tasks|jrnl|ledger|all   # default: all
ww stream ingest --from <date>
```

Each source has an adapter in `services/stream/lib/adapters.sh`. Ingest
deduplicates on `ts + op + action + object` — `ctx` is *not* in the dedup key,
so two events differing only in context count as the same event — and appends
in timestamp order. It is idempotent: safe to run repeatedly.

## 6. Record — append-only, and what that actually permits

The log is never edited in place. Corrections are entries, never erasures. A
punch-out that never happened (an operator who forgot, an agent that died
mid-loop) is closed by appending a correcting event, marked in `ctx`:

```json
{"actor":"human:op-03","proj":"line-a",
 "reconciled":{"by":"human:morgen","at":1752349000,"reason":"shift boundary"}}
```

The rules, from the schema doc: a reconciled `B stop` must carry
`reconciled`; an unmarked stop asserts the actor really did punch out, a
marked one asserts a human decided they should have; nothing may auto-close a
punch silently — closure is an act, attributable to an actor. Bulk
reconciliation emits one event per closure, each individually auditable.

`ww stream reconcile` is the tool for this. It takes `--stale <seconds>` and
a required `--reason`, and without `--confirm` it is a dry run: it prints what
it would close and appends nothing. With `--confirm` it appends the closing
events, each attributed to the reconciler (`profile:<name>` by default, or
`--by`).

One exception exists, and it is the only destructive operation in the
service: `ww stream reset --confirm` truncates `stream.log`. It records an `S
reset` event first, then clears the log — the record of the reset is itself
cleared with it.

## 7. Interpret

**Lenses** are read-only interpreters in `services/stream/lenses/`. They read
`stream.log`; they never write to it. `S` and `H` events are excluded from
lens input at a single point (`lib/replay.sh`).

| Lens | Purpose |
|---|---|
| `board.sh` | Current state — who is IN, on what (open `B start` without a matching `B stop`) |
| `bundy.sh` | Interval accumulation — duration totals with ASCII timeline |
| `burroughs.sh` | Raw chronological event log |
| `frick.sh` | State transitions — `F` op timeline per object |
| `felt.sh` | Activity density — event-count heat map across time buckets |
| `dey.sh` | Behavioural signal — intensity / stability / fragmentation time-series |
| `hollerith.sh` | Matrix grid — time-bucket rows × object columns |
| `pacioli.sh` | Running event balance per object (ledger view) |
| `cooper.sh` | Geometric polar projection of the Dey signal |

`ww stream view [--lens NAME] [--format text|json]` projects the log through
a lens; `ww stream replay` is the same with `--from` / `--to` time filtering;
`ww stream sessions [--gap SECS]` (default 300) detects session boundaries.

**The board** (`ww stream board [--actor …] [--proj …] [--stale …] [--format
text|json]`) is the board lens with filters: actor, project, duration so far.
It answers "who is currently IN" from the log alone.

**The derived journal.** `services/stream/sync-to-journal.py` regenerates the
hledger journal from `stream.log` on every run. It never appends
incrementally; the output is a pure function of the log. If the journal is
corrupted or out of sync, delete it and regenerate. Each punch interval
becomes a double-entry posting — the actor's account debited (they spent
time), the project's account credited (it received time), so total hours in
the system sum to zero. This is the standard's §26 thesis in running code:
double-entry bookkeeping as a conservation law for any measurable quantity.

**The attention queue.** `ww ledger attention` (via `services/stream/attention.py`)
answers "which 3 machines need attention now?" and "which task should I do
next?" as the same query: a valuation report over a synthetic commodity. It
reads actor weights from the profile's `actors.yaml` overlay, falling back to
the instance `config/actors.yaml` (weight 1.0 for all active actors), generates
`P` price directives into a temporary weights journal, and runs `hledger
balance -X att -S` against the combined data. The coefficients are data, not
code — dated, diffable, inspectable. A mode *is* a price table: the same
records under different coefficients produce different priority orders, which
is why `--profile safety` ranks differently from the default. A user must be
able to ask *why* something ranks high and get a traceable answer.

**The hazard.** Auto-rule output must never write back. `lib/ledger-dispatch.sh`
enforces write-back refusal at the dispatcher level: no auto-generated output
may write back to the stream or source data. If the output of an auto-rule
were piped back in as new input, it would double-count every transaction — a
conservation-law violation, not a style preference.

## 8. Where the standard (v0.1.0, Draft) disagrees

The standard's §25/§26 describe an earlier stream. Each row is a doc fix in
ww-standard unless the owner decides otherwise; the implementation's own
divergence log (`workwarrior/dev/docs/standard-divergences.md`) already
records the first of these.

| # | Standard says (§25/§26) | Implementation does | Resolution |
|---|---|---|---|
| 1 | `stream.log` is per-profile | One log per installation (`$WW_BASE/stream/stream.log`), shared by every profile; profile carried in `ctx.prof` | Doc fix |
| 2 | Timestamp is ISO-8601 UTC | `unix_ts`, integer seconds; log sorted by it | Doc fix |
| 3 | Op table: B binding, S schema, T annotation, F state, D signal | T task, B Bundy punch, F Frick state, D Dey signal, H Hollerith, S system, A annotation (§4) | Doc fix — the letters mean different things |
| 4 | `ww stream punch start <project>` | `ww stream punch in\|out --actor <kind>:<id> --object <obj>`; actor required, registry-checked | Doc fix |
| 5 | Reconciliation "reports only — never mutates the log" | Dry run by default; with `--confirm` appends closing `B stop` events marked `reconciled` | Doc fix — closing by appending is still append-only |
| 6 | Three lenses: board, pacioli, cooper | Nine lenses (§7) | Doc fix |
| 7 | Actor weights in `config/actors.yaml` (§26) | Instance `config/actors.yaml` *plus* per-profile overlay `profiles/<name>/actors.yaml`; overlay wins | Doc fix — both locations exist |
| 8 | No stream section at all (per the divergence log, written when §25/§26 did not exist) | Full service + `dev/schemas/stream-event-v1.md` normative contract | Now partially covered by §25/§26, which themselves need the fixes above |

The README's own simplifications need the same treatment on the site: its
`ww stream reconcile human:op-03 lathe-01 --reason "shift boundary"` example
does not match the current CLI (positional arguments are rejected), and its
"TimeWarrior on-modify hook" is really a sourced helper in the shell wrapper.
The site must not copy either sentence verbatim.

## 9. Open questions

1. **Dey fallback.** The Dey lens has two paths: measured `D` samples (only
   written by the live browser stream service, every `dey_interval` seconds,
   default 60) and a fallback that synthesizes intensity/stability/fragmentation
   from raw event density alone. The fallback is unconditional — there is no
   flag to disable it — and a log built only by ingest is always in fallback
   mode. Should the spec state which mode a reading came from?
2. **Dedup key.** Ingest dedup keys on `ts + op + action + object`, excluding
   `ctx`. Two events differing only in context are duplicates. Intended?
3. **Reset audit.** `ww stream reset --confirm` clears the log including its
   own `S reset` record. Who may reset, and is the reset audited anywhere that
   survives it?
4. **Session gap.** `ww stream sessions` defaults to a 300-second inactivity
   gap. Chosen value or arbitrary? It is stated in help text, not in the
   schema doc.
5. **Which fixes are doc fixes?** §8 assumes the implementation is right and
   the standard is stale. The owner confirms that per row when the standard is
   revised — one of them could instead be a code fix.

## 10. Commands (verified against the current CLI)

```bash
ww stream emit <op> <action> <object> [ctx]        # append one event
ww stream punch in|out --actor <id> --object <obj> [--proj P] [--tags ...] [--at <t>] [--reason ...] [--by ...]
ww stream board [--actor …] [--proj …] [--stale …] [--format text|json]
ww stream reconcile --stale <secs> --reason <text> [--at <t>] [--confirm]   # dry run without --confirm
ww stream ingest [--source tasks|timew|jrnl|ledger|all] [--from <date>]
ww stream view [--lens NAME] [--format text|json]
ww stream replay [--lens NAME] [--from DATE] [--to DATE]
ww stream sessions [--gap SECS] [--from DATE] [--to DATE]
ww stream lens list
ww stream hooks install|remove|status [--profile NAME]
ww stream status
ww stream reset --confirm                          # destructive: truncates stream.log
ww ledger attention [--top N] [--format json] [--profile NAME]
ww ledger explain                                  # auto-expanded postings, read-only
```

---

*Sources: `babbworks/workwarrior` master `25f67ed` — `README.md` (Stream
Engine, Attention Queue), `services/stream/stream.sh`,
`services/stream/lib/{replay,adapters,actor}.sh`,
`services/stream/lenses/*.sh`, `services/stream/hooks/timew-stream-hook.sh`,
`services/stream/sync-to-journal.py`, `services/stream/attention.py`,
`lib/actor-registry.sh`, `lib/ledger-dispatch.sh`, `dev/schemas/stream-event-v1.md`,
`dev/docs/stream-technical-briefing.md` (2026-07-15, Phase 1),
`dev/docs/standard-divergences.md`; `babbworks/ww-standard` main `4298848` —
`WORKWARRIOR-STANDARD.md` §25–§26; `Workwarrior-Dot-Org` main `162a233` —
`docs/architecture.md` (the "Formal Cause" and pipeline passages, which the
other copies lack); `ww-standard/times-research/stream as WW service.md`
(research note — treated as a proposal, not doctrine). Verified by reading the
code at `25f67ed`, not by running the commands against a live instance.*
