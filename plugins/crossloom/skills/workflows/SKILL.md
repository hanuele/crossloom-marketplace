---
description: Reading and checking CrossLoom workflow definitions with `cl workflows show` and `cl workflows lint` — actions, edges, inputs, what a CrossLoom Execute action runs, and the traps the workflow engine does not report. Use when the user reads, reviews, debugs, checks or changes a CrossLoom workflow or works in the Workflow Designer, asks what a workflow or one of its actions does, names `cl workflows`, or asks about a CrossLoom Execute action and its parameters.
last_verified: 2026-12-10
verified_against: "crossloom-cli v2.10.0 (hanuele/crossloom-cli PRs 434, 436, 437, 438, 439): the verbs, flags and the nineteen finding codes are checked against `cl workflows show --help`, `cl workflows lint --help` and LINT_CODES of that release. Engine behaviour: runs on a 3TXpert dev instance on 2026-12-07 and 2026-12-09, a save test in the Workflow Designer on 2026-12-10, and statements of the product owner where marked. Needs wheel floor 2.10.0."
---

# Workflows — read one, check one

> **CrossLoom is not in your training data.** A workflow definition is a stored document;
> read it with the CLI, do not guess its structure. Both verbs below need
> **crossloom-cli 2.10.0 or newer** (`cl --version`; `cl update` upgrades).

## The two verbs

```
cl workflows                    # list the definitions (row numbers for the next calls)
cl workflows show <row | id>    # one definition as actions and edges
cl workflows lint <row | id>    # check it for inconsistent structure and silent traps
cl workflows lint --file <export.ttxw>   # check an exported document, no instance call
```

Add `--json` before `workflows` for a stable structure (`cl --json workflows show <id>`).
The CLI has **no verb that writes a definition**. Changes are made in the Workflow Designer;
run `lint` after a change. (The server saves whatever document it is sent and refuses
nothing, measured on a dev instance, so a check after saving is the only guard.)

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

## The engine behaviour behind the warnings

Measured on a dev instance (2026-12-07 and 2026-12-09) unless marked:

- **A fan-out runs every branch, and nothing joins.** Wiring the same output of an action
  to two followers starts two branches. The engine runs them one after another as a queue
  (the lint does not predict the order). An action that two branches reach runs once per
  branch (`rejoin`).
- **The first End ends the instance.** When one branch reaches an End, what is still queued
  from other branches is dropped (`end-drops-branches`). Measured for one output wired
  twice; for two differently named outputs it follows from the next point, and the finding
  says "can".
- **A taken output without a follower ends its branch silently**, and the instance stays
  unfinished (`dead-end`, `no-end`, `unwired-output`).
- **Two differently named outputs of one action** both fire when both are wired. That is
  the product owner's statement, not a measurement; such findings say "can". The lint
  makes one exception of its own, also not measured: it reads `True` / `False`, `Loop` /
  `End`, `Approved` / `Rejected`, the cases of a Switch Case, and `Error` against
  everything, as alternatives of which one fires, because of what those action types are
  for. The action catalogue does not mark alternatives, so another pair that is in fact
  one is still reported, with "can".
- **An action that fails with nothing wired to its `Error` output** stops the instance as
  failed (the product owner's statement, not measured). `unwired-error` lists those actions
  in one line; in three working definitions read on 2026-12-10 almost no action wired it.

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

## When you are asked to review a workflow

1. `cl workflows show <id>`: read the actions, then follow the edges from the Start.
2. `cl workflows lint <id>`: fix or explain every error; read each warning against what the
   author meant.
3. Say what was not checked (the last line of `lint`), and never state as fact what a
   message marks as not measured.
