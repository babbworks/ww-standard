---
---
Workwarrior keeps one list of what happened, in order, never edited in place — the system's clock. Everything else is a reading of it: the board, the ledgers, the ranked list of what needs attention. Ledgers add one rule: every posting must balance, so nothing is lost or fabricated. This section is the log, the readings, and the conservation law. It matters because the log is the one thing that cannot be rebuilt from anything else.
{: .plain}

### The log

The stream engine is an append-only event log recording all time-binding operations: capture → record → interpret, one direction, never backwards. Raw events are immutable once written; interpretation happens downstream, in lenses and derived journals.

An event is one line in the log, five fields, frozen: `<unix_ts> <OP> <action> <object> <ctx_json>`.
{: #event data-kind="definition" data-name="Event"}

```
1752300142 B start lathe-01 {"actor":"human:op-03","proj":"line-a"}
```

The log is `$WW_BASE/stream/stream.log` — one per installation, shared by every profile, each event carrying its profile in `ctx.prof`. The timestamp is integer seconds; the log is sorted by it. `OP` is one character; `action` is a verb with no spaces (`start`, `stop`, `add`, `done`, `delete`, `modify`, `write`, `post`, `track`, `fail`, `reset`, `schema`); `object` is what was acted upon; `ctx_json` is a JSON object and the only extension point — new dimensions go in `ctx`, never as a positional field. Readers must tolerate unknown keys. The shape is frozen — a sixth field corrupts the parse.

The log has no header; the schema version is an `S` event: `<ts> S schema v1 {"schema":"v1","prev":"v0"}`. A log with no `S schema` event is v0. v1 is a strict superset of v0 — no migration of existing logs is required or permitted — adding `actor` and `reconciled` to `ctx`.

### Op codes

Named for the lineage: Bundy, Dey, Hollerith.

The seven op codes: T task, B Bundy punch (the clock), F Frick state transition, D Dey behavioural signal, H Hollerith positional record (legacy, excluded from lenses), S system lifecycle (`reset`, `schema`; excluded from lenses), A annotation. Unknown op codes must be skipped, not rejected: a lens filtering for `B` ignores the rest, so new op codes are additive.

### Actor and object

v1 adds `ctx.actor`: identity and object are a pair, actor IDs `<kind>:<local-id>`, kind one of `human`, `agent`, `machine`, resolved against the actor registry. The rule: **actors punch; objects get punched onto.** A machine an operator works is an object; a machine running unattended is an actor; the same machine may appear in either slot.

### Capture

A punch is the primary capture: `ww stream punch in|out --actor <kind>:<local-id> --object <obj> [--proj P] [--tags ...] [--at <time>] [--reason ...]` — actor required and registry-checked, `--reason` only on punch out.
{: #punch data-kind="definition" data-name="Punch" data-from="event"}

The TimeWarrior hook (`services/stream/hooks/timew-stream-hook.sh`) is a sourced helper called from the `timew()` shell wrapper — every `timew start`/`stop` emits a `B` event in real time, failing soft so it never breaks `timew`. It is not a TimeWarrior on-modify hook file; the README's "on-modify hook" wording is stale. Task hooks (`ww stream hooks install`) feed task lifecycle events the same way. Ingest backfills from the tools' own data (`ww stream ingest [--source tasks|timew|jrnl|ledger|all] [--from <date>]`, adapters in `services/stream/lib/adapters.sh`), deduplicating on `ts + op + action + object` — `ctx` is not in the key — in timestamp order, idempotently.

### Record

The log is never edited in place; corrections are entries. A punch-out that never happened is closed by appending a `B stop` carrying `ctx.reconciled` (`by` actor, `at` timestamp, `reason` — all required). Nothing may auto-close a punch silently — closure is an act, attributable to an actor. `ww stream reconcile --stale <seconds> --reason <text> [--at <time>] [--confirm]` is a dry run without `--confirm`; with it, it appends the closing events. The one destructive operation is `ww stream reset --confirm`, truncating `stream.log` — recording an `S reset` event first, then clearing it with the log. Reset is human-only and must be audited somewhere that survives it; the mechanism is the implementer's.

### Interpret

A lens is a read-only interpreter in `services/stream/lenses/`, reading `stream.log` and never writing to it; `S` and `H` events are excluded from lens input.
{: #lens data-kind="definition" data-name="Lens" data-from="event"}

The nine lenses are `board` (who is IN), `bundy` (intervals and ASCII timeline), `burroughs` (raw log), `frick` (state transitions), `felt` (activity density), `dey` (behavioural signal), `hollerith` (time-bucket × object matrix), `pacioli` (running balance per object), `cooper` (polar projection of the Dey signal). `ww stream view [--lens NAME] [--format text|json]` projects the log through a lens; `ww stream replay` adds `--from` / `--to`; `ww stream sessions [--gap SECS]` (default 300) detects session boundaries; `ww stream board` is the board lens with actor, project, staleness, format filters.

The derived journal is a projection of the log, regenerated from `stream.log` on every run by `services/stream/sync-to-journal.py` — never appended to incrementally. If it is corrupted or out of sync, delete it and regenerate.
{: #derived-journal data-kind="definition" data-name="Derived journal" data-from="lens"}

The attention queue (`ww ledger attention`, via `services/stream/attention.py`) answers "which machines need attention now?" and "which task next?" as the same query: it reads actor weights from the profile overlay, falling back to the instance `config/actors.yaml` (weight 1.0 for all active actors), generates `P` price directives into a temporary weights journal, and runs `hledger balance -X att -S` on the combined data. The coefficients are data, not code — dated, diffable, inspectable. A mode *is* a price table: same records, different coefficients, different priority orders.
{: #attention-queue data-kind="definition" data-name="Attention queue" data-from="derived-journal"}

### The ledger thesis

Double-entry bookkeeping is a conservation law for ANY measurable quantity — not just money. Every posting that debits one account must credit another by the same amount, whether the quantity is time, attention, energy, or any unit in the registry. If debits ≠ credits, something was lost or fabricated.
{: #conservation data-kind="logic" data-name="Conservation" data-from="derived-journal"}

The unit registry (`config/units.yaml`, owned by `lib/unit-registry.sh`) is the shared vocabulary of measurable dimensions — time in hours, minutes, days; money in USD, EUR; energy in points — each with a base unit and precision. The actor registry (`config/actors.yaml`, owned by `lib/actor-registry.sh`) is the operational roster — the subjects who bind time and accumulate attention, each with id, display name, and weight. A profile may carry an overlay at `profiles/<name>/actors.yaml` overriding weights; the attention queue reads the overlay first.

A punch interval becomes a double-entry posting: the actor's account is debited (they spent time), the project's credited (it received time), so total hours sum to zero. Auto-rules are strictly opt-in (`ww ledger <cmd> --auto`). And the hazard: **`print --auto` output MUST NEVER write back.** Piping auto-rule output back in as new input double-counts every transaction — a feedback loop the dispatcher detects and refuses. Not a style preference; a conservation law violation.

### Where the old standard disagreed

The v0.1.0 text of §25/§26 disagreed with the implementation in eight ways; the v0.2 standard carries the corrections, recorded here because each correction's shape is the evidence. The log was called per-profile (one per installation, profile in `ctx.prof`); the timestamp ISO-8601 UTC (integer unix seconds); the op-code letters meant different things (B binding, S schema, T annotation in the old text; T task, B Bundy punch, F Frick state, D Dey signal, H Hollerith, S system, A annotation in the implementation); the punch syntax was stale (`ww stream punch start <project>` against `ww stream punch in|out --actor <kind>:<id> --object <obj>`, actor required and registry-checked); reconciliation was called reports-only (dry run by default, appending closing `B stop` events marked `reconciled` with `--confirm`); three lenses were listed (nine exist); actor weights were given one location (two, the overlay winning); there was no stream section at all (a full service plus the v1 contract).

The README needs the same treatment: its reconcile example uses positional arguments the CLI rejects; its "TimeWarrior on-modify hook" is a sourced helper in the shell wrapper.

### Open questions

#### Should a Dey reading say which mode it came from?
{: #should-a-reading-say-whether-it-came-from-measured-dey-samples-or-the-fallback data-state="open" data-from="lens"}

The Dey lens has two paths: measured `D` samples (written only by the live browser stream service, every `dey_interval` seconds, default 60) and a fallback synthesizing intensity, stability, fragmentation from raw event density alone. The fallback is unconditional — no flag disables it — and an ingest-only log is always in fallback mode. Should the spec state which mode a reading came from? A reader who cannot tell reads a synthesis as a measurement.

#### Is the ingest dedup key intended to ignore context?
{: #is-the-ingest-dedup-key-intended-to-ignore-context data-state="open" data-from="event"}

Ingest deduplicates on `ts + op + action + object`, excluding `ctx`, so two events differing only in context count as the same event. That is the implemented behaviour; whether it is intended was not established. Changing it costs re-ingest semantics; keeping it silently drops events differing only in who acted or on which project.

#### Is the 300-second session gap chosen or arbitrary?
{: #is-the-300-second-session-gap-a-chosen-value-or-an-arbitrary-one data-state="open" data-from="lens"}

`ww stream sessions` defaults to a 300-second inactivity gap, stated in help text, not in the schema document, with no reasoning recorded. If chosen, the choice should be written down with its reason; if arbitrary, a reader should know tuning it is safe.
