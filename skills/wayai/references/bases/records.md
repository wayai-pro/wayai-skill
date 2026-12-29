# Record types, records, relationships

Open this before authoring a record-type schema, writing or querying records, linking entities, or
loading data in bulk. Concepts are in [README.md](README.md); this is the command and schema grammar.

Record types, relationship types and file types are **config** — write them in a preview base, then
promote. Records and relationships are **data** — write them anywhere.

## Table of Contents
- [Record types](#record-types)
- [Records](#records)
- [Relationship types](#relationship-types)
- [Relationships](#relationships)
- [Batch (atomic)](#batch-atomic)
- [Bulk import](#bulk-import)
- [Output and input conventions](#output-and-input-conventions)

## Record types

```bash
wayai record-types list --base <base>
wayai record-types get <id> --base <base>
wayai record-types upsert <id> --base <base> --name <name> \
  [--schema <json|@file>] [--description <desc>] [--icon <name>] [--color <hex>] [--sources <json|@file>]
wayai record-types delete <id> --base <base> [-y]
wayai record-types history <id> --base <base> [--limit <n>] [--offset <n>] [--diff]
```

A record type is a JSON Schema. Only `--name` is required; for a schema longer than a line, write it
to a file and pass `--schema @path/to/schema.json`. `--icon`/`--color` are display hints. `--sources` declares external
sources — see [integrations.md](integrations.md).

Deleting a record type also removes all of its records and any relationships pointing at them, with
the files those relationships owned (a [`cascade`](files.md) link) that no other owning link still
holds; a record type recreated with the
same id starts empty.

## Records

```bash
wayai records upsert <record_type> --base <base> --data <json|@file> \
  [--id <uuid>] [--external-id <id>] [--external-source <src>]
wayai records get <record_type> <id> --base <base> [--external-source <src>]
wayai records query <record_type> --base <base> \
  [--filter <json|@file>] [--search <field>=<text>] [--sort <json>] [--fields <list>] [--limit <n>] [--offset <n>] [--external-source <src>]
wayai records export <record_type> --base <base> [--out <file>]   # NDJSON for `bases import run` (see Bulk import)
wayai records delete <record_type> <id> --base <base> [-y]
wayai records history <id> --base <base> [--record-type <type>] [--limit <n>] [--offset <n>] [--diff]
```

`--external-id` is what makes a write idempotent: re-upserting the same external id updates the
existing record in place instead of creating a twin. Set it on every record with a natural key.

`records upsert` writes **one** record per command. For more than a handful, use
[`wayai bases import run`](#bulk-import) (an NDJSON file, chunked and resumable) or
[`wayai bases batch`](#batch-atomic) (up to 1,000 operations, all-or-nothing) — never a loop of
single upserts, which pays a new command per record.

**Who wrote it.** Every record carries `created_by` and `updated_by`, and every relationship
`created_by`. The server writes them from who is calling, and ignores any value a write sends for them,
on every way of writing: a single write, a toolset's tool, a batch, a composite Action, an import, a
seed fixture. They hold ids only, never a name or an email: `user:<WayAI user id>` for a person,
`token:<id>` for an API token or an agent (the agent's id), `inbound_webhook` for an inbound webhook,
and `system` for a trigger. `created_by` names the writer that created it and never changes;
`updated_by` names the last writer that wrote its data; a delete and a cancel leave it as it was
(`history` names them). Both are empty on a record an external source serves live, and a record or
relationship written before the server wrote them keeps what that write sent.

`history` returns every change, newest version first, with the actor, operation, source and timestamp
(ISO-8601 UTC) and the fields it changed (`changes`, each `{ from, to }`). A deletion or purge also
carries the whole record as it was (`snapshot`), and so does every change of a record type, a
relationship type or a file. A record's or relationship's entry also carries its system columns as that
version left them (`system`: external key, writers, deleted and cancelled marks, import and seed markers,
a relationship's endpoints), and each entry its place in the base's log (`seq`, strictly increasing).
`--diff` is accepted and changes nothing: `changes` is always there, except on a record type's,
relationship type's or file's oldest version the log still holds when it is not a create (its predecessor
has left the log, so what it changed is unknown).
**Admin-only** — available to an admin of the base's organization signed in with `wayai login` (or in the web
app), to platform admins, and to a data token granted `read:audit`. An organization's API token and ordinary
agent tokens are rejected, as is any toolset-bound token.

**The history is kept in the base for 30 days**, on every analytics tier, eval clones included. Past 30
days a change leaves; a base that changes very often (more than 200,000 changes in 30 days, e.g. a preview
fed by repeated imports or evals) keeps only its last 200,000, so its oldest leave sooner. An import
logs one change per record. The answer's `meta.complete_since` says from when the history is complete: once
a change has left, or for a base that held data before it kept its own log (null: since the base began). A
field replaced by a very large value keeps its previous value and marks the new one `to_elided` (the record
holds it). A page ends early once its entries pass 16 MiB: read on from `offset` plus the entries it holds. Deleting a base deletes its history with it. Only
records, relationships, files, record types, relationship types and file types are logged: toolsets,
triggers, inbound webhooks, seeds, credentials and the base's own settings are not.
The same subcommand exists on `relationships`, `record-types` and `relationship-types`.
A record is named by its record type and id together, so two records of different types may share
an id: `--record-type` (the `record_type` query parameter) reads one of them, and a history spanning
several record types is refused until it is given.

Each version also carries `toolset_id`: the toolset whose tool made the change, and empty for every
other writer (a person, an API token, an import, a trigger), and for changes recorded before toolsets
were tracked. That is how you read one agent kind's changes apart from everyone else's. The base-wide change feed, `GET /v1/<base>/audit`
(`wayai bases history`, below), takes the same grant and narrows by `entity_type`, `record_type`, `actor_id`,
`operation`, `from`/`to`, `toolset_id` (the changes made through one toolset's tools), `batch_id`, `import_id`
and `source` (how the change came in: `api`, `cli`, `mcp`, `import`, `seed`, `inbound_webhook`, `cascade`,
`promote`, `archival` or `snapshot`). Each change made by an import names it (`import_id`), its rollback's
deletions included; changes written before the history kept imports have none. Read the feed on with `cursor`:
each page's `meta.cursor`, present while `meta.has_more`, names where the next page starts, so a page never
repeats or skips a change, whatever is written in between. `meta.total` counts the matching changes on the first
page only.

### A base's whole history: `wayai bases history`

```bash
wayai bases history <base> [--since <time>] [--until <time>] [--actor <id>] [--toolset <id>] \
  [--batch <id>] [--import <id>] [--record-type <type>] [--kind <kind>] [--limit <n>] [--cursor <cursor>] [--diff]
```

Every change of the base, newest first, from the same history `records history` reads one record of, so
the two always agree. Each line: the time (UTC), the kind (`create`, `update`, `delete`, `cancel`,
or `archive` (a deleted record or link purged from the base)), the record (`type/id`; a relationship's type and its two ends; a record type's or file's id), the
actor (`user`, `token`, `inbound_webhook` or `system`, with its label and id), how it came in (`via`: the
toolset when an agent's tool made it, else the source), its batch, its import and the names of the fields it
changed (`(whole record)` for a deletion or purge, which keeps the whole record). `--diff` also prints each
field's previous and new value. `--json` prints `{ data, meta }` for agents: each change with `fields` (the
names), or whole with `--diff`.

- **Filters**, each exact: `--since`/`--until` (UTC, `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS.mmmZ`, both
  inclusive), `--actor` (the actor id each change shows), `--toolset` (an agent's changes), `--batch` (one
  batch call, one import chunk or rollback step, or one seed), `--import` (one import's every change: its
  creates, its updates of records that existed and its rollback's deletions), `--record-type` (records of that
  type, or relationships of that type) and `--kind`.
- **Paging.** `--limit` prints up to that many (50 by default, at most 10,000); when more remain it prints a
  cursor, and `--cursor <cursor>` reads on from there.
- **No run of an agent is recorded**, only which agent (`--toolset`) and on whose behalf (`--actor`): narrow
  one run by the two and a time window. `--batch` is one batch call, not one conversation.
- **Who may read it**: as for `records history`, above.

**Recipe — what changed in this base?**

```bash
wayai bases history <base> --since 2026-12-18                       # everything today
wayai bases history <base> --kind delete --since 2026-12-11         # what was deleted this week
wayai bases history <base> --toolset <toolset> --since 2026-12-18T09:00:00Z --until 2026-12-18T10:00:00Z --diff
                                                                    # what one agent changed in an hour, value by value
wayai bases history <base> --import <import_id> --json              # everything one import did
wayai records history <id> --base <base> --record-type <type>       # then one record's every version
```

The history reaches back 30 days at most; the last line says when it is complete from if older changes have
left it.

There is no `records list`: listing IS `records query` with no `--filter`.

### Filtering & search

`query` takes a Filter DSL expression — a condition `{field, op, value}` or an `and`/`or` group of
them. Operators: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `in`, `not_in`, `like`, `ilike`, `is_null`,
`is_not_null`, `has`, and **`search`**. This DSL is the only accepted form — Mongo-style shorthand
(`{"data.field":"value"}`, `{"field":{"$in":[...]}}`) is **not** supported.

**A field a record lacks, or holds as `null`,** matches `neq`, `not_in` and `is_null`, and no other
operator: `{"field":"data.status","op":"neq","value":"done"}` keeps a record with no `status`, while
`eq`, `in`, the ranges (`gt`, `gte`, `lt`, `lte`), `like`, `ilike`, `has` and `is_not_null` drop it.
Every read the base answers keeps this one rule — a list, a query Action's comparisons, an
indicator's filter — and so do a trigger's `filter`, judged on the whole record (its built-in
columns such as `cancelled` and `created_at` included), and a write's `precondition`, judged on the
record as stored: a `neq` precondition on a record that does not exist yet passes.

`search` matches a field by **approximate** value — use it when you have a near-correct string but
not the exact stored one (a model name, a place, a SKU with a possible typo). Results come back
ranked by closeness, each carrying a `_search_score` (0–1, higher = closer). Every field is searchable
by default; no setup needed. Exact conditions and `search` compose — put the exact legs alongside the
`search` leg so they narrow the set and `search` ranks within it:

```jsonc
// "vehicles whose model is close to 'honda civic', active ones only"
{ "and": [
  { "field": "data.status",    "op": "eq",     "value": "active" },
  { "field": "data.car_model", "op": "search", "value": "honda civic" }
] }
```

`--search <field>=<text>` is the shorthand for one `search` leg: `--search car_model='honda civic'`
sends `{"field":"data.car_model","op":"search","value":"honda civic"}` (a bare field name means
`data.<field>`; the text is everything after the first `=`). It repeats, and joins `--filter` by
`and`, so `--filter '{"field":"data.status","op":"eq","value":"active"}' --search car_model='honda
civic'` is the query above.

To **tune** how a field is matched — `x-search` modes (`name`/`text`/`fuzzy`), `threshold`, and
`searchable: false` — see [querying.md](querying.md). To expose `search` to an **agent** through a
toolset, declare `match: search` on a `list` Action's `filterable_fields`; that is the only match that
reaches this operator ([toolsets.md](toolsets.md)).

**Consistency.** Every list, filter and search is read in the base itself, so it is read-after-write
consistent — a record you just wrote appears in the very next query, `search` included. A
`created_at`/`updated_at` bound written without a timezone offset is read in the record type's timezone
([Datetimes](#datetimes)), as any datetime is.

**How large a list may be.** A list looks at every record of its type, whatever it filters, and is
held to fixed amounts per call (counted, never timed, so the same list on the same records always gets
the same verdict):

| Limit | Per list |
|---|---|
| `scanned_rows` | 120,000 records looked at (above a base's maximum of 100,000, so only a base-wide list of relationships meets it) |
| `scanned_bytes` | 64 MB of record bodies read: a body is read only when the filter or sort names a `data.*` field |
| `work` | 6,000,000 units, charged by the characters and items each condition touches |
| page | 16 MiB of `data` in the page answered |

A list past one is refused whole, never answered in part: 409, `details.reason` `LIST_OVER_LIMITS`,
`details.limit` naming the limit, `details.used` what the list had used, and a message saying what clears
it:

- filter and sort by the built-in columns only (`created_at`, `updated_at`, `id`, `external_id`, …): no
  body is read;
- when the filter or sort names a `data.*` field, add a `created_at` or `updated_at` range to the filter, at
  the top level or under an `and`: only the bodies of the records in the range are read and judged (a range
  under an `or` narrows nothing, nor does one on a list of relationships);
- use a simpler filter: fewer conditions, fewer datetimes in an `in` or `not_in`, shorter `like`/`ilike`
  patterns. A `like`/`ilike` over long text is the costliest condition: over 220-character notes it is
  refused past about 32,000 records of the type. An `in` or `not_in` matches its other values (ids, texts,
  numbers) by one lookup a record however many it lists, but each datetime in it is compared on its own;
- page `page_bytes`: ask a smaller `--limit`.

A base-wide list of relationships past `scanned_rows`, `scanned_bytes` or `work` names one record's links
(`wayai query-relationships <record_type> <id>`, read by index) as what clears it. A `search`, and a toolset list of a type with
[inherit entries](access.md#inherit-entries), keep their own limit of 10,000 active records of the type
([search limits](querying.md#search-tuning)).

What a list takes, measured on one base (milliseconds, median, by records of the type):

| List | 10,000 | 50,000 | 100,000 |
|---|---|---|---|
| A page, newest first, with its total | 12 | 63 | 140 |
| A deep page (offset 5,000) | 12 | 63 | 141 |
| Sorted by `created_at` | 11 | 63 | 140 |
| A `created_at` range | 19 | 96 | 191 |
| A `data.*` `eq` | 25 | 125 | 247 |
| Sorted by a `data.*` field | 24 | 128 | 268 |
| An `in` of 20 values | 28 | 134 | 262 |
| An `external_id` `in` of 1,000 values | 14 | 68 | 129 |
| A `data.*` datetime range | 35 | 173 | 359 |
| A `data.*` filter and a `created_at` range | 11 | 62 | 122 |
| `ilike` over 220-character notes | 54 | 277 | refused |

The slowest list these limits admit, at the base's maximum of 100,000 records, takes about 360 ms.

### Sorting

`--sort` takes a **JSON array** of terms, each `{"field":"data.<field>","direction":"asc"|"desc"}`:

```bash
--sort '[{"field":"data.created_at","direction":"desc"}]'
```

Multiple terms sort lexically (first term primary); `direction` defaults to `asc`. The colon shorthand
`data.name:asc` is **not** accepted. Omit `--sort` when using `search` so the relevance ranking
survives. A `data.*` field sorts numbers first (in both directions); its other values sort in the
`direction` you give: missing ones, then datetimes by point in time (whatever offset each was written
with), then other text.

### Datetimes

Declare datetime fields in the schema with `"format": "date-time"` (or `"format": "date"` for
date-only). Values are stored in one canonical form: a naive value (no offset) gets the record type's
timezone attached, so `2026-06-11T13:00:00` is stored and returned as `2026-06-11T13:00:00-03:00` —
the same shape from a query and a single-record read, with no UTC math required of you. The timezone
resolves record type `x-timezone` → base `settings.timezone` → UTC.

**Filtering is instant-aware:** `eq`/`neq`/`in`/`not_in` and the range operators match datetimes by
point in time, so the exact representation you pass (`T` vs space, with or without offset) does not
change the result. A date (`2026-06-12`) bounding a range on a datetime field is the start of that day
in the record type's timezone, as `datetime('2026-06-12')` is in a [query](querying.md). Use `eq` for
an exact datetime, never `like` (plain substring). Raw
`wayai bases sql` is **not** rewritten this way — prefer the Filter DSL for datetime conditions.
Timezone configuration is in [querying.md](querying.md).

### Partial vs full updates

A full upsert writes the **whole** record — send every field. To change just one field without
re-sending the rest, use a **partial update**: the `patch` operation on the MCP record tool, an
`update` Action exposed through a toolset (its tool name is whatever `id` you gave the Action —
[toolsets.md](toolsets.md)), or REST `PATCH .../records/<record_type>/<id>`. A
partial update merges the provided fields over the stored record (top-level merge; nested objects are
replaced wholesale), targets an existing record by id or `external_id`, and the merged result must
still satisfy the schema.

For a record type backed by an **external source**, the provided fields are forwarded upstream, which
decides how the update is applied — the merge-and-keep-the-rest guarantee applies to records stored in
the base.

### Cancellation & write locks

Records are **updatable by default** — re-upserting the same `external_id` updates in place, and you
can advance state freely (`scheduled → confirmed`). A record type can lock its records against updates
via its schema's `x-archival.mode`:

| Mode | Behavior |
|---|---|
| `immutable` | Write-once — any update is rejected |
| `on_attribute` | Updatable until a configured terminal value (`archive_when: {field, values}`, or the older `terminal_field`/`terminal_values`); a record that reaches it refuses every update |

A record can also be **cancelled** — a first-class state distinct from delete — via the MCP record
tool's `cancel` operation or REST `POST .../records/<record_type>/<id>/cancel`. There is no CLI
`cancel` subcommand. A cancelled record can no longer be updated.

**Records never leave a base by themselves.** Every record you write stays in the base, readable by
every read, until you delete it; a lock only refuses updates. A deleted record is purged after
`x-archival.retention_days` (30 by default), and a deleted relationship once neither of its ends is a
live record. Records archived out of a base before this change are not brought back: the base's reads
no longer answer them.
`x-archival.age_field` is refused at push, as is a query Action's `accepts_missing_archived`. A base
holds at most 100,000 live records; past it, creating one is refused
([README.md](README.md#bases--the-data-surface)).

**A finished record stays, and stays closed.** A record in an end state (one with no next state) of an
`x-workflow` field remains in default lists: filter on the field to leave it out. Every update to it is
refused (`Record has reached terminal state and cannot be updated`), even one with the same values, and
so is an upsert by its `external_id`. A [bulk import](#bulk-import) refuses the whole chunk that holds
such a row, so leave finished records out of a file you import again. To reuse the `external_id`, delete
the finished record first; to let finished records take updates that keep their state, set
`mode: mutable`.

**A list names no `archived` field.** A filter or sort on `archived` is refused (400): nothing is
archived out of a base, so every list reads all of its records. Relationships are the same.

### Referential integrity (`x-fk`)

An immediate child of the schema's root `properties` can be declared a **foreign key** into another
record type with an `x-fk` hint. Every native write then checks the value points at a real record — a
missing reference is rejected with an actionable error instead of landing as silent bad data.

```jsonc
"patient_id":      { "type": "string", "x-fk": { "record_type": "patients" } },                     // matches patients by external_id (default)
"professional_id": { "type": "string", "x-fk": { "record_type": "professionals", "key": "code" } }, // matches a named field on the target
"note_patient_id": { "type": "string", "x-fk": { "record_type": "patients", "key": "id" } }         // matches the target's system id
```

- `key` is the field on the **target** the value must match — `external_id` by default, the target's
  system `id`, or any top-level field (a `code`).
- Use `key: "id"` when the target is a native record with no external id. The system id is assigned at
  creation, so create the target first and read its `id` back — which cannot be done in one batch pass
  or a seed fixture (both resolve by `external_id`), so use `external_id`/data keys there.
- Checked on every write (create, full upsert, partial update, batch). Empty/absent values are
  skipped — mark the field `required` if it must be present.
- **The restriction is on the referencing type**, which must be native (`sources: []`). The target may
  itself use external sources; the local existence probe is skipped for such a target because its rows
  live upstream.
- Nested/composed declarations (`insurance.plan_id`), declarations on a source-backed referencing
  type, and declarations in a relationship type's `data_schema` are rejected at config write with the
  exact schema pointer. Hoist the reference to a root property, drop `x-fk`, or make the referencing
  type native. Existing production config keeps serving while it is corrected in a linked preview; a
  promotion dry run reports blockers across the full resulting config and a real promotion stays
  blocked until they are fixed.
- In a **batch**, write the target before the record referencing it (the batch is atomic — a bad
  reference rejects the whole batch). That ordering helps `external_id`/data keys only.
- Use foreign keys for **reference data** (patients, plans, products), not high-volume event logs.

### Customer scope (`x-customer-scope`) — removed

`x-customer-scope` (`root`, `owned`, `shared`) said what a record type was to a customer-scoped toolset. Customer scope is removed, replaced by person rules: declare who reaches a record type in its `x-access` — [person entries](access.md#person-entries) for records that belong to people (`owner: true` on the field a new record's owner goes in), and `{ shared: true }` for a catalog every [customer-facing call](access.md#customer-facing-calls) may read.

- A record type write, a batch or a `wayai push` carrying `x-customer-scope` is refused, and so is a promotion whose resulting production config holds one, listed among its access problems. Remove the key from the schema.
- A record type a base still stores with it is read as if it declared none: the key grants nothing and narrows nothing. A preview clone and a rollback copy it as stored.
- A customer's root record, keyed by a contact id under the `external_source` `wayai_contact`, is an ordinary record now, and `wayai_contact` an ordinary source: any writer keys a record under it as under any other source, and the key names no person. A record is a contact's when a person field names the contact id: a person [linked](access.md#person-links-and-the-deny-list) to that contact reaches it, on a hub that sees the contact.

### Access dimensions (`x-access`)

A record type can hold records that only some people, hubs and agents may reach, by naming a `type: string` field (or a list of strings, [List fields](access.md#list-fields)) that holds a value of one of the organization's access dimensions:

```jsonc
{ "type": "object",
  "properties": { "class": { "type": "string" } },
  "x-access": [ { "field": "class", "dimension": "class", "mode": "enforce" } ] }
```

`mode` is `enforce` (filters the type for calls bound to a toolset; switch back to `report` to undo) or `report` (counts what enforce would hide or refuse, filters nothing), for a type that already has live users. Assign values before declaring `enforce`: a hub or person with none reaches nothing on the type. A native record type only; a source-backed one may declare `[{ shared: true }]` alone ([A shared source-backed type](access.md#a-shared-source-backed-type)). `x-access` also takes person entries (`{ "field": "guardian_ids", "person": true, "owner": true, "mode": "report" }`), naming the field that holds each record's people: in `enforce`, a hub toolset call reads only the records naming each person it is for and writes them only as those people allow ([Person writes](access.md#person-writes)), a customer-facing call included, and a token bound to a toolset reaches none unless it is [bound to persons](access.md#tokens-bound-to-persons) ([Person entries](access.md#person-entries)). An [inherit entry](access.md#inherit-entries) (`{ "field": "patient_id", "inherit": true, "mode": "report" }`, on an `x-fk` keyed on `id`) lets a record follow the people of the record it references instead. A customer-facing call reaches only such types and those declaring `x-access: [{ shared: true }]` ([Customer-facing calls](access.md#customer-facing-calls)). The declaration, the organization's dimensions, who is assigned which values and what an enforcing type refuses are in [access.md](access.md).

### Reviewed records (`x-review`)

A record type can hold records that a person approves before agents read them, such as knowledge notes: agents write drafts, a person approves them, and only approved records reach the agents that read them. Declare it with `x-review` at the root of the schema:

```jsonc
{ "type": "object",
  "properties": {
    "title":       { "type": "string" },
    "body":        { "type": "string" },
    "status":      { "type": "string", "enum": ["draft", "approved", "retired"] },
    "audience":    { "type": "array", "items": { "type": "string" } },
    "approved_by": { "type": "string" },
    "approved_at": { "type": "string", "format": "date-time" },
    "drafted_by":  { "type": "string" }
  },
  "required": ["title", "status", "audience"],
  "x-review": {
    "field": "status",
    "audience": "audience",
    "writers": ["notes-curator"],
    "stamps": { "approved_by": "approved_by", "approved_at": "approved_at", "drafted_by": "drafted_by" }
  } }
```

- `field` names the status: a top-level property listed in `required`, whose `enum` is all strings and holds `draft` and `approved`. Any other value (`retired`) means not approved.
- `audience` (optional) names a top-level array of strings listed in `required`: the toolset ids that read each record, or `*` for every reader. An id that names no toolset matches nothing.
- `writers` lists the toolset ids that write drafts ([toolsets.md](toolsets.md#reviewed-record-types)). An id that names no toolset is inert, so the record type can be written before its toolsets.
- `stamps` (optional) names the fields the server writes: `approved_by` and `drafted_by` (strings) and `approved_at` (`format: date-time`). None of them may be listed in `required`.
- The record type is native (`sources: []`) and stays updatable: no `x-archival` mode other than `mutable`, and no terminal `x-workflow` state, so a person can always edit an approved record.

**Who approves.** Only a person signed in to WayAI: the console, the CLI after `wayai login` (not `--token` or `WAYAI_TOKEN`), and that person's REST writes, batches and imports. A seed fixture on a preview base approves too, so a preview can hold approved records. Every other writer writes drafts: a toolset call (a person's included), an API token, an agent, an inbound webhook, a trigger. Such a writer:

- creates a draft when it sends no status;
- is refused setting `approved`, moving a record out of `approved`, changing an approved record (its data, or its `external_id` or `external_source`), and deleting or cancelling one. A full replace that leaves out the status would move the record to `draft`, so it is refused too;
- is refused deleting or cancelling a record of the type the base does not hold, whose status cannot be read;
- may write again what an approved record already holds: a write that changes nothing passes, so a nightly import re-asserting the same rows keeps working.

A deleted record written again counts as a new record. A person may do anything; editing an approved record keeps it approved.

A refused write answers `REVIEW_APPROVER_REQUIRED` (403), naming the record type. A batch, a composite or an import answers `BATCH_OPERATION_FAILED` (403), naming the refused operation, with `REVIEW_APPROVER_REQUIRED` as its `details.original_error.code`. An [import rollback](#bulk-import) by any other writer keeps the records that are approved now, and its REST answer reports them under `kept.records`; a person's rollback of the same import removes them. Before a rollback runs, its plan, asked for its counts (`GET /v1/<base>/import/<import_id>/rollback-plan?counts=true`), reports the same `kept.records` for the caller beside `matched_records`, so `matched_records` minus it is what the rollback would remove now. Neither answer carries `kept` when the rollback keeps nothing. `wayai bases import rollback` asks to delete exactly that difference, saying how many approved records stay, and asks nothing when it would delete none; once done, it prints the count the rollback kept.

**Stamps.** The server writes the fields `stamps` names, and ignores any value a write sends for them. They hold ids only, never a name or an email:

- `approved_by`: `user:<WayAI user id>`, or `seed:<fixture>` for a seed fixture. `approved_at`: when. Both are written when a person approves a record or edits an approved one, and removed when the record leaves `approved`.
- `drafted_by`: written whenever a writer that is not an approver changes a record: the toolset id for a toolset call, `token:<token id>` for an API token, `inbound_webhook` or `system` (a trigger) otherwise. A person's writes, and any write that changes nothing, leave it as it was.

They are ordinary fields: `records get` and `records query` return them, and a filter can select on them (`{"field":"data.approved_by","op":"eq","value":"user:..."}`).

**Not held to the rule:** deleting the record type itself, which is a config change, and the external key a trigger's `external_write` links back onto a record.

**Checked at config write and at promotion**, across the base ([toolsets.md](toolsets.md#reviewed-record-types)): the declaration's shape; a toolset its `writers` do not name holding a create, update or delete on the type (an Action, a composite step or a `batch`), or a [query Action](toolsets.md#query-actions) that reads it; a writer's `writable_fields` naming the status or a stamp; and an `internal_write` [trigger](integrations.md#triggers) targeting the type. `x-review` promotes like any other schema key. Records do not promote: production's are approved in production, and a preview gets approved records from seed fixtures. A reviewed type's records stay in the base's active records whatever their age, so an approved record never drops out of a list.

#### Recipe: notes for agent kinds

Notes are the short procedures and recurring issues an agent kind follows, such as "a red LOS light means the fiber signal is cut: check the green connector before anything else". A back-office or curator agent writes them as drafts, a person approves them, and each agent reads only the approved notes meant for its kind. A note's `audience` names the toolsets that read it: for each kind, the id of the toolset that holds its notes tools (step 3).

**A note never holds anything about one end user:** no name, document number, phone, address, order or invoice. That is what lets a customer-facing agent read notes on every channel, including those where its end user has no person id. Facts about an end user stay in records whose [person entries](access.md#person-entries) name them.

**1. The record type**, `record-types/notes.yaml`, declared `shared`, open to customer-facing calls (`x-access: [{ shared: true }]`: without it a customer-facing agent's call finds no note, [access.md](access.md#customer-facing-calls)) and reviewed:

```yaml
id: notes
name: Notes
json_schema:
  type: object
  properties:
    title:
      type: string
      minLength: 1
      maxLength: 200
      x-search: { mode: text, threshold: 0 }
    body:
      type: string
      minLength: 1
      maxLength: 4000
      description: The procedure. Never a customer's name, document, phone, address or invoice.
      x-search: { mode: text, threshold: 0 }
    status: { type: string, enum: [draft, approved, retired] }
    audience:
      type: array
      minItems: 1
      items: { type: string, enum: ["*", support, notes-curator] }   # ids of the toolsets holding the notes tools, or * for all
    tags: { type: array, items: { type: string } }
    supersedes:                       # the approved note a corrected draft replaces
      type: string
      x-fk: { record_type: notes, key: id }
    approved_by: { type: string }
    approved_at: { type: string, format: date-time }
    drafted_by: { type: string }
  required: [title, body, status, audience]
  x-access:
    - { shared: true }
  x-review:
    field: status
    audience: audience
    writers: [notes-curator]
    stamps: { approved_by: approved_by, approved_at: approved_at, drafted_by: drafted_by }
sources: []
```

An `enum` on the audience items keeps a writer from naming a kind that does not exist, which would leave the note unread. Adding an agent kind then means adding the id of the toolset that holds its notes tools there. The writer's own id, `notes-curator`, marks a note for the back office alone: the writer reads every note, and no reader's id matches it.

`mode: text` with `threshold: 0` makes a search keep every note the reader may see and rank them, best match first: a few words score low against a long title or body, and a higher threshold would hide a note that holds them ([Search tuning](querying.md#search-tuning)). The tool still answers one page, the Action's `default_limit` (step 2).

**2. The Actions.** A reader's search and a writer's search are separate Actions, so each returns the fields its kind needs:

```yaml
# actions/search_notes.yaml: readers
id: search_notes
record_type: notes
operation: list
description: Search the approved notes for you (procedures and recurring issues) by title or text.
filterable_fields:
  - { field: title, match: search, optional: true }
  - { field: body, match: search, optional: true }
default_limit: 50
default_fields: id,data.title,data.tags
```

A search answers titles, not bodies, so a page of 50 costs the agent little; it reads the note it needs with `get_note`. Keep each kind's notes within that page: a note ranked past it never comes back, and the answer then says `truncated: true`. A kind that will hold more notes than a page needs `expose_offset: true` on `search_notes`, with an instruction to page on while the answer is `truncated`.

- `search_all_notes`: the same `list`, for the writer, whose `default_fields` add `data.status`, `data.audience`, `data.supersedes`, `data.drafted_by` and `data.approved_at`.
- `get_note`: a `get` on `notes`.
- `draft_note` (`create`) and `revise_note` (`update`), whose `writable_fields` are `title`, `body`, `audience`, `tags` and `supersedes`. The status and the stamps stay out: the server writes them.

**3. The toolsets.**

- **The writer**, `notes-curator`, the one toolset `x-review.writers` names: `search_all_notes`, `get_note`, `draft_note` and `revise_note`. It writes and reads as [Reviewed record types](toolsets.md#reviewed-record-types) says; to correct an approved note, it writes a new draft whose `supersedes` names it.
- **A reader per kind**, holding `search_notes` and `get_note`, added to the toolset that kind already holds. Every call answers only the approved notes whose `audience` holds that toolset's id or `*`.

On a hub, connect each toolset with a [Base Toolset](../connections.md#base-toolset) connection, bound to that toolset on the base of the hub's environment with no token, never through `hub.yaml` or an org credential. Give the writer's tools to an agent the team works with, such as the hub's copilot, and the reader's to the agents of its kind: a customer-facing agent may hold them, and never the writer's ([Base Toolset](../connections.md#base-toolset), *Customer-facing agents*). After adding the notes tools to a toolset the hub already connects, sync the connection's tools and assign them to the agents ([Giving agents its tools](../connections.md#base-toolset)).

**4. The instructions.** Tell a reader where notes fit beside its documents, for example:

```markdown
- For a procedure or a recurring issue (a fault, an outage, how to fix something), search the notes with
  `search_notes` by the subject's words. It answers the closest titles first: read the note whose title
  is about the subject with `get_note`. If no title is, and the answer isn't marked `truncated`, there is no
  such note. A person approved every note you get: follow it as written.
- Notes never hold customer data. A customer's details come only from <where they live>.
- Before saying you don't have some information, look in the documents and also in the notes with
  `search_notes`. If neither has it, say you don't have that information.
```

Without that last line, an agent asked something its documents don't cover tends to answer from them alone, without searching the notes.

Tell the writer what a note is and what it never holds: one procedure or recurring issue per note, the audience it is for, no end-user data, `search_all_notes` before writing so it doesn't duplicate a note, and a new draft with `supersedes` to correct an approved one.

**5. What a person approves.** Signed in to WayAI (the console, or the CLI after `wayai login`), a person reads the drafts and approves each one that is right, holds no end-user data, and names the right audience:

```bash
wayai records query notes --base <base> --filter '{"field":"data.status","op":"eq","value":"draft"}'
wayai records get notes <id> --base <base>
wayai records upsert notes --base <base> --id <id> --data @note.json   # the whole note, with "status": "approved"
```

`records upsert` replaces the whole record, so send every field, with the status changed. Approving a draft that `supersedes` a note means retiring that note too (`"status": "retired"`). The server stamps `approved_by` and `approved_at`.

**6. Preview and production.** The record type, the Actions and the toolsets are config: write them on a preview, then promote. Notes are data and don't promote: production's notes are written and approved in production. A preview holds notes from a [seed fixture](config-as-code.md#seed-fixtures), which may write `approved`, so an eval can show what each kind reads: a reader answers from an approved note of its own kind, and doesn't know what a draft, a retired note or another kind's note says.

### Field constraints

The schema's own keywords are enforced on every write — they are not documentation. Reach for these
before anything more elaborate:

```jsonc
"status":  { "type": "string", "enum": ["draft", "sent", "paid"] },
"email":   { "type": "string", "format": "email" },
"cpf":     { "type": "string", "pattern": "^\\d{11}$" },
"title":   { "type": "string", "minLength": 1, "maxLength": 200 },
"quantity":{ "type": "integer", "minimum": 1 }
```

`enum`, `pattern`, `minLength`/`maxLength`, `minimum`/`maximum`, and asserted `format` (`email`,
`uri`, `uuid`, `date`, `date-time`, …) all reject a bad value at write time with an error naming the
field. `required` at the schema root is what makes a field mandatory.

One bound worth knowing: **`pattern` is only evaluated on values up to 1024 characters.** A longer
value skips *that* assertion and is written — every other constraint on it still applies. Patterns
guard short identifier-shaped fields in practice, and the alternative (rejecting long values) would
start failing writes on data that was legal when it was stored. Don't use `pattern` as a length cap;
use `maxLength`, which has no such bound.

Keep patterns simple. Nested quantifiers over overlapping alternatives — `^(a+)+$`, `^(\w+\s?)*$`
and their shape — can take exponentially long to reject a near-miss value, and that time is charged
to your base's writes. Prefer a flat character-class pattern and move anything more involved into a
custom field rule below, which runs under a compute budget.

### Custom field rules (`x-validate`)

When a rule can't be written as a constraint keyword — a check digit, a comparison between two
fields, a value that must never change once set — declare it as `x-validate` on the field it belongs
to:

```jsonc
"end_date": {
  "type": "string", "format": "date",
  "x-validate": {
    "code": "({ value, data }) => value >= data.start_date ? { valid: true } : { valid: false, message: 'end_date must be on or after start_date' }"
  }
}
```

The `code` is a JavaScript **function expression** returning `{ valid, message? }`:

| Argument   | What it is |
|------------|------------|
| `value`    | This field's value. `undefined` when the field is absent (use `required` to make it mandatory). |
| `data`     | The whole record as it will be stored — after a partial update is merged. Cross-field rules read this. |
| `previous` | The record's data before this write; `null` when creating. Immutable-once-set rules read this. |

```jsonc
// check digit — the case `pattern` cannot express
"cpf": {
  "type": "string", "pattern": "^\\d{11}$",
  "x-validate": { "code": "({ value }) => { const d = String(value).replace(/\\D/g, ''); const dv = (n) => { let s = 0; for (let i = 0; i < n; i++) s += Number(d[i]) * (n + 1 - i); const r = (s * 10) % 11; return r === 10 ? 0 : r; }; return d.length === 11 && !/^(\\d)\\1{10}$/.test(d) && dv(9) === Number(d[9]) && dv(10) === Number(d[10]) ? { valid: true } : { valid: false, message: 'cpf check digits are invalid' }; }" }
}

// conditional requirement
"cnpj": { "type": "string", "x-validate": { "code": "({ value, data }) => data.person_type !== 'company' || value ? { valid: true } : { valid: false, message: 'cnpj is required when person_type is company' }" } }

// immutable once set
"invoice_number": { "type": "string", "x-validate": { "code": "({ value, previous }) => !previous || previous.invoice_number === undefined || previous.invoice_number === value ? { valid: true } : { valid: false, message: 'invoice_number cannot be changed once issued' }" } }
```

Rules of the road:

- **Your `message` is the error the caller sees**, so write it as an instruction: say what is wrong
  and what a correct value looks like. That string is how an agent corrects itself on the retry.
- **Return `{ valid: true }` explicitly.** Anything else — throwing, returning nothing, returning a
  non-object — rejects the write. The rule fails closed on purpose: a validator that quietly stops
  asserting is worse than one you never wrote.
- **Keep it a pure function of its three inputs.** It runs in a secure sandbox with no network, no
  storage, and no access to other records — and with strict time and memory budgets. A rule that runs
  long or allocates heavily is stopped and the write is rejected, naming the field and the budget.
  Cross-record checks belong in `x-fk`; anything needing a lookup or a call out belongs in a trigger.
- **Determinism matters.** Every write re-runs every rule, and promoting a config replays the new
  rules against a sample of existing production records. A rule whose answer changes over time — one
  comparing a stored date against "today", say — will eventually block a promotion or start failing
  writes on records nobody touched. Compare fields to each other, not to the clock.
- Declare rules on **root-level fields only** — a nested declaration is rejected at config write —
  at most 16 per record type, each up to 32 KB of code. Note that 16 is a cap on how many rules a
  type may declare, not a compute allowance: a record write also has a **combined** budget across all
  of its rules, so 16 individually-expensive rules can still be rejected together. Ordinary rules
  cost a tiny fraction of it.
- The code is parsed when you write the config, so a syntax error is rejected at
  `record-types upsert` rather than on the first record write.
- Rules run on **every** write — create, full upsert, partial update, batch, bulk import, seed
  fixtures, and writes made by triggers. One request's rules share a single compute budget, including
  the writes its triggers cascade into; if a large batch is rejected for exceeding it, send fewer
  operations per request.
- A **seed fixture** restore is the one exception to `previous`: it is putting a record *back*, so
  rules see `previous` as `null`. Value and cross-field rules still apply; an immutable-once-set rule
  does not block a `seed reset`.
- A record type backed by **external sources** is validated by the upstream system, so `x-validate`
  (like the rest of the schema) does not run against writes that go there.
- Relationship types accept the same declarations in their `data_schema`, with the same contract.

## Relationship types

A relationship type defines a `rel_type` — its **id is the type**, and there is no separate name.
It must exist before any relationship of that type. Config: preview, then promote.

```bash
wayai relationship-types upsert <rel_type> --base <base> \
  [--description <text>] [--schema <json>] [--source-record-types <json>] [--target-record-types <json>]
wayai relationship-types list --base <base>
wayai relationship-types get <rel_type> --base <base>
wayai relationship-types delete <rel_type> --base <base> [-y]
wayai relationship-types history <id> --base <base> [--limit <n>] [--offset <n>] [--diff]
```

`--schema` (optional) validates relationship metadata; omit it to allow any metadata.
`--source-record-types`/`--target-record-types` (optional, JSON arrays) restrict which record types
the type may connect. Deleting a relationship type also removes every relationship of that type, and
for a `cascade` type the files those relationships owned that no other owning link still holds
([files.md](files.md)).

## Relationships

```bash
wayai relationships upsert --base <base> --type <rel_type> \
  [--source <record_type/id>       | --source-external <record_type/external_id> [--source-external-source <name>]] \
  [--target <record_type/id>       | --target-external <record_type/external_id> [--target-external-source <name>]] \
  [--id <id>] [--external-id <key> [--external-source <name>]] [--data <json>]
wayai relationships get <id> --base <base> [--rel-type <type> [--external-source <name>]]
wayai relationships delete <id> --base <base> [--rel-type <type> [--external-source <name>]] [-y]
wayai relationships history <id> --base <base> [--limit <n>] [--offset <n>] [--diff]
wayai query-relationships <record_type> <id> --base <base> \
  [--type <type>] [--direction outgoing|incoming|both] [--limit <n>] [--offset <n>]
```

Each endpoint takes **exactly one** of `--source`/`--source-external` (same for target). The two modes
differ on missing records: an internal id is stored as given (linking before the record exists is
allowed), while external addressing **requires the record to exist** and resolves active records only
— the write fails with a clear error otherwise. External addressing is the convenient one right after
an `external_id` upsert, when you never kept the returned ids.

A relationship can also carry its **own** external key: `--external-id` on upsert makes creation
idempotent (a retried upsert with the same key updates the first row instead of duplicating it), and
`get`/`delete` accept that key in place of the id when `--rel-type` scopes it.

`--data` is validated against the relationship type's schema. `query-relationships` traverses from one
record; it takes no filter — narrow with `--type` and `--direction`. It reads the base itself, so a link
written a moment ago is already there. One call reads at most 100,000 of the record's links in the scope
asked (deleted ones count), and one page answers at most 16 MiB of the links' `--data`; past either it is
refused (409, `RELATED_LINK_CAP` or `RELATED_PAGE_BYTES`): narrow with `--type` and `--direction
outgoing|incoming`, or lower `--limit`.

## Batch (atomic)

Up to 1,000 operations, all-or-nothing:

```bash
wayai bases batch --base <base> --operations '[
  {"type":"upsert_record","record_type":"invoices","external_id":"inv-1","data":{"customer":"A","amount":100}},
  {"type":"upsert_record","record_type":"customers","external_id":"cust-1","data":{"name":"A"}},
  {"type":"upsert_relationship","rel_type":"belongs_to","source_record_type":"invoices","source_external_id":"inv-1","target_record_type":"customers","target_external_id":"cust-1"}
]'
```

Operation types: `upsert_record`, `delete_record`, `upsert_relationship`, `delete_relationship`,
`upsert_record_type`, `delete_record_type`. A relationship op addresses each endpoint by internal id
(`source_id`/`target_id`) or external key (`source_external_id` + optional `source_external_source`) —
exactly one per endpoint. An `upsert_record` with `"merge": true` changes only the fields its `data`
sends when its `external_id` names a live record, instead of replacing the record (it creates one
as usual when there is none). A relationship op
that names an existing relationship by `id` acts only on one of its own type: an
`upsert_relationship` fails on an `id` held by another `rel_type` (change a relationship's type with
`wayai relationships upsert`), and a `delete_relationship` given a `rel_type` fails on a
relationship of any other type.

Ops run **in order inside one transaction**, so the example above creates two records and links them
in a single atomic call: the link resolves the external ids the earlier ops just wrote, and a
resolution miss rolls the whole batch back. Add `--json` for the full per-operation payload; the
default table output prints one summary line per op. A single failing operation rolls the **whole**
batch back and exits non-zero naming the offending index — no partial writes land. A refusal by a
`transactional` [trigger](integrations.md#triggers) rolls it back too, and names no index.

## Bulk import

For a historical backfill, import is the purpose-built path: it writes like ordinary upserts but
**skips trigger fan-out** (no webhooks, no internal/external write cascades fire for backfilled rows),
which is why it needs the dedicated `write:imports` permission on top of `write:records`.

**What a trigger would have written, the import must carry.** An imported appointment does not take its slot: the
slot stays `free`, and an agent offers and books the same time. Nor does an import that cancels an appointment free
its slot, and no later edit of that appointment does. So import the other side too, in its final state (the `slots`
rows, each `busy` or `free` as the appointments leave it), before anyone books on the base, and then
[look for double bookings](integrations.md#finding-double-bookings): nothing refuses two imported appointments on one
slot. The same goes for any status, counter or link your triggers keep.

**Once a base takes bookings, an import can undo them.** An imported row overwrites the record, whatever it says now:
an older `slots` file sets a slot booked since back to `free`, and an imported appointment lands on a slot somebody
already holds. Import only the slots the base does not have yet, each as `free`. Then load the appointments it does not
have yet with [`wayai bases batch`](#batch-atomic), which overwrites existing ones too but fires the triggers: they mark
the slots `busy`, and refuse the whole batch when one is taken. That refusal does not say which appointment: load in
small batches, and one by one after a refusal.

```bash
wayai bases import run <record_type> --file patients.ndjson --base <base>  # one JSON object per line
wayai bases import list --base <base> [--limit <n>] [--offset <n>]         # sessions, newest first
wayai bases import rollback <import_id> --base <base> [-y]                # undo
wayai records export <record_type> --base <base> [--out <file>] [--include-without-external-id]  # the NDJSON `run` loads
```

The CLI streams the file (size is not bounded by memory) and chunks it. It retries a *transient*
failure in place; a run that dies is resumed by hand.

- **Resume.** `run` prints the `request_key` it generated — keep it. If the run dies partway, it
  prints the exact flags to resume with, and you re-run using them: `--request-key <key>
  --start-chunk <n>` and **the same `--chunk-size`**. Chunk numbers are derived from the chunk size,
  so resuming under a different one points index N at different rows; the CLI requires the flag
  explicitly whenever `--start-chunk` is used. Re-run the *same* command with every other flag
  unchanged — a too-high `--start-chunk` skips rows silently, and dropping `--base` resumes into a
  different base entirely. `--chunk-size` is ≤ 1,000; `--no-finalize` leaves the session open for a
  later resume.
- **Idempotent by `external_id`.** A row whose content already matches is skipped without a write, so
  re-running a full refresh only rewrites actual changes.
- **Every validation and write lock applies** exactly as on normal writes: import into an
  `immutable` record type is create-only. Native record types only — a source-backed type cannot be
  bulk-written.
- **Sessions expire, and the month boundary is handled for you.** A session idle for 24h has its slot
  reclaimed. A session also cannot outlive the UTC month it was granted in, because its allowance
  snapshot *is* that month's grant — but the CLI recovers that one in place: it begins a fresh
  session, re-sends the in-flight chunk, and carries on. Already-written rows hit the unchanged-row
  skip, so the boundary costs one extra `begin`, not a re-import. **What it does change is undo:** the
  logical run now spans **two `import_id`s**, and the CLI says so on the spot
  (`this run now spans two import_ids; undo needs both`). Roll back each one — a single
  `rollback <import_id>` leaves the other half of the import live.

**Undo.** `wayai bases import rollback <import_id>` soft-deletes only the rows the import **created** —
a row it merely overwrote stays, keeping the imported values (there is no version-revert). Links
pointing at deleted rows go too, so nothing dangles, and so does a file such a link owned (a
[`cascade`](files.md) link), even one attached after the import, unless another owning link still holds it. It works in pages and the CLI loops until
complete; retrying is always safe, since pages already swept stay swept. **In a terminal** it shows
how many live records it will delete (those [kept](#reviewed-records-x-review) left out) and asks to
confirm, or asks nothing when that is none. **Off a TTY — a script, CI, or an agent — a missing
`--yes` is REFUSED, never assumed**: the prompt would have no one to answer it, so the command errors
out rather than sweeping unattended. Pass `--yes` deliberately when you mean it. Like the import
itself it **fires no triggers**, so a trigger that syncs deletions elsewhere will not see them. Rows
already deleted and purged (after `retention_days`) are out of reach. **Re-importing with corrected data is usually the better fix** — rows upsert by
`external_id`, so a corrected re-run overwrites in place.

**Export.** `wayai records export <record_type> --base <base>` writes a record type's records as the
file `import run` loads — one `{external_id, data}` line each, with `external_source` when the record
has one — to stdout, or to `--out <file>`; what it exported, and any warning, go to stderr. It is how
records travel between bases, a preview's to production included, since a promotion carries config
only ([config-as-code.md](config-as-code.md#environments-preview-production-promote)):

```bash
wayai records export plans --base crm--dev --out plans.ndjson
wayai bases import run plans --file plans.ndjson --base crm
```

It exports the records `records query` lists — not deleted ones — with their fields only:
no relationships, attachments or history. **A record without an `external_id` is left out**, and the
count is printed: the import would have no key to update it by. `--include-without-external-id`
writes those as `{data}` lines, which every import run creates again, so re-running doubles them. A
base written during the export may be read inexactly; the command warns when the count it read
differs from the count at its start.

Import rows are metered against a plan entitlement (`import_rows_included`), separate from the record
cap; rows past the allowance are metered per request, so send rows in reasonable batches — smaller
chunks never cost less. Only rows actually **written** count: skipped rows and replayed chunks are
free. Beginning and finalizing a session are
free; each rollback page is metered.

## Output and input conventions

- `--json` (or `--output json`) on any Data command for machine-readable output; the default is a
  table, and `bases promote` a summary of the changes and failing checks (`--json` for the whole answer).
- Any `--data`, `--schema`, `--sources`, `--operations` or `--filter` flag accepts inline JSON
  (`'{"key":"value"}'`) or a file reference (`@path/to/file.json`).
- **Confirmation is not one convention — check the command before scripting it.** Three shapes, and
  commands that never ask take no `-y`: `bases import run` refuses it (`error: unknown option '-y'`), so
  run it as it is from a script, CI or an agent:
  - `bases credentials delete`, `bases tokens prune` and `bases import rollback` **refuse** without
    `-y`/`--yes` when stdin/stdout are not TTYs, exiting non-zero. Pass it from a script, CI, or an
    agent.
  - `bases tokens revoke` is otherwise unguarded: an ordinary token is revoked permanently by the
    first call. Only a token the server reports as live (recently used, or toolset-bound) is held
    back: in a terminal it asks "Revoke anyway?", which `-y`/`--yes` answers; off a TTY there is no
    prompt, so it prints the reason and exits 1, `--yes` included — only **`--force`** revokes a live
    token there. See [toolsets.md](toolsets.md).
  - The ontology deletes (`records delete`, `record-types delete`, `relationship-types delete`,
    `relationships delete`) always ask: with no input left to answer they **refuse and exit
    non-zero**, deleting nothing; on an open pipe that never closes they wait. `-y` or a piped `y` goes ahead.
