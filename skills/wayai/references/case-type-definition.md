# Case type definition (`type.json`)

What a case type's `type.json` may hold, and how a case runs the plan it describes. Pulling,
diffing and pushing the folder are in [Case types as files](cases.md#case-types-as-files); working
one case is the operator skill, `wayai-cases`
([full text](https://github.com/wayai-pro/wayai-skill/blob/main/skills/wayai-cases/SKILL.md)).

## The file

`type.json` is one JSON object with two keys, nothing else:

- `name`: the type's name, 1 to 200 characters. It renames the type when the draft is published.
- `definition`: the plan (below). A published version's definition never changes: a change is the
  type's next version, which only new cases open on.

`type pull` writes the definition with every default filled in. When you write one, leave out any
field that has a default and it takes it. **Every object refuses a key it does not name**, so a
misspelled field is an error, never ignored.

`type push` checks the definition before it sends anything and names the first rule it breaks,
with where (`phase_dependency_cycle at type_phases.kickoff`); fix it and push again. Package
problems are all reported at once. The space then checks what only it can: every team the
definition names is an active team of the space (`team_unknown`), and the version and package
revision the folder was pulled at.

### An example

A kickoff phase whose work plan feeds a report, delivered with its spreadsheet in one set:

```json
{
  "name": "Regulatory report",
  "definition": {
    "type_party_roles": [{ "code": "client", "name": "Client", "required": true }],
    "type_outcomes": [{ "code": "delivered", "name": "Delivered" }],
    "attributes": {
      "type": "object",
      "properties": {
        "city": { "type": "string", "title": "City" },
        "contract_start": { "type": "string", "format": "date", "title": "Contract start" }
      },
      "required": ["city"]
    },
    "type_phases": [
      {
        "code": "kickoff",
        "folder": "01-kickoff",
        "name": "Kickoff",
        "depends_on": [],
        "phase_inputs": [
          { "key": "client-data", "name": "Client data", "origin": "received", "document_type": "Data request" }
        ],
        "phase_outputs": [
          {
            "code": "workplan",
            "document_type": "Work plan",
            "file_paths": ["01-kickoff/workplan.md"],
            "output_items": [
              { "code": "scope", "title": "Scope", "item_requirements": { "inputs": ["client-data"] } }
            ]
          }
        ]
      },
      {
        "code": "report_1",
        "folder": "02-report-1",
        "name": "Report 1",
        "depends_on": ["kickoff"],
        "joint_delivery": true,
        "review_mode": "edit",
        "phase_inputs": [
          { "key": "workplan", "name": "Approved work plan", "origin": "previous_output", "document_type": "Work plan" }
        ],
        "phase_outputs": [
          {
            "code": "report",
            "document_type": "Report",
            "executive_approval": true,
            "file_paths": ["02-report-1/report.md"],
            "output_items": [
              {
                "code": "findings",
                "title": "Findings",
                "task": "draft_findings",
                "item_requirements": { "inputs": ["workplan"], "calculations": ["total_cost"] }
              }
            ]
          },
          {
            "code": "model",
            "document_type": "Cost model",
            "format": "file",
            "position": 1,
            "label": "Annex I",
            "file_paths": ["02-report-1/model.xlsx"]
          }
        ],
        "type_tasks": [{ "code": "draft_findings", "name": "Draft the findings", "output": "report" }]
      }
    ]
  }
}
```

With a package, each required item (`scope`, `findings`) also needs its instruction file
([The package](#the-package)).

## The fields

"Required" marks a field with no default. A **code** is lowercase letters and digits joined by
single underscores (`total_cost`), at most 64 characters; the other patterns are given where they
apply. A team is named by its id, and must be an active team of the space.

### The definition

| Field | Type | Default | Rules |
|-------|------|---------|-------|
| `type_phases` | array of [phases](#phase) | required | 1 to 50 |
| `type_party_roles` | array of [party roles](#party-role-and-outcome) | `[]` | at most 50, codes unique |
| `type_outcomes` | array of [outcomes](#party-role-and-outcome) | `[]` | at most 50, codes unique |
| `attributes` | [the case attributes' schema](#case-attributes) | `{ "type": "object" }` (no fields) | |

### Party role and outcome

A **party role** is a role a case's parties take (a client, a counterparty). An **outcome** is a way
a case can close.

| Field | Type | Default | Rules |
|-------|------|---------|-------|
| `code` | code | required | |
| `name` | text | required | 1 to 200 characters |
| `required` (role only) | boolean | `false` | a case opens with a party in it |
| `multiple` (role only) | boolean | `false` | more than one party may take it |

### Phase

| Field | Type | Default | Rules |
|-------|------|---------|-------|
| `code` | text | required | lowercase letters, digits and `_`; unique |
| `folder` | text | required | two digits, a dash, then lowercase letters, digits and dashes (`02-report-1`); unique, and so are its two digits, which order the phases. The case's files for the phase live under it |
| `name` | text | required | 1 to 200 characters |
| `depends_on` | array of phase codes | required (`[]` for none) | at most 50; no unknown phase, no self, no cycle ([Phases](#phases)) |
| `expected_documents` | text | `""` | at most 2,000 characters |
| `optional` | boolean | `false` | a person may dispense it |
| `on_demand` | boolean | `false` | starts not activated; a person activates it |
| `joint_delivery` | boolean | `false` | its outputs are delivered together ([Deliveries](#outputs-and-deliveries)) |
| `review_mode` | `none`, `edit`, `conduct`, `team` | `conduct` | who signs off a delivery ([Sign-off](#sign-off-approval-and-return)) |
| `review_team_id` | team id or `null` | `null` | set in `team` mode, and only there |
| `case_inputs_allowed` | boolean | `false` | a case may add inputs of its own to the phase |
| `phase_outputs` | array of [outputs](#output) | `[]` | at most 30 |
| `phase_inputs` | array of [inputs](#input) | `[]` | at most 50, keys unique in the phase |
| `type_tasks` | array of [tasks](#task) | `[]` | at most 100, codes unique in the phase |
| `agenda_groups` | array of [agenda groups](#agenda-group-and-decision) | `[]` | at most 20, codes unique in the phase |

A phase with no output and no required task is refused (`phase_without_work`): it could never be
delivered.

### Output

An output is one piece the phase delivers: a document or a file.

| Field | Type | Default | Rules |
|-------|------|---------|-------|
| `code` | code | required | unique in the phase |
| `document_type` | text | required | 1 to 200 characters; unique in the phase, letter case ignored. An input of the same document type can link it ([Inputs](#inputs)) |
| `format` | `document`, `file` | `document` | `document`: Markdown, rendered to PDF and Word at delivery. `file` (a spreadsheet, a PDF, a drawing): kept as it came, never rendered |
| `file_paths` | array of paths | required | 1 to 10 paths under the phase's folder: a file, or for a document a folder of chapters (ending in `/`). Each segment starts with a letter or digit, then letters, digits, `.`, `-`, `_`; at most 8 segments and 256 characters. The same path under `conf/` is the confidential copy. No two paths of the version may overlap, and none may lie in a phase's `received/` or `external/` |
| `required` | boolean | `true` | the phase waits for it |
| `executive_approval` | boolean | `false` | its delivery needs an approval ([Sign-off](#sign-off-approval-and-return)) |
| `position` | integer 0 to 9,999 | `0` | its place in the phase's set |
| `label` | text or `null` | `null` | at most 100 characters: how it is shown in the set (`Annex I`) |
| `case_items_allowed` | boolean | `false` | a case may add items of its own; documents only |
| `approving_team_ids` | array of team ids | `[]` | at most 20, no repeats: only their Approve holders approve its delivery (none: any holder of the Approve right on the case). In a joint phase every output names the same teams |
| `output_items` | array of [items](#item) | `[]` | at most 200; documents only |

A file output carries a `.yaml` beside it (the same path with `.yaml` for its extension) for its
title, confidentiality and correction reason; that path counts as the output's too, so no other
output may bind it.

`approving_team_ids` names who approves the output's delivery at its approval step
([Sign-off](#sign-off-approval-and-return)): a person holding the Approve right through one of these
teams; none listed, any holder of the Approve right on the case. It also routes the approval a
deviation from an item's [playbook](#item) needs in external review, when the playbook names no
escalation team.

### Item

An item is one section of a document output, which the document anchors as `## Title {#code}`.

| Field | Type | Default | Rules |
|-------|------|---------|-------|
| `code` | code | required | unique in the phase, across its outputs |
| `title` | text | required | 1 to 200 characters |
| `grouping` | boolean | `false` | a heading over the items after it, with no text of its own |
| `required` | boolean | `true` | the document must hold it |
| `waivable` | boolean | `true` | a person may dispense a required item on a case |
| `task` | task code or `null` | `null` | the phase's task that writes it |
| `legal_basis` | text or `null` | `null` | at most 2,000 characters |
| `template_mode` | `guide`, `fixed` | `guide` | `guide`: written from its template; `fixed`: its text is `fixed_text`, and a delivery must keep it unchanged |
| `fixed_text` | text or `null` | `null` | in `fixed` mode, and only there: at most 16 Ki characters, with no heading, no HTML comment and no `{{fill:`. A grouping item is never fixed |
| `item_requirements.inputs` | array of input keys | `[]` | at most 50: the phase's inputs the item must cite |
| `item_requirements.calculations` | array of names | `[]` | at most 50, each a lowercase letter then lowercase letters, digits, `_`: names in the case's `analysis/results.csv` the item must cite |
| `item_requirements.decisions` | array of decision codes | `[]` | at most 50: agenda decisions the item must cite; each one of the version's, unless an agenda group takes a case's own decisions |
| `item_links.depends_on` | array of items | `[]` | at most 50: an item of this phase by its code, or of another phase as `<folder>/<code>`; never itself, no repeats. Cycles are allowed |
| `item_links.reflects` | `"all"` or `null` | `null` | the item reflects every other item of its output |
| `playbook` | object | absent | how the item is negotiated in external review: `stance` (`fixed`, `negotiable`, `free`; default `negotiable`), `presence` (`required`, `prohibited`, `optional`; default `required`), `missing_instruction`, `fallbacks` (at most 5, each `text`, `when_to_use`, `requires_approval`), `examples` (at most 10, each `kind` `acceptable` or `unacceptable` and `text`), `external_comment_template`, `internal_note`, `escalation_team_id`. A grouping item holds none; a fixed item's is stance `fixed` with no fallbacks. Pulling or pushing a type with one takes a CLI released with this support |

A submit checks that each item cites what its `item_requirements` name. Graph review pairs items
by their `task` and `item_links`, and by what their text cites (calculations, decisions, input
passages, other items), whatever the requirements say
([Graph review](https://github.com/wayai-pro/wayai-skill/blob/main/skills/wayai-cases/SKILL.md#graph-review)).

### Input

An input is evidence the phase works from, cited in its documents as `[[key@v1#L3-L4|label]]`.

| Field | Type | Default | Rules |
|-------|------|---------|-------|
| `key` | text | required | lowercase letters and digits joined by single dashes (`client-data`), at most 64 characters |
| `name` | text | required | 1 to 200 characters |
| `origin` | `collection`, `previous_output`, `received` | required | what it links ([Inputs](#inputs)) |
| `document_type` | text or `null` | `null` | at most 200 characters: when set, only a source of this type links it |
| `required` | boolean | `true` | a delivery waits for its link |

### Task

| Field | Type | Default | Rules |
|-------|------|---------|-------|
| `code` | code | required | unique in the phase |
| `name` | text | required | 1 to 200 characters |
| `required` | boolean | `false` | the phase waits for it. A linked task takes its link's `required` instead |
| `output` | output code or `null` | `null` | completes when that output is published or dispensed |
| `input` | input key or `null` | `null` | completes when that input is linked or dispensed |
| `agenda_group` | group code or `null` | `null` | completes while that group is approved or dispensed |
| `depends_on` | array of task codes | `[]` | at most 50, tasks of the same phase; no self, no cycle |

A task links at most one of `output`, `input` and `agenda_group`. An unlinked task is completed by
a person.

### Agenda group and decision

An agenda group is a set of decisions its teams approve together, cited in documents as
`[[decision:code|label]]`.

| Field | Type | Default | Rules |
|-------|------|---------|-------|
| `code` | text | required | lowercase letters and digits joined by single dashes; unique in the phase |
| `name` | text | required | 1 to 200 characters |
| `approving_team_ids` | array of team ids | `[]` | at least 1 (`approving_teams_missing`), at most 20, no repeats: their Approve holders approve and dispense it |
| `quorum` | `one`, `all` | `one` | `one`: an approver from any of its teams; `all`: one from each |
| `required` | boolean | `true` | needs a required output in its phase or a task linked to it (`agenda_group_unbound`) |
| `confidential` | boolean | `false` | marks the group and what depends on it confidential |
| `case_decisions_allowed` | boolean | `false` | a case may add decisions of its own |
| `agenda_decisions` | array of decisions | `[]` | at most 100; at least one unless it takes a case's own |

A decision: `code` (a lowercase letter then lowercase letters, digits, `_`; unique across the
version), `question` (1 to 1,000 characters), `why` (at most 2,000; default `""`), `type`
(`percent`, `currency`, `number`, `date`, `choice`, `yes_no`, `text`), `decimals` (0 to 6, numeric
types only; percent and currency default to 2), `unit` (at most 50), `min` and `max` (numeric types
only, `min` at most `max`), `options` (`choice` only, 2 to 50, each `code`, `name` and an optional
`effect`, `calc:<name>`), `required` (default `true`).

### Case attributes

`attributes` is a JSON Schema for each case's custom fields, in a subset:

- `{ "type": "object", "properties": { … }, "required": [ … ] }`, nothing else at the top.
- Each property's key is a lowercase letter then lowercase letters, digits and `_`, at most 64
  characters; at most 100 properties.
- A property holds `type` (`string`, `number`, `integer`, `boolean`), `title` (at most 200),
  `description` (at most 2,000), `enum` (1 to 100 options, each text of at most 200 or a number)
  and `format: "date"` (a string, `YYYY-MM-DD`). It needs `type` or `enum`; an option must fit its
  `type`; `required` names only its properties.

A case is opened with values that fit the schema, at most 16 Ki characters of JSON in all. On an
open case, a person with Conduct changes them in the web app, with a reason. A field a later version
adds never reaches a case opened on an earlier one.

## How a case runs the plan

### Phases

A phase is, in this order:

1. **delivered** from the first moment every requirement held: released, activated if on demand,
   every required output published or dispensed, every required task completed, and, with no
   required output, one output published (a phase with no outputs is delivered by its required
   tasks). It stays delivered.
2. **dispensed** by a person, or by the case's closing, which dispenses every phase still pending
   except an on-demand one never activated.
3. **not activated**: on demand and not activated. It waits for nobody and holds back nobody.
4. **waiting** while a phase in its `depends_on` is neither delivered, dispensed nor not activated.
5. **in progress** otherwise.

- **Dependencies hold a phase back.** A delivery of a waiting phase is refused (`phase_waiting`),
  and so is one of a not-activated or dispensed phase. They also decide what its
  `previous_output` inputs may link: an output of a phase it depends on, directly or through
  others ([Inputs](#inputs)). A phase may depend on up to 50 others.
- **Initial activation:** every phase that is not `on_demand` is released as soon as its
  dependencies are delivered, dispensed or not activated, so a phase with `depends_on: []` is in
  progress from the case's opening. An `on_demand` phase starts not activated until a person with
  Conduct activates it, once, with a reason; it cannot be deactivated, and is refused once a phase
  depending on it is delivered. Nothing else in a type sets which phases start active.
- **Dispensing a phase** is a person's (Conduct, with a reason), for an `optional` phase or an
  activated on-demand one. Any other phase is never dispensed but by the case's closing.

### Outputs and deliveries

A delivery freezes the outputs' files at submit; a person submits it in the web app.

- **Without `joint_delivery`**, each output is delivered on its own: one submission per output,
  one open at a time per output.
- **With `joint_delivery`**, one submission takes every output of the phase that holds a document
  and is not dispensed, approved together, all or nothing; one is open at a time per phase. A
  required output with no file and no published version refuses it (`piece_missing`). A report
  and its spreadsheet go in one delivery this way ([the example](#an-example)).
- A document output is rendered to PDF and Word, each with a verification mark, and published with
  the CSVs of `analysis/` its front matter names (`data: results.csv`). A file output is kept and
  published as it came.
- **Codes and document types:** an output's `code` names it in the folder's paths, the package
  (`instructions/<folder>/outputs/<code>.md`) and citations (`[[doc:<code>#<item>|label]]`); its
  `document_type` is the document's title in the skeleton and what an input's `document_type`
  matches.
- Once an output is published, a new version of it is a correction: a new submission naming the
  published one, with a reason.

### Inputs

| Origin | Links | Who links it |
|--------|-------|--------------|
| `collection` | A document of the space's collection | A person, in the web app |
| `previous_output` | The current published version of an output of a phase this phase depends on (directly or through others), whose `document_type` matches | The case's agent (`wayai cases link`) or a person |
| `received` | A document a party sent, registered in any phase of the case (`wayai cases received add`), whose type matches | The case's agent (`wayai cases link`) or a person |

- **Document types match** with letter case and outer spaces ignored. An input with no
  `document_type` takes a source of any type.
- **`received add --type` takes any text** of 1 to 100 characters: no list is checked at
  registration. Only linking compares it, so register a document under the exact
  `document_type` of the input it will feed.
- **An unlinked required input blocks submit** (`input_unlinked`), unless a person dispenses it.
  An optional input does not, and neither does a linked input no document cites (a warning). A
  document citing an input that is not linked is refused (`citation_input_unlinked`), whatever
  `required` says. A linked source with a newer version waits for a person's decision
  (`input_version_undecided`).
- How an agent links, cites and reads its inputs is the operator skill's
  ([Work commands](https://github.com/wayai-pro/wayai-skill/blob/main/skills/wayai-cases/SKILL.md#work-commands)).

### Sign-off, approval and return

Who holds Edit, Conduct and the Approve right on a case is the space's teams', set in the web app,
not the type's. A delivery goes through at most three steps, each one decision on the whole set:

1. **Sign-off**, unless `review_mode` is `none`: `edit`, anyone with Edit on the case; `conduct`
   (the default), anyone with Conduct; `team`, anyone with Edit holding a seat on
   `review_team_id`. The person who submitted never signs off their own delivery.
2. **Approval**, when any of the set's outputs has `executive_approval`: a holder of the Approve
   right on the case approves, which publishes it; when the output names `approving_team_ids`,
   only someone holding the Approve right through one of those teams. An author of the work may
   approve it; the approval is marked as their own work.
3. Otherwise, **publication** by anyone with Conduct.

- **One sign-off per delivery.** A type cannot ask for two sign-offs, or for approvals from several
  teams, on one delivery. Several teams approve together only an agenda group's decisions
  (`quorum: all`).
- **A delivery can be returned after sign-off**: at the approval or publication step, whoever may
  take that step returns it, with a comment, and the case's agent reads why. Once published it is
  not returned; it is corrected.
- A push that changes a file an open delivery froze, or its phase's required agenda group going back
  into review, ends that delivery (stale): submit again.

### Tasks

A type's tasks are its phases' `type_tasks`, with their instructions in the package
(`instructions/<folder>/tasks/<code>.md`).

- **No relative deadlines and no recurrence.** A type holds neither. A phase's due date (set by
  Conduct) and a task's due date and owner (set by Edit) are calendar dates set on each case, and
  a phase or task is late while open past its date.
- A task's `depends_on` only informs: it shows waiting, and can still be completed.
- A case may add tasks of its own (Edit) to a phase not yet delivered or dispensed.

### Skeleton placeholders

`wayai cases skeleton` starts a phase's documents from its items: each `guide` item from its
template (`templates/<folder>/<item code>.md`), each `fixed` item from its `fixed_text`.

- In a template, `{{name}}` (or `{{name: a hint}}`) is filled with the case's attribute of that key
  when its value is text or a number. Anything else, a missing value or a boolean, is written as
  `{{fill: name}}`.
- `{{fill: …}}` marks text still to write; a delivery still holding one is refused
  (`item_fill_left`). An item with no template is written as `{{fill: <its title>}}`.

The rest of `skeleton` is the operator skill's
([Work commands](https://github.com/wayai-pro/wayai-skill/blob/main/skills/wayai-cases/SKILL.md#work-commands)).

## The package

Beside `type.json`, the folder's four package folders. A type's skills
(`instructions/skills/`) and linked organization skills (`instructions/org/`) are in
[A type's skills](cases.md#a-types-skills) and
[Organization skills on a type](cases.md#organization-skills-on-a-type).

| Path | Holds |
|------|-------|
| `instructions/case.md` | The case's instructions |
| `instructions/<folder>/phase.md` | A phase's instructions |
| `instructions/<folder>/tasks/<code>.md` | A task's: front matter `executor: agent` or `executor: person`, and sections Objective, Inputs, Steps, Output, Acceptance |
| `instructions/<folder>/items/<code>.md` | An item's: sections Content, Steps, Acceptance. Every required item that is not a grouping needs one |
| `instructions/<folder>/{outputs,inputs,agenda}/<code>.md` | An output's, an input's (by key) or an agenda group's |
| `instructions/figures/<image>`, `templates/figures/<image>` | PNG or JPEG images |
| `templates/<folder>/<item code>.md` | A `guide` item's template (never a `fixed` item's) |
| `tools/…` | Scripts and data: `.py`, `.r`, `.sql`, `.js`, `.mjs`, `.sh`, `.json`, `.yaml`, `.yml`, `.csv`, `.txt`, `.md` |
| `sources/…` | Reference material: `.md`, `.txt`, `.csv`, `.json`, `.yaml`, `.yml`, PNG or JPEG |

- Each path names a phase folder and a code the definition holds (`package_phase_unknown`,
  `package_code_unknown`). Markdown is never blank; text is UTF-8; an image's bytes are its format.
- A section is a Markdown heading of that name, any level, letter case ignored.
- **Confidential:** a confidential agenda group's instruction, the instructions of the tasks linked
  to it, and those tasks' items' instructions and templates are marked, by the definition alone.
- A type with no package at all is taken, with none of these requirements.

### Tools and checks

- **WayAI never runs a tool.** `tools/` is delivered read-only to each case's clone, where the
  case's agent may run it as its instructions say
  ([Work commands](https://github.com/wayai-pro/wayai-skill/blob/main/skills/wayai-cases/SKILL.md#work-commands)).
- **No custom checks.** The checks a submit runs are WayAI's fixed set (cited inputs, decisions and
  figures, items present, fixed texts unchanged, no `{{fill:` left, and the rest
  `wayai cases check` reports); a type adds none. What a type can make checkable is what its items
  require: a tool that writes `analysis/results.csv` (a `name` and a `value` column) gives figures
  an item cites as `[[calc:<name>|label]]`, and a cited figure whose label is not the file's value,
  rounded as written, refuses the submit.

## Limits

**The definition.** At most 256 Ki characters of JSON with every default filled in, and 2,000
rows (`definition_too_large`). Rows count: 1, each party role and outcome, and per phase 1, each
`depends_on` entry and each input; per task 1 and each `depends_on` entry; per agenda group 1,
each team and each decision; per output 1; per item 1, each requirement, each `item_links` entry
(`reflects` counts 1), and a playbook 1 plus its fallbacks and examples. Items dominate: 22 phases
in a chain, one of them depending on 9, take about 50 rows before their outputs, inputs and items.

**The package.** At most 500 files, 20 MiB in all, 4 MiB of text together, 1 MiB per image; a path
at most 200 characters and 8 levels, each segment starting with a letter or digit then letters,
digits, `.`, `-`, `_`, and no two paths one file when letter case is ignored
(`case_package_invalid`, naming every problem).

**The space.** At most 200 types, 200 versions per type and 200 package revisions per version;
every published definition of the space together at most 16 Mi characters, its drafts' too, and
100,000 package files.

**`review_too_large`** is not a limit on the type: it refuses one graph review of a running case,
past what the review may read — by the platform's defaults, 2,000 file reads (each document at
each revision it compares), 16 MiB of their bytes and 20,000 item pairs (the platform may set
others). Pairs grow with items that share a connection: items whose text cites one calculation
or decision, or that share a task, pair as about N²/2 (one output's 200 items all citing one
calculation make 19,900). Phase dependencies make no pairs
([Graph review](https://github.com/wayai-pro/wayai-skill/blob/main/skills/wayai-cases/SKILL.md#graph-review)).
