---
---
This section collects what is undecided, unbuilt, or missing: seven questions carried forward from the enrichment work, a decision that must be revisited when the Issues work is addressed, five reference pages that do not exist yet, and machinery that is proposed but not built. Nothing here is a capability. It is the list of what the design still owes an answer to.
{: .plain}

### What is still open

A carried-forward question is a question the enrichment work consolidated from the staged pieces and left open, numbered C-Q. Seven remain open; five were decided in the same pass and are recorded at the end of this section so the two lists are not confused.
{: #carried-questions data-kind="definition" data-name="Carried-forward question"}

The seven cover the stream, the profile model, and sync. Three are about the stream's readings: whether a Dey reading should say it came from the fallback, whether ingest should treat two events differing only in context as duplicates, and whether the 300-second session gap is chosen. Two are about profiles: whether a profile actor overlay changes membership or only weights, and whether `profile delete` is a soft delete or the older name for `ww remove`. Two are about sync: whether one task can link to several issues and whether task deletion mirrors issue deletion, and whether the orphan asymmetry is intended. Each is stated in full below.

### The Issues revisit

The conflict-window decision is provisional. The v0.2 standard states the timestamp rule only, because a repo-wide search found no window logic anywhere in the implementation — and the decision that follows, D-C7, is a doc fix, marked for revisit when the Issues work is addressed.
{: #issues-revisit data-kind="logic" data-name="Issues revisit" data-from="carried-questions"}

If the Issues work adds a window, the decision flips from doc fix to code fix, and §14 of the standard and the GitHub sync overview change with it. Until then, the window is a claim in an old docs page, not a behaviour. The revisit is not a standing invitation to re-argue the search: the search was repo-wide and found nothing. It is a trigger — when the Issues work lands, re-verify §14 and the overview against it, and record whether D-C7 stands or flips.

### Reference pages that do not exist

Five reference pages are listed in the technical overview's directory map as implementation paths, but exist nowhere: browser, ctrl, compile-heuristics, gun, and sword.
{: #missing-pages data-kind="logic" data-name="Missing reference pages" data-from="carried-questions"}

Their links were dropped from the overview (D-C8, 2026-12-02) rather than kept as dead ends. The pages remain to be written as a separate job. Each is a real surface — the browser server, the ctrl service, the heuristic compiler, the two weapons — and each currently has no reference page of its own. The standard's sections describe them; the reference tree does not.

### Proposed, not built

The Stream Monitoring Manager (observer plugins and normalisation) and the Regeneration layer (long-term adaptive state) are proposals from the research notes, not built.
{: #smm-regeneration data-kind="logic" data-name="SMM and Regeneration, proposed" data-from="carried-questions"}

There is no agent handoff event in the implemented stream, no multi-agent coordination in the CLI, and the instruction-tape framing of the CLI design note is speculative, not the shipped subcommands.
{: #agent-handoff data-kind="logic" data-name="Agent handoff, not built" data-from="carried-questions"}

The Babbage–Lovelace framework is a Rust design sketch for an implementation that does not exist. All three stay as research: they may shape schema questions — the agent direction is a near-term constraint on those — but none of them describes a shipped capability, and none should be quoted as one.

### What was decided

Five carried-forward questions were decided on 2026-12-02 and are not open: C-Q3 — `ww stream reset` is human-only and must be audited somewhere that survives it, mechanism left to the implementer; C-Q5 — §23 is the install and instance doctrine home; C-Q6 — the `plain` → `basic` correction stands, `plain` an undocumented accepted-with-warning alias; C-Q7 — the Start page's install path lands on `ww profile create`; C-Q8 — the instance view of the shared stream is the default, the profile view a filter. They are recorded here so this section is the complete account, open and decided.

### Open questions

#### Should a Dey reading say whether it came from measured samples or the fallback?
{: #should-a-dey-reading-say-whether-it-came-from-measured-samples-or-the-fallback data-state="open" data-from="carried-questions"}

The Dey lens has two paths: measured `D` samples (only written by the live browser stream service, every `dey_interval` seconds, default 60) and a fallback that synthesizes intensity, stability, and fragmentation from raw event density alone. The fallback is unconditional, with no flag to disable it, and a log built only by ingest is always in fallback mode. Should the spec state which mode a reading came from? A reader who cannot tell is reading a synthesis as if it were a measurement.

#### Is the ingest dedup key intended to ignore context?
{: #is-the-ingest-dedup-key-intended-to-ignore-context data-state="open" data-from="carried-questions"}

Ingest deduplicates on `ts + op + action + object`, excluding `ctx`. Two events differing only in context count as the same event. That is the implemented behaviour; whether it is the intended behaviour was not established. The cost of changing it is re-ingest semantics; the cost of keeping it is silently dropping events that differ only in who acted or on which project.

#### Is the 300-second session gap a chosen value or an arbitrary one?
{: #is-the-300-second-session-gap-a-chosen-value-or-an-arbitrary-one data-state="open" data-from="carried-questions"}

`ww stream sessions` defaults to a 300-second inactivity gap. It is stated in help text, not in the schema document, and no reasoning for the value is recorded. If it is a chosen value, the choice should be written down with its reason; if it is arbitrary, a reader should know that tuning it is safe.

#### Does a profile actor overlay change membership, or only weights?
{: #does-a-profile-actor-overlay-change-membership-or-only-weights data-state="open" data-from="carried-questions"}

A profile may carry `actors.yaml` as an overlay that overrides weights, and the attention queue reads the overlay first. What is not stated is whether the overlay also changes membership — who counts as an actor in this profile — and what happens to events recorded under an actor the profile does not know.

#### Is `profile delete` a soft delete, or the older name for `ww remove`?
{: #is-profile-delete-a-soft-delete-or-the-older-name-for-ww-remove data-state="open" data-from="carried-questions"}

Two deletion paths exist with different scrubbing behaviour. The standard says `profile delete` "marks deleted, creates safety backup", but the word "marks" was not verified against the code: no marker was checked for in this work. Either there is a marker and the standard should say where it lives, or there is not and the wording should say so.

#### One task, multiple issues — and is task deletion symmetric with issue deletion?
{: #one-task-multiple-issues-and-is-task-deletion-symmetric-with-issue-deletion data-state="open" data-from="carried-questions"}

The guide's FAQ answers both: whether one task can link to several issues, and what happens when a task (rather than an issue) is deleted. The overview deliberately did not restate those answers without re-verifying them against the code, and the verify pass has not happened. Until it does, the FAQ is a claim about the guide, not about the code.

#### Is the orphan asymmetry intended?
{: #is-the-orphan-asymmetry-intended data-state="open" data-from="carried-questions"}

Deletion of a linked issue logs a warning and skips; the operator cleans up with `ww issues disable <uuid>`. Deletion of the task is the mirror case, and the guide's FAQ addresses it — with the same verify-pass caveat as above. If the two directions genuinely behave differently, that asymmetry should be stated as a design choice, not left as an accident of two code paths.

#### Will the conflict window come back as code?
{: #will-the-conflict-window-come-back-as-code data-state="open" data-from="issues-revisit"}

The window is absent from the implementation and the doc fix stands — until the Issues work is addressed. When it is, §14 and the GitHub sync overview must be re-verified against whatever that work contains. If a window appears, D-C7 flips from doc fix to code fix and the standard gains a window it currently refuses to describe. If it does not, the revisit closes and the timestamp rule stands as the whole story.

#### What covers the five missing reference pages?
{: #what-covers-the-five-missing-reference-pages data-state="open" data-from="missing-pages"}

Browser, ctrl, compile-heuristics, gun, and sword have implementation paths and no reference pages. The question is not only who writes them but what they should contain that the standard's sections do not: the standard describes each surface, so a reference page that repeats it adds nothing. Either the pages carry the detail the standard omits — flags, edge cases, failure modes — or they should not be separate pages at all.

#### Is there a stream event for agent handoff?
{: #is-there-a-stream-event-for-agent-handoff data-state="open" data-from="agent-handoff"}

The design vision makes the agent direction a near-term constraint on schema questions: it decides whether handoff events belong in the stream schema. No such event exists in the implemented stream. The open question is what the event would carry — an attributable, replayable state transition with its context as a range of the stream — and whether admitting it changes the actor registry's terms for agents. Until it is answered, the direction shapes questions and the schema stays as it is.
