---
---
Tasks are the working surface: weapons reshape them, extra fields extend them, question templates capture into them, and export carries them out. This section is the four tools that operate on tasks directly. It matters because tasks are where the system's promises meet the user's data — a weapon that splits wrong, or an export that drops a field, is a loss, not an inconvenience.
{: .plain}

### Weapons

Weapons are service-level tools that manipulate profile data in special ways — creating, slicing, and packaging tasks. They appear as a weapons bar in the browser sidebar.
{: #weapon data-kind="definition" data-name="Weapon"}

**Sword** is native to Workwarrior. It splits a single task into N sequential subtasks with dependency chains: `ww sword <task_id> -p <N>`, with `--interval <Nd>` for N-day intervals between parts and `--prefix "Phase"` for a custom prefix. Each subtask receives the description "Part N of: {original description}", the parent task's project and tags, a due date offset by N × interval from now, and a dependency on the previous subtask in the chain. The parent task is archived after the split. The chain is strictly sequential — a subtask cannot be completed until all its dependencies are complete.

**Gun** wraps taskgun (Rust): a bulk task series generator. `ww gun <args>` passes arguments through to taskgun, respects the active profile (reading TASKRC and TASKDATA from the environment), and returns taskgun output with error handling.

**Next** wraps the `next` binary: a CFS-inspired next-task recommendation. `ww next` recommends a single optimal next task, factoring the TaskWarrior urgency score, deadline proximity, and context signals.

**Schedule** wraps taskcheck: an auto-scheduler for time blocks, run as `ww schedule`.

Three further weapons are listed as planned and nothing more: Bat, Fire, Slingshot. No definition is given for any of them.

All weapons share four constraints: they read TASKRC and TASKDATA from the environment, so profile isolation is respected; they work via `POST /cmd` in the browser UI; they never modify data outside the active profile scope; and they respond to `--help`.

### UDAs

A User Defined Attribute is a custom field on a TaskWarrior task, declared in the profile's `.taskrc`. TaskWarrior User Defined Attributes are first-class in Workwarrior: a profile can carry 100+ UDAs, and the browser UI renders all of them in the task inline editor dynamically.
{: #uda data-kind="definition" data-name="UDA"}

| Type | TaskWarrior declaration | Use |
|------|------------------------|-----|
| string | `uda.<name>.type=string` | Text values |
| numeric | `uda.<name>.type=numeric` | Numbers, billable hours |
| date | `uda.<name>.type=date` | Dates |
| duration | `uda.<name>.type=duration` | Estimated time |

UDAs are classified by source: `[github]` for fields injected by Bugwarrior from issue tracking services, `[extension:<name>]` for fields added by TaskWarrior extensions or hooks, `[custom]` for fields defined by the user via `ww profile uda add`. Extension-classified UDAs are protected from accidental deletion. TWDensity injects `density` and `densitywindow`; taskcheck injects `estimated` and `time_map`.

Management is `ww profile uda list` (all UDAs with source badges), `add` (interactive creation wizard), `remove` (blocked for extension UDAs), `group` (apply a UDA template group), and `perm` (set a sync permission token). Permission tokens are stored in `profiles/<name>/.config/ww-sync-permissions.yaml`: `nosync` excludes a field from GitHub sync push, `private` excludes it from AI context, `noai` excludes it from AI context, and `readonly` makes it pull-only, never pushed.

Urgency is per-profile too, so different contexts can have different priority models. `ww profile urgency` opens an interactive urgency coefficient tuner for `urgency.due.coefficient`, `urgency.priority.coefficient`, `urgency.age.coefficient`, `urgency.project.coefficient`, `urgency.tags.coefficient`, and per-UDA urgency weights; results are written to the profile's `.taskrc`. `ww profile density` is the TWDensity integration: due-date density scoring, where higher density means more tasks due in the window and higher urgency.

### Questions

A question template is a YAML file defining a series of prompts that write to tasks, journal, or ledger.
{: #question-template data-kind="definition" data-name="Question template"}

```yaml
name: standup
description: Daily standup notes
prompts:
  - field: yesterday
    label: "What did you do yesterday?"
    target: journal
    journal: standup
  - field: today
    label: "What will you do today?"
    target: task
    project: standup
  - field: blockers
    label: "Any blockers?"
    target: journal
    journal: standup
```

`q <template>` runs a template with interactive prompts; `ww questions list`, `new`, and `delete` manage them. Templates live in `services/questions/templates/`; per-profile templates in `profiles/<name>/templates/` shadow global templates. Each prompt names a field, a label, and a target — journal, task, or ledger — with the journal name or project the answer goes to.

### Export

Export carries profile data out in three formats, and can cover a whole group at once.
{: #export data-kind="definition" data-name="Export"}

```bash
ww export json          # Full profile export as JSON
ww export csv           # Tasks as CSV
ww export markdown      # Tasks as Markdown table
ww export --group <g>   # Export all profiles in group
```

Export scopes are tasks only, time only, journals only, ledgers only, or all resources. It is implemented in `lib/export-utils.sh`. Output goes to stdout by default; `--output <path>` writes to a file.

### Open questions

#### What are Bat, Fire, and Slingshot?
{: #what-are-bat-fire-and-slingshot data-state="open" data-from="weapon"}

Three weapons are listed as planned with no definition — no description, no command shape, no status beyond the word "Planned". Either they are names waiting for designs, in which case the designs should be recorded before the names are quoted, or they are designs recorded elsewhere, in which case the standard should cite them.

#### What distinguishes `private` from `noai`?
{: #what-distinguishes-private-from-noai data-state="open" data-from="uda"}

The sync permission table gives `private` and `noai` the same effect: "Excluded from AI context". Two tokens with one stated effect is either a redundancy or a distinction the table does not capture — perhaps one governs the browser and the other the CLI, or one governs reading and the other writing. As written, a user cannot choose between them on any stated ground.

#### What happens when a template names a journal or ledger that does not exist?
{: #what-happens-when-a-template-names-a-journal-or-ledger-that-does-not-exist data-state="open" data-from="question-template"}

A prompt targets a journal or a ledger by name. The standard does not say who validates a template, or what happens at run time when the target does not exist — whether the run fails, creates the target, or silently drops the answer. A capture workflow that silently drops an answer is worse than one that fails loudly.

#### Does "all resources" include the stream log?
{: #does-all-resources-include-the-stream-log data-state="open" data-from="export"}

Export scopes are tasks, time, journals, ledgers, or all resources, and `--group` exports all profiles in a group. Neither the standard nor the export section says whether "all" includes `stream.log`, or whether a group export produces one stream or one file per profile. The stream is the system's clock; an export that omits it exports the readings without the record they were read from.
