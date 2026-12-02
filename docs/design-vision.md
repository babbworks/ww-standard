# Design vision

**Kind:** vision — ADOPTED AS A DIRECTION DOCUMENT, 2026-12-02 (D-C6).
NOT A DESCRIPTION OF WHAT IS BUILT.
**Home:** `ww-standard` `docs/design-vision.md` (fills the Start
page's missing w20 design-vision reading-list block).

**Status note, read first.** This document states where the design is
reaching toward. It was adopted as a direction document on 2026-12-02; the
answers to the §6 questions are recorded there and in `DECISIONS.md` in the
prep folder. It is not the standard, it does not describe the implementation
as it stands, and no sentence in it should be quoted as a claim about what
Workwarrior does today. Every claim below is marked **built**, **in progress**,
or **direction**; the direction claims come from the research notes in
`times-research/`, which are exploration, not doctrine. Where the research
notes use the superseded v0 stream format, the idea is carried over and the
format is not.

## 1. The problem

Productivity tools force you into one paradigm. Task managers don't track
time. Time trackers don't do accounting. Journals live in a separate app.
Ledgers live in another. And none of them understand that you might have
three completely different work contexts that should never touch each other.
Power users who want the full stack end up wiring five tools together by
hand, and re-doing it every time they switch machines or add a context.

The tools themselves are excellent — TaskWarrior is the best terminal task
manager, TimeWarrior tracks time with zero friction, JRNL turns journaling
into a one-liner, Hledger brings double-entry accounting to plain text.
The problem is the space between them. When you start a task, your time
tracker doesn't know. When you finish a project, your ledger doesn't
reflect it. When you switch from client work to personal tasks, every tool
needs reconfiguring. The data is scattered across config files, databases,
and directories with no awareness of each other.

## 2. The answer, in one line

**Workwarrior is the layer that makes them work together — and the record
of that working-together is a single append-only stream of what happened,
when, and who did it.**

The first half of that sentence is built. The second half is the direction
of travel: the stream is currently the clock of the system; the vision is
that it becomes the substrate everything else is built on.

## 3. Three commitments

### Commitment 1 — The tools stay themselves. **Built.**

Workwarrior is not a replacement for any tool it wraps, and it never hides
them. You still use `task`, `timew`, `j`, and `l` directly; the tools don't
even know Workwarrior exists. What Workwarrior adds is pointing: profile
activation sets the environment variables, and all five tools read the same
data for the current context. A profile is a complete, isolated workspace —
its own tasks, time, journals, ledgers, configuration — and switching is
instant, because switching is only environment variable changes.

This commitment is the one that must never be traded away for convenience.
A version of Workwarrior that absorbed the tools into itself would be a
different product, and a worse one: it would lose the best-in-class tools
and gain the maintenance burden of reimplementing them.

### Commitment 2 — One record, many readings. **Built as the clock; direction as the substrate.**

Everything that happens is captured once, in one place, in order:
`capture → record → interpret`. The stream is an append-only log of events
— who did what, when, on which object — and everything downstream is a
projection of it. The board is a projection. The derived journal is a
projection, regenerated from the log as a pure function. The attention
queue is a projection: the same records under different actor weights give
different priority orders, because a mode is a price table.

The built part is the clock: punches, the board, reconciliation,
ingest, the derived journal, the attention queue (see the B1 stream-pipeline
overview). The direction is the substrate claim, from the research notes:
that the same single time-indexed stream can carry telemetry (continuous
state), control events (discrete transitions), scheduling (intervals),
semantic intent (task bindings), and derived state — one operational truth
stream instead of separate logs, metrics, tasks, and dashboards. The
historical shape of that claim is the convergence the backgrounder names:
19th-century time clocks, early data encoding, and modern replay systems,
collapsed into one temporal abstraction layer.

What is *not* built, and must not be claimed: the Stream Monitoring Manager
(SMM, observer plugins and normalization) and the Regeneration layer
(long-term adaptive state) from the synthesis note are proposals. The
Cooper projection exists as a lens over the Dey signal; the fuller
"derived state machines" reading of the stream is direction, not a shipped
capability.

### Commitment 3 — Humans and agents work the same stream. **Direction.**

The session is the wrong unit of work. Today a human has sessions, an
agent has sessions, and each project has its own context — and the handoff
between them is a meeting, a status update, a ticket transfer, a re-prompt.
The direction is a continuous operational field where intent, execution,
and observation are co-written into a single timeline, and a handoff is not
a transfer but a state transition in the stream: an event, attributable,
replayable, carrying its context as a range of the stream rather than a
pasted summary.

In that direction, agents are stream readers and stream writers like anyone
else: they read the log to know what happened, and they write events to
record what they did — with the same actor identity rules as a human
operator (see the B1 overview, §3: actors punch, objects get punched
onto). Annotation becomes execution fuel: a human note is read by an agent,
an agent's note is written back into the system, and the context an agent
needs arrives as a pointer to the relevant span of the log, not as a
reconstructed brief.

None of this is built. There is no agent handoff event in the implemented
stream, no multi-agent coordination in the CLI, and the instruction-tape
framing of the CLI design note ("the CLI is a compiler front-end for a
time-structured event machine") is a speculative design, not the shipped
`stream.sh` subcommands. The direction is worth stating because it decides
present questions — whether handoff events belong in the stream schema,
whether the actor registry admits agents on the same terms as humans —
but it is a decision, not a description.

## 4. The horizon: two places this reaches toward

**Agentic work.** If the stream is the shared substrate, an agent does not
need a session, a memory file, and a toolbelt bolted together: it needs the
stream, the actor registry, and the lenses. The research note's three
problems it would solve — fragmented memory, no temporal structure, no
grounding in real operational load — are the right problems to name, and
the vision's test is whether a future agent feature can be stated as a
stream event plus a lens, or whether it needs a new silo. If it needs a
new silo, the vision has failed that round.

**Industrial operations.** The same stream, pointed at a factory floor
instead of a desk, is a time clock that already knows the work: operator
punches, machine intervals, continuous load, and the ledger that proves
where the hours went. The floor-manager question ("which 3 machines need
attention now?") and the personal question ("which task should I do
next?") are already the same query in the attention queue. That is the
strongest evidence the direction is real — it is already true for one
pair of questions, and the vision is to make it true for more.

Both horizons are direction. Neither is a promise, and neither should be
quoted on the site as a capability.

## 5. What this vision would change if adopted

- The stream stops being described as a feature ("the Stream Engine") and
  starts being described as the system: the thing everything else is a
  projection of. The standard's §25/§26 would be revised toward that
  framing, and the v0.1.0-vs-v0.2 gaps the B1 overview names would be fixed
  in the same pass.
- Handoff and agent events become a schema question, not a feature request:
  what belongs in the stream, what belongs in a lens, what belongs nowhere.
- The Design page's framing follows: the product is the layer between the
  tools plus the record of their working-together, not a dashboard over
  five apps.
- The Start page's reading list gains this document as w20, so a new user
  meets the direction before the mechanics.

## 6. Questions for the owner — answered 2026-12-02

1. **Adopt, cut, or reject?** Is this the right statement of where the
   design is reaching, or does it overreach — in particular the substrate
   claim in §3 and the two horizons in §4?
   **Adopted as stated.**
2. **How far does the agent direction go?** Is the shared human–agent
   stream a near-term design constraint (it decides schema questions now),
   or a far horizon to keep out of the standard until something is built?
   **Near-term constraint:** it decides schema questions now.
3. **What is deliberately not here?** The research notes also contain a
   full instruction-tape CLI design and a Babbage–Lovelace framework
   sketch. Neither is in this vision. Should either be — or should both
   stay as research?
   **Both stay as research.**
4. **The industrial horizon:** is the factory-floor reading a real second
   audience for Workwarrior, or a useful analogy that should not be
   presented as a direction?
   **A real second audience, as a direction** — presented as direction,
   never as a capability.
5. **Wording:** the one-line answer in §2 and the three commitments are
   the parts a reader will remember. Which sentences survive, and which
   get rewritten in your words?
   **Keep as written.** The owner may rewrite any sentence; a rewrite
   replaces the draft rather than layering on it.

---

*Sources: `babbworks/ww-standard` main `4298848` — `whyworkwarrior.md`,
`WORKWARRIOR-STANDARD.md` §1–§2, `summary.md`; `babbworks/workwarrior`
master `25f67ed` — `README.md` (The Problem, How it Works, Current Status);
`ww-standard/times-research/` (B6 triage) — `stream bg.md` (§9–§12, the
synthesis and the one-line summary), `agentic and industrial relevance of
stream.md` (§1–§4, the operational-substrate framing), `agentic human
collaboration.md` (§1–§7, the shared human–agent layer and handoff
compression), `stream command line inclusion.md` (§1–§2, the
instruction-tape framing, speculative). The research-note files use the
superseded v0 stream format; their ideas are carried here, their format is
not. Status of every direction claim is marked in the text; nothing in §3–§4
marked "direction" describes a shipped capability.*
