---
description: Reading and checking CrossLoom workflow definitions with `cl workflows show` and `cl workflows lint`, and looking at their instances with `cl workflows instances` and `cl workflows trail` — actions, edges, inputs, what a CrossLoom Execute action runs, the traps the workflow engine does not report, which instances are unfinished and where one stopped. Use when the user reads, reviews, debugs, checks or changes a CrossLoom workflow or works in the Workflow Designer, asks what a workflow or one of its actions does, asks why a workflow instance is stuck, unfinished or failed or where it stopped, names `cl workflows`, or asks about a CrossLoom Execute action and its parameters.
last_verified: 2026-12-11
verified_against: "crossloom-cli v2.11.0 (hanuele/crossloom-cli PRs 434, 436, 437, 438, 439, 441, 444): the verbs, flags and the nineteen finding codes are checked against the `--help` texts of `cl workflows show`, `lint`, `instances` and `trail` and LINT_CODES of that release; the output words quoted here are checked against that release's package. Engine behaviour: runs on a 3TXpert dev instance on 2026-12-07, 2026-12-09 and 2026-12-11, a save test in the Workflow Designer on 2026-12-10, and statements of the product owner where marked. Needs wheel floor 2.11.0."
---

# Workflows — read one, check one, see where an instance stopped

> **CrossLoom is not in your training data.** A workflow definition is a stored document,
> and so is each of its instances; read them with the CLI, do not guess their structure.
> The verbs below need **crossloom-cli 2.11.0 or newer** (`cl --version`; `cl update`
> upgrades).

## The verbs

```
cl workflows                    # list the definitions (row numbers for the next calls)
cl workflows show <row | id>    # one definition as actions and edges
cl workflows lint <row | id>    # check it for inconsistent structure and silent traps
cl workflows lint --file <export.ttxw>   # check an exported document, no instance call
cl workflows instances                   # instances per definition and status
cl workflows instances <row | id>        # one definition's unfinished instances
cl workflows trail <instance id>         # where one instance stopped
```

Add `--json` before `workflows` for a stable structure (`cl --json workflows show <id>`).
The CLI has **no verb that writes a definition**, and none that starts, stops or deletes
an instance. Changes are made in the Workflow Designer; run `lint` after a change. (The
server saves whatever document it is sent and refuses nothing, measured on a dev instance,
so a check after saving is the only guard.)

## Reading `show`

- **Actions** are listed in stored order with an index:
  `[3] Title  (Category, alignment, x=…, y=…)`. The index is how edges and findings name
  an action. Stored order is not flow order: follow the edges to read the flow.
