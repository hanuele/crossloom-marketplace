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

- **Actions** are listed in stored order with an index: `[3] Title  (Category, alignment, x, y)`.
  The index is how edges and findings name an action. Stored order is creation order, not
  flow order: follow the edges to read the flow.
- **Inputs** of an action are shown parsed. Three reference forms exist inside an input:
  `&Name&` a global variable of the workflow, `|Name|` an instance variable, and `$Name$` an
  output of another action. When the input names a sender, `$Name$` is read from that
  action. Without a sender it reads the output of the previous action, the one whose edge
  arrives (the product owner's statement; the Designer's own code looks the name up among
  the arriving edges).
- **Edges**: `[1] A --Output--> [2] B`. One edge per wired output. "mapped to `&G&`" means
  the output's value is also written to that global variable.
- **A CrossLoom Execute action** runs a Trusted Script, a Trusted SQL, a Lookup or another
  workflow. `show` adds a line `executes: Trusted Script "<title>"` (kind and title of the
  executable, resolved on the instance) and one line per parameter. Its `Parameters` input
  is stored in one of two forms, `Name=Value;` pairs or a JSON list
  `[{"Name": …, "Value": …}]`; both run, and the Designer's dialog writes the JSON list as
  soon as one parameter field is edited (measured by a save test). `show` reads both the
  same way.

## What `lint` reports

Findings come in three severities; the exit code is 1 only when there is an **error**.

| Severity | Codes | Meaning |
|---|---|---|
| error | `over-docked`, `start-count`, `duplicate-id`, `dangling-edge`, `unknown-sender`, `unknown-output`, `unknown-global`, `execute-kind-mismatch` | The structure is inconsistent: a reference names nothing, or a CrossLoom Execute names an executable of another kind than its Action Type says. |
| warning | `rejoin`, `end-drops-branches`, `dead-end`, `no-end`, `execute-missing`, `execute-unknown-parameter`, `execute-parameters-unreadable` | The structure is consistent, and the engine does something that surprises. |
| hint | `unfed-reference`, `unwired-output`, `unwired-error`, `execute-parameter-not-passed` | Worth a look; often intended. |

Each finding names the action by index and title and says what happens. Where the engine's
behaviour was not measured, the message says so: read that as "unknown", not as "harmless".

## The engine behaviour behind the warnings

Measured on a dev instance (2026-12-07 and 2026-12-09) unless marked:

- **A fan-out is real parallel work, and nothing joins.** Wiring the same output of an
  action to two followers starts two branches. The engine runs them as a queue. An action
  that two branches reach runs once per branch (`rejoin`).
- **The first End ends the instance.** When one branch reaches an End, what is still queued
  from other branches is dropped (`end-drops-branches`).
- **A taken output without a follower ends its branch silently**, and the instance stays
  unfinished (`dead-end`, `no-end`, `unwired-output`).
- **Two differently named outputs of one action** both fire when both are wired, unless they
  are alternatives of which the engine takes one (`True` / `False`, `Loop` / `End`,
  `Approved` / `Rejected`, the cases of a Switch Case, and `Error` against everything). That
  they both fire is the product owner's statement, not a measurement; such findings say
  "can".
- **An action that fails with nothing wired to its `Error` output** stops the instance as
  failed (the product owner's statement, not measured). `unwired-error` lists those actions
  in one line; in three working definitions read on 2026-12-10 almost no action wired it.

## CrossLoom Execute checks

`lint` and `show` ask the instance about each executable: one object read and one call of
the Designer's own parameter helper per executable. **`--no-resolve` turns these calls
off**; `lint --file` never makes them. Mind which environment is active before you run
either verb (`cl env show`).

- `execute-kind-mismatch`: the stored Action Type and the executable's real kind differ.
- `execute-missing`: the instance shows no object with the stored id (deleted, or not
  visible to this login).
- `execute-unknown-parameter`: the action passes a parameter the instance does not list
  for the executable. What the instance lists depends on the kind: for a Trusted Script,
  as far as one script showed, its public properties; for a workflow, the target's global
  variables.
- `execute-parameter-not-passed` (Trusted SQL and Lookup only): a listed parameter is not
  passed.
- The instance's list is not always usable: it can be empty for an executable that takes
  parameters, and it can hold entries that are no names. `lint` then compares nothing and
  says so in its last line, `Not checked against the instance: …`. Read that line: it is
  the part of the definition nobody checked.

## When you are asked to review a workflow

1. `cl workflows show <id>`: read the actions, then follow the edges from the Start.
2. `cl workflows lint <id>`: fix or explain every error; read each warning against what the
   author meant.
3. Say what was not checked (the last line of `lint`), and never state as fact what a
   message marks as not measured.
