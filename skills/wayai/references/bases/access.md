# Access dimensions (`x-access`)

Open this when records in a base must reach only some of the people, hubs and agents that use it:
a school whose teachers see only their own classes, a company whose regions see only their own
accounts. Concepts for the rest of the Data surface are in [README.md](README.md).

A record type names one of its fields in `x-access`, and the organization's **access dimension**
that field holds a value of (`class`, holding `6A`, `7A`, …). People, hubs and agents are assigned
the values they may read and write. A hub agent's call through a toolset then reaches only the
records whose value is in its set.

> [!IMPORTANT]
> **Declare `enforce` once values are assigned.** A record type in `enforce` is filtered, and its whole
> base refuses what [an enforcing base refuses](#what-an-enforcing-base-refuses). Before you declare it:
>
> - **Assign values first.** Under `enforce`, a hub or a person with no values reaches nothing on the
>   type, and neither does an assignment that leaves the type's dimension out; an agent with no values
>   narrows nothing ([Who sets each layer](#who-sets-each-layer)). Give every record a value too: one
>   without is reached only by a set holding `*`. [`wayai access explain`](#wayai-access-explain) shows
>   what a set reaches.
> - **One enforcing type changes its whole base.** Every call bound to a toolset there is refused
>   file writes, and `batch` runs each operation under the call's set ([`batch` under an access set](#batch-under-an-access-set)). A [query Action](toolsets.md#query-actions) reads each type as a `list` tool does
>   ([Query Actions under an access set](#query-actions-under-an-access-set)), save a
>   [privileged query Action](toolsets.md#privileged-query-actions), which reads every record and answers only the scalars
>   it declares. Such a type serves file reads only as
>   its person entries allow. If that base's toolsets need file writes, keep the
>   types you enforce in a separate base.
> - **Enforce holds only calls bound to a toolset.** Organization members in the console or the
>   `wayai records` and `wayai bases` commands, and base API tokens not bound to a toolset, reach the base
>   unfiltered ([Limits](#limits)), save a download URL on a base with a type whose
>   [person entries](#person-entries) are in `enforce` (but of a [shared file type](#shared-file-types)).
>
> **`report` is for adding `x-access` to a type that already has live users**: it hides and refuses
> nothing, and only counts what `enforce` would ([Report mode](#report-mode)). Declare `report`, assign
> values, give every record a value, then switch. **The undo is switching the type back to `report`**,
> which stops its filtering and refusals at once. An `x-access` a record type already held before
> declarations were checked takes effect as it is stored: `wayai pull bases/<base>` shows each type's
> declaration.

## Table of Contents
- [How it fits together](#how-it-fits-together)
- [Declaring `x-access` on a record type](#declaring-x-access-on-a-record-type)
- [Customer-facing calls](#customer-facing-calls)
- [Dimensions and values](#dimensions-and-values)
- [Assigning values](#assigning-values)
- [How a turn's set is formed](#how-a-turns-set-is-formed)
- [What an enforcing base refuses](#what-an-enforcing-base-refuses)
  - [`batch` under an access set](#batch-under-an-access-set)
  - [Query Actions under an access set](#query-actions-under-an-access-set)
- [Report mode](#report-mode)
- [`wayai access explain`](#wayai-access-explain)
- [Limits](#limits)

## How it fits together

| Piece | Where it lives | Who sets it |
|---|---|---|
| The rule: which field of a record type holds which dimension | The record type's schema (`x-access`), so it goes through preview → promote | Whoever edits the base's config |
| The dimensions and their values | The organization (`wayai dimensions`, or Settings → Organization → Access) | Organization admins |
| Who may use which values: org members, hubs, hub admins, team members, hub users, agents | WayAI, beside each of them | Organization admins and hub admins ([below](#assigning-values)) |

A base holds no people: WayAI works out each call's set from the assignments and sends it with the
call. The base only compares the set with each record's value.

## Declaring `x-access` on a record type

`x-access` is a list at the root of the schema. A dimension entry names a field, a dimension and a mode
(a list may also hold [person entries](#person-entries) and `{ shared: true }`):

```yaml
# record-types/attendance.yaml
id: attendance
name: Attendance
json_schema:
  type: object
  properties:
    student_id: { type: string }
    class: { type: string }        # holds a value id of the "class" dimension, such as "7A"
    present: { type: boolean }
  required: [student_id, class]
  x-access:
    - { field: class, dimension: class, mode: enforce }
sources: []
```

- `field` — a top-level property of the record type declared `{ "type": "string" }`, or a list of strings (`{ "type": "array", "items": { "type": "string" } }`; see [List fields](#list-fields)). Values are matched as text, so a field of any other type is refused.
- `dimension` — the id of one of the organization's dimensions: ASCII letters, digits, `_` or `-`, starting with a letter or digit, as every dimension id is. The base cannot check it against the organization's list: a misspelled dimension is accepted, and once enforced it reaches nothing.
- `mode` — `enforce` (filters the type and turns on [the refusals](#what-an-enforcing-base-refuses); switch back to `report` to undo) or `report` (counts what enforce would hide or refuse, and changes nothing; [Report mode](#report-mode)), for a type that already has live users.
- **Several entries combine with AND**: a record is reached only when every entry's field holds a value the set has for that entry's dimension. Within one dimension, the set's values combine with OR. A dimension may appear in only one entry of a record type, so it filters one field.
- **A record with no value** in the field is reached only by a set holding `*` for that dimension.

### List fields

A dimension entry may name a field that holds a list of value ids, for a record that belongs to several
values at once (a lesson shared by classes `7A` and `7B`):

```yaml
properties:
  classes: { type: array, items: { type: string } }   # ["7A", "7B"]
x-access:
  - { field: classes, dimension: class, mode: enforce }
```

- **Reads**: a record is reached when **any one** of its list's values is one the set reads. An empty
  list, like a missing field, is no value: reached only by a set holding `*`.
- **Writes**: **every** value of the list must be one the set writes: the new list on a create, both
  the current list and the new one on an update, the current list on a delete. An empty or missing
  list is written only by a set holding `*`.
- **Query Actions**: a [query Action](toolsets.md#query-actions) reads the type as a `list` does, held to
  the list's values as above.

**Checked at config write and at promotion.** The list must be non-empty and each entry well formed
(no other keys) — a dimension entry, a [person entry](#person-entries) or `{ shared: true }`; the
record type must be native (`sources: []`), since a source-backed type's rows are
upstream, where nothing filters them; the one declaration it may hold is
[`{ shared: true }` alone](#a-shared-source-backed-type), which filters nothing. A refused write answers
`Invalid x-access`, listing each problem. A promotion is refused for any of them, including one
production already holds. `x-access` promotes like any other schema key.

**What a push reports.** `wayai push bases/<base>` warns, without refusing anything, for each toolset
that will stop serving some of its tools once a type enforces: its file write tools
([`access-enforcement`](toolsets.md#tool-design-warnings-at-push)); and, once a type declares a person
entry, its file read tools too (file reads then served only as
[person entries](#person-entries) allow, the file types it names as marked
[shared](#shared-file-types) still read by calls for team members). Query Actions are
not named: they read as a `list` does. See
[What an enforcing base refuses](#what-an-enforcing-base-refuses).

**Before a type enforces,** give every record a value: a record without one stays hidden from every
set that does not hold `*`. A type in `report` counts the records that would be hidden.

### Person entries

A record type whose rows belong to people (a patient's records) names, in a **person entry**, the field
that holds the ids of the people each record belongs to:

```yaml
# record-types/patient.yaml
json_schema:
  type: object
  properties:
    clinic: { type: string }
    guardian_ids: { type: array, items: { type: string } }
    doctor_id: { type: string }
  x-access:
    - { field: clinic, dimension: clinic, mode: enforce }                # a dimension entry
    - { field: guardian_ids, person: true, owner: true, mode: enforce }  # a person entry
    - { field: doctor_id, person: true, mode: enforce }                  # a person entry
```

- `field` — a top-level property declared `{ "type": "string" }`, or a list of strings
  (`{ "type": "array", "items": { "type": "string" } }`). A field is named by one entry only: never
  twice, and never by a dimension entry too.
- `person: true` — marks a person entry.
- `owner: true` — on exactly one of the type's person entries.
- `mode` — `enforce` or `report`, the same on every person entry of the type, and on its
  [inherit entries](#inherit-entries). Dimension entries beside them keep their own modes.

**Person ids.** A person field holds **person ids**: `prs_` followed by 52 letters and digits, one per
WayAI account and organization. The same person has a different id in each organization, so two
organizations' bases cannot tell they are the same person, and an id never changes. End users and team
members get ids the same way. An organization admin gets each person's id:

- in the app, beside each organization member (Settings → Organization), each hub admin and each team
  member who accepted their invite (the hub's Users tab), a button that copies it;
- in the app, in a conversation's user context, its end user's id when WayAI can prove who the end user
  is ([Person links and the deny list](#person-links-and-the-deny-list)), with a copy button;
- in [`wayai access explain`](#wayai-access-explain), for the person explained.

The app shows a person id to no one but an organization admin. Write a record's person fields from these ids. A hub agent is told
the ids of the team members its call is for (below), never an end user's.

**What a hub agent is told: the people its call is for.** On a [call for team members](#person-entries), every
answer of a hub agent's toolset tool — a refusal included — names the person id of each person the call is
for, under the key `wayai_persons`, beside the answer's own keys:

```json
{ "data": { "id": "appt-1" }, "wayai_persons": [{ "party": "originator", "person_id": "prs_…" }] }
{ "wayai_persons": [{ "party": "originator", "person_id": "prs_…" }], "error": "…" }
```

- `party` says which of the turn's people each one is. The same team member is named by a different
  `party` in each kind of turn:

  | Turn for a team member | Their `party` |
  |---|---|
  | Their own conversation with the agent (the app, or a channel that verifies them) | `requester` |
  | A scheduled follow-up in their own conversation | `requester` |
  | Their message in a team conversation with no end user | `originator` |
  | An eval run they started (no person declared) | `originator` |
  | Their message in a consult thread they opened, in a conversation with no end user | `originator` |
  | A turn in a consult thread they opened that no message of theirs started (a consultant answering, a schedule), in a conversation with no end user | `initiator` |
  | A task delegated from a call for them | `delegator` |
  | Their message in a delegated task's conversation | `originator`, beside the task's `delegator` entries |

  So one turn may name the same person twice, by two parties (a team member writing in a task delegated from
  a call for them), and a task delegated from a call for several people names each as `delegator`.
- So a doctor's agent can fill `doctor_id` from a toolset answer in the same turn, but only by taking the id
  whatever its `party` — never one `party` name, which matches in some kinds of turn only (an eval run names
  its starter `originator`, the doctor's own conversation names them `requester`). Say so in its
  instructions: "set `doctor_id` to the `person_id` in `wayai_persons` when every entry names the same one,
  whatever its `party`; if there is none, or entries name different ids, don't write it — ask the team;
  never ask the person for an id, never invent one".
- Each person's own id — never their person links' —, also for a person holding
  [`$person`](#every-persons-records-person). A person with no id (an unredeemed team invite) is not named,
  and an answer naming no one carries no `wayai_persons`.
- **Never on a [customer-facing call](#customer-facing-calls)**: a customer-facing agent's, any call with an
  end user in the turn (a team member consulting in an end user's conversation included), an eval run
  declaring persons, a task delegated from such a call. Its answers name no one, so neither an end user's
  id nor a team member's can be repeated to an end user.
- Only a toolset tool's answer: neither a hub page's nor the `data/` file mount's. A call refused before
  WayAI works out whom it is for — its tool no longer in the connection's catalog, a toolset it can no longer
  reach — names no one.
- Never another id. When a person id cannot be derived at all, the call is refused with a retryable error.
  When whom the call is for cannot be worked out just now (a read that failed, a consult's initiator no
  longer on the hub), the call is still made, reaching nothing a person entry rules
  ([How a turn's set is formed](#how-a-turns-set-is-formed)), and its answer names no one: an agent told to
  fill a person field from `wayai_persons` should leave the record unwritten when the key is absent.

#### Person links and the deny list

A person who comes back on a new WhatsApp number, say, is a new person id. A **person link** says a
person is also another person id — their earlier identity — or a contact of the organization, so their
records can be theirs again. The **deny list** holds person ids and contacts the organization denied, such
as a recycled phone number's previous owner.

**Every call reads them.** A hub toolset call names each person it is for by their **person set**: their
own person id, then every id they are linked to, less every id on the deny list. So a person back on a new
number, linked to their earlier identity, reaches the records naming either id, on a
[customer-facing call](#customer-facing-calls) as on a call for team members.

- **A contact counts only where the hub sees it.** A link to a contact holds on a hub that sees the
  contact (its scope tags and environment, as the hub's contact lists see it); on any other hub the person
  is not matched by that contact id. A link to another person id holds on every hub.
- **A denied id matches no one:** it leaves every person set that held it, and a person whose own id is
  denied reaches none of a type's records, `$person` or not. The one exception is an
  [eval run](../evals.md#declare-the-persons-person) on a preview hub: the persons its scenario declares
  are used as declared, their links and the deny list unread.
- **A person set holds at most 16 ids**, the person's own and their 15 links, counted after the two rules
  above. A person whose set would hold more (someone linked 16 times before the cap was 15) and who does not
  hold `$person` reaches none of a type's records on that hub until one link is removed.
- A link or a denial reaches the next call; a turn already running sees it within a minute.
- An end user WayAI cannot prove (no id, [above](#person-entries)) has no person set: links never stand in
  for one.

- **From the conversation view.** In the WayAI app, an organization admin opening a conversation's user
  context sees its end user's person id and links, when the end user is a person WayAI can prove
  ([above](#person-entries)), and can link them there: when someone back on a new number has lost their
  earlier one, check who they are outside the conversation (a call, a document), paste the earlier person id
  (from that person's earlier conversation) or their contact id, check whom it names, confirm the check,
  and link. Links show and are removed there too. An agent never proposes whom to link: it can only hand the
  conversation to your team.
- A person is named by their person id. `wayai contacts lookup-person <person_id>` names whom an id
  belongs to: a hub of the organization where a conversation carries it, and that hub's name and email
  for the person. An id no conversation of the organization carries is unknown: that person's links
  can't be written or listed.
- `wayai contacts link-person <person_id> --to <person_id|contact_id>` links a person; it also copies
  the target's own links, at the time of the link (a later change to them isn't copied). A person holds
  at most 15 links: a link that would pass that is refused whole. `unlink-person` removes one link; the
  links it copied stay. `person-links <person_id>` lists them.
- `wayai contacts deny-person <person_id|contact_id>` denies an id for the organization,
  `undeny-person` lifts it, and `denied-persons` lists the deny list.
- **Who:** only a person signed in to WayAI (`wayai login`, through the browser) — never an API token,
  whatever it holds. Linking and unlinking needs `org:write` over the whole organization; the
  lookup, a person's links and the deny list need an organization admin. A person's links and the deny
  list name each writer by their person id. `link-person` shows the links it copied (and, with `--json`,
  the person's links after it) only to an organization admin; anyone else is told whether it linked.
- The organization's lookups are limited to 30 a minute, its admins together: each lookup, and each
  listing, link or unlink of a person's links, takes one. An organization with more than 200 hubs can't
  look up a person id.

**What a person entry does today.** Every hub toolset call carries the people its turn is for
([Whose sets bound a turn](#whose-sets-bound-a-turn)), and a person entry in `enforce` is matched against
them on every such call: a **call for team members** — one whose agent is not customer-facing (roles `pilot`,
`pilot_specialist`, `pilot_advisor`, or the host turn's agent of a background agent's call), whose every person
is an organization member, a hub admin or a hub team member ([A person's kind](#a-persons-kind)), and which is
neither an eval run declaring persons nor a task delegated from any other call — and a
[customer-facing call](#customer-facing-calls) alike. A page's call is for one person, the person using
it, and has no agent: a team page's call, a hub's or an [app](../pages.md#apps)'s, is a call for team
members when that person is one of those kinds, and a [user page](../pages.md#user-pages)'s call is
customer-facing. In `enforce`:

- **A call reads a record when every person it is for is named in one of the type's person fields** (one id
  of a list field is enough), or holds [`$person`](#every-persons-records-person). With two people on a turn
  (a team member consulting in an end user's conversation, say), a record naming only one of them is not
  reached: the end user reaches their own records, and nobody reaches a third person's. Dimension entries
  still hold beside them.
- **Every person's records:** when every person the call is for holds `$person` (or, on a turn for no
  one, such as a hub automation's, when the agent does), the call reads every record of the type. A turn
  for no one whose agent does not hold it reaches none of them. A conversation's end user never holds
  `$person`, nor does the person using a user page, so a call in an end user's conversation, or from a user
  page, never reads every person's records.
- **A person WayAI cannot prove reaches nothing:** an end user who wrote by email or the API, or whose
  conversation has no message of theirs on a verified channel, is a person with no id, and a call for them
  reaches none of the type's records.
- **Every read follows them:** `get`, `list`, a relationship `list` and a reference (`x-fk`) to a record;
  a reference to a record the call does not read answers as one to a record that does not exist.
- **A call writes its records for the people it is for** ([Person writes](#person-writes)). A call its
  people reach none of writes none of them: each write is refused with `ACCESS_REFUSED`, or answers as not
  found when the call does not read the record.
- **Query Actions follow them too:** a [query Action](toolsets.md#query-actions) reads
  only the records a `list` of the type would ([Query Actions under an access set](#query-actions-under-an-access-set)). A
  customer-facing call is refused one over any type not marked `{ shared: true }`
  ([Customer-facing calls](#customer-facing-calls)) unless it is
  [privileged](toolsets.md#privileged-query-actions), which no person narrows.
- **Its base** counts the type as enforcing for [every base-wide refusal](#what-an-enforcing-base-refuses).
  Files carry no person: a call reads every file of a [shared file type](#shared-file-types) (`list`, `get` and `get_url`).
  Of any other file type, a call holding every person's records (above) is served every file read but
  `get_url`; any other call reads with `get` only a file an owning link holds from a record the call reads
  (any other answers as not found), and is refused `list` and `get_url`. A token bound to a toolset and to
  no person carries no people, and is refused file reads, of a shared file type too; one
  [bound to persons](#tokens-bound-to-persons) reads files as a customer-facing call does.
- **In `report`, person entries filter and refuse nothing** for a call for team members; report mode counts
  what enforcing them would hide from, or refuse, one ([Report mode](#report-mode)). A customer-facing call
  finds no record of a type whose person entries are all in `report` ([Customer-facing calls](#customer-facing-calls)).
- Calls not bound to a toolset are not filtered ([Limits](#limits)), with one exception: on such a base
  no call is given a download URL (`get_url`) but of a shared file type, since the URL would not open.
  Read the file with `get`.

So declare person entries in `report` first, and switch them to `enforce` once each record names its
people and those meant to reach every person's records hold `$person`.

#### Person writes

With person entries in `enforce`, a call (above) writes a record of the type only as the people it is for
allow — a customer-facing call's end user included, who adds only their own ids. A person field's ids are judged one by one, against what the field held before:

- **Adding** an id a field did not hold: every person the call is for must hold that id — it is one of
  their own ids — or hold `$person`. With a team member holding `$person` beside another person, the
  other person must hold it too.
- **Keeping** an id the field already held: always allowed.
- **Removing** an id: allowed when some person the call is for holds it; any other id only when every
  person the call is for holds `$person` (or, on a turn for no one, the agent does). A full replace
  (`create` keyed onto an existing record) removes what it leaves out, and **a `delete` removes every id
  the record names**.
- **The record it leaves** must still name each person the call is for who does not hold `$person`
  (one id of theirs in any person field), unless every one holds it.
- **A new record names someone**, whoever the call is for: a write that creates a record (a `create`, or a
  composite's `update` step that finds none) and leaves every person field empty, referencing no record
  through an [inherit entry](#inherit-entries)'s field, is refused, to a call holding every person's records
  too, since no one without `$person` would ever reach it. The refusal names the `owner` field: name the
  person the record belongs to. An `update` of a record that exists, or a `create` keyed onto one (a full
  replace), may still leave it naming no one, to a call holding every person's records only. A type with
  inherit entries only has no `owner`, and its own rule ([Inherit entries](#inherit-entries)).

Each refusal is `ACCESS_REFUSED` (403); one for adding or removing names the field and the id. Dimension entries hold beside
them as on any enforcing type ([What an enforcing base refuses](#what-an-enforcing-base-refuses)), and so
does the rest of that section: an update or delete of a record the call does not read answers as not
found, a `create` keyed onto one as a held key (`CONFLICT`), and a reference (`x-fk`) to one as a
reference to a record that does not exist. Linking or unlinking a record changes no person field: it is
allowed when the call reads the record. A composite holds every step to these rules and rolls back as a
whole, and so does `batch` ([`batch` under an access set](#batch-under-an-access-set)). File writes stay refused on the base.

**The owner field is filled with the conversation's end user.** On a hub agent's
[customer-facing call](#customer-facing-calls) in a conversation with an end user, and on a
[user page](../pages.md#user-pages)'s call, whose end user is the person using it, a `create` that leaves out
the field marked `owner` gets the end user's id (below: their person id, or their one linked contact; as one
value, or a list holding it on a list field),
then is held to the rules above like an id the call named: beside a team member who does not hold
`$person`, such a `create` is refused. So a new end user's first record needs no lookup: the agent creates it
and leaves `owner` out.

- **Only a new record is filled.** An update, and a `create` keyed onto a record that already exists (a full
  replace), fill nothing, so a returning end user's records are never re-owned. A `create` that names the
  owner field keeps what it names.
- **Only on a customer-facing call.** When the conversation's end user is an organization member, a hub
  admin or a hub team member, an agent that is not customer-facing, such as a copilot, answering them makes a
  [call for team members](#person-entries) (the `requester` rows of *What a hub agent is told*, above): it
  names no end user, so its `create` must name `owner` itself. `wayai send-message` writes as you, so with
  your own staff account a copilot's `create` that leaves `owner` out is refused for naming no one. To test
  the fill, write as an account that is not staff on the hub, or run an
  [eval declaring `person:`](../evals.md#declare-the-persons-person).
- **Whose id:** the contact the end user is [linked](#person-links-and-the-deny-list) to, when they are
  linked to exactly one contact the hub sees; otherwise their own person id (links to earlier person ids
  never change it). A task delegated from an end user's conversation fills it the same way, for that
  end user; an eval run declaring persons on a preview hub, with the first id it declares.
- **Nothing is filled** for an end user WayAI cannot prove (by email or the API, say), who writes none of the
  type's records anyway, on a [call for team members](#person-entries), on a team page's call but the one
  below, or with a [token bound to persons](#tokens-bound-to-persons): name the person the record belongs to.

**Writing a person's records from a team page.** A team page's call, a hub's or an app's, is for the person
using it alone ([What a person entry does today](#person-entries)): it reads and writes what they reach.

- **Opened over a conversation**, a hub's team page fills the owner with that conversation's end user, for a
  person holding [`$person`](#every-persons-records-person): a `create` that leaves out the field marked
  `owner` gets the end user's id, chosen as on an agent's call (above). The reception desk that took over an
  end user's conversation books their appointment and leaves `owner` out. Only when all of these hold:
  - the page is opened on web from the conversation's header, as for a [`summary` note](../pages.md#the-manifest),
    and the person using it may write through it ([Who Sees a Team Page](../pages.md#who-sees-a-team-page));
  - they may send in that conversation as a team member, and their message would reach the end user without
    anyone's approval: the conversation is this hub's, not ended, not an eval run, and its contact is approved;
  - WayAI has proven who the end user is (they wrote on a channel that vouches for them, as an agent's call
    requires);
  - every person the call is for holds `$person`.

  Otherwise nothing is filled. The fill never widens what the call reaches: it holds only an id the person
  using the page could name themselves, it fills only a new record's omitted owner field, and what the call
  reads and every other write stay theirs. An update, and a `create` naming the owner, are as above.
- **Anywhere else** (an app's page, a page opened from no conversation, a person without `$person`, an
  end user WayAI cannot prove), nothing is filled: the page names the people of a record it creates for
  someone else (a receptionist booking a patient's appointment by phone), and a `create` naming no one on a
  type with an `owner` is refused ([above](#person-writes)):

  - **Through an inherit entry**, the better way: declare the record type with an [inherit entry](#inherit-entries)
    (`patient_id`, with an `x-fk` keyed on the patients' `id`) and have the page set that field. The record
    follows the patient's people, now and after they change. The person using the page must reach the patient's
    record: be named in it (a patient's doctor), or hold [`$person`](#every-persons-records-person) (the
    reception desk).
  - **By copying them:** read the patient's record and set the new record's `owner` field to the ids the
    patient's own `owner` field holds. Only a person holding `$person` adds ids that are not their own.
    WayAI tells a page only the id of the person using it
    ([Knowing Who Uses the Page](../pages.md#knowing-who-uses-the-page)), never an end user's, so the ids come
    from a record that already names them.
- **A record naming a contact** (its contact id in a person field) reaches the end user only once their
  person is [linked](#person-links-and-the-deny-list) to that contact, and only where the contact is seen.
- **Choosing the person on the page:** a page that sets `pickers: [persons]` asks the person using it, when
  they hold `$person`, to choose a contact or end user in WayAI's own dialog, and is answered the id to write
  into the `owner` field, chosen as an end user's own owner fill chooses it
  ([Asking the Person to Choose Someone](../pages.md#asking-the-person-to-choose-someone)).

What such a page reads is in [What a person entry does today](#person-entries) and
[Every person's records](#every-persons-records-person).

**Triggers.** A record write is refused when an `internal_write` trigger it sets off writes a record
type that enforces an access rule ([What an enforcing base refuses](#what-an-enforcing-base-refuses)),
with one exception: a trigger that writes a type whose only rule is its person or
[inherit](#inherit-entries) entries, set off by a call its people reach, runs when

- it locates its target through a top-level field declaring an `x-fk` into that type, keyed as it
  matches (`match.source_field: data.<field>`), so it patches only a record the call reads;
- every trigger on the target type sets `skip_cascade_writes: true`;
- and its `patch` sets no person field and no inherit entry's field of the target, unless every person the
  call is for holds `$person`.

Otherwise the write that would set it off is refused with `ACCESS_REFUSED`, naming the trigger.

**`{ shared: true }`** is an entry of its own, with no other key, at most once, beside dimension entries
only (never beside a person or inherit entry). It opens the type to [customer-facing calls](#customer-facing-calls),
held to its dimension entries; it changes nothing for any other call.

#### A shared source-backed type

A record type with an [external source](integrations.md#external-sources) may declare `x-access` only as
exactly this, with no other entry:

```yaml
x-access:
  - { shared: true }
```

Any other entry on it, a dimension entry beside this one included, is refused at config write and at
promotion. The entry filters nothing, so **every customer-facing call reaches every row the source answers**,
through whichever tools the toolset gives it. **Access per person to a source's rows is not available**: no
entry holds an end user to their own.

- **When the type holds personal data** (sign-ups, bookings, customers), give a customer-facing toolset a
  `create` tool only, **never `get` or `list`**, and no `update` or `delete` either: both take any
  `external_id`, and an `update` answers with the row it changed. A `create` takes no `external_id`, so it
  reaches no existing row. For end users to read their own rows, keep them in a native record type with
  [person entries](#person-entries).
- **A write answers what the source answers**, through the endpoint's `field_mapping`; with no mapping, the
  source's whole answer. Map only the fields an end user may see on every endpoint such a toolset uses.
- **A refusal quotes the source in its message, which the agent reads**: the first 300 characters of the answer to an
  HTTP error, or, when the source's `success_path` reads as a failure, the whole text at the source's
  [`message_path`](integrations.md#external-sources). The answer itself and the request sent are left out for a customer-facing call.
- A [query Action](toolsets.md#query-actions) reads no source-backed type, and a
  [reviewed](toolsets.md#reviewed-record-types) type has no source, as for any call.
- On a preview with [integrations disabled](config-as-code.md#eval-mode---integrations-disabled), the same
  declaration serves the base's own seeded records to a customer-facing call.

### Inherit entries

A record that belongs with another record — an appointment with its patient, a note with its appointment —
can follow that record's people instead of naming its own, through an **inherit entry**:

```yaml
# record-types/appointment.yaml
json_schema:
  type: object
  properties:
    patient_id: { type: string, x-fk: { record_type: patients, key: id } }
    starts_at: { type: string, format: date-time }
  x-access:
    - { field: patient_id, inherit: true, mode: enforce }   # reached when its patient is
```

- `field` — a top-level property declared `{ "type": "string" }` with an `x-fk` keyed on the referenced
  record's system id (`key: id`). An `external_id` or a data field is refused as the key, since more than
  one record may hold it. Never a field another entry names.
- The referenced type must itself declare a [person entry](#person-entries) or an inherit entry, in either
  mode. A chain — a note inheriting from its appointment, which inherits from its patient — holds at most
  **three hops**, and never comes back to a type it passed. Each is checked across the base's record types at
  config write and at promote: a write that would leave any type's chain broken (a target dropping its person
  entries, say) is refused, naming that type.
- `inherit: true` and `mode`, the same as the type's person entries. A type may hold inherit entries beside
  person entries — then it still marks one `owner` — or inherit entries alone, with no owner.

**Reads.** A person the call is for passes a record when one of the type's person fields holds one of
their ids, **or** the record an inherit entry references passes for them, judged on the referenced record
as it is now (its person fields, and its own inherit entries). Every person the call is for must pass, as
for person entries ([Person entries](#person-entries)), and dimension entries hold beside them. So the
patient's guardian and doctor reach the patient's appointments and their notes; nobody reaches another
patient's. A reference that names no live record — a deleted patient — passes for no one. A type with inherit
entries in `enforce` is person-ruled everywhere person entries are: a [customer-facing call](#customer-facing-calls)
reaches it, and its base's file rule and refusals apply.

**What it is not served.** The records an inherit entry reads are matched one hop at a time on the base's
own active records, so a type with inherit entries in `enforce` is read only from them:

- a `list` of a type holding more than 10,000 active records is refused
  with `ACCESS_REFUSED` (a list that runs past the time a list may take is refused as retryable, 503); a
  search is served, each record held to the rule, within the [search limits](querying.md#search-tuning);
A [query Action](toolsets.md#query-actions) that reads such a type is served: it reads the base's active records as a `list` does,
looking up each record a record references once per call
([Query Actions under an access set](#query-actions-under-an-access-set)). A
[privileged query Action](toolsets.md#privileged-query-actions) reads every record of it and answers only the scalars
it declares: the way to answer a question about such records (is this time free?) without marking the type
`{ shared: true }`, which would open every record of it to a customer-facing call.

**Writes.** An inherit entry's field is the record's link to its people, so a call writes it as it writes a
person field ([Person writes](#person-writes)), judged on the record it references as it is when the write runs:

- **Setting** it (on a `create`, or changing it on an `update` — moving an appointment to another patient):
  every person the call is for who does not hold `$person` must reach the record it names, through that
  record's own person fields or its own inherit entries (the same chain a read follows). So an end user links
  a record only to their own, and beside a team member holding `$person` the end user must still reach it.
- **Keeping** it as it is: always allowed.
- **Moving it off** a record, and a `delete` of a record holding one: some person the call is for must reach
  the record it referenced, unless every one holds `$person`.
- **Clearing** it (`null`, `""`, or left out of a full replace): only a call every person of which holds
  `$person`.
- **The record it leaves** must pass every person the call is for, through a person field of its own or
  the record an inherit entry references, unless every one holds `$person`.

A type with inherit entries only has no `owner`, so nothing is filled on a `create`: name the record it
belongs to (an end user's agent names the end user's own patient record). Refusals are `ACCESS_REFUSED` (403),
naming the field — save setting it to a record the call does not read (by that record's own type), which is
answered as a reference to a record that does not exist, exactly as one naming no record is. As for any reference, every `x-fk` the record a write leaves holds must name a record the
call reads, a kept one included: an update of a record a person reaches by a person field of its own, whose
inherit field references a record they do not reach, is answered as a reference to a record that does not
exist. Linking or unlinking such a record (a relationship) changes no inherit field, and is allowed when the
call reads it. An update or delete of a record the call does not read answers as not found, and a `create`
keyed onto one as a held key (`CONFLICT`), as on any enforcing type. An `internal_write` trigger into such a
type runs under [the person trigger rule](#person-writes); its `patch` sets no inherit field unless every
person the call is for holds `$person`.

In `report`, inherit entries filter and refuse nothing; report mode counts what enforcing them would hide
from a call for team members, and the lists above it would refuse ([Report mode](#report-mode)).

### Shared file types

A file type marked `shared: true` ([files.md](files.md#file-types)) holds files every call for team
members reads directly on a base whose person entries are in `enforce`, and every
[customer-facing call](#customer-facing-calls) on any base: forms, price lists, clinic policies. Mark it in the preview and promote it; a file type with no mark is not shared. The mark lives
on the file type only: a folder whose files must be open becomes a file type of its own, since there is
no folder-level mark. A token bound to a toolset and to no person, which carries no people, still reads
none of them on a base whose person entries are in `enforce`; one [bound to persons](#tokens-bound-to-persons)
reads them. On a base whose person entries are in `enforce`, taking the mark off stops the download URLs already given for its files; on any other, a URL already given works until it expires (5 minutes).

## Customer-facing calls

A hub toolset call is **customer-facing** unless it is a [call for team members](#person-entries): its agent
is customer-facing, a person of its turn is a hub user, everyone else or the conversation's end user, it is a
delegated task or an eval run declaring persons, it is a [user page](../pages.md#user-pages)'s call
(for the person using it), or WayAI names no people on it. A call made with a
[token bound to persons](#tokens-bound-to-persons) is customer-facing too. On every base, whatever
its record types enforce, such a call:

- **Reaches two kinds of record type only:** one whose person or [inherit](#inherit-entries) entries are in
  `enforce`, by its people ([Person entries](#person-entries)), and one declaring `{ shared: true }`, every record,
  held to its dimension entries (a source-backed type only [with that entry alone](#a-shared-source-backed-type)). Every other record type — one declaring no `x-access`, dimension entries only, or
  person and inherit entries all in `report` — holds nothing for it: a `get` answers not found, a `list` and a search
  answer empty, a relationship `list` leaves its records out (and answers not found from one), a write
  answers as when the type or the record is not there, and a reference (`x-fk`) to one as a reference to a
  record that does not exist. No refusal says such a type or record is there.
- **Is refused** `batch`, file writes (`put`, `delete`, `put_url`), writes of a
  [reviewed](toolsets.md#reviewed-record-types) record type, a [query Action](toolsets.md#query-actions) unless every record type
  its query reads holds `{ shared: true }` or it is [privileged](toolsets.md#privileged-query-actions), and a write that sets off an `internal_write` trigger into a record type
  whose every record it may not write — any but one holding `{ shared: true }` whose `enforce` dimension entries its
  set reaches unrestricted, or a person-ruled one under [the person trigger rule](#person-writes) — each with
  `ACCESS_REFUSED`.
- **Reads files** of a [shared file type](#shared-file-types) (`list`, `get` and `get_url`); of any other,
  only with `get`, a file an owning link holds from a record it reads. A relationship `list` keeps a file only
  through such a link, or of a shared file type.
- **A call naming a customer is refused**: customer scope is removed ([toolsets.md](toolsets.md#customer-scope)),
  so no toolset serves one. A record type's stored `x-customer-scope` grants such a call nothing either.

A token bound to a toolset and to no person carries no people, and is not held to these rules.

### Tokens bound to persons

An app or portal serving its own signed-in people calls a toolset with a token bound to the people one
session serves: `toolset_binding.person` lists their ids, as the base's person fields hold them (WayAI
person ids, contact ids, or the ids your app keeps for its people), matched literally. Mint one per
session ([toolsets.md](toolsets.md#tokens-bound-to-persons)); it expires within 24 hours. Every call it
makes is a [customer-facing call](#customer-facing-calls) for one person holding exactly those ids:

- **Reads** a record of a type whose person entries are in `enforce` when one of its ids is in one of the
  type's person fields, or of a type whose [inherit entries](#inherit-entries) are when the record it references
  passes for it, and every record of a `{ shared: true }` type; any other record answers as not there. It never holds `$person`.
- **Writes** as [Person writes](#person-writes) states for that one person: it adds only its own ids, links
  an [inherit entry](#inherit-entries)'s field only to a record it reaches, and the record it leaves must name
  one of its ids or reference a record it reaches. The owner field is not filled for it, so a `create` names
  the person, or the record, it is for.
- **Holds no dimension value**: a record type with a dimension entry in `enforce` holds nothing for it,
  one declaring `{ shared: true }` too.
- **Reads files** of a [shared file type](#shared-file-types), and with `get` a file an owning link holds
  from a record it reads.

A hub's [Base Toolset](../connections.md#base-toolset) connection takes no token at all, and a
connection that stored one bound to persons before is refused every call until it is bound to its base,
its calls being for the conversation's people, never the token's.

## Dimensions and values

An organization defines its dimensions and each dimension's values. Each has a fixed **id** (what
`x-access` and assignments name) and an editable **label** (what people read).

```bash
wayai dimensions list [--org <org_id>] [--json]
wayai dimensions create <dimension> --label <label>
wayai dimensions relabel <dimension> --label <label>
wayai dimensions add-value <dimension> <value> --label <label>
wayai dimensions relabel-value <dimension> <value> --label <label>
wayai dimensions retire-value <dimension> <value>
wayai dimensions restore-value <dimension> <value>
```

- **Who.** Listing needs organization membership; every change needs an organization admin, and an API token holding `org:admin` may make them. `--org` names the organization, else the workspace's (`wayai-ws/wayai.yaml`). The same lists live in the app under Settings → Organization → Access (`/settings/organizations/<orgId>/access`).
- **Ids** are ASCII letters, digits, `_` and `-`, starting with a letter or digit, up to 32 characters (`class`, `7A`, `north-campus`). `*` is never an id. An id never changes: change the label instead.
- **Limits.** At most 8 dimensions per organization, and at most 100 values per dimension, retired ones counted.
- **A value is never deleted, only retired.** WayAI cannot see which records hold a value, so a retired value keeps matching the records that hold it. It cannot be assigned anywhere new; where it is already assigned (the same person, hub or agent, in the same read or write list), it stays and keeps working. `restore-value` makes it assignable again. A dimension has no delete either.

## Assigning values

An assignment names, per dimension, the value ids its holder may **read** and may **write**:

```yaml
class:
  read: ["7A", "7B"]
  write: ["7A"]
```

- **Write stays within read**: every value in `write` must be in `read`, unless `read` is `["*"]`.
- **`["*"]`** reaches the dimension unrestricted, records with no value included. It is always explicit and stands alone in its list. It is never automatic, not even for admins.
- **A dimension the assignment leaves out reaches nothing** on the record types that dimension scopes, and so does a layer that was never assigned, except an agent's (below).
- Every dimension and value must be the organization's own. A write replaces the whole assignment.

### Who sets each layer

| Layer | Set by | Where | Never assigned |
|---|---|---|---|
| Org member values | An organization admin, signed in as a person | Settings → Organization → Access → Organization members → the member → **Access values**; [`$person`](#every-persons-records-person) and [`$contact_create`](#creating-contacts-contact_create) for several members at once there too | Reaches nothing |
| Hub values | An organization admin, signed in as a person, on a **production** hub | Settings → Organization → Access → Hubs → **Hub values** | Reaches nothing |
| Hub public values | The same | Settings → Organization → Access → Hubs → **Public values** | Reaches nothing |
| Hub admin values | An organization admin, signed in as a person (a hub admin never sets their own) | Hub → Users → the admin → **Access values** | Reaches nothing |
| Hub team member values | A hub admin, signed in as a person: one assignment per person per team | Hub → Users → the team member → **Access values** | Reaches nothing |
| Organization team member values | An organization admin, signed in as a person: one assignment per person per organization team, carried to every hub team linked to it, and used in every [app](../pages.md#apps) the team opens | Settings → Organization → Teams → the team → the member → **Access values**; [`$person`](#every-persons-records-person) for several members at once, or when adding one, and [`$contact_create`](#creating-contacts-contact_create) for several at once, there too | Reaches nothing |
| App values | An organization admin, signed in as a person: one assignment per app, for both its sides. They narrow what its pages reach for each viewer | Settings → Organization → Apps → the app → **Access values** | Reaches nothing |
| Hub user values | A hub admin, signed in as a person | Hub → Users → the hub user → **Access values** | Reaches nothing |
| Agent values | A hub admin, on a **preview** hub, or an API token holding `hub:admin` | The agent's page in the app, or `access_values` in `agents/<slug>.yaml` with `wayai push` | **Narrows nothing**: the agent reaches what its hub and the person it serves reach |

- **People's values are a person's to assign.** An API token is refused every assignment but an agent's, whatever its permissions. The CLI assigns agent values only (`access_values`); every other layer is set in the app.
- **A preview hub uses its production hub's hub values and public values**, so they are set on the production hub. A preview never published has none, and reaches nothing.
- **Agent values are config**: set on the preview hub, carried to production by `wayai publish`, and shown read-only on production. In `agents/<slug>.yaml`, leaving `access_values` out keeps what is stored, `null` clears it (the agent narrows nothing again), and an assignment replaces it whole. A push that changes them needs `hub:admin` on the hub.
- **Hub user values** go only on a hub user whose access was granted, never on a contact recorded automatically when they wrote in, and never hold `*`.
- **Team member values** go on the person's membership of one team; a person in several teams gets the union of those teams' values. An invite not yet accepted matches the person who signs in with its email address. Deleting a team removes its members' values.
- **Organization team member values** are kept once, on the person's place in the organization team, and every hub team linked to it carries them as that member's team member values; they are never changed in the hub. A person who is also an organization member uses their organization member values instead, on every hub and in every app: the team's roster marks them so, offers no values of the team's for them, and shows their `$person` from their organization member values, which only Organization members changes.
- **An agent with its own values that can run code needs a sandbox of its own** ([Limits](#limits)).

### Every person's records (`$person`)

Beside its dimensions, an assignment may hold the reserved key `$person`, which reaches **every
person's records**:

```yaml
$person: { read: ["*"], write: ["*"] }   # its only value
class:
  read: ["7A"]
  write: []
```

- It is for record types whose rows belong to people (a patient's records), named by
  [person entries](#person-entries). **What it reaches today:** a call for team members whose every
  person holds it reads every record of those types, and their files; so does a turn for no one whose
  agent holds it, and a team page's call, a hub's or an app's, whose person holds it. Where only some
  of the people hold it, each other person must be named in a record for the call to reach it. Such a
  call writes those records too: with every person holding it, any record but a new one naming no one
  on a type with an `owner` (on a hub's team page opened over a conversation, such a `create` leaving the
  owner out is filled with the conversation's end user: [Writing a person's records from a team page](#person-writes));
  otherwise as [Person writes](#person-writes) allows.
- It is always explicit, never automatic, not even for admins, and it is not a dimension: it counts
  against no dimension limit, and leaves every dimension as the assignment states it. An agent whose
  values hold only `$person` has values, with no dimension, so it reaches nothing on the record types
  that enforce a dimension.
- **Who may hold it:** org members, hub admins, team members and organization team members (per team),
  and agents. Never hub users, a hub's values, its public values or an app's values: those writes are
  refused. A person holds it as they hold values ([their kind](#a-persons-kind)): an organization
  member by their organization member values alone, never by an organization team's.
- **A customer-facing agent never holds it** (roles `pilot`, `pilot_specialist`, `pilot_advisor`). A
  write that gives it one is refused, and so is a role change, a `wayai push` or a `wayai publish`
  that would leave a customer-facing agent holding it. To move an agent holding it to such a role,
  remove `$person` first; a push that does both in one file writes the values first.
- **In an end user's conversation, it never reaches past that end user.** The end user is always one
  of the people a turn is for, and never holds `$person`, so a call there reaches only records the
  end user reaches too.
- Set it in the app with the **Every person's records** switch where the values are edited, or, for an
  agent, as `$person` in `access_values` in `agents/<slug>.yaml`.
- **For several people at once**, select them and turn **Every person's records** on or off: in
  Settings → Organization → Access → Organization members, or on an organization team's roster, for
  its members who are not organization members. Only `$person` changes: each person keeps their
  dimensions as they were. The people selected are written together, at most 250 at a time: if one
  of them is no longer there, no one written with them changes. Both lists show who holds it. Adding a person to an organization team by email offers the switch too, for someone who
  is not an organization member; for an organization member it shows what their organization member
  values hold instead.

### Creating contacts (`$contact_create`)

Beside `$person`, an assignment may hold the reserved key `$contact_create`, **Create contacts**: its
holder may add someone new to the organization's [contact book](../automations.md#the-contact-book)
from a team page's person picker, where they already choose people
([Asking the Person to Choose Someone](../pages.md#asking-the-person-to-choose-someone)). It is for a
front desk that books for people phoning for the first time.

```yaml
$contact_create: { read: ["*"], write: ["*"] }   # its only value
```

- **What it allows, and nothing else:** adding one contact at a time from a picker the person may
  already search (the page sets `pickers: [persons]`, they open it at its write level, and they hold
  `$person` there), placed where the page's hub sees it. It does not edit, delete, list, import or
  suppress contacts, nor link an account: those stay with whoever manages the contact book.
- **Who may hold it:** org members and team members (a hub team's, or an organization team's, per
  team). Never hub admins, hub users, agents, a hub's values, its public values or an app's values:
  those writes are refused. A person holds it as they hold values ([their kind](#a-persons-kind)): an
  organization member by their organization member values alone; a team member when any of their
  teams on the page's hub (or the app's) gives it.
- It is always explicit, never automatic: no one holds it until an organization admin (or, for a
  hub team, a hub admin) gives it. Whoever manages the contact book adds people from the picker
  without it.
- Set it in the app with the **Create contacts** switch where the values are edited, or for several
  people at once in the same lists as `$person`, with its own buttons: only `$contact_create` changes.
  Both lists show who holds it.

## How a turn's set is formed

Every hub toolset call a turn makes carries one set, worked out for that turn and agent. **Every layer
only narrows**: the set is the intersection of the hub's values, the set of each person the turn is
for, and the agent's values, per dimension, each list intersected and write kept within read.

### A person's kind

A person's values depend on what they are on the hub, checked in this order; the first that matches wins:

1. **Organization member** of the hub's organization: their org member values.
2. **Hub admin**: their hub admin values.
3. **Hub team member**: the union of their values across the teams they are in.
4. **Hub user** whose access was granted: their hub user values.
5. **Everyone else**, such as a channel contact: the hub's **public values**, and the call is
   [customer-facing](#customer-facing-calls). On a hub agent's or a [user page](../pages.md#user-pages)'s
   call, which names no customer, they hold on the record types such a call reaches: a person-ruled type, by
   its people, and a `{ shared: true }` type.

So a teacher who is also a contact of a customer-facing hub gets their team values there, never its
public values. A parent who must see their own child's records gets them through a person entry naming
the parent on the child's records; public values (for example `class: ["*"]`) only stop narrowing them
by a dimension.

**Only a verified identity makes a person.** A conversation's person counts as themselves only while
they write on a channel that verifies its sender: the app (their signed-in account), WhatsApp,
Instagram or Telegram. A message from any other channel, such as email or an API channel (whose
email address is free text), makes them **everyone else** until the conversation has answered them
and they write on a verified channel again. `wayai send-message` writes on the app channel as you.

### Whose sets bound a turn

| Turn | Its set |
|---|---|
| A person's message in their own conversation | Hub ∩ that person's ∩ agent |
| A team member's message or consult in an end user's conversation | Hub ∩ the team member's ∩ the end user's ∩ agent: never more than the end user's own turn reaches, because the agent answers into a conversation the end user reads |
| A team member's send with no end user | Hub ∩ the team member's ∩ agent |
| A turn no person started (a scheduled follow-up, a continuation) | Hub ∩ the conversation's person's, if it has one ∩ agent |
| A consultant answering a consult thread | Also ∩ the thread's initiator's: a team member's set, or an agent initiator's values. A thread that is gone reaches nothing |
| A hub automation with no person | Hub ∩ agent |
| An eval run | Hub ∩ the set of the person who started it ∩ agent. A run started with an API token takes the set of the person who created the token; a run with no recorded starter reaches nothing |
| A background agent's call inside another turn (a monitor, an evaluator) | The host turn's set ∩ the host turn's agent's values ∩ its own |
| A task started with `delegate_to_hub`, or a consult with another hub | The delegating turn's set, stored when the task starts ∩ the current set of each person who started a delegating turn, on their hub ∩ the task hub's ∩ the task agent's. Revoking such a person's values reaches the running task. One who is no longer the kind they were, or is gone, reaches nothing. A delegation from an everyone-else turn keeps the hub's public values, and its task's calls are customer-facing |
| A call from a hub's team page | Hub ∩ the set of the person using it |
| A call from a [user page](../pages.md#user-pages) | Hub ∩ the set of the person using it. Customer-facing, so never `$person` |
| A call from an [app](../pages.md#apps)'s page | The app's values ∩ the set of the person using it: an organization member's org member values, anyone else's the union across the organization teams that open the app to them |

- A person, team row, agent or thread that cannot be found reaches nothing, and so does a set that
  could not be worked out: a call never reaches more because a lookup failed.
- A turn reuses its set for up to a minute, so a change of values reaches a long turn within a
  minute and the next turn at once. A page's call reads every layer on each call.
- An organization admin gets no `*` in chat: assign yourself values like anyone else.

## What an enforcing base refuses

This applies once a record type enforces, on its whole base, to every call **bound to a toolset**:
a hub agent's call through a [Base Toolset](../connections.md#base-toolset) connection (which carries
the set) and a call made with a toolset-bound `rec_` token (which carries none, or, when it is
[bound to persons](#tokens-bound-to-persons), the empty set: no value of any dimension). A base where every
declaration is in `report` mode refuses and filters nothing, save what it refuses and hides from a
[customer-facing call](#customer-facing-calls), which is held on every base.

**Reads** of an enforcing type reach only the records the set reads:

- `list`, `get` and search return only those records; a `get` of any other answers as not found.
- A relationship `list` returns a link only when each end on an enforcing type is readable, and a filter over related records runs only over the related records the set reads.

**Writes** on an enforcing type:

| Operation | Allowed when |
|---|---|
| `create` | the new value is one the set writes (on a [list field](#list-fields), every value of the list) |
| `update` | the current value and the new one are both ones the set writes |
| `delete` | the current value is one the set writes |
| linking or unlinking two records | each end on an enforcing type is one the set writes |
| a reference (`x-fk`) to an enforcing type | the referenced record is one the set reads |

A write never reveals a record the set does not read: an update or delete of one answers as not
found, a create keyed onto one as a held key (`CONFLICT`, 409), and a reference to one as a reference
to a record that does not exist. A record
the set reads but does not write is refused. A composite runs every step under these rules and rolls
back as a whole, and so does `batch` ([below](#batch-under-an-access-set)). A type whose [person entries](#person-entries) are in `enforce` holds a write's person
fields too ([Person writes](#person-writes)), and one whose [inherit entries](#inherit-entries) are, its inherit
entries' fields.

**Refused with `ACCESS_REFUSED` (403)** on such a base, whatever the call's set:

- file writes (`put`, `delete`, `put_url`): files carry no value, so they stay readable (`list`, `get`, `get_url`) and are written by none of these calls. Deleting a record that holds an owning link to a file is refused too. On a base with a type whose [person entries](#person-entries) are in `enforce`, file reads are refused as well, save as its person entries allow and of a [shared file type](#shared-file-types);
- a record write that sets off an `internal_write` trigger writing an enforcing type, since the trigger's write is not held to the call's set (but for a trigger into a type whose only rule is its person or [inherit](#inherit-entries) entries, held as [Person writes](#person-writes) states);
- a call that carries no set (a toolset-bound `rec_` token bound to no person, for one) to a record, relationship or composite tool or a query Action, that reaches an enforcing type, and to `batch`, whatever types its entries name.

None of these refuses a [privileged query Action](toolsets.md#privileged-query-actions), which no set narrows.

Reading config (`describe_graph`, the toolset's tool list) is always served.

**Not filtered:** anything that reaches a base without a toolset binding, such as the console, the
`wayai records` and `wayai bases` commands, and base API tokens not bound to a toolset. Those
answer as they do today, save a download URL on a base with a person-ruled type, but of a
[shared file type](#shared-file-types) ([Person entries](#person-entries)).

### `batch` under an access set

A call carrying a set is served its toolset's `batch` on a base that enforces, so a page or an agent can write
many records in one call (a week of `slots`, say). Each operation is held to the call's set, and to the people
it is for on a type whose [person entries](#person-entries) are in `enforce`, as the same write through a
record or relationship tool is:

- a `delete_record` of a record the set does not read answers as not found, and an `upsert_record` keyed by
  `external_id` onto one as a held key (`CONFLICT`), or, with `merge`, as not found;
- a reference (`x-fk`) to such a record answers as a reference to a record that does not exist;
- a link to or from such a record answers as a missing end, and a link the call cannot read, addressed by its
  `id` (to rewrite or delete it), as not found;
- a write that sets off an `internal_write` trigger into an enforcing type is refused, as above.

One operation refused writes nothing: the batch answers that operation's error, naming it by its place, counted from 1 ([What a `batch` entry takes](toolsets.md#toolsets)). Limiting the
toolset's `batch` entries to a `{ shared: true }` type does not lift these checks, since its references, links
and triggers reach other types. A call carrying no set is refused `batch` on such a base, and a
[customer-facing call](#customer-facing-calls) is refused it on every base.

### Query Actions under an access set

A [query Action](toolsets.md#query-actions) runs on the base's own active records and reads each record
type as a `list` tool of that type reads it for the same call: only the records the call's set reaches,
and of a type whose person entries are in `enforce`, only those every person the call is for passes,
[list fields](#list-fields) and [inherit entries](#inherit-entries) included.
Records the call may not read are left out before any step of the query sees them.

- A call that reaches no record of a type its query reads (a call carrying no set, for one) is refused
  with `ACCESS_REFUSED`, rather than answered as if the type were empty: "no clash, so the time is
  free" would be false.
- A [customer-facing call](#customer-facing-calls) is served one only when every type its query reads
  holds `{ shared: true }`.
- A [privileged query Action](toolsets.md#privileged-query-actions) reads every record of its types,
  whatever the call's set and people, and answers only one row of the scalar columns it declares.
- Reading a type with inherit entries looks up each record its records reference, once per call, which
  counts toward the call's [limits](toolsets.md#limits-and-what-a-refusal-says).
- In report mode a call is counted as a `list`'s is: refused when a reported entry would reach no record
  of a type it reads, or holding records a reported entry would hide.

## Report mode

A record type whose `x-access` is in `report` mode is filtered and refused nothing. Each call bound to
a toolset is still judged as if every dimension entry were `enforce`, and one that would be refused, or
whose answer holds records that would be hidden, is counted. [Person entries](#person-entries) in `report`
are judged on a call for team members only: the records a `get`, `list` or relationship `list` would hide. [Inherit entries](#inherit-entries)
in `report` are judged like person entries, through the records they reference; a large `list` of such a type
is counted as refused, since enforcing them would refuse it. Each count records the base, the record type,
the dimension (`$person` for a person entry), the kind of caller (a hub agent's call carrying a set or none, or
a base API token), the calling agent or token, the toolset, whether it was refused or hidden (and
where), and how many records. Only ids are kept, never a person's name or email or any record's
content, and nothing is counted on a base with no `x-access`.

Nothing in the CLI or the app reads these counts yet. To see what a set reaches before enforcing, use
[`wayai access explain`](#wayai-access-explain).

## `wayai access explain`

```bash
wayai access explain --agent <agent_id> [--hub <uuid|folder>] [--user <user_id>] [--json]
```

Prints the set every hub toolset call of one agent sends for one person: the person's kind, each layer
in the order it is intersected, the effective read and write lists per dimension, and, for each value
left out, the layers that removed it; then the persons each call is for (below). The agent id is the `id:` that `wayai pull` writes in
`agents/<slug>.yaml`; the hub is `--hub`, else the workspace's. It reads only, and needs read access to
the hub.

- **Without `--user`**, signed in as a person: your own set. With an API token: no person, so the hub's ∩ the agent's, what a hub automation's turn of the agent gets.
- **With `--user`** for anyone but yourself: needs an organization admin. Someone else's invites to a team that they have not accepted yet are not counted.
- It shows a person's own turn in their own conversation on a verified channel. A turn in someone else's conversation, a delegated task and a background agent's call are narrowed further and are not shown.
- It says when the set is customer-only (everyone else), when the person's own set reaches nothing (so every turn in their conversations does too, a team member's included), and when a preview hub was never published.
- **The persons each call is for**, which [person entries](#person-entries) are matched against, in each
  kind of turn it covers. For a person: their message in their own conversation, where they are the
  conversation's end user and never hold `$person`, and their message with no end user in the turn (a
  team send, or a consult they start), where `$person` applies. With no person: a turn for no one (a hub
  automation's own), where only the agent's `$person` applies. For each turn: whether the call is for team
  members or [customer-facing](#customer-facing-calls) (held to the audience gate), each person's
  [person set](#person-links-and-the-deny-list) (their person id and the ids they are linked to) or `$person`, and whether the call has **full reach** — every person it is
  for holds `$person`, or, on a turn for no one, the agent does. A team member's message or consult in an
  end user's conversation is not shown as a turn of its own: it is
  [customer-facing](#customer-facing-calls), whatever the agent's role.
- **Whom a call would name on a Postgres base.** An agent of a preview hub can call the tools
  of one ([Postgres bases](README.md#postgres-bases)). For a person, the last lines show whom a call for their own message in the app would name
  there: their person id, as a staff member (with the ids of their organization teams) or a customer. It
  is always their own person id: an id they are linked to is not named there. It names nobody when their own is on the
  deny list, or when WayAI cannot confirm they are still a member of the organization (if they are, an organization admin can
  add them again). Someone invited to a hub team by email who has not accepted yet may be named as staff on the
  call, while explaining them, as anyone but themselves, says customer.
- **Which values that call would carry.** What the hub and the agent together let anybody reach comes with
  every call, and a staff member comes with their own values from one source, the first that applies:
  1. a member of the organization: those an organization admin set for them as a member;
  2. else an admin of the hub: those an organization admin set for them as an admin of this hub;
  3. else: those of each of their organization teams, kept apart, because each counts only for the role that
     team gives in the base.

  Sources are never added together, and one with no values does not fall back to the next: someone who is
  made an admin of the hub no longer brings their teams' values. The explanation says which source is used
  and names values that do not count, those they hold on a team of the hub's own among them. An organization admin sets the
  values of all three, and the hub's; a hub admin sets the agent's, on a preview hub. A customer comes with
  no values, and the hub's public values are not used. A call that would carry more than 1,000 value ids (each counted
  in the read and in the write list) names nobody: assign `*` instead of a long list. Value and
  dimension ids go to the base as they are written, so put no personal data in them (`south`, not a person's name).
- Person ids, those team ids and the values of those teams are shown only to an organization admin; anyone
  else sees how many ids each person has.
- A layer that cannot be read, or a person id that cannot be worked out, answers a retryable error, never a smaller set.

## Limits

- **Values bind only people who cannot change the hub.** They are a boundary for team members, hub
  users and contacts. A hub admin, or anyone who can write the hub's config, can author an automation
  (which runs with the hub's ∩ the agent's values), edit an agent's values, or change their own rows,
  so for them values narrow their turns but are not a boundary.
- **Organization members are not bound either.** Their org member values narrow what agents fetch for
  them, but they reach the organization's bases directly, unfiltered.
- **Only a verified identity makes a person.** A person named only by an unverified channel is
  everyone else, whoever the address belongs to ([A person's kind](#a-persons-kind)).
- **Shared conversations.** Values limit what a call fetches, not who reads the conversation
  afterwards: whatever an agent fetched within its set is in the conversation for everyone who reads it.
- **Shared sandboxes.** A sandbox shared by a conversation's agents keeps files beyond the
  conversation's history and reaches every agent sharing it. So an agent with its own access values
  that can run code must use a sandbox of its own: an agent write that would leave an agent holding
  values with `code_execution_enabled` on and a `sandbox_scope` other than `agent` is refused at config
  write. Set its `sandbox_scope` to `agent`
  ([Code sandbox](../agents/roles-and-settings.md#code-sandbox-all-llm-connectors)), turn its sandbox
  off, or clear its values.
- **Trigger webhooks.** A [trigger](integrations.md#triggers) delivers its records' payloads as the
  base is configured; no set filters them.
- **Unbound tokens.** A base API token not bound to a toolset reaches everything its grants allow,
  unfiltered, wherever it is placed, a hub's HTTP or MCP connection included. The one exception: on a
  base with a type whose [person entries](#person-entries) are in `enforce`, it is refused `get_url`, but
  of a [shared file type](#shared-file-types), and reads the file with `get`.