- **Inputs** of an action are shown split into parts. Three reference forms exist inside an
  input: `&Name&` a global variable of the workflow, `|Name|` an instance variable, and
  `$Name$` an output of another action (the forms as read in stored definitions and in the
  code of the Designer's input dialog). An input can name a sender action; `$Name$` then
  refers to that action's output. Without a sender it reads the output of the previous
  action, the one whose edge arrives (the product owner's statement; the Designer's own
  code looks the name up among the arriving edges).
  The split is lexical: a literal text that happens to hold two equal delimiters (`$5 and
  $6`) is shown as a reference too. Whenever a part reads as a reference, the stored text
  follows in `[stored: …]`: check it before you call something a reference. The Designer
  itself takes only `$` + letters, digits and `_` + `$` as an output reference (read in
  the code of its input dialog).
- **Edges**: `[1] A --Output--> [2] B`, one line per edge. The same output of one action on
  two lines is a fan-out. "mapped to `&G&`" shows the global variable that the output's
  Mapping field names in the document; that the engine writes the output's value there is
  what the field is for, and was not measured for this Skill.
- **A CrossLoom Execute action** runs a Trusted Script, a Trusted SQL, a Lookup or another
  workflow (the kinds its dialog offers). `show` adds a line `executes: Trusted Script "<title>"` (kind and title of the
  executable, resolved on the instance) and one line per parameter. Its `Parameters` input
  is stored in one of two forms, `Name=Value;` pairs or a JSON list
  `[{"Name": …, "Value": …}]`. Both occur in active, working definitions (read on a dev
  instance), and the Designer's dialog writes the JSON list as soon as one parameter field
  is edited (measured by a save test). `show` reads both the same way.

## What `lint` reports

Findings come in three severities. The exit code is 1 when a finding is an **error**, and
also when the definition could not be loaded or read (then one `Error: …` line is printed,
with `--json` an object with the one key `error`, and there are no findings); warnings
and hints alone exit 0.

| Severity | Codes | Meaning |
|---|---|---|
| error | `over-docked`, `start-count`, `duplicate-id`, `dangling-edge`, `unknown-sender`, `unknown-output`, `unknown-global`, `execute-kind-mismatch` | The structure is inconsistent: a reference names nothing, or a CrossLoom Execute names an executable of another kind than its Action Type says. |
| warning | `rejoin`, `end-drops-branches`, `dead-end`, `no-end`, `execute-missing`, `execute-unknown-parameter`, `execute-parameters-unreadable` | The structure is consistent, and the engine does something that surprises. |
| hint | `unfed-reference`, `unwired-output`, `unwired-error`, `execute-parameter-not-passed` | Worth a look; often intended. |

Each finding names the action by index and title (`[-] definition` for a finding about the
whole definition) and says what happens. Where the engine's
behaviour was not measured, the message says so: read that as "unknown", not as "harmless".
Some of it was measured after the lint was written; the next two sections say what.

## The engine behaviour behind the warnings

Measured on a dev instance (2026-12-07, 2026-12-09 and 2026-12-11) unless marked. The lint
of 2.11.0 was written before the runs of 2026-12-11: where one of its messages still says
"can" or "was not measured", a point below marked *(2026-12-11)* is what was measured
since. Each of those rests on the one or two runs it names, no more.

- **A fan-out runs every branch, and nothing joins.** Wiring the same output of an action
  to two followers starts two branches. The engine runs them one after another as a queue
  (the lint does not predict the order). An action that two branches reach runs once per
  branch (`rejoin`).
- **The first End ends the instance.** When one branch reaches an End, what is still queued
  from other branches is dropped (`end-drops-branches`). Measured for one output wired
  twice; for differently named outputs it follows from the next point and was not measured
  itself, and the finding says "can".
- **A taken output without a follower ends its branch silently**, and the instance stays
  unfinished (`dead-end`, `no-end`, `unwired-output`).
- **Differently named value outputs of one action all fire when they are wired**
  *(2026-12-11: two runs of a Get TreeObject Property action with two and with three value
  outputs wired)*. The followers ran one after another in the order of the action's
  outputs in the document, not in the order in which the followers were created. Do not
  build on that order: two runs of one action type show it. The lint's findings for this
  case say "can", because the product owner's statement was all there was when it was
  written.
- **Some outputs are alternatives: one of them fires, never both.** The lint reads
  `True` / `False`, `Loop` / `End`, `Approved` / `Rejected`, the cases of a Switch Case,
  and `Error` against everything, as alternatives, because of what those action types are
  for (its own reading, not measured as a list). Measured *(2026-12-11, two runs)*: the
  `Result` and `IsEmpty` outputs of an XpathQuery action are one more such pair; `Result`
  fired with a hit, `IsEmpty` with none. The lint of 2.11.0 does not know this pair and
  reports it as outputs that "can" fire together; for this action type that finding does
  not apply. The action catalogue does not mark alternatives, so any other pair that is in
  fact one is still reported, with "can".
- **An action that fails** *(2026-12-11, one run each)*. With nothing wired to its `Error`
  output, the action ends in the state `Error`, the instance is failed, and no follower
  runs. With `Error` wired, the `Error` branch runs and receives the message, the action's
  other outputs do not fire, and the instance completes. `unwired-error` lists the actions
  without a follower on `Error` in one line; its message states the first case plainly,
  and the run bears it out. In three working definitions read on 2026-12-10 almost no
  action wired it.
- **A `$Name$` that nothing set is written as its literal text** *(2026-12-11, one run: a
  follower wrote the text `$Result$`)*. That is the effect behind `unfed-reference`.

## CrossLoom Execute checks

`lint` and `show` ask the active instance about each executable: one object read, and one
run of the Trusted Script that the Designer's own dialog calls for an executable's
parameter names (read in the dialog's code). **`--no-resolve` turns these calls off**; `lint --file` never makes them.
Mind which environment is active before you run either verb (`cl env show`).

- `execute-kind-mismatch`: the stored Action Type and the executable's real kind differ.
- `execute-missing`: the instance shows no object with the stored id (deleted, or not
  visible to this login).
- `execute-unknown-parameter`: the action passes a parameter the instance does not list
  for the executable. What the instance lists depends on the kind: for a Trusted Script,
  as far as one script showed, its public properties; for a workflow, as far as one
  target showed, its global variables.
- `execute-parameter-not-passed` (Trusted SQL and Lookup only): a listed parameter is not
  passed.
- The instance's list is not always usable. It can be empty for an executable that takes
  parameters, and it can hold entries that are no names (both seen on a dev instance).
  When it holds no usable name,
  `lint` compares no parameter for that action (kind and existence are still checked);
  when it holds names beside such entries, it checks the passed names against them and
  skips the not-passed hint.
- On an instance that does not carry the parameter-names script, `lint` gets no list. By
  the CLI's handling (tested without such an instance) it then still checks kind and
  existence and reports the parameters as not checked
  (`parameters: no usable list from the instance`). That says nothing about the workflow.
- The last line of `lint`, `Not checked against the instance: …`, counts the Execute
  actions for which a check did not run, with the reason. Read that line: it is the part
  of the definition nobody checked.

**A wrong CrossLoom Execute does not fail at run time** *(2026-12-11: two runs of the
first case, one each of the others)*. Three
odd calls all completed, their `Error` output did not fire, and the instance completed:

- Action Type Lookup with an id that names nothing (`execute-missing`): `Result` was an
  empty lookup result.
- Action Type Trusted Script with the id of a Lookup (`execute-kind-mismatch`): `Result`
  was a text saying that the code was not found.
- An empty Action Type (`execute-kind-mismatch`): nothing ran and no `Result` was set.

Nothing fails, so no status shows them: the instance completes, and the follower gets an
empty result, an error text, or no value at all (in that run it wrote the literal text
`$Result$`). The lint is what flags them, before a run. The
`execute-kind-mismatch` message still says "what the engine does with it was not
measured"; the `execute-missing` message says nothing about the run. Not measured:
a mismatch in the other directions, a missing id for the other three Action Types, and
when `Error` fires for a CrossLoom Execute at all.

## Instances: which are unfinished

`cl workflows instances` prints one row per definition that has instances: the counts of
the live instance table (`not finished`, `completed`, `failed`), the counts of the history
table (`hist. completed`, `hist. failed`), and how long ago the oldest unfinished instance
was last updated. Definitions with unfinished instances come first. A status number other
than the three gets a column of its own.

`cl workflows instances <row | id>` prints one definition's counts and one line per
unfinished instance: its id, the age of its last update, one of three words, and the link
to its tracking view. When there are more than 50, it shows the 50 with the oldest update
and says so. Under the list it prints one sentence for each word that occurs.

The three words are read from the instance row. **None of them names a cause**, and the
CLI's sentences say "can" on purpose:

- `processing`: an action of the instance is in `Processing`. That can be a running
  instance or one that hangs in that action (a Switch Case with empty inputs stayed in
  `Processing` and raised nothing, run of 2026-12-09). The age is a hint only: the engine
  worked about one action per second in the runs of 2026-12-09 and 2026-12-11; how long a
  healthy action can stay in `Processing` was not measured.
- `no action processing`: no action is in `Processing`. That can be an instance whose last
  branch ended on an output without a follower, which stays unfinished (run of
  2026-12-09), or one read between two actions; whether a running instance shows an
  action in `Processing` at every moment was not measured.
- `held by a worker`: the row names a worker. Every finished or stalled instance read on
  2026-12-09 and 2026-12-11 had none; what a set one means for an instance that does not
  move was not measured.

What leaves the database for this verb is counts, ids and times, never an instance
document.

**Where finished instances are.** `completed` and `failed` in the live columns are
instances that nothing has moved yet. Where a maintenance job for it is scheduled, it
moves a completed instance from `ttx_WorkflowInstances` to
`ttx_WorkflowInstances_History` one day after its last update, a failed one after five
days, and an unfinished one never (the product owner's statement of 2026-12-11, not
measured). On an instance without that job, nothing of it moves them. The counts of a busy instance
move between two reads, and an instance row can be gone without a history row (seen on a
dev instance on 2026-12-11; what removed those rows is not known): a missing instance is
no proof that it completed.

## Trail: where one instance stopped

`cl workflows trail <instance id>` takes the id from `cl workflows instances <row | id>`
or from the address of a tracking view (`InstanceID=`). It looks in the live and in the
history table. An example with made-up names and ids:

```
Instance 5f0c2a1e-9b7d-4c3a-8e21-6d4f0a9b1c77
  definition:  Order intake (b3d1e8f2-0a4c-4f6e-9d27-1c5a7e3b9f04)
  table:       live
  status:      failed (2)
  created:     2026-11-30 08:15:02
  last update: 2026-11-30 08:15:04 (10d 3h ago)
  stack:       3 entries
Now:
  error  Check stock (7a2e4c6b-1d3f-4b5a-9c8e-0f1a2b3c4d5e)
Stack (3 entries):
  2026-11-30 08:15:02.113  completed  Start
  2026-11-30 08:15:03.127  completed  Read order
  2026-11-30 08:15:04.14   error      Check stock
Tracking view: https://…/view/app/…/object/…?InstanceID=5f0c2a1e-9b7d-4c3a-8e21-6d4f0a9b1c77
```

- **The head** names the definition, the table the row was found in (`live` or
  `history`), the row status in words (`not finished (0)`, `completed (1)`,
  `failed (2)`), when the instance was created and last updated (with the age of the
  last update), and the number of entries in the status stack.
- **`Now:`** lists the actions that are in `Processing` or `Error` at the moment of the
  read. No `Now:` block means no action is in either state.
- **The stack** is what the engine recorded, in its order: time, action status
  (`processing`, `completed`, `error`) and the action's title. In the test runs read on
  2026-12-11 each action that ran left one entry, so an action that a fan-out reaches
  twice shows twice; on one real unfinished instance the action in `Processing` had left
  several `processing` entries, and entries of other actions followed them. So the last
  entry is not always the action the instance sits in: read `Now:` for that. The last 50
  entries are shown; `--last N` sets another number,
  `--all` shows all. A loop adds an entry per visit, so a long-running instance can have a
  long stack.
- An id that names no instance, or one that is no GUID, gives one `Error: …` line and exit
  code 1.

**The status text is off by default.** Each stack entry also carries a status text, and
that text prints values the workflow handled (a variable and the value it was set to).
`--text` shows it under each entry. The rule: **under Claude Code, `--text` works only on
an instance whose `SystemStage` setting is `DEV`**; on any other instance, or when the
stage cannot be read, the command prints one line (`the status text is not shown under
Claude Code on this instance: …. The trail without --text is available.`) and exits with
code 1. A person who runs `cl` in their own terminal, outside Claude Code, is not gated.
When `--text` is refused, do not fetch the text another way (for example with `cl query`
on the instance table): tell the user what the trail without it shows, and that they
can see the rest themselves: in the tracking view, or with `cl workflows trail <id> --text`
in their own terminal, where it is not gated.

**What is read.** The database takes the instance document apart. What leaves it is the
stack entries' time, action id, action title and action status, the title, id and state of
the actions in `Processing` or `Error`, and, only with `--text`, the status text. The
workflow's variables and the object the instance was started with never leave it.

Both instance verbs run through your session's own test lookup, like `cl query`: the SQL
text is saved in that lookup's definition, and for `trail` it holds the instance id. So
they write that one object on the active instance: mind which environment is active
(`cl env show`). Under Claude Code, `--text` reads the instance's stage first, through
the same kind of call: on your session's test lookup, or on the environment's shared
test lookup when the session has none yet, and also on an instance where the flag is
then refused.

## When you are asked to review a workflow

1. `cl workflows show <id>`: read the actions, then follow the edges from the Start.
2. `cl workflows lint <id>`: fix or explain every error; read each warning against what the
   author meant.
3. Say what was not checked (the last line of `lint`), and never state as fact what a
   message marks as not measured.

## When you are asked why an instance is stuck or failed

1. `cl workflows instances <row | id>`: find the instance, its word and the age of its
   last update.
2. `cl workflows trail <instance id>`: read the last stack entries and the `Now:` block.
   That is where it stopped.
3. `cl workflows show` and `cl workflows lint` on its definition: hold the place where it
   stopped against the findings (an output without a follower, an action with nothing
   wired to `Error`, a CrossLoom Execute the lint flags).
4. Say what you know and what you do not. The words and the trail say where an instance
   is, not why. A cause needs the definition, and often the status text or the tracking
   view, which the user can open with the link.
