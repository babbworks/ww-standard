---
---
Workwarrior wraps five existing tools — for tasks, time, journals, ledgers, and issues — into one command surface, so a person with several different work contexts can keep each context's data apart without relearning five tools. It adds two things of its own: profiles, which isolate one context's data from another, and a single list that only grows, recording what happened, when, and who did it. That list is the record everything else is read from. The idea is simple to state and hard to keep honest: the tools stay themselves, and the record of their working-together is one list.
{: .plain}

### The problem

Productivity tools force you into one paradigm. Task managers do not track time. Time trackers do not do accounting. Journals live in one app and ledgers in another, and none of them understand that you might have three completely different work contexts that should never touch each other. The tools themselves are excellent — TaskWarrior is a strong terminal task manager, TimeWarrior tracks time with little friction, JRNL turns journaling into a one-liner, Hledger brings double-entry accounting to plain text. The problem is the space between them: when you start a task, your time tracker does not know; when you finish a project, your ledger does not reflect it; when you switch from client work to personal tasks, every tool needs reconfiguring. The data is scattered across config files, databases, and directories with no awareness of each other. A power user who wants the full stack ends up wiring five tools together by hand, and re-doing it every time they switch machines or add a context.

### The answer, in one line

Workwarrior is the layer that makes the five tools work together — and the record of that working-together is a single list of what happened, when, and who did it. The first half of that sentence is built. The second half is the direction of travel: the stream is currently the clock of the system, and the vision is that it becomes the substrate everything else is built on.

A profile is a directory containing all of one work context's data: its tasks, time, journals, ledgers, and configuration. Switching profiles is switching which data the tools see.
{: #profile data-kind="definition" data-name="Profile"}

The stream is the system's clock: one append-only log per installation, shared by every profile, recording events in the order they happened.
{: #stream data-kind="definition" data-name="Stream"}

A projection is a reading of the stream computed from the log: the board, the derived journal, and the attention queue are projections, not separate stores.
{: #projection data-kind="definition" data-name="Projection"}

### Three commitments

The design vision, adopted as a direction document on 2026-12-02, states three commitments, each marked with its standing. Nothing marked direction describes a shipped capability.

**The tools stay themselves — built.** Workwarrior is not a replacement for any tool it wraps, and it never hides them. You still use `task`, `timew`, `j`, and `l` directly; the tools do not even know Workwarrior exists. What Workwarrior adds is pointing: profile activation sets the environment variables, and all five tools read the same data for the current context. This commitment is the one that must never be traded away for convenience. A version that absorbed the tools into itself would be a different product, and a worse one: it would lose the best-in-class tools and gain the maintenance burden of reimplementing them.

**One record, many readings — built as the clock; direction as the substrate.** Everything that happens is captured once, in one place, in order: capture → record → interpret. The built part is the clock: punches, the board, reconciliation, ingest, the derived journal, the attention queue. The direction is the substrate claim: that the same single time-indexed stream can carry telemetry, control events, scheduling, semantic intent, and derived state — one operational truth stream instead of separate logs, metrics, tasks, and dashboards. The historical shape of that claim is a convergence the research notes name: nineteenth-century time clocks, early data encoding, and modern replay systems, collapsed into one temporal abstraction layer.

**Humans and agents work the same stream — direction.** The session is the wrong unit of work: a human has sessions, an agent has sessions, and each project has its own context, and the handoff between them is a meeting, a status update, a ticket transfer, a re-prompt. The direction is a continuous operational field where intent, execution, and observation are co-written into a single timeline, and a handoff is not a transfer but a state transition in the stream: an event, attributable, replayable, carrying its context as a range of the stream rather than a pasted summary. None of this is built. There is no agent handoff event in the implemented stream, no multi-agent coordination in the CLI, and the instruction-tape framing of the CLI design note — "the CLI is a compiler front-end for a time-structured event machine" — is a speculative design, not the shipped `stream.sh` subcommands. The direction is worth stating because it decides present questions, such as whether handoff events belong in the stream schema and whether the actor registry admits agents on the same terms as humans. It is a decision, not a description.

### Two horizons

**Agentic work.** If the stream is the shared substrate, an agent does not need a session, a memory file, and a toolbelt bolted together: it needs the stream, the actor registry, and the lenses. The research note's three problems it would solve — fragmented memory, no temporal structure, no grounding in real operational load — are the right problems to name. The vision's test is whether a future agent feature can be stated as a stream event plus a lens, or whether it needs a new silo. If it needs a new silo, the vision has failed that round.

**Industrial operations.** The same stream, pointed at a factory floor instead of a desk, is a time clock that already knows the work: operator punches, machine intervals, continuous load, and the ledger that proves where the hours went. The floor-manager question ("which three machines need attention now?") and the personal question ("which task should I do next?") are already the same query in the attention queue. That is the strongest evidence the direction is real — it is already true for one pair of questions, and the vision is to make it true for more.

Both horizons are direction. Neither is a promise, and neither should be quoted as a capability.

### What is not built

The Stream Monitoring Manager (observer plugins and normalisation) and the Regeneration layer (long-term adaptive state) from the synthesis note are proposals, not built. The Cooper projection exists as a lens over the Dey signal; the fuller "derived state machines" reading of the stream is direction, not a shipped capability. The Babbage–Lovelace framework is a Rust design sketch for an implementation that does not exist, and it stays as research.

### Open questions

#### What would show the stream has become the substrate?
{: #what-would-show-the-substrate data-state="open" data-from="projection"}

The vision's test is a feature stated as a stream event plus a lens. No feature has yet been put through that test in public, and no reading has been named as the one that would count as the substrate arriving. Candidates are a second consumer of the log that is not a lens over punches — telemetry, or a control event — but each candidate needs its own statement of what would count as success and what would count as needing a new silo.

#### What would confirm the industrial horizon as a second audience?
{: #what-would-confirm-the-industrial-horizon data-state="open" data-from="stream"}

The vision was adopted with the factory-floor reading as a real second audience, presented as direction and never as a capability. What is not settled is what evidence would move it from direction to plan: a deployment, a named operator, or a floor question that the current stream cannot already answer. Until that evidence exists, the horizon shapes schema questions and nothing else.
