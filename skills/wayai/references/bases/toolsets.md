# Toolsets and Actions (the MCP factory)

How a base publishes a **purpose-built MCP server** for an agent: Actions (the tool definitions), toolsets (the surface that composes them), the tokens that reach them, and the credentials behind them. Open this when you are about to author or debug a curated tool surface over base data — for the base ontology itself see [`records.md`](records.md) and [`querying.md`](querying.md); for the config-as-code round trip see [`config-as-code.md`](config-as-code.md).

An agent connected to a toolset sees `create_invoice`, `list_payments` — its own domain verbs. It never sees generic record CRUD, and no Data-platform concepts at all.

**Contents**

- [Actions](#actions)
- [Composite Actions](#composite-actions)
- [Query Actions](#query-actions)
- [Privileged query Actions](#privileged-query-actions)
- [SQL Actions](#sql-actions)
- [Privileged SQL Actions](#privileged-sql-actions)
- [Toolsets](#toolsets)
- [File tools](#file-tools)
- [Customer scope](#customer-scope)
- [Reviewed record types](#reviewed-record-types)
- [The MCP connection URL](#the-mcp-connection-url)
- [Which base serves a slug](#which-base-serves-a-slug)
- [Promotion blocking](#promotion-blocking)
- [Per-Action grammar](#per-action-grammar)
- [API tokens](#api-tokens)
- [Credentials behind a base's integrations](#credentials-behind-a-bases-integrations)
- [Modeling principles for agent consumption](#modeling-principles-for-agent-consumption)
- [Tool design principles](#tool-design-principles)
- [Recipes](#recipes)

---

## Actions

An **Action** is *one record type + one operation* (`create` / `get` / `list` / `update` / `delete`) under an immutable slug `id`. The Action owns all guard and shaping config — `filterable_fields`, `expose_*`, `default_*` on reads; `writable_fields`, `precondition`, `binding` on writes — and **its `id` is the agent-facing tool name**. Name it for the job (`book_slot`, `find_patient_by_phone`), not for the table.

```bash
wayai actions upsert get_invoice    --base my-base --record-type invoices --operation get
wayai actions upsert list_invoices  --base my-base --record-type invoices --operation list
wayai actions upsert create_payment --base my-base --record-type payments --operation create
wayai actions upsert list_payments  --base my-base --record-type payments --operation list

wayai actions list   --base my-base
wayai actions get    get_invoice --base my-base
wayai actions delete get_invoice --base my-base [-y]
```

| Flag | Notes |
|------|-------|
| `--record-type <t>` | The record type the Action operates over (single-op; omit for a composite) |
| `--operation <op>` | `create` \| `get` \| `list` \| `update` \| `delete` |
| `--description <d>` | Agent-facing description |
| `--config <json>` | Full Action config; `@file.json` reads it from disk. Merged with the flags above when both are given |

A `list` Action with **no** `filterable_fields` generates a tool with **no parameters at all** (machinery is hidden by default) — right for a small catalog the agent reads whole. If the tool is meant to filter, declare the fields:

```bash
wayai actions upsert search_invoices --base my-base --record-type invoices --operation list \
  --description "Find a customer's invoices, optionally narrowed by status" \
  --config '{ "filterable_fields": [
    { "field": "customer_id", "match": "exact" },
    { "field": "status", "optional": true }
  ] }'
```

`search_invoices` is shaped the way [the push-time warnings](#tool-design-warnings-at-push) want: `customer_id` is the tool's question so it stays required, and it takes an exact match safely because the **native** `invoices` schema declares the root `customer_id` property as `x-fk` into `customers` — a made-up id is rejected by the foreign-key probe rather than silently matching nothing. The referencing record type must have `sources: []`; nested or composed `x-fk` and relationship-data declarations are rejected at config write. `status` is a genuine narrowing filter, so it is marked `optional`. An exact-match string with neither a closed set nor a foreign key behind it is the shape to avoid.

### `create`, `update` and create-only

Pick the write by what should happen to a record that already exists:

| Action | Record with that `external_id` exists | None exists |
|--------|---------------------------------------|-------------|
| `create` | **Replaced whole**: every field the call leaves out of `data` is erased | Created |
| `update` | Merged: only the fields sent change, the rest keep their values | Not found (404); a composite `update` step creates it instead |
| `create` with `precondition` `{ "field": "version", "op": "is_null" }` | Refused (409), nothing written | Created |

- **A `create` by an existing `external_id` is a full replace, not a merge.** That makes it a safe retry, but a caller that sends only some fields (a page form that shows only some of them, say) erases the others. Give such a caller an `update` Action, or make its `create` create-only.
- **The answer says which happened**: a record write answers the record with `created: true` when it made the record (a composite `update` step that found none included) and `created: false` when it wrote over one. Each record a composite or `batch` writes carries the same flag. A record type backed by an [external source](integrations.md) answers as its source does, without the flag, while the base's integrations are on; with them off, the base answers it like any record it stores.
- A `create` without an `external_id` always creates a new record.
- The generated `create` tool says all this to the agent, in its description and on its `external_id` parameter; a `description_override` replaces the description, never the parameter's.

## Composite Actions

An Action can instead be a **composite** — an ordered list of write `steps[]` executed **atomically** as one MCP tool. All steps commit together or none do, so the agent gets a single semantic call (`place_order`) instead of a create-then-link-then-update sequence it could leave half-applied.

- Each step is one native write: a record `create`/`update`/`delete`, or a relationship `create`/`delete`. Give each a unique `key` — it namespaces that step's inputs on the generated tool. A composite carries `steps` **instead of** the top-level `record_type`/`operation`, so it is authored with `--config` only (the flags cover single-op).
- **Per-step write shape.** A record step's `writable_fields` bounds its `data` exactly as on a single-op Action: a key outside the list is rejected, and a renamed `param` is the key the agent sends. An `update` step changes only the fields it sends when its `external_id` names an existing record, and creates the record otherwise. A relationship `delete` step removes only a relationship of its own `rel_type`.
- **Per-step guards, AND-combined.** A step may carry a `precondition` (the same compare-and-set Filter DSL as a single write). If *any* step's precondition fails, the whole Action is rejected (409) and nothing is written — so one call can be gated on the current state of several records at once.
- Steps must be **native** record types. A proxy- or source-backed record type cannot join the atomic write and is rejected when you save the Action.

```bash
wayai actions upsert place_order --base my-base --config '{
  "description": "Create an order and its first line atomically",
  "steps": [
    { "key": "order", "record_type": "orders",      "operation": "create", "writable_fields": [{ "field": "status" }, { "field": "total" }] },
    { "key": "line",  "record_type": "order_lines", "operation": "create" }
  ]
}'
```

Reference it from a toolset like any Action (`--action place_order`). The generated tool takes one input object per step key: record steps take `data` (plus `external_id` for an idempotent upsert, or `id` for delete); relationship steps take `source_record_type`/`target_record_type` plus, per endpoint, exactly one of the internal id (`source_id`/`target_id`) or the external key (`source_external_id`/`target_external_id`, with optional `source_external_source`/`target_external_source`), an optional relationship-level `external_id`/`external_source` (the link's own key — makes a re-run of the whole Action idempotent for that step), and `id` for delete. The agent never sees the preconditions.

**Cross-step references work through external ids.** Set an `external_id` on a create step and address the link step's endpoint with `source_external_id`/`target_external_id` — steps run in order inside one transaction, so the link resolves the record the same Action just created. Referencing a same-Action record by its *server-assigned* id remains impossible: the id does not exist until the step runs. A miss rejects the whole Action.

## Query Actions

A **query Action** is a read-only query you write once, as named steps over the base's record types, with typed parameters the agent fills. It is one tool that can do what a `list` Action's filters over a single record type cannot: join record types, check a value against another type's records, negate a membership, group and count, or add a column the agent relays. The agent never sees or writes the query.

The base runs it on its own live records at each call, so it answers as of the call: nothing lags behind the latest write. It reads each record type as a `list` tool of that type would for the same call ([Who is served one](#who-is-served-a-query-action)). The query is checked against the base's record types whenever it, a shared rule or a record type it reads is written ([What a write checks](#what-a-write-checks)).

```yaml
# actions/free_slots.yaml
id: free_slots
description: Free slots of a service, with the professional who holds each
params:
  - name: service_id
    type: String
    description: The service's external_id, from list_services
    pattern: ^svc-[a-z0-9-]+$
  - name: starts_after
    type: DateTime64(3, 'UTC')
    optional: true
    description: Earliest start
limit: 20
samples:
  - { service_id: svc-cardio }
  - { service_id: svc-cardio, starts_after: "2027-01-04T12:00:00Z" }
query:
  free:
    records: slots
    where: "data.status = 'free' and data.service_id = $service_id and ($starts_after = null or data.starts_at >= $starts_after)"
  pros:
    records: professionals
    where: external_id in free.data.professional_id
  answer:
    from: free
    join:
      pro: { with: pros, on: { external_id: data.professional_id } }
    columns:
      slot_id: id
      starts_at: data.starts_at
      professional: pro.data.name
    order: [starts_at]
```

Here `slots` declares `status`, `service_id`, `professional_id` and `starts_at` (`{ type: string, format: date-time }`), and `professionals` declares `name`. Push it as `actions/free_slots.yaml` ([`config-as-code.md`](config-as-code.md)), or with `wayai actions upsert free_slots --base my-base --config @free_slots.json`. An Action holds either `query` or `sql`, never both, and a query Action takes no `record_types`: what it reads is what its query names.

### The query format

`query` maps step names to steps. The step named `answer` is what the call answers; every other step must be used by it, directly or through another step. A step is one of three things:

- **Rows**: an object that reads records or another step's rows and shapes them (the keys below).
- **A value**: an expression, worked out once per call (`insurer_words: words(first(insurer.data.name))`).
- **A shared rule**: `{ use: <rule id>, with: { <its parameter>: <expression> } }`. Its steps are then named `<this step>.<rule step>` ([Shared rules](#shared-query-rules)).

A rows step runs its keys in this order:

| Key | What it does |
|---|---|
| `records: <type>` | Reads every live record of a native record type of the base. Each row has `id`, `external_id`, `external_source`, `version`, `created_at`, `updated_at`, `cancelled` and `data` (the record's fields: `data.status`; a field name with a `-` is written in quotes, `data.'start-date'`) |
| `from: <step>` | Takes the rows of another step instead (`from: plan.same` for a shared rule's step). A step takes `records` or `from`, never both |
| `where` | Keeps a row when the expression is true |
| `join` | `{ <name>: { with: <step>, on: { <its column>: <expression here> }, optional: true } }`: pairs each row with every row of that step whose columns match; the match is then `<name>.<column>`. A row with no match is dropped, or kept with `<name>` null when `optional: true`. At most 8 |
| `each` | `{ <name>: <list> }`: one row per item of a list, such as a list field of objects (`each: { rule: data.insurer_rules }`), the items in the list's order and with no index. It runs after `where`, which cannot name the item: test it in `having` ([Items of a list](#items-of-a-list)). At most 4 |
| `group` | `{ <key>: <expression> }`: one row per distinct key. After it, a name of the rows read is the list of the group's values (`data.amount` is every member's amount) and `count()` is the group's size. At most 8 keys |
| `columns` | `{ <name>: <expression> }`: values added to each row; a column may use another column of the step. At most 100 |
| `having` | Keeps a row when the expression is true, after `columns` |
| `order` | A list of expressions, or `{ by: <expression>, direction: desc }`. At most 8 |
| `limit` | The most rows the step keeps, 1 to 1,000 |

A step's rows are named by the step: `count(free)` and `exists(free)` read them, and `free.data.professional_id` is the list of that field over every row, which `in`, `contains_any` and `flatten` take. The `answer` step must have `columns`, and they are exactly what each answered row holds: plain values or lists of plain values (name an object's fields one by one). An `answer` with no `records` or `from` answers one row, the shape of a count or a check.

**Expressions.** Text in single quotes (`'free'`, with `\'`, `\n`, `\t`), numbers, `true`, `false`, `null`, lists (`['canceled', 'no_show']`), parameters (`$service_id`), and `and`, `or`, `not`, `=`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `not in`, `+`, `-`, `*`, `/`. There is no SQL in it: `AND`, `LIKE`, `IS NULL`, `CASE` and the like are refused, and the fault names what to write instead. Write the YAML value in double quotes when it starts with a quote or holds `: `.

**Types come from the record type's JSON Schema.** A `string` field is text (with `format: date-time`, a datetime; with `enum`, a text compared only with its values: `data.status = 'fre'` is refused), `number` and `integer` are numbers, `boolean` is yes or no, an `array` is a list of its `items`, an `object` has its `properties`. A field with no single declared type is refused where its type matters: wrap it in `text()`, `number()` or `datetime()`. A stored value of another JSON type than its field declares reads as `null`.

**Missing values.** A field a record does not hold, and an optional parameter the agent leaves out, are `null`. Only `= null` and `!= null` ask whether a value is missing; any other comparison with `null` is false, so an optional filter is written `$starts_after = null or data.starts_at >= $starts_after`. A list is never `null`, only empty: test it with `exists()`.

**Functions.** The list is closed:

| Kind | Functions |
|---|---|
| Choice | `if(condition, value, …, otherwise)` (pairs, then a last value), `coalesce(a, b, …)` |
| Text | `fold` (lower case, accents dropped, every run of other characters one space, none at either end: `fold('  Rede  800 ')` is `'rede 800'`; `null` when no letter or digit is left), `words` (the words of `fold`), `lower`, `length`, `contains`, `starts_with`, `concat`, `digits`, `text`, `number`, `round(n, places)` |
| Time | `now()`, `today()`, `datetime(text)`, `date(t)` (`YYYY-MM-DD`), `time(t)` (`HH:MM`), `weekday(t)` (0 is Sunday), `add_minutes(t, n)`, `minutes_between(a, b)` |
| Lists and steps | `count`, `exists`, `first`, `sum`, `avg`, `min`, `max`, `any`, `all`, `contains_all`, `contains_any`, `except`, `append`, `sort`, `distinct`, `take(list, n)`, `flatten`, `equal_words` |

`append(a, b)` joins two lists of one type, `a`'s items then `b`'s. One value is no list (`append(): value 2 must be list, not text`): write it as one, `append(data.tags, [$tag])`. A list field a record does not hold is empty, so `append` of it is the other list.

A query holds at most 60 steps and 32,000 characters, and one expression at most 2,000.

#### Items of a list

A step's `where` runs before its `each`, so it cannot name the item (`there is no 'rule' here`): keep the items you want with `having`, which runs after `each` and `columns`. To answer each record's first matching item, keep the matches in one step and group them by record in the next; a group keeps its members in the order they came, so `first()` reads the first match:

```yaml
query:
  matches:
    records: professionals
    each: { rule: data.plan_group_limits }
    having: rule.insurer_id = $insurer_id
  answer:
    from: matches
    group: { pid: external_id }
    columns:
      professional_id: pid
      mode: first(rule.mode)
```

A record with no matching item has no group. To keep it, with `null` for its match, join the grouped step back to the records with `optional: true`.

### Parameters, `timezone` and `limit`

- **`params`** are declared as on a [SQL Action](#sql-actions): `name`, `type` (`String`, `Int64`, `Float64`, `Bool`, `Date`, `DateTime64(3, 'UTC')`, `Array(String)`, `Array(Int64)`), `optional`, and the `description`, `enum` and `pattern` the generated tool holds an argument to. The query reads each as `$name`; a `Date` is the text `YYYY-MM-DD`.
- **`timezone`**: the IANA zone (`America/Sao_Paulo`, `UTC`) the query reads local days and times in, so a call answers the same whoever makes it. `date()`, `time()`, `weekday()` and `today()` need it, and so does `datetime()` of a text with no zone of its own: without it, the query is refused (`date() reads a local day or time: name the query's timezone`). A stored datetime without a zone is read in it, or in UTC when the query names none.
- **`limit`**: the most rows a call answers, 1 to 200 (default 50). When more matched, the answer says `truncated: true`.

```yaml
# actions/day_agenda.yaml
id: day_agenda
description: A professional's appointments on one day, by the clinic's clock
params:
  - name: professional_id
    type: String
  - name: day
    type: Date
    description: The day, YYYY-MM-DD
timezone: America/Sao_Paulo
samples:
  - { professional_id: pro-ana, day: "2027-01-05" }
query:
  answer:
    records: appointments
    where: data.professional_id = $professional_id and date(data.starts_at) = $day
    columns:
      at: time(data.starts_at)
      service_id: data.service_id
    order: [at]
```

### Shared query rules

A rule several query Actions apply — which plan a patient means, which professionals take an insurer — is written once as a **shared rule**, so it cannot drift between them. It lives in `query-rules/<id>.yaml` and is pushed, promoted, cloned and pulled like an Action; there is no CLI command of its own. Its `id` is the name a `use` step gives: letters, digits and `_`, a letter first. It holds `params` (declared as a query's, without `description`, `enum` or `pattern`) and `steps` (in the query format, with no `answer`):

```yaml
# query-rules/match_plan.yaml
id: match_plan
description: "The plan a patient names, among the insurer's plans: the same one (by name, or by its words) and those alike"
params:
  - name: insurer_id
    type: String
    optional: true
  - name: plan_name
    type: String
    optional: true
steps:
  insurer:
    records: insurers
    where: external_id = $insurer_id
  insurer_words: words(first(insurer.data.name))
  asked: "if($plan_name = null or $plan_name = '', null, coalesce(fold($plan_name), ''))"
  asked_words: "if(asked = null, null, coalesce(except(words($plan_name), insurer_words), []))"
  refused:
    records: plan_coverage
    where: data.insurer_id = $insurer_id and data.not_accepted = true
  groups:
    records: plan_groups
    where: data.insurer_id = $insurer_id
  plans:
    records: insurer_plans
    where: data.insurer_id = $insurer_id
    columns:
      name: "coalesce(data.name, '')"
      key: "coalesce(fold(name), '')"
      plan_words: "coalesce(except(words(name), insurer_words), [])"
      is_refused: external_id in refused.data.plan_id
      is_ruled: is_refused or external_id in flatten(groups.data.plan_ids)
  same:
    from: plans
    where: "asked != null and (key = asked or (exists(asked_words) and equal_words(plan_words, asked_words)))"
  alike:
    from: plans
    where: "is_ruled and (contains_all(plan_words, asked_words) or (exists(plan_words) and contains_all(asked_words, plan_words)))"
```

A query uses it with `plan: { use: match_plan, with: { insurer_id: $insurer_id, plan_name: $plan_name } }` and reads `plan.same`, `plan.alike`, `plan.insurer`. `with` binds each parameter to an expression of the query; a required one left out is refused, and an optional one left out is `null`. A query runs only the rule's steps it reads, directly or through other steps of the rule: the rest are neither run nor charged, and a record type only they read is not among the types the query reads ([Who is served one](#who-is-served-a-query-action)). The rule's own write still compiles every step of it. A step of the query itself that its answer never uses is refused (`<step>: is never used by the answer`). A rule may use another, at most three deep. A base holds at most 100 rules. Each call reads the rule as stored now, so a change to it applies to every query that uses it on their next call. A rule is not deleted while a query Action or another rule uses it (`Query rule 'match_plan' is used by query Action 'check_insurer_plan': remove those uses first`); `wayai push --prune` deletes toolsets, Actions and shared rules before record types, a rule after the rules that use it.

### What a write checks

A query Action's write — `wayai actions upsert`, a push, a promotion — is refused with 400, naming every fault of every query Action and rule together, when:

- its own shape is wrong: a key of a SQL, single-op or composite Action beside `query`, a `limit` out of range, a `timezone` that is no IANA zone, `samples` that is not a list of at most 20 objects naming only declared parameters, or `privileged` without its `output`;
- its query does not compile against the base's native record types and shared rules: a step, field, function, parameter or rule it names is not there, or a value is of the wrong type. Each fault names where it is and, often, the name you meant (`plan.plans.columns.name: 'data' has no field 'name' (there is: insurer_id)`);
- it reads a record type whose own `x-archival` archives its records, without naming it in `accepts_missing_archived`, or names there a type it does not read ([Archived records](#archived-records-and-accepts_missing_archived)).

The same check runs on every other write that could break a query: a shared rule's write or delete, a record type's write or delete, a `batch` that writes record types, and a push. Changing a record type so that a query no longer compiles (dropping a field it reads, say) is refused, naming the query Action. A push checks the base it leaves: a query Action or rule whose file you deleted stays on the base unless you pass `--prune`, so it must still fit what the push changes (the refusal says `not in the pushed files, so left on the base`); with `--prune`, which asks before the push applies, it is judged gone. A preview clone and a rollback copy what was live and are not checked. A query Action that no longer fits (stored before these checks) is refused at each call: `Query '<id>' no longer fits this base. Ask its author to check it.`

### Limits, and what a refusal says

Each call is held to fixed amounts, counted, never timed, so the same call on the same records always gets the same verdict:

| Limit | Per call |
|---|---|
| `scanned_rows` | 120,000 records looked at |
| `scanned_bytes` | 20 MB of record bodies read |
| `kept_rows` | 20,000 rows kept by steps, joins and `each`, over all steps |
| `kept_bytes` | 8 MB of the records kept |
| `work` | 3,000,000 units, charged by the characters and items each operation touches |
| `answer_bytes` | 256 KB of answer |

A call that would pass one is refused whole, never answered in part: 400 `VALIDATION_ERROR`, `Query '<id>' needs to read more than one call may (its scanned rows limit), so it is refused rather than answered in part.`, with the limit in `details.limit`. Such a refusal bills one operation, as an answer does.

What counts:

- **Every step that reads a record type counts each of the type's live records** in `scanned_rows`, whatever its `where`. Its `where` keeps the other records' bodies from being read when it, or a condition it joins with `and`, tests `id`, `external_id` or a text field for a value or a list of values the row does not decide (`external_id = $id`, `external_id in free.data.professional_id`), or a yes/no field for `true` (`data.not_accepted = true`): fewer bytes and less work. That holds only for a call no access rule holds (below); a call held to one reads and judges every record of the type.
- A step is worked out once per call however many others name it; a shared rule used twice is read twice.
- A record type whose `x-access` entries [inherit](access.md#inherit-entries) from another makes each read of it look up the records it references, each once per call: more scanned rows and work for every such call.
- A `join` or an `each` keeps every row it makes: a join of 200 rows with 200 that all match makes 40,000, past `kept_rows`.

Keep each query well inside these on production's records, and narrow the step that reads the most: filter it by a parameter or by `external_id`, read a step's matches (`external_id in other.data.x`) rather than the whole type, or split the query into two Actions. `samples` show how close each call comes (below).

### `samples`, the push report and the promote trial

`samples` lists the calls a query Action is tried with: at most 20, each an object of parameter values. With none, it is tried once with no arguments, where a required parameter fails that call. Give one sample per kind of call the agent makes, with values that find records.

- **Push** applies, then tries each query Action it adds or changes (every one, when it changes a shared rule or a record type) with each sample on the preview's records, read-only, as a call no access rule holds would read them: the most a call can read. It prints, to stderr, each call's rows and the two limits it came closest to, as shares, and warns when the call, at ten times the records, would pass a limit: `At ten times the records, this call would pass its kept_rows limit: narrow the step that reads the most before the base grows.` The estimate grows each step's reads and kept rows ten times, and what a `join` or `each` keeps by the product of its sides. It is advice: a push is never refused on it. A sample that fails (a value its parameter refuses, a required one left out) is reported as not run.
- **Promote** (`wayai bases promote`, `--dry-run` too) tries the query Actions it writes the same way on **production's** records, before it writes anything, and prints the same report (`--json`: the answer's `query_report`). It is refused when any call passes a limit there (`Query Actions that cannot serve on production's records: '<id>' (samples[0] reached its work limit). Narrow the step that reads the most …`), when the engine could not run a call (`could not be run`, a fault the platform is alerted to), or when production cannot run the trial. A failed sample does not refuse it.

The report starts `Query Actions tried on preview "<base>"'s records` (or `production "<base>"`), one block per Action. CLI 0.3.544 and older print none of it, though the answer carries it: `wayai update`. `wayai actions upsert` writes one Action without trying it: push, or `wayai bases promote --dry-run`, to see it tried.

Both also print, per query Action, how many records of each type it reads are already archived out of the base, which it does not see (below), up to 1,000 of each type, and fewer when the query reads more than 50 types, which share 50,000 (`1000+`, or the smaller count with `+`, past it); a base of the `local` analytics tier keeps every record, and says so.

### Archived records and `accepts_missing_archived`

A query reads only the records the base holds live: never an archived one. Two things archive records ([records.md](records.md#cancellation--archival)):

- **A record type's own `x-archival`** — `mode: immutable`, or `archive_when` (or the older `terminal_field`) — archives its records whatever the base's size. A query Action reading such a type is refused until it names the type in `accepts_missing_archived`, saying that the records gone from the base do not matter to its answer:

  ```yaml
  # actions/open_orders.yaml: orders archive when their status reaches delivered or cancelled
  id: open_orders
  description: A customer's open orders
  params:
    - name: customer_id
      type: String
  accepts_missing_archived: [orders]
  samples:
    - { customer_id: cus-1 }
  query:
    answer:
      records: orders
      where: data.customer_id = $customer_id
      columns:
        order_id: external_id
        status: data.status
      order: [order_id]
  ```

  Without it: `reads 'orders', whose x-archival (archive_when) archives its records out of the base, where a query no longer sees them: name 'orders' in accepts_missing_archived to accept that, or take archive_when off the record type`. Naming a type the query does not read is refused too.
- **The larger-base sweeps** (records in a workflow's end state, and records unwritten for 90 days, in a base above 10,000 active records) never take a record type a query Action reads, unless every query Action reading it names it in `accepts_missing_archived`. A type that is only ever growing (appointments, messages) then stays whole in the base; give it [`x-archival.age_field`](records.md#cancellation--archival) and accept it, so a record leaves only once its own date is also past the window.

A SQL Action could read archived records; when you convert one that did (`archived = true`, or no `archived = false`), decide whether the answer still holds on live records alone.

### Who is served a query Action

A query reads each record type as a `list` tool of that type reads it for the same call: only the records the call's [access set](access.md) reaches, and of a type whose person entries are in `enforce`, only those of the people the call is for, [list fields](access.md#list-fields) and [inherit entries](access.md#inherit-entries) included. None of the refusals a SQL Action meets over such types, or while a type's access values are being updated, applies to it. Records the call may not read are left out before any step sees them, and the answer's `meta.limited_to_readable_records` names each type the call's access held. A call that reaches **no** record of a type its query reads is refused (`ACCESS_REFUSED`) rather than answered as if the type were empty, since "no clash, so the time is free" would then be false. That is decided by the type's `x-access` and the call's access set, never by the records: a type that holds no record, or none a step keeps, answers as empty (`count()` is 0, `exists()` false).

- **A [customer-facing call](access.md#customer-facing-calls)** is served one only when every record type its query reads holds `x-access: [{ shared: true }]`, and refused it otherwise with `ACCESS_REFUSED`, unless it is [privileged](#privileged-query-actions). A step added later that reads another type can stop it being served to such calls.
- **A [reviewed record type](#reviewed-record-types)'s reader** may not hold one whose query reads the type.
- **A token** not bound to the toolset calls it with `read:records`, and [minting](#permissions-and-scope) a bound token covers the record types its query reads.

**What a call can learn.** A query cannot choose which records it probes: under an access rule, every step reads and judges every record of its type, whatever its `where`, and charges each the same whatever the caller may read. What still depends on records the caller cannot read is how much a call uses, so a call near a limit may be refused because of them. Keep every query well inside its limits on production's records, so that a refusal at a limit never happens and tells nothing.

On a WayAI hub, a customer-facing agent may hold one on any toolset the hub lets it hold ([Base Toolset](../connections.md#base-toolset)), held to the rule above.

The generated tool takes the parameters as its arguments, each refused when it is blank, outside its `enum` or off its `pattern`, and answers `{ "data": [ …rows… ], "meta": { "rows": n, "truncated": false } }`, as a SQL Action's does. Its description is the Action's, plus a line on the row limit and that rows are read from the base's records as of the call. `wayai toolsets get --resolved` lists each under `query_actions`: its tool name, description, parameters, the record types its query reads, and its limit — never its query. A call bills one operation, answered or refused at a limit; one refused for its arguments or its access bills nothing. It runs on a base of the `local` analytics tier as on any other.

### Privileged query Actions

A **privileged** query Action answers a question about everyone's records without showing any of them, as a [privileged SQL Action](#privileged-sql-actions) does, with the same rules: `privileged: true` beside `output` (each `{ name, type }`, `boolean`, `number` or `string`, at most 16), no `limit`, exactly one answered row of those columns, no ids and no field that identifies a record or a person, and only on a toolset holding no enabled `batch`. Its query reads every live record of each type it reads, whoever calls it: no access set, dimension or person narrows it, and a customer-facing call is served it over any record type. A reviewed record type's reader is still refused one that reads the type.

```yaml
# actions/team_count_upcoming_uses.yaml
id: team_count_upcoming_uses
description: How many upcoming appointments (not cancelled or closed) and upcoming slots use a professional, a service or an insurer. The team page checks it before deleting one.
params:
  - name: ref
    type: String
    description: The external_id of the professional, service or insurer.
samples:
  - { ref: pro-ana }
privileged: true
output:
  - name: upcoming_appointments
    type: number
  - name: upcoming_slots
    type: number
query:
  upcoming:
    records: appointments
    where: "coalesce(data.status, 'scheduled') not in ['canceled', 'completed', 'no_show'] and data.starts_at >= now() and (data.professional_id = $ref or data.service_id = $ref or data.plan_id = $ref)"
  slots:
    records: slots
    where: data.starts_at >= now() and (data.professional_id = $ref or data.service_id = $ref)
  answer:
    columns:
      upcoming_appointments: count(upcoming)
      upcoming_slots: count(slots)
```

The SQL Action it replaces:

```sql
SELECT
  countIf(record_type = 'appointments'
    AND ifNull(data.status.:String, 'scheduled') NOT IN ('canceled', 'completed', 'no_show')
    AND parseDateTime64BestEffortOrNull(data.starts_at.:String) >= now()
    AND (data.professional_id.:String = {ref:String} OR data.service_id.:String = {ref:String} OR data.plan_id.:String = {ref:String})) AS upcoming_appointments,
  countIf(record_type = 'slots'
    AND parseDateTime64BestEffortOrNull(data.starts_at.:String) >= now()
    AND (data.professional_id.:String = {ref:String} OR data.service_id.:String = {ref:String})) AS upcoming_slots
FROM records
WHERE org_id = {org_id:String} AND base_id = {base_id:String}
  AND record_type IN ('appointments', 'slots')
  AND deleted = false AND archived = false
```

Each `countIf` became a step and a `count()`; the scoping, `deleted` and `archived` conditions went away, since a query reads only the base's live records; `ifNull` became `coalesce`; and `starts_at`, declared `format: date-time`, compares with `now()` as it is.

### Converting a SQL Action

1. Keep `id`, `description`, `params` (unchanged: the agent's tool does not change), `limit`, `privileged` and `output`.
2. Remove `sql` and `record_types`: what a query Action reads is what its query names.
3. Write `query`: one step per record type the SQL reads, its `WHERE` as the step's `where`; a `JOIN` as a `join` on a step of the other type; `ARRAY JOIN` as `each`; `GROUP BY` as `group`; the `SELECT` list as the answer's `columns`; `ORDER BY` as `order`. Drop the `org_id`, `base_id`, `deleted` and `archived` conditions: a query reads only the base's live records.
4. Write each `{name:Type}` placeholder as `$name`, and each `Nullable` comparison as `$name = null or …`.
5. Add `samples`, and `timezone` if it reads local days or times; name in `accepts_missing_archived` each type it reads whose own `x-archival` archives records.
6. Push to a preview, read the report, and compare the answers: call the tool with the same arguments before the push, while the SQL Action answers, and after it, with `wayai call-toolset-tool --hub <preview hub> --connection <its Base Toolset connection> --tool <tool name> --args '<json object>'` ([cli-commands.md](../cli-commands.md)). A yes/no column answers `true` or `false`, where the SQL answered `1` or `0`.

For example, the clinic's `list_insurers` read four record types in one SQL statement, folding each into arrays and joining them back:

```sql
SELECT ins.1 AS external_id, ins.2 AS name, if(has(ruled, ins.1), 'listado', 'sem_restricao') AS plans_policy
FROM (
  SELECT
    groupArrayIf((external_id, data.name.:String, data.inc_link.:String = 'own_credential' OR has(data.types.:`Array(Nullable(String))`, 'private_internal')), record_type = 'insurers') AS insurers,
    groupUniqArrayIf(data.insurer_id.:String, record_type = 'insurer_coverage' AND notEmpty(data.service_ids.:`Array(Nullable(String))`)) AS covered,
    groupUniqArrayIf(data.insurer_id.:String, (record_type = 'plan_coverage' AND data.not_accepted.:Bool = true) OR (record_type = 'plan_groups' AND notEmpty(data.plan_ids.:`Array(Nullable(String))`))) AS ruled
  FROM (
    SELECT record_type, external_id, data,
      row_number() OVER (PARTITION BY record_type, ifNull(nullIf(external_id, ''), id) ORDER BY archived, updated_at DESC) AS copy
    FROM records
    WHERE org_id = {org_id:String} AND base_id = {base_id:String} AND deleted = false
      AND (archived = false OR record_type IN ('insurer_plans','plan_coverage','plan_groups','insurer_coverage','coverage_exceptions','specialties'))
      AND record_type IN ('insurers', 'insurer_coverage', 'plan_coverage', 'plan_groups')
  )
  WHERE copy = 1
)
ARRAY JOIN insurers AS ins
WHERE ifNull(ins.3, false) OR has(covered, ins.1)
ORDER BY name
```

As a query, each array is a step, and the answer reads their columns:

```yaml
# actions/list_insurers.yaml
id: list_insurers
description: "Insurers the clinic takes. plans_policy: sem_restricao = any plan of it is taken; listado = some plans have a rule of their own, so check the plan with check_insurer_plan."
limit: 200
query:
  covered:
    records: insurer_coverage
    where: exists(data.service_ids)
  refused:
    records: plan_coverage
    where: data.not_accepted = true
  groups:
    records: plan_groups
    where: exists(data.plan_ids)
  answer:
    records: insurers
    where: "external_id in covered.data.insurer_id or data.inc_link = 'own_credential' or 'private_internal' in data.types"
    columns:
      external_id: external_id
      name: data.name
      plans_policy: "if(external_id in refused.data.insurer_id or external_id in groups.data.insurer_id, 'listado', 'sem_restricao')"
    order: [name]
```

The SQL also read archived copies of four types and kept the newest copy of each record (`row_number() … copy = 1`); the query reads each record once, as the base holds it live, and none of these types archives its own records.

Its `check_insurer_plan` was some 45 lines of SQL: a lambda normalising names, a subquery gathering the insurer's plans, refusals and groups with `groupArrayIf`, and word arrays compared with `arraySort` and `hasAll`. The same plan matching is needed by three more of its Actions, so it became the shared rule [`match_plan`](#shared-query-rules) above, and the Action uses it:

```yaml
# actions/check_insurer_plan.yaml
id: check_insurer_plan
description: "Whether the clinic takes an insurer's plan. result: aceito; nao_aceito; or conferir_nome, when the name looks like plans that have a rule of their own (similar_plans): ask for the full name on the card."
params:
  - name: insurer_id
    type: String
    pattern: ^[a-z0-9][a-z0-9._-]{1,}$
    description: The insurer's external_id, from list_insurers.
  - name: plan_name
    type: String
    pattern: ^.{2,}$
    description: The plan's name as the patient gave it or as the card shows it.
limit: 1
samples:
  - { insurer_id: amil, plan_name: Rede 800 }
query:
  plan:
    use: match_plan
    with: { insurer_id: $insurer_id, plan_name: $plan_name }
  answer:
    columns:
      result: "if(any(plan.same.is_refused), 'nao_aceito', exists(plan.same), 'aceito', exists(plan.alike), 'conferir_nome', 'aceito')"
      plan_name: $plan_name
      similar_plans: "if(result = 'conferir_nome', take(sort(plan.alike.name), 6), [])"
```

`fold` and `words` replace the normalising lambda, `equal_words` the sorted word arrays compared, `contains_all` `hasAll`, `if` with several pairs `multiIf`, and `take(sort(…), 6)` `arraySlice(arraySort(…), 1, 6)`.

## SQL Actions

**Write a [query Action](#query-actions) instead.** It does a SQL Action's job on the base's own records, as of the call, held to each call's access as a `list` tool is, and is checked against the base whenever it or what it reads is written. Convert a SQL Action when you next change it ([Converting a SQL Action](#converting-a-sql-action)): keep its `params`, write each table it reads as a step, its `WHERE` as `where`, its `SELECT` as `columns`, its `GROUP BY` as `group`, and remove `sql` and `record_types`. A SQL Action keeps working until you remove it, and you may still fix one; the rest of this section is for those.

A **SQL Action** is a read-only query you write once, with typed parameters the agent fills. It is one tool that can do what a `list` Action's filters over a single record type cannot: join record types, check a date against two fields of each row, negate a membership, aggregate, or add a column of notices the agent relays. The agent never sees or writes the query.

```json
{
  "description": "Free slots of a service, with the professional who holds each",
  "sql": "SELECT s.id AS slot_id, s.data.starts_at.:String AS starts_at, p.data.name.:String AS professional FROM records AS s JOIN records AS p ON p.external_id = s.data.professional_id.:String AND p.org_id = {org_id:String} AND p.base_id = {base_id:String} AND p.record_type = 'professionals' AND p.deleted = false WHERE s.org_id = {org_id:String} AND s.base_id = {base_id:String} AND s.record_type = 'slots' AND s.deleted = false AND s.archived = false AND s.data.status.:String = 'free' AND s.data.service_id.:String = {service_id:String} AND ({starts_after:Nullable(DateTime64(3, 'UTC'))} IS NULL OR parseDateTime64BestEffort(s.data.starts_at.:String) >= {starts_after:Nullable(DateTime64(3, 'UTC'))}) ORDER BY starts_at",
  "params": [
    { "name": "service_id", "type": "String", "description": "The service's external_id, from list_services", "pattern": "^svc-[a-z0-9-]+$" },
    { "name": "starts_after", "type": "DateTime64(3, 'UTC')", "optional": true, "description": "Earliest start" }
  ],
  "record_types": ["slots", "professionals"],
  "limit": 20
}
```

```bash
wayai actions upsert free_slots --base my-base --config @free_slots.json
```

In config-as-code it is `actions/free_slots.yaml`, the query as a block scalar (`sql: |`); see [`config-as-code.md`](config-as-code.md).

- **The query.** One `SELECT` (or `WITH … SELECT`) in ClickHouse's SQL over the `records` table. No command runs this dialect on its own (a production base takes no SQL, and a preview's is SQLite's): the push check plans the query, and a call answers the engine's error, which is why a new read is a [query Action](#query-actions), tried first with `wayai bases query` ([querying.md](querying.md#one-off-queries)). It must scope by `{org_id:String}` and `{base_id:String}`, which the server binds on every call; add `deleted = false`, and `archived = false` when archived records should not count.
- **Parameters.** Every value the agent supplies is a typed parameter, `{name:Type}`, declared in `params` with one of these types: `String`, `Int64`, `Float64`, `Bool`, `Date`, `DateTime64(3, 'UTC')`, `Array(String)`, `Array(Int64)`. A parameter is required unless it sets `optional: true`; write an optional one as `Nullable(<type>)` in the query, where it is `NULL` when the agent omits it (an array parameter cannot be optional). `description`, `enum` and `pattern` mean what they mean on [`filterable_fields`](#typed-filter-params-filterable_fields), and `org_id` and `base_id` are reserved. A value is always bound as a value of its type, never pasted into the query text.
- **`record_types`.** The record types the query reads, and the only ones it can read: a row of any other type, of another base or of another organization is invisible to it, whatever the query says. Each must be a native record type of the base (not [source-backed](integrations.md)). The query reads no other table: not relationships, change history or usage. A call bound to a toolset reads only the rows its access set reaches, and of a type whose [person entries](access.md#person-entries) are in `enforce`, only those of the people it is for ([access.md](access.md#sql-under-an-access-set)) — unless the Action is [privileged](#privileged-sql-actions).
- **`limit`.** The most rows a call answers, 1 to 200 (default 50). A call runs for at most 5 seconds.

Push checks the Action: its parameters against the query's placeholders, every declared record type, and the query itself, planned against the query engine, so an unknown column or function is refused (400) before anything is stored. When the check cannot run, the push is refused with a 503 and nothing is stored; push again.

Reference it from a toolset like any Action (`--action free_slots`, or `free_slots=<surface_name>` to rename it). The generated tool:

- takes the parameters as its arguments, each refused when it is blank, outside its `enum` or off its `pattern`; a list parameter also takes a JSON-encoded string of its list;
- answers `{ "data": [ …each row, with the query's columns… ], "meta": { "rows": n, "truncated": false } }`. When more rows matched than `limit`, `truncated` is `true` in `meta` and beside it, with a note telling the agent to narrow its parameters. An empty answer carries an `empty_result_hint` naming the parameters the agent supplied;
- has the Action's description, plus one line on the row limit and on freshness: a query reads records as the base's analytical copy holds them, which can be a moment behind the latest write. Keep writes guarded where it matters ([`precondition`](#conditional-writes-precondition)), as a booking that checks the slot is still free does;
- reads the query from the Action at each call, so a pushed change to it applies on the next call.

`wayai toolsets get --resolved` lists each under `sql_actions`: its tool name, description, parameters, record types and limit — never its query.

A SQL Action bills one operation per call. A token not bound to the toolset calls it with `read:records`, and [minting](#permissions-and-scope) a bound token covers the Action's record types. On a base of the `local` analytics tier, the tier eval clones default to, every call is refused with 409 `ANALYTICS_LOCAL`, and cloning such a base warns `ANALYTICS_LOCAL_SQL_ACTION`: evaluate an agent that holds one on a base created on the `standard` tier ([`querying.md`](querying.md#reading-a-base-ad-hoc)).

A [reviewed record type](#reviewed-record-types)'s reader may not hold one that declares that type: the query reads every row of each type it declares. A [customer-facing call](access.md#customer-facing-calls) is served one only when every record type it declares holds `x-access: [{ shared: true }]`, and refused it otherwise with `ACCESS_REFUSED`.

On a WayAI hub, a customer-facing agent may hold a SQL Action on any toolset the hub lets it hold ([Base Toolset](../connections.md#base-toolset), *Customer-facing agents*): each of its calls is customer-facing, so the Action is served only when every record type it declares holds `{ shared: true }`, and so is a [user page](../pages.md#user-pages)'s — unless it is privileged (below).

### Privileged SQL Actions

A **privileged** SQL Action answers a question about everyone's records without showing any of them: "is this time free?" when the appointments that hold it belong to other patients. It is the one path across people a customer-facing call has. Its query reads every row of each record type it declares, whoever calls it — no access set, dimension or person narrows it — and a call answers only one row of the scalar columns it declares:

```json
{
  "description": "Whether a time is free",
  "sql": "SELECT count() = 0 AS free FROM records WHERE org_id = {org_id:String} AND base_id = {base_id:String} AND record_type = 'appointments' AND deleted = false AND data.starts_at.:String = {starts_at:String}",
  "params": [{ "name": "starts_at", "type": "String", "description": "The time, as the appointments store it" }],
  "record_types": ["appointments"],
  "privileged": true,
  "output": [{ "name": "free", "type": "boolean" }]
}
```

- **`privileged: true`** beside **`output`**: the columns of its answer, each `{ name, type }` — the column's name in the query, and `boolean`, `number` or `string`. At most 16 columns; no list, object or id type. It takes no `limit`, and `output` is refused on any other Action.
- **Its answer is exactly that row.** The generated tool answers `{ "data": { "free": true } }`. A call is refused (400) when the query answers no row or more than one, a column `output` does not declare (it is never dropped: fix the query), or misses a declared one, or a value its column does not take: a `boolean` is true or false (or `0`/`1`), a `number` a finite number, a `string` text of at most 200 characters. Any column may be `null`. A refusal never names a value; it names a declared column that is missing or holds a value its type does not take.
- **No ids, no records.** The answer is a fact about the base — a flag, a count, a time, a label — never what identifies a record or a person: no record, file or contact id, no person id, no `external_id`, and no field read from a record (a name, a phone, an email). The column types cannot tell those apart from other values, so this is your rule to hold. What the platform checks: the one row of declared scalar columns above, and that no `string` value contains a UUID (record, file and contact ids) or a person id (`prs_…`), which is refused. Anything you derive from an id (a hash, a substring, a number) is yours to keep out.
- **Only on a toolset holding no `batch`** (an enabled one). Refused with 400 at config write — a toolset write, an Action write that would make one privileged, a push — and at promotion, and with `ACCESS_REFUSED` at the call.
- **Who is served it:** every call of a toolset that exposes it — a [customer-facing call](access.md#customer-facing-calls) over any record type, a call for team members, a token bound to no person — and on every base: the SQL refusals of a type with [inherit entries](access.md#inherit-entries) or a [list field](access.md#list-fields) in `enforce`, and of one whose access values are still being updated, do not apply to it. It is the way to let a customer-facing call ask about records it may not read without marking their type `{ shared: true }`, which opens every record of the type to such calls. A [reviewed record type](#reviewed-record-types)'s reader is still refused one that declares the type, and a base on the `local` tier still refuses every call.

`wayai toolsets get --resolved` lists it with `privileged: true`, its `output` and `limit: 1`. Turning it back into an ordinary SQL Action (dropping `privileged` and `output`) holds it to each call's access again.

## Toolsets

A **toolset** composes Actions **by reference** and adds the surfaces that are not Actions: relationship tools, [file tools](#file-tools) and batch.

```bash
wayai toolsets upsert invoicing-agent --base my-base \
  --name "Invoicing Agent" \
  --action get_invoice --action list_invoices \
  --action create_payment --action list_payments \
  --relationship "invoice_payment:list" \
  --batch "invoices:create,update" --batch "payments:create" --batch "invoice_payment:create"

wayai toolsets list   --base my-base
wayai toolsets get    invoicing-agent --base my-base [--resolved]   # --resolved inlines record-type schemas
wayai toolsets delete invoicing-agent --base my-base [-y]
wayai toolsets url    invoicing-agent
```

| Spec | Format |
|------|--------|
| `--action` | `<action_id>`, or `<action_id>=<surface_name>` to rename it in this toolset (repeatable) |
| `--relationship` | `rel_type:op1,op2` — operations `create`, `list`, `delete` (repeatable) |
| `--batch` | `record_type_or_rel:op1,op2` (repeatable); the key names a relationship type when the toolset has a relationship tool for it, and a record type otherwise |

For advanced control use `--config` with full JSON (or `--config @toolset.json`):

```bash
wayai toolsets upsert invoicing-agent --base my-base --config '{
  "name": "Invoicing Agent",
  "actions": [
    { "action": "search_invoices" },
    { "action": "get_invoice" },
    { "action": "create_payment" },
    { "action": "get_payment" },
    { "action": "list_payments", "description_override": "List the payments recorded against an invoice" }
  ],
  "relationships": [
    {
      "rel_type": "invoice_payment",
      "operations": ["create", "list"],
      "names": { "create": "assign_payment" },
      "description_override": "Link a payment to an invoice"
    }
  ]
}'
```

A toolset `actions[]` entry accepts **only** `action`, `action_name`, and `description_override`, whatever kind of Action it references (single-op, [composite](#composite-actions), [query](#query-actions) or [SQL](#sql-actions)). Any other key — a stray `record_type`, `operations`, `filterable_fields` — is rejected at config write: the shaping config lives on the Action, not on the reference.

Relationship tools and `batch` are declared inline on the toolset because they are not first-class Actions. A relationship entry is `{ rel_type, operations, name?, names?, description_override? }`; `batch` is `{ "enabled": true, "operations": { "invoices": ["create","update"] } }`.

**What a `batch` key names.** A key names a relationship type when the toolset also has a relationship tool for that type (`--relationship`, any operation), and a record type otherwise, whatever the base defines by that id. Its operations are then only that kind's: `upsert_relationship` and `delete_relationship` on a relationship type's key, `upsert_record` and `delete_record` on a record type's. Any other operation on the key is refused (400) and the batch writes nothing. So to write links of a type through `batch`, give the toolset a relationship tool for it too, as `invoice_payment` has above. A [bound token](#api-tokens) is minted with `write:relationships` for such a key and `write:records` for the others, so what `batch` runs is what the token may call.

### Relationship `list` tools: one hop

A relationship `list` tool walks one hop from a record: given `record_type`, `record_id` and an optional `direction` (`source`, `target`, or `both`, the default), it answers each link of its relationship type at that record, newest first, as a row `{ link, node }`.

- **`link`**: its `id`, `rel_type`, `direction` (`outgoing` when the start is its source, `incoming` when it is its target), `created_at`, and `data`, a summary of the link's data (see `fields` below; up to 512 bytes), with `omitted`, the number of its fields left out.
- **`node`, a record**: its `record_type`, `id` and `external_id`. When the toolset has a `get` tool for that record type, it also carries `fields`, a summary of the record (its top-level text, number, true/false and null fields, each text cut to 200 characters, up to 1 KiB; a field is left out whole, never cut to fit), and `omitted`, the number of fields left out. Call the type's `get` for the whole record. A type the toolset only lists answers its record's identity alone. A record the base no longer holds (deleted or archived) answers `"held": false` with its type and id, and a record of a [source-backed](integrations.md) type answers its type and id.
- **`node`, a file**: its `file_type`, `path`, `version` and `title` (from its metadata, cut to 200 characters), and `get_tool`, the toolset's `get` file tool that reads it by `path` (absent when only a `list` tool's folder holds it).
- **Only what the toolset reads.** A link is answered only when its other end is a record of a type the toolset has a `get` or `list` tool for, or a live file in the folder of one of its `list` or `get` [file tools](#file-tools). Any other link is left out, so the graph an agent walks is the one its tools read. A hop starts from a record of such a type; any other start, a file included, is refused with the record types it can start from. A file node is a leaf.
- **Paging.** A page holds up to 25 rows and 64 KiB. While `meta.has_more` is true, call again with `meta.next_cursor` as `cursor`. A link written while you page does not move the pages. Each call reads a bounded number of links, so a page may hold fewer rows than it could, even none, while `has_more` is still true: keep paging.
- **Permissions.** A token not bound to the toolset calls a relationship `list` tool with `read:relationships`, plus `read:records` when the toolset reads a record type and `read:files` when it reads a folder.
- **Link tools are not confined this way.** A relationship `create` writes any end its relationship type allows.
- **A toolset removes only the files it can delete, and ties only those to a record.** Deleting a link of a `cascade` relationship type to a file removes the file, rewriting it so it no longer holds that file (a link `create` whose `external_id` it holds) does too, and so does deleting a record that holds such a link, once archival moves the link out ([files.md](files.md)). Writing such a link (a rewrite to another file or record, or a deleted link written back by its `id`) makes the record at its other end decide the file's lifecycle: the file goes when that record is deleted, through the plain API too, or archived. A toolset call that would do any of these — a relationship or record tool, a composite step or `batch` — is refused (403 `FORBIDDEN`, naming the file type) unless the toolset has a [file tool](#file-tools) with `delete` over that file's type and folder; a folder it only lists or reads does not count. Nothing is written, and a batch or composite rolls back whole. A live link written back with its own type and ends (its `data` changed, say) changes no file's lifecycle and is written. The answer is the same whether or not another owning link also holds the file. The plain API (a base token's record, relationship and batch routes) is not held to this.

### Navigating the graph

Every toolset with a relationship `list` tool also gets `describe_graph`, a generated tool that answers the map of what the toolset reaches, read from its current config on every call:

- **`record_types`**: each record type the toolset has a record tool, a composite Action step, a [query Action](#query-actions) or [SQL Action](#sql-actions) reading it, or a `batch` entry for (a `batch` key with no relationship tool for it, when the base defines a record type by that id): its `key` (`record:<id>`), `name`, `description` (cut to 200 characters), `tools` (each operation, or `composite`, `query`, `sql_action` or `batch`, to this toolset's tool name; a list when several share one), and `references`, its `x-fk` fields whose record type a hop can answer. A [reviewed record type](#reviewed-record-types) the toolset only reads carries `"review": "approved_only"` (or `"refused"` when its review cannot be applied to this toolset, which then reads none of its records).
- **`relationship_types`**: each relationship type with a relationship tool, a composite step or a `batch` entry (a `batch` key counts as a relationship type when the toolset has a relationship tool for it; see [What a `batch` key names](#toolsets)), with `source` and `target`: the ends a hop of its `list` tool can answer, by key. A record type is an end when the toolset has a `get` or `list` tool for it, a file type (`file:<id>`) when one of its folders has a `list` or `get` tool, and `["*"]` marks a side the relationship type leaves open. A `create` tool may link other ends.
- **`file_types`**: each file type with file tools, and its folders (`path_prefix`, `""` for the whole type), each with its tools. A folder whose tools are only `get_url`, `put` or `put_url` is listed, but a hop answers none of its files, so it makes its file type no end.
- **`truncated`**: the map holds up to 64 KiB of whole entries; when it leaves some out, it says `true`.

Pass `detail` with a key from the map for one entry's fields: a record type's top-level fields (name, `type`, `format`, `enum` up to 20 values, `required`, `description`, and `references` when its `x-fk` names a record type a hop answers), a relationship type's data fields with its ends and `cascade`, or a file type's metadata fields with its folders. Up to 32 KiB of whole fields, with `truncated` as above. A record type the toolset reaches only through `batch` has no detail, and an unknown key is refused with the valid ones. Nothing outside the toolset's own tools appears in either answer.

The name `describe_graph` is reserved on every toolset, whether or not it has a relationship `list` tool: config write and promotion refuse a toolset that names another tool `describe_graph`. A toolset that took the name before it was reserved keeps that tool, and gets no `describe_graph`, until you rename it; a copy of its base (a new preview, a rollback) keeps it as it is. A call bills as one `get`. A token not bound to the toolset calls it with `read:toolsets`, `read:relationship_types` and `read:file_types`, and [minting](#permissions-and-scope) a token bound to a toolset with a relationship `list` tool takes those two reads too.

**Give `describe_graph` to every agent that holds a relationship `list` tool.** It tells the agent which links lead where, which tool reads each record type it meets, and where to start a hop, so it walks the graph instead of guessing. Assign it alongside the relationship tools.

**Toolsets and Actions are preview-only config.** Author them against a preview base and promote with the schema change they depend on. Config-as-code round-trips them under `wayai-ws/bases/<base>/` via `wayai pull bases/<base>` / `wayai push bases/<base>` — see [`config-as-code.md`](config-as-code.md).

## File tools

A toolset can give its agent the documents of a file type ([files.md](files.md)): a `files` entry per file type and folder, declared inline like a relationship tool. A toolset of file tools alone is valid (`"actions": []`), the usual shape for an agent that only reads documents.

```bash
wayai toolsets upsert support-agent --base my-base --config '{
  "name": "Support Agent",
  "actions": [],
  "files": [
    { "file_type": "policies", "path_prefix": "public", "operations": ["list", "get"] },
    { "file_type": "policies", "path_prefix": "drafts", "operations": ["put", "delete"], "name": "draft" }
  ]
}'
```

A file entry is `{ file_type, path_prefix?, operations, name?, names?, description_override? }`. Its operations are `list`, `get`, `put`, `delete`, `get_url` and `put_url`. Each operation becomes one tool named `<op>_<name>`, where `name` defaults to the file type (`list_policies`, `get_policies`, `put_draft`, `delete_draft`, `get_url_policies`); `names` overrides one operation's tool name. Two tools of a toolset can't share a name: an entry named `url_policies` with `get` and an entry for `policies` with `get_url` would both publish `get_url_policies`, and the toolset write is refused.

- **`path_prefix` is the tool's whole reach.** It is a folder (`public` reaches `public/eu/refunds.md`, never `public-old/…`); omit it for the whole file type. Every path a tool takes or returns is the file's full path, and a path outside the folder is refused. No file tool moves a file, and no other tool of the toolset removes a file outside every folder it has `delete` over, or links one so it goes with a record ([owning links](#relationship-list-tools-one-hop)).
- **`list`** — searches the folder tree; `path` narrows it to a folder beneath. `query` matches the file name or a `title` in the file's metadata (case-insensitive); `tags` matches files whose metadata `tags` array holds any of them; `metadata_filter` is a MongoDB-style filter over the metadata (`$eq` `$ne` `$gt` `$gte` `$lt` `$lte` `$in` `$nin` `$contains` `$and` `$or` `$not`), and a field the file type's metadata schema does not declare is refused. Declare `title` and `tags` in the metadata schema to search on them. Pages of 50 by default and up to 100 (`limit`, `offset`); a full page may have more after it, so page on with `offset`; a search that reads 5,000 files without filling its page is refused — search a narrower folder.
- **`get`** — the file with its `content` and `version`: UTF-8 text for a text file, base64 otherwise (`encoding` says which).
- **`put`** — `path`, `content`, optional `encoding` (`utf-8` default, or `base64`), `content_type`, `metadata`, and `version`. **With `version` it overwrites only while that version is still current** — the one the agent read; **without it, it only creates**, refusing a path that is taken. A write whose version is no longer current is refused (409) and changes nothing. A version counts content and moves: new content becomes a new version in the file's history, and so does a move to another path (a REST or CLI rename; no file tool moves a file), while a write that changes only metadata keeps the version (so it does not make another reader's version stale). A path's version numbers never start over: a file created at a path, or moved onto it, continues past the versions of any file deleted or moved away from there, so a version read from that earlier file is refused. A new file with no `content_type` gets one from its extension (`.md` → `text/markdown`), else `text/plain` (or `application/octet-stream` for base64); an existing file keeps its own, and keeps its metadata when `metadata` is omitted.
- **`delete`** — `path` and a **required `version`**: it removes the file only while that version is current.
- **`get_url`** — `path`. Answers a **download URL** for the file's current version, with `expires_at`, `version`, `size`, `content_type` and `content_sha256`. It is for code that fetches the file itself (a script, a sandbox), so the file can be any size: an HTTP `GET` of the URL returns that version's bytes, as an attachment, and `Range` requests work. The URL works for **5 minutes**, needs no credential, and serves that exact version even after a newer one lands. It stops working once the file is deleted or moved out of the tool's folder, the toolset no longer has `get_url` over it, or a record type of its base starts enforcing [person entries](access.md#person-entries) — unless its file type is [marked shared](access.md#shared-file-types), until the mark is taken off.
- **`put_url`** — `path`, the **`content_sha256`** (64 lowercase hex characters) and **`size`** of the exact bytes to upload, and optional `content_type`, `metadata` and `version`, which work as on `put`: **with `version` the upload replaces only that version; without it, it only creates**. Answers a **single-use upload URL** with `method: "PUT"`, `expires_at`, `size`, `content_type`, `content_sha256` and the `version` it replaces. Send the declared bytes as one HTTP `PUT` with a `Content-Length` equal to `size`, starting within **5 minutes**; an upload has 120 seconds to finish. The URL writes one new version, once, of that file at that version, and only bytes whose hash and size match what was declared; a repeat of a finished upload answers the same result and writes nothing. Content identical to the file's current content is refused (it would write no version), and so is a stale version (409), a taken path for a create, and a size, content type or metadata the file type doesn't allow, all before any URL exists. At most 100,000,000 bytes. The new version is recorded under the caller that asked for the URL.
- **Size.** A file tool carries at most 1 MiB of content per call, in either direction. `get_url` and `put_url` carry no content, so their files can be larger.
- **Permissions.** A token bound to the toolset carries `read:files` for `list`/`get`/`get_url` and `write:files` for `put`/`delete`/`put_url`, so minting one requires those on the base. A token not bound to the toolset needs the same permission for each call.
- **A URL is a secret for its lifetime.** Anyone holding one can use it until it expires (a download) or is used (an upload), without a credential: hand it only to the code that uses it.

Give a customer-facing agent `list` and `get` only: a hub refuses a pilot, pilot specialist or pilot advisor a toolset with `put`, `delete` or `put_url` ([Base Toolset](../connections.md#base-toolset)). A customer-facing call reads a file only of a file type [marked shared](access.md#shared-file-types) (`list`, `get` and `get_url`), or with `get` a file an owning link holds from a record the call reads; it is refused `list` and `get_url` of any other file type ([Customer-facing calls](access.md#customer-facing-calls)). So mark `shared: true` on each file type its documents live in. Keep those for curator or back-office toolsets. A file tool needs its file type on the base: a toolset write naming a missing one is refused, and so is a promotion that would leave one missing.

**`wayai toolsets upsert` replaces the whole toolset.** Pass `files` on every upsert of a toolset that has file tools — through `--config`, since the flag form has no file option. An upsert without `files` (the flag form included) removes them.

> **In config-as-code.** `wayai pull` writes a toolset's `files` into `toolsets/<id>.yaml`, and
> `push` applies them. Unlike `toolsets upsert`, a pushed toolset that omits `files` keeps the base's
> file tools; [config-as-code.md](config-as-code.md) says how to remove them.

### URL tools and hub agents

`get_url` and `put_url` serve an external agent that connects to the toolset with its own token. A hub agent edits a large or binary document by copying it into its [code sandbox](../agents/native-tools.md#code-sandbox-tools) instead: a Base Toolset connection leaves those tools out of its tool list, and a tool call WayAI makes for a hub agent is refused when its answer carries a signed file URL, whatever the connection (a generic MCP connection to the toolset's MCP URL or a REST tool included). A hosted agent's MCP tools are calls WayAI makes too, so the refusal applies to them as well; the only MCP server its vendor calls directly holds no credential (`vendor_direct`, [MCP Server](../connections.md#mcp-server)), and a toolset's MCP URL always needs its token.

## Customer scope

Customer scope — a toolset serving one customer per call (`customer_scope: true`), its record types declaring what they were to it (`x-customer-scope`: `root`, `owned`, `shared`) — is removed, replaced by person rules. Declare who reaches each record type in its `x-access` instead: [person entries](access.md#person-entries) for records that belong to people, `{ shared: true }` for a catalog every [customer-facing call](access.md#customer-facing-calls) may read. A token an app or portal mints per session is [bound to persons](#tokens-bound-to-persons).

- **Refused when written.** A toolset write or a `wayai push` stating `customer_scope: true` is refused; `customer_scope: false` is accepted and stored as nothing, and a promotion never carries the flag. A record type's `x-customer-scope` is refused at config write and at promotion ([records.md](records.md#customer-scope-x-customer-scope--removed)).
- **Read as absent where stored.** A toolset a base still stores as customer-scoped, and a record type still declaring a role, are served as any other: neither grants a call anything or narrows it. A write tool names every field the record type's schema has, the owner field included; who may write it is the person rule's ([Person writes](access.md#person-writes)).
- **A token bound to a customer is refused.** Minting a token with `toolset_binding.customer` is refused, and a token minted with one before the removal is refused on every request (401), never served as a token bound to no one; it expired within 24 hours of its mint anyway. A WayAI connection that still records its toolset as customer-scoped is refused before any call ([Base Toolset](../connections.md#base-toolset)).
- **What the resolve reports.** `wayai toolsets get --resolved` still answers `customer_scope`, always `false`, and `record_type_scopes`: for each record type the toolset can reach, its relationship tools' ends included, `{ "role": "shared" }` when its `x-access` declares `{ shared: true }`, else `null`. A stored `x-customer-scope` role is never reported.
- **A customer's record keyed by a contact** (`external_source` `wayai_contact`) is an ordinary record, and `wayai_contact` an ordinary source: a tool call keys a record under it as under any other, and the key reaches no one. A create keyed onto a record the call cannot read answers as a held key (`CONFLICT`, 409), under this source as under any other ([Person writes](access.md#person-writes)). Who reaches the record is its person fields' ([records.md](records.md#customer-scope-x-customer-scope--removed)).

## Reviewed record types

A [reviewed record type](records.md#reviewed-records-x-review) holds drafts and approved records. Its `x-review.writers` names the toolsets that write its drafts; every other toolset that reaches it only reads its approved records.

**A writer** — a toolset its `writers` name:

- reads every record of the type, drafts included, so it can tell what is already there;
- writes drafts. Its create and update tools leave out the status and the stamp fields, and a create lands as `draft`, stamped with the toolset id in `drafted_by`. A tool call is never an approver, even a person's;
- is refused changing, deleting or approving an approved record (`REVIEW_APPROVER_REQUIRED`, 403). To correct one, it writes a new draft — a field naming the record it replaces lets the person approving it retire the old one;
- may not name the status or a stamp field in an Action's `writable_fields`: the server writes them. A create's `writable_fields` need not name the status, though it is `required`.

**A reader** — any other toolset that reaches the type through an Action, a composite step or a relationship tool:

- `list`, `get` and a relationship `list` answer only approved records whose `audience` holds the toolset's own id or `*` (every approved record, when the type declares no audience). Any other record is answered as not found, and a link to one is left out; a relationship `list` starting from one is answered as not found. The rule is not a tool parameter: an agent cannot see it or turn it off, and it applies to every filter the agent sends. A list of archived records of the type answers none; a `get` still reads an archived record that meets the rule;
- holds no write on the type: a create, update or delete Action, a composite step that writes it, or a `batch` that allows any operation on it under a key naming the record type ([What a `batch` key names](#toolsets): a key the toolset has a relationship tool for names that relationship type instead);
- holds no [SQL Action](#sql-actions) that declares the type, nor a [query Action](#query-actions) whose query reads it: either reads every row of the type, drafts included.

A toolset that breaks either list is refused when it, an Action it references, or the record type is written, and at [promotion](#promotion-blocking). A config restored without these checks — a rollback, or a preview clone of a source that already had the problem — still refuses each such call with `REVIEW_READER_REFUSED` (403). The same code refuses every reader of a type whose `x-review` is malformed, whose status or audience field is not one plain top-level name, or, when an audience is declared, a reader whose own toolset id reads as a date-time (`2026-01-01`).

A reader whose record type also declares [person entries](access.md#person-entries), or `{ shared: true }`, is held to both rules at once.

**What the resolve reports.** `wayai toolsets get --resolved` carries, under `record_types`, the schema (its `x-review` included) of each record type the toolset's Actions, composite record steps and SQL Actions reach, and of every reviewed record type it reaches any other way: at either end of a relationship tool's or a composite relationship step's relationship type (every reviewed type, when that type names none on an end), and in a `batch` entry that names a record type. So whoever holds the toolset can tell from `x-review.writers` which reviewed types it writes.

On a WayAI hub, neither a customer-facing agent nor a user page holds the tools of a writer of a type they reach ([Base Toolset](../connections.md#base-toolset)).

For a worked example, with a writer toolset, a reader per agent kind and what a person approves, see [Recipe: notes for agent kinds](records.md#recipe-notes-for-agent-kinds).

## The MCP connection URL

```bash
wayai toolsets url invoicing-agent
# → https://data-mcp.wayai.pro/t/invoicing-agent/mcp
```

Streamable HTTP. Connect the agent with a token scoped to exactly one base — for least privilege, one **bound to the toolset** (see [API tokens](#api-tokens)). The agent sees only the tools you configured.

## Which base serves a slug

`https://data-mcp.wayai.pro/t/<slug>/mcp` resolves the toolset from the base your **token** is scoped to.

- **Production:** promote the toolset (and the Actions it references), then connect with a token scoped to the production base (`my-base`).
- **Preview (sandbox testing):** connect with a token scoped to the **preview base id** (`my-base--<preview-slug>`) to serve the not-yet-promoted toolset.

If the slug cannot be resolved for your token's base — unknown toolset, or one that exists only in a preview you are not scoped to — listing the tools returns a clear JSON-RPC error telling you to scope to the preview base id or promote. It never silently hands back an empty tool list. A tool call made *without* listing first reports the underlying not-found instead, so read the error from the listing step.

## Promotion blocking

`wayai bases promote <production-id> --from <preview-id>` is blocked if it would break a published toolset:

- removing a record type, relationship type, or file type the toolset exposes,
- dropping an Action a reference points at,
- removing a field its `filterable_fields`, `writable_fields`, `base_filter`, or `precondition` depend on,
- removing a named write binding an Action's `binding` selects,
- a toolset naming a tool `describe_graph`, the [reserved](#navigating-the-graph) name,
- a toolset exposing a [privileged SQL Action](#privileged-sql-actions) or [privileged query Action](#privileged-query-actions) while it holds an enabled `batch`,
- a [query Action](#query-actions) whose query would not compile against production's record types and shared rules, or reads a type whose own `x-archival` archives records without accepting it ([What a write checks](#what-a-write-checks)), or a call of which, tried with its `samples`, passes a limit on production's records or could not be run by the engine ([the promote trial](#samples-the-push-report-and-the-promote-trial)),
- a record type declaring `x-customer-scope`, which [customer scope](#customer-scope)'s removal refuses.
- breaking a [reviewed record type](#reviewed-record-types): a malformed `x-review`, a toolset its `writers` do not name holding a write on the type, a SQL Action that declares it or a query Action that reads it, a writer's `writable_fields` naming the status or a stamp, or an `internal_write` trigger targeting the type.

So promote the Actions and the toolset **together with** the schema change. `--dry-run` lists any such conflicts first.

---

## Per-Action grammar

Everything below is Action config (`wayai actions upsert <id> --config '{…}'`), not toolset config.

### Tool names

An Action's generated MCP tool name defaults to its **`id`**. A toolset reference can override two things per surface without touching the Action:

- **`action_name`** — rename this Action *in this toolset*: `{ "action": "search_invoices", "action_name": "find_invoices" }`. The `--action <id>=<surface_name>` flag form is the same thing.
- **`description_override`** — replace the Action's default description for this toolset.

Tool names must be unique across the toolset, so if you reference the same Action twice (or two Actions that would collide) give one a distinct `action_name`. No tool may be named `describe_graph`, which is [reserved](#navigating-the-graph). **Relationship** tools are named by the inline `name`/`names` map on their entry: `name` sets the base noun (link / list / unlink over it), `names` overrides a specific operation (`{ "create": "assign_payment" }`). Every key inside `names` must be a valid relationship operation (`create`/`list`/`delete`), or the override is rejected at config write.

### Typed filter params (`filterable_fields`)

A read-shape knob on a **`list`** Action. Expose chosen fields as typed parameters on the generated tool, derived from the record-type schema — so the agent fills native arguments instead of writing a filter expression.

```bash
wayai actions upsert search_invoices --base my-base --record-type invoices --operation list --config '{
  "filterable_fields": [
    { "field": "customer", "match": "text" },
    { "field": "status", "optional": true },
    { "field": "issued_at" }
  ]
}'
```

Each field becomes a parameter shaped by its type: an `enum` or boolean field → an exact-match param; a number or date/date-time field → a range pair; a string field → a `_contains` substring param.

**`param` is a stem, not always the final param name.** Some matches suffix it:

| `match` | Generated param(s) |
|---|---|
| `exact`, `any_of`, `member` | `<param>` (verbatim) |
| `text` | `<param>_contains` |
| `range` | `<param>_min` / `<param>_max` (`_after` / `_before` for dates) |
| `search` | `<param>_search` |

So `{"field": "plan_name", "match": "text"}` exposes `plan_name_contains`, not `plan_name`.

Per field you may set:

| Key | Meaning |
|---|---|
| `field` | Required. Record-data path — `data.status` or a bare `status`; a nested path such as `address.city` is allowed |
| `param` | Rename the generated param **stem** (see table above) |
| `match` | `exact` \| `range` \| `text` \| `any_of` \| `member` \| `search`. `any_of` accepts a list and matches any; `member` exposes an **array** field as a single membership value |
| `enum` | Constrain the param to a fixed set, so the agent can only pick a valid value |
| `pattern` | A regex declaring the valid format of a structured string field (`^pat-[0-9]+$`), so a placeholder like `"null"`/`"undefined"` is rejected with an actionable error instead of silently matching nothing. Applies to `exact`/`any_of`/`member` on a plain string field; cannot be combined with `enum` |
| `optional` | Opts out of required-by-default (below) |
| `description` | Nudge text — name the field's kind, source, and when to use it; placeholder shapes, never real data values |

An array field auto-exposes as a `member` param. Object fields are rejected — expose a nested path instead. The generic `filter` escape hatch (for OR / nesting) is **not** on the tool unless `expose_filter: true`; when it is, typed params and `filter` are AND-combined.

#### The ranked `search` match

`match: search` exposes a **ranked similarity** param (`<field>_search`) compiling to the `search` operator. It is the **only** match that reaches `search`, and therefore the only way a field's `x-search` tuning (`mode`, `threshold`) affects an agent-facing tool — `match: text` is a plain `%contains%` (`ilike`): case-insensitive, but accent-**sensitive** and typo-intolerant.

- **Plain string fields only.** `enum`/`pattern` do not apply (the value is a fuzzy query, not a value to pick), and a field whose `x-search` sets `searchable: false` is rejected at config write.
- **Tuning is top-level-only.** `x-search` is read from top-level schema properties, so a `search` param on a nested path (`address.city`) works but uses the default blend — see [`querying.md`](querying.md).
- **Ordering.** When a search param is filled, results come back best-match-first by default; an explicit `sort` overrides that.
- **Native record types only.** Like every non-`eq` match, `search` is not forwardable to a proxy-backed source — such a call fails loudly rather than silently ignoring the filter.
- **Rank is not existence — pick a `threshold` deliberately.** Everything above the cutoff is returned ranked, so a value that *doesn't exist* can still return a confident-looking near-match of something else. This bites hardest with `mode: name` on datasets sharing a prefix token (hundreds of plans all starting `AMIL`), where scores compress high and stop discriminating. If your workload needs "no match" to be a reliable signal, raise `threshold` for that field, or keep a `match: exact`/`text` param alongside for confirmation.

#### Required by default (`optional`)

A declared field **is** the tool's question, so its generated param is **required**. `"optional": true` opts one out:

```json
{ "filterable_fields": [
  { "field": "patient_id", "match": "exact" },
  { "field": "status", "match": "exact", "optional": true }
] }
```

Why this direction: an optional parameter is one a weak model may fill with an invented placeholder (`null`, `none`, `sem_filtro`, `.*`). That compiles to a real condition matching zero rows — which, without the recovery hint below, reads as "nothing found" rather than an error, so the model retries with another guess instead of correcting, and can burn its whole iteration budget. Requiring the parameters that define the tool's question makes that failure unreachable.

- A **range** field's two bounds are always optional — `"optional": false` on a range is rejected at config write.
- A required param must carry a real value: blank or whitespace-only input counts as missing. On a **multi-select** (`any_of`) param an empty selection counts too — both the native `[]` and its JSON-encoded `"[]"` spelling — since either compiles to no condition at all. On a scalar param `"[]"` is just a value.
- **Several optional filters on one tool is a design smell.** It usually means the tool answers more than one question. Split it into per-intent Actions (`find_patient_by_phone` + `search_patient_by_name`) rather than widening one.

### Machinery params, hidden by default (`expose_*` / `default_*`)

Read-shape knobs on a **`list`** Action. The five machinery params — `filter`, `sort`, `limit`, `offset`, `fields` — are **not** on a generated tool unless you ask for them, so its inputSchema is pure typed semantics. Server-side translation of the typed params is unaffected, and so is the underlying REST API; this is about what the *agent* sees.

Opt one back in with `"expose_<param>": true`, and set the server-side value applied while a param stays hidden with `"default_sort"` / `"default_limit"` / `"default_fields"`:

```bash
wayai actions upsert search_invoices --base my-base --record-type invoices --operation list --config '{
  "default_limit": 50,
  "default_fields": "external_id,data.status",
  "filterable_fields": [ { "field": "status" } ]
}'
```

- `default_fields` takes the same shape as the `fields` param — a comma-separated string or an array.
- A hidden `limit` defaults to a generous page and surfaces a `"truncated"` flag in the response if it caps the result, so rows are never silently dropped. Set `default_limit` (1 to 1000) when you know the right page size, and `default_fields` to keep large records from filling the agent's context.
- An **empty result** where the agent itself narrowed the search carries an `"empty_result_hint"` naming the parameters it supplied (names only, never values) with the recovery that actually works: verify the value for a required parameter, drop it for an optional one, simplify a raw `filter`. This is what breaks the guess → zero rows → guess-again retry loop. An empty page the agent did **not** cause gets no hint: no filters supplied, only a `base_filter` it cannot see, or a page past the last row.
- Expose a param only when the agent genuinely needs to drive it. `"expose_filter": true` restores the raw Filter-DSL escape hatch for OR / nesting the typed params cannot express.
- `"agent_minimal": true` named the old opt-in preset for this behavior. It is still accepted (existing config keeps working) but does nothing, since hiding is now the default — omit it in new Actions.

### Lists a person scrolls (`expose_cursor`)

A hub page that shows a long list (stock, orders) reads it a page at a time, sorted and filtered by the server. Give it its own `list` Action with `"expose_cursor": true`, beside the typed filters and `expose_sort` it needs:

```bash
wayai actions upsert browse_orders --base my-base --record-type orders --operation list --config '{
  "expose_cursor": true,
  "expose_sort": true,
  "default_limit": 50,
  "default_sort": [ { "field": "created_at", "direction": "desc" } ],
  "filterable_fields": [ { "field": "status", "optional": true }, { "field": "customer", "match": "search", "optional": true } ]
}'
```

- The tool takes `cursor` and `limit` (1 to 100, default `default_limit` or 50). It never takes `offset`, and `expose_limit` or `expose_offset` beside `expose_cursor` is refused.
- Each answer is one page: at most `limit` rows, and at most 256 KiB of them (a single larger record is a page of its own). While more follow, `meta.next_cursor` is set; pass it as `cursor` for the next page. The last page has none, and no `truncated` flag.
- A cursor continues the query it came from. Change a filter, the sort or `fields` and start again without one: a cursor from another query is refused. `limit` may change between pages.
- The cursor is a position in the list's order (its sort, then the record id), so the list can move under a reader who scrolls. A record that enters the list ahead of their position repeats a row on the next page: drop it by `id`. One that leaves it there skips a row: deleted, or changed so it no longer matches the filter or sorts elsewhere, the page's own write included. After a write that takes a row out of the list, read it again from its first page.
- Every call is still decided by the server, under the caller's own access, and counts as one call against the page budgets. Agents seldom need it: keep it on a toolset made for pages.

### Curated write surface (`writable_fields`)

A write-shape knob on a **`create`**/**`update`** Action — the write-side mirror of `filterable_fields`. List exactly the fields the tool may set. The allowlist does two things at once:

- **Least-privilege, intent-scoped tools.** A field the agent sends that is not on the list is rejected with an actionable error. A front-desk tool can be barred from ever setting a price or an internal field, and one operation splits into intent tools — a `confirm` tool allowed to set only `status`, a `reschedule` tool allowed to set only the time — instead of relying on prose to fence them.
- **A rich, typed write schema.** The tool's `data` parameter is generated from the record-type schema for just those fields — their types, enums, formats, `required`, and descriptions — instead of a generic "any object" slot.

```bash
wayai actions upsert reschedule_appointment --base my-base --record-type appointments --operation update --config '{
  "writable_fields": [
    { "field": "start_time", "param": "when", "description": "New start time (ISO 8601)" }
  ]
}'
```

Per field you may set `param` (rename the key the agent sets in `data`; the tool maps it back to the real field) and `description`. Fields are **top-level only** — writes merge at the top level, so a partial update changes just the fields you send and leaves the rest untouched, while nested objects are replaced whole. The record-type schema stays the validation source of truth: `writable_fields` shapes *which* fields the tool exposes and *how they are described*, it does not re-validate values. Omit it to keep the generic any-field `data` slot.

### Baked-in read predicates (`base_filter`)

A read-shape knob on a **`list`** Action. `base_filter` is a Filter-DSL expression AND-merged into every call of that tool, **server-side and invisible to the agent** — it never appears in the generated `inputSchema`.

```bash
wayai actions upsert list_active_practitioners --base my-base --record-type practitioners --operation list --config '{
  "base_filter": { "field": "data.status", "op": "eq", "value": "active" },
  "filterable_fields": [ { "field": "specialty", "match": "exact", "enum": ["cardiology", "dermatology", "pediatrics"] } ]
}'
```

The agent sees one parameter (`specialty`) and cannot see, set, or widen the status predicate. This is the read-side twin of `precondition`: the alternative — an optional `status` param the model is supposed to know to fill — is exactly the shape that invites an invented value. Use it to carve a narrow tool out of a broad record type: `list_active_practitioners` and `list_open_tickets` are the same `list` Action shape with a different predicate baked in, and each reads to the model as a single-purpose tool.

- **Combines flat.** The baked predicate, the typed params, and (if exposed) the raw `filter` are AND-combined into ONE group rather than nested pairwise, so the merge costs exactly **one** nesting level no matter how many parts are present. Config write reserves that level — a `base_filter` is validated in its merged shape, so one that only fits un-merged is rejected up front. The level is not free: an agent filter already at the maximum depth is now one over, so a `base_filter` costs the raw escape hatch one level of headroom.
- **`list` only.** Rejected on a `get`, which fetches one record by key and has no filter to merge into.
- **Native record types, or a source-backed one whose list endpoint declares `local_filters`.** A plain source forwards only the filters it declares, so an invisible predicate there would either be dropped upstream (silently widening the result the tool promised to narrow) or fail every call with an error naming a filter the agent never sent. `local_filters` removes that risk by construction: it asserts the collection is bounded and returned whole, and the whole predicate is evaluated locally, exactly as for a native record type. `forward_filters` is **not** enough — it forwards a flat AND of equalities only, so a grouped or range-bearing predicate could never survive the trip. Rejected at config write, and re-checked at promote in case a promote adds a source, drops `local_filters` from the bound one, or renames the source a declared `external_source` names. See [`integrations.md`](integrations.md).

  On a `local_filters` source the predicate is only as faithful as the values it compares. A datetime predicate assumes the upstream field arrives as an ISO datetime — map it with `field_mapping`'s `date_format` if it does not, or the comparison degrades to string ordering in proxy mode while an eval run against seeded (canonicalized) data looked correct.

  **It also changes what each call fetches.** The predicate can only be applied to rows held locally, so an Action with a `base_filter` puts every call into local mode: the upstream fetch becomes the whole bounded collection (`max_rows + 1`, 501 by default) from offset 0, rather than the agent's own page — and paginating re-fetches that collection per page. Set `cache_ttl` on the source's list endpoint to amortize it; the local-mode cache key excludes the filter, so one fetch per TTL serves every filter value (including every distinct `$now`).

  **A multi-source record type must name its source.** The predicate is evaluated against one source, and auto-binding happens only when the record type has exactly one. With two or more, set `external_source` on the Action to say which — otherwise config write rejects it as unresolvable.
- **No `search`.** A predicate the agent cannot see may only narrow by exact comparison.
- **Paths** address record data (`data.status`, or a bare `status`) and must resolve against the record-type schema — checked at config write and again at promote, since a dangling predicate would surface to the agent as "no results" with no way to recover. Bare paths are stored canonicalized, so `wayai pull bases/<base>` always writes `data.status`.
- **The field must be comparable by the operator.** A value comparison needs a field the schema shows to be scalar — a declared `string`/`number`/`integer`/`boolean`, or (with no declared type) an `enum`/`const` of scalar values, which is how a workflow status field is spelled. **Array** fields take `has` and nothing else (any other operator compares the whole array and matches inconsistently); conversely `has` requires an array. Everything else — objects, maps, `$ref`/`oneOf`-composed fields, a bare `{}` — is rejected with a message naming the fix: address a nested path, declare the field's type, or use `is_null`/`is_not_null`, which are presence checks and stay valid against any shape. The rule is stated as what is *allowed* rather than what is blocked, deliberately: JSON Schema has open-ended ways to express structure, so an unrecognized shape is refused at config write with an actionable error rather than becoming a predicate that silently matches nothing.
- **A filterless Action with a `base_filter` no longer forwards the raw `filter` verbatim** — merging requires parsing it first. Practically, a malformed `filter` is rejected by the translator rather than the engine; the error is the same class either way.

#### `$now` — a predicate that stays current

A literal date baked into a `base_filter` ages: `list_free_slots` written today keeps offering yesterday's slots tomorrow. The value `"$now"` is resolved server-side to **the instant of each call**, so "future only" stays true without anyone editing the config.

```bash
wayai actions upsert list_free_slots --base my-base --record-type slots --operation list --config '{
  "base_filter": { "and": [
    { "field": "data.status",    "op": "eq", "value": "free" },
    { "field": "data.starts_at", "op": "gt", "value": "$now" }
  ] }
}'
```

- **Where it is allowed.** A field declared `format: date-time`, with a range operator (`gt`, `gte`, `lt`, `lte`). A moving instant is a boundary, not a value, so `eq`/`in` are rejected — as is a `format: date` field, whose right boundary depends on a timezone the predicate does not carry.
- **One instant per call.** Every occurrence in one predicate resolves to the same value, so two conditions cannot straddle a tick and produce an empty window.
- **Only a `base_filter` resolves it.** A precondition is checked against a live record at the write chokepoint and a trigger filter runs at dispatch — neither is a query the tool translator ever sees. An unresolved `"$now"` would stay a literal string, and a range comparison against it degrades to text ordering, which **matches every row**. So it is **rejected** in a precondition (both in an Action's config and in the raw `precondition` a REST or batch write may carry), in a trigger filter, and in a typed datetime param (`starts_at_after`). It stays an inert literal only in an agent's raw `filter` argument. Within a `base_filter` it must be the condition's own value — not an array member, which the substitution never reaches — and on a date/date-time field a near-miss spelling like `"$Now"` is refused rather than silently compared as text.

**It binds this one tool, not the record type.** Every call of this `list` tool applies it — and nothing else does. A toolset-bound token can call only its toolset's tools, so what an agent can read is exactly what *any* of those tools returns: a tool that returns or reaches a record of the same type by key or by link (`get`, `update`, `delete`, a relationship `list`, a composite or `batch` write) returns rows the filter excludes, a [SQL Action](#sql-actions) that declares the type, or a [query Action](#query-actions) that reads it, reads every row the call may read, and a base token on the plain API reads everything. To keep rows from an agent, `base_filter` alone is not enough: no tool in its toolset may be able to return them.

### Conditional writes (`precondition`)

A write-shape knob on a **`create`**/**`update`** Action — a Filter DSL expression checked against the record's **current** state before the write applies. If it does not hold, the write is rejected with a 409 and nothing changes. This turns a fragile read-then-write into one correct, race-free call: model a bookable slot as a record and make "book it" a guarded update, so two agents cannot both book the same slot.

```bash
wayai actions upsert book_slot --base my-base --record-type slots --operation update --config '{
  "precondition": { "field": "data.status", "op": "eq", "value": "free" }
}'
```

The guard is **invisible to the agent** — Action config, never a tool parameter — so the agent just calls `book_slot(...)` and booking integrity is enforced for it. Paths address the current record as `data.<field>`, `version`, or `id` (`{ "field": "version", "op": "is_null" }` = create-only-if-absent). One precondition per Action; the `search` operator is not allowed. Idempotent writes (retries that must not double-create) are already handled by upsert-by-`external_id` — the precondition is for cross-state guards, not retry safety.

#### Guarded and unguarded writes on one record type

A `precondition` is one-per-Action, so to expose both a guarded write and a plain write on the same record type, author **two Actions** with the same operation but distinct ids, then reference both:

```bash
wayai actions upsert book_slot   --base my-base --record-type slots --operation update --config '{
  "precondition": { "field": "data.status", "op": "eq", "value": "free" }
}'
wayai actions upsert manage_slot --base my-base --record-type slots --operation update
```

`book_slot` succeeds only on a slot that is still `free`; `manage_slot` updates the same slot unconditionally (an operator correction). Because each Action has its own id, both surface as distinct tools with no name collision.

### Named write bindings (`binding`)

A write-shape knob on a **`create`**/**`update`**/**`delete`** Action. When a proxy-backed record type's source declares **named write bindings** — a `create`/`update`/`delete` op given as a map of named endpoint variants, see [`integrations.md`](integrations.md) — a write Action picks which one it dispatches to:

```bash
wayai actions upsert book_trial  --base my-base --record-type bookings --operation create --config '{ "binding": "trial" }'
wayai actions upsert book_makeup --base my-base --record-type bookings --operation create --config '{ "binding": "makeup" }'
```

This is what keeps one canonical record type (`bookings`) serving a backend whose writes fan out to several endpoints. The agent never sees a `binding` parameter — it is injected server-side, exactly like `precondition`. Required when the bound op is a binding map with no `default`; rejected when the op is a single endpoint or names a binding the source does not declare (validated at config write, re-checked at promotion).

### External addressing and source topology

`external_id` and `external_source` are envelope parameters, not fields of `data`, and a generated tool publishes them only where the agent's value is actually used. `writable_fields` does not reach them — it scopes keys inside `data`.

- **`create` on a source-backed record type omits `external_id`.** The upstream owns identity: it assigns the id and the source's `id_path` captures it from the create response. A supplied value would not be an idempotency key there — the write path reads it as the upstream *address* and issues an **update** instead of a create, against a record the upstream has never seen. A native record type keeps the parameter, where upsert-by-`external_id` is the core primitive.
- **`create` omits `external_source` wherever the server already resolves it** — an Action that pins one, or a record type with exactly one source (auto-bind). Passing it there could never redirect the write; it was always overridden. It stays published on a sourceless record type, where it is a free-form tag scoping your own `external_id`. A multi-source record type must pin `external_source` on the Action, so the param is withheld there too; a published one can still be reached by drift, if you add a source to a record type whose Actions already exist.
- **`get`/`update`/`delete` are unchanged.** Both params stay published on every topology. `external_id` is the only address a proxy-backed row has — read it off the `list` tool rather than inventing one — and while `external_source` is overridden there just as on `create`, withholding it would prevent no misroute and only break a call that names it.

Both rules read config alone, never the base's `integrations` mode, so an `--integrations disabled` eval clone publishes an identical surface.

### Lenient list-tool arguments

Generated `list` tools are lenient about how structured arguments arrive: `filter` is always a JSON-encoded Filter DSL string, while `sort` and any multi-value (`any_of`) parameter accept **either** the native array **or** a JSON-encoded string of it — so an agent that serializes array arguments as strings still works. (`sort` is the same JSON array of `{"field","direction"}` terms described in [`querying.md`](querying.md).)

Generated tool schemas are otherwise **closed**: an argument not declared by the tool's `inputSchema` is rejected with the unknown name, a likely correction when one exists, and the valid parameter list. This includes stale typed-filter names after a rename and machinery parameters that are not exposed; they are never silently discarded into a broader call. A missing **required** filter param is rejected the same way, naming every missing parameter at once so one round trip carries the whole fix.

### Tool-design warnings at push

`wayai push bases/<base>` lints the `list` Actions in your config against the principles below, reports what an `x-access` declaration will stop serving, and prints any suggestions to stderr. They are **advisory** — a rule encodes a heuristic about how a model behaves, and a heuristic that failed your push would be worse than the shape it objects to. Config validity is separate and still fails loudly.

| Rule | What it catches |
|---|---|
| `all-filters-required` | Every **value** filter is required and there is more than one, so the agent must supply all of them on every call. Usually means narrowing filters need `"optional": true`, or the Action is several intents fused together. This is the shape a config authored *before* required-by-default lands in. A `range` field is ignored here, so declaring a date window neither triggers the rule nor silences it. |
| `many-optional-filters` | More than two optional filter **params** on one tool — each is a parameter a weaker model may fill with an invented value. A `range` field's two bounds do not count: they are optional by construction, so an anchor plus a date window stays clean. |
| `unconstrained-string-filter` | A value-picking string param with no `enum` and no `pattern`, so a made-up value compiles to a real condition that matches nothing. A supported **root-property** `x-fk` on a native referencing record type is exempt: its valid values are whatever rows exist in the target record type, and the foreign-key probe rejects a bad one. A nested path such as `insurance.plan_id` stays flagged; nested/composed `x-fk` is rejected at config write, while grandfathered production config remains unenforced until corrected. |
| `filter-escape-hatch` | `expose_filter` enabled alongside declared filter fields — the agent can bypass them with a raw expression, which is the untyped surface the typed params exist to replace. Fires on any truthy value, since `expose_filter: yes` is a *string* in YAML and still opens the hatch. |
| `access-enforcement` | A record type in your config declares `x-access`, and this toolset (named where the other rules name an Action) has `batch` or a file write tool. Once a declaration is in `enforce`, those tools are no longer served to calls bound to a toolset, since no access set confines them. Nothing changes while every declaration is in `report` mode. If the toolset needs those tools, keep the types you enforce in a separate base ([access.md](access.md#what-an-enforcing-base-refuses)). Once a record type declares a [person entry](access.md#person-entries), it also names the toolset's file read tools, which a base refuses once a person entry is in `enforce` (but for a call holding every person's records, a `get` of a file an owning link holds from a record the call reads, and a call for team members reading a file type marked [`shared`](access.md#shared-file-types), which the warning names). SQL Actions are not named: they stay served, held to each call's set and, on a type whose person entries are in `enforce`, to the people it is for ([access.md](access.md#sql-under-an-access-set)) — a [privileged SQL Action](#privileged-sql-actions) to neither — except one that reads a type whose dimension entry on a [list field](access.md#list-fields), or [inherit entry](access.md#inherit-entries), is in `enforce`, which is refused. |

Warnings appear on `wayai push bases/<base>`, on `--dry-run`, and on a push with no changes — that last case matters, because a config written before these rules existed is exactly the one that never diffs again.

---

## API tokens

`rec_` tokens scope access to base data, distinct from the platform's own `way_` tokens. They can be restricted to specific bases and permissions, and are hashed before storage — **the raw value is shown only once, on creation**.

**A data token is created only by a person in the WayAI web app:** open the base in Settings, then its **Tokens** tab. There you choose either grants (bases and permissions) or one toolset of the base, a name, a description and an expiry. Everything else is refused with a 403 that says so: a `wayai login` sign-in, a WayAI API token (`way_`), the mobile app, and so any agent or script. A hub's agents need no token at all ([Base Toolset](../connections.md#base-toolset)). Tokens created before this rule keep working, and a token that can write bases still mints others on the data host itself, as an app minting a token per session does ([Tokens bound to persons](#tokens-bound-to-persons)).

```bash
wayai bases tokens list                # status, last_used_at, expires_at, description
wayai bases tokens revoke <token_id>   # permanent
```

Each token lists `mint_channel`, how it was started: `web` for one a person created in the web app, or `data_token` when another data token minted it directly. A token minted through WayAI before only the web app could create one may list the sign-in it used instead (`cli` for `wayai login`, `mobile`, `scoped_token` for a WayAI API token, or `none`), or `unstated` when WayAI did not say. A token minted before the channel was recorded lists none.

**Only the organization's owner can mint a token holding `write:bases` or `*`** (a 403 for any other member); a token without either, and a toolset-bound one, stays open to members.

**A token holding `write:bases` or `*` that was minted before this rule is revoked**, the owner's own included: no record says who minted it. Every request with it is refused as revoked (a 401), `tokens list` shows it as `revoked`, and `tokens prune` removes it. Whatever held one — a CI pipeline, an MCP client, a connection's credential — needs a new token, which the owner creates in the web app.

A token without `write:bases` or `*` keeps working, unless a grant of it names a scope by record type or environment ([Permissions and scope](#permissions-and-scope)). A toolset-bound token keeps working either way.

**A token lives at most a year.** An expiry later than a year from its creation is refused, never shortened; left out, a token expires in 90 days. A token that another data token mints on the data host also expires no later than that token: a later `expires_at` is refused, and one left out stops at that token's expiry. Revoking a token does not revoke the tokens it minted, so this is what bounds them. A token created before these limits keeps its expiry.

**Give probe, test and diagnostic tokens a short expiry** so they expire on their own — a disposable token never needs a manual revoke. Use the description to record what holds a token, so future you knows what breaks if it is revoked.

**Toolset-bound (consumer) tokens.** For least privilege, create a token whose authorization **is** the toolset: in the Tokens tab, pick one toolset of the base instead of grants. It can call that toolset's tools through its MCP endpoint (`wayai toolsets url <slug>`) and nothing else. The plain API (records, relationships, batch, SQL) refuses it with a 403, even for a record type its toolset has a tool for; use a normal base token for the plain API. A leaked one cannot reach past the tools you exposed, and you rotate or revoke one per agent — so what such a token can do is exactly what those tools can.

### Tokens bound to persons

For an app or portal that serves its own signed-in people, mint a toolset-bound token per session, bound to
the people that session serves: `toolset_binding.person` lists their ids as the base's
[person fields](access.md#person-entries) hold them, matched literally. Every call it makes is
[customer-facing](access.md#customer-facing-calls), for one person holding exactly those ids: it reaches the
records those ids reach, of record types whose person entries are in `enforce`, and every record of a
`{ shared: true }` type, nothing else ([Tokens bound to persons](access.md#tokens-bound-to-persons)).

The app mints each one with a data token that can write bases, on the data host itself (a person can also
name the persons in the web app's Tokens tab):

```bash
curl -X POST "https://data.wayai.pro/v1/tokens" \
  -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  --data '{"name": "portal session",
           "toolset_binding": {"base_id": "clinic", "toolset_id": "patient-portal",
                               "person": ["prs_7f3k", "pat-1042"]}}'
```

- **Ids:** 1 to 16, each 1 to 64 characters of `A-Z a-z 0-9 _ -`. `*` is refused: no token reaches every
  person's records. A token holds no dimension value either.
- **Lifetime:** within 24 hours: 24 hours from the mint when `expires_at` is omitted; a later `expires_at` is
  refused. Never past the token minting it: in that token's last 24 hours, an omitted `expires_at` stops at its
  expiry, so rotate the app's minting token before it expires.
- **Who mints it:** whoever may mint a token bound to the toolset (`write:bases`, and the permissions its
  tools need on the base).
- **Refused:** beside `toolset_binding.customer`, which is refused on its own ([Customer scope](#customer-scope));
  and on a hub's [Base Toolset](../connections.md#base-toolset)
  connection, whose calls are for the conversation's people: it takes no token at all, and a connection
  that stored one before is refused every call until it is bound to its base.
- `wayai bases tokens list` shows each token's `toolset_binding.person`.

### Keeping the one-time secret

The web app shows a new token's value once. Store it straight into the secret store of the program that uses it;
never paste it into a chat with an agent, a file in a repository, or a shell command that echoes it. Nothing on
the CLI prints a token's value: `list` and `prune` read metadata only.

### Permissions and scope

**Permissions:** `read:records`, `write:records`, `read:record_types`, `write:record_types`, `read:relationships`, `write:relationships`, `read:relationship_types`, `write:relationship_types`, `read:attachments`, `write:attachments`, `read:files`, `write:files`, `read:file_types`, `write:file_types`, `read:inbound_webhooks`, `write:inbound_webhooks`, `read:triggers`, `write:triggers`, `read:toolsets`, `write:toolsets`, `read:actions`, `write:actions`, `read:seeds`, `write:seeds`, `read:bases`, `write:bases`, `read:audit` (read-only change history; admin-gated, not implied by other grants), `write:imports` (bulk historical import — separate from `write:records` because an import commits without firing triggers, and not implied by other grants), `read:base_credentials` / `write:base_credentials` (a base's credentials, and its inbound webhooks' and webhook triggers' secrets, which only `write:base_credentials` sets or deletes; metadata only on read — a stored value is never returned, and neither is implied by other grants), or `*` for all.

**Scope fields:** `bases` (required). A token is confined by its bases and its permissions, and by nothing else: a scope by record type (`record_types`) or by environment (`environments`) is refused (`400`), since neither is enforced yet. To keep a token away from production, name only preview bases in `bases`.

**A token minted with either field before that refusal is revoked**, since it would reach beyond what it claims: every request with it is refused (a 401 naming the field, or the owner-only rule's reason above when that rule refuses the token first), `tokens list` shows it as `revoked`, and `tokens prune` removes it. Mint a replacement without the field. Two values confine nothing and stay working: `record_types` holding `*`, and `environments` naming both `production` and `preview`. A toolset-bound token is not affected.

Tokens enforce a privilege ceiling: you can only create tokens with equal or narrower scope than your own.

### Revoking and pruning

Revoking a token that was used in the last 7 days, or that is toolset-bound (a consumer token an MCP connection likely holds), is refused with a warning; `--force` overrides. In a terminal the command then asks whether to revoke anyway, and `-y`/`--yes` answers that yes; off a TTY it prints the reason and exits 1 rather than auto-confirming, `--yes` included. Do **not** `--force` (or prune with `--include-bound`) unless a human has confirmed nothing depends on the token — revocation is permanent and breaks live traffic immediately. A hub's Base Toolset connection stands on its binding, never a token, so revoking a token cuts none off: only revoking its binding does ([connections.md](../connections.md#base-toolset)). Expired and revoked tokens revoke without friction.

```bash
wayai bases tokens prune                        # expired and revoked tokens only (preview)
wayai bases tokens prune --unused-since 30d     # + tokens with no activity for 30 days
wayai bases tokens prune --unused-since 30d --yes
```

`prune` selects by **staleness only** — expired, revoked, or unused past the window — never by name, and previews before revoking (`--yes` is required non-interactively). Expiry is authoritative: an **expired** token is pruned regardless of binding, so `--include-bound` does not gate that half; a **revoked** token is pruned however recently it was used. The bound-token skip (and `--include-bound`) applies to the *unused-past-the-window* branch only, which also always skips legacy tokens whose usage was never tracked — "stale" is unknowable for those; revoke them individually if truly unused.

## Credentials behind a base's integrations

A base credential is a secret held by the base itself, such as an API key, that its external sources send to a third-party API. A source names one as `credential:<name>`, in its `auth` (`header` and a `value_template` around `{{secret}}`, text before and after it allowed) or in a header injection. A reference resolves against the credentials of the base serving the request, so a preview and production each use their own credential of that name. The value is write-only: no read, on any surface, returns it.

**Storing one can be off.** Until storing base credentials is turned on, creating a credential and entering a new value are refused by name and store nothing, and a source whose credential is not usable fails with a clear "no usable credential configured" error before anything is sent upstream. The CLI and the base's Credentials tab ask first, before reading a value, and say so.

**Storing is on only for admitted organizations.** Once storing is turned on, it is open only to the organizations WayAI has admitted to it. For any other organization, creating a credential and entering a new value are refused by name (`org_not_admitted`) and store nothing; the CLI and the Credentials tab say so before reading a value. A credential stored while its organization was admitted keeps working, and can still be edited and deleted, if the organization is later taken off.

**Source first.** Write the source, then enter the credential it names: a credential no source names is refused. The platform derives where the credential may be sent from the sources that name it, and stores the value with that **rule**:
- each origin the sources call, with each path and the methods called there;
- a path and the paths below it become one destination with every method (`/orders` and `/orders/{{id}}` become `/orders` and below);
- the header the credential is placed in, and the headers each call forwards.

A create and a new value answer the rule they stored, and `list` and `get` show it (`policy`). The person entering the value may state a **wider rule**: for each destination an origin, a path, whether it covers only that path or everything below it, and its methods. It must still cover every use the sources make, each destination must cover at least one, it holds at most 16 destinations, and none may be a whole host (a path of `/` with everything below it). A path with everything below it takes no trailing slash: `/api`, not `/api/`.

**What a credentialed source must be:** `https` on the default port, to a public host name (no IP address, single-label or private host, and no WayAI host), with at most 8 credentials placed in one call. The value is printable ASCII with no spaces, from 8 characters to 16 KiB (`--file` base64-encodes a file). A base credential can be placed in a header only: one a source names for `signing`, a body injection or an executor secret cannot be created, a save that names a stored one that way is refused, and an inline `auth.secret` is refused on every write.

```bash
wayai bases credentials create --base crm --name erp-key --value-prompt     # or --value-stdin, or --file <path>
wayai bases credentials create --base crm --name erp-key --value-stdin \
  --rule '{"scopes":[{"origin":"https://erp.example.com","path":"/api","match":"prefix","methods":["GET","POST"]}]}'
wayai bases credentials list --base crm                  # metadata and each one's rule; never a value
wayai bases credentials get <id> --base crm
wayai bases credentials rotate <id> --base crm --value-prompt [--keep-rule | --rule @rule.json]
wayai bases credentials delete <id> --base crm [-y]
```

There is no `--value` flag: a value comes from a pipe, a masked prompt or a file, never the command line. `delete` requires `--yes` when non-interactive.

**A new value** (`rotate`) gets the rule derived again from the sources as they are now. A wider rule stated earlier is kept only when stated again: `--keep-rule` states the stored one again, and the Credentials tab fills it in. A credential whose sources grew past 16 derived destinations under a wider rule needs it stated again; the CLI says so when a rotation is refused for that.

**A use outside the rule needs the value again.** A config push, a record type write or a preview re-clone that would send a stored credential where its rule does not reach (a new host, a path outside it, a new method, header or header template) is refused, naming the credential and what is new, and nothing is saved. The fix is to enter the value again with the change: the rotation takes the sources the save proposed and stores a rule covering them beside every use the base already makes, then the same save lands.
- `wayai push` in a terminal offers this itself: it asks for each refused credential's value, rotates it, and pushes again. Off a terminal it prints the rotation to run: `wayai bases credentials rotate <id> --base <base> --value-stdin --proposed-sources @sources.json`, with a JSON list of the sources in your files that name the credential.
- When the change and the existing uses together do not fit one rule (for example many sources moved to a new host), the refusal says to delete the credential, save the change, and create the credential again.
- A use no rule can hold (plain `http`, a whole host, signing) says to change the source.

**Production has its own credential.** Promotion and preview clones carry no credential: a person, or a CI token holding `write:base_credentials`, enters production's own value on the production base. The promote result names every source, on a record type it adds or changes, whose credential production does not hold or holds only as a value stored before the credentials vault (which no call uses), and each use production's stored rule does not cover: the promotion applies, and those calls fail until the value is entered again on production. A clone warns that it copied none (`CREDENTIALS_NOT_COPIED`) when its origin holds any, and always for a caller without `read:base_credentials` on the origin.

**When the credentials vault is unreachable**, a call that needs a credential answers a retryable error, never a bad credential, and a delivery that needs one is held and retried.

A credential stored before the credentials vault is listed with no rule, and no call uses it: delete it and create it again. A credential an earlier version linked from an organization credential shows as organization-linked: deleting that organization credential removes it.

---

## Modeling principles for agent consumption

The grammar above is the *mechanics*. This is how to **combine** it so an agent-backed app is reliable. The mechanics make almost any shape possible; these principles pick the shape that makes a fallible LLM agent succeed. Domain-neutral — apply them whether you model invoices, appointments, or tickets. These shape the agent-facing tool surface; for how to **back** an entity (native, proxied, mirrored) see [`integrations.md`](integrations.md).

**The one rule: model it so the right thing is the only easy thing to express, and the wrong thing is impossible.** The gap between an agent that systematically drops steps and one that runs a clean full lifecycle is usually the *shape* of the schema and tools — not the prompt or the model.

1. **One intent = one atomic write.** An action that takes N separate writes is N chances to drop one and leave the system half-updated. Collapse a single user intent into a single write; when one intent genuinely spans multiple records, use a [composite Action](#composite-actions) or `wayai bases batch` so they all commit or all roll back.
2. **State lives on the entity — don't duplicate it.** Keep each piece of state in exactly one place, on the entity it describes. Mirroring a status onto a second record forces the agent to update both in sync, recreating the multi-write problem. Link or query the source of truth instead of copying its fields.
3. **Expose the job, nothing more.** Generated tools already hide the machinery (sort, limit, offset, field selection, the raw filter DSL). The agent fills meaning via typed `filterable_fields` on reads and `writable_fields` on writes — the tool sees only the fields its job sets — not plumbing.
4. **Guards belong in config, not arguments.** Enforce invariants server-side where the agent cannot forget them, not as instructions it must follow. A `precondition` makes a state-dependent write race-free and invisible; schema `required` + enums reject malformed input. The rejection message is the recovery channel — keep it legible and actionable so the agent self-corrects.
5. **Narrow the input space.** Every degree of freedom is a way to get it wrong. Constrain with enums, typed `filterable_fields`, stable `external_id` keys (idempotent upsert, no invented ids), and `x-fk` on writes (a reference must resolve to a real record).
6. **Model for the fallible agent, not the ideal one.** Agents skip steps, send empty strings for fields they did not fill, and invent ids. `required` rejects the missing field, enums reject the made-up value, `x-fk` rejects the invented reference, `precondition` rejects the out-of-order write — each turns a silent corruption into a clear, correctable error.
7. **Separate the operator surface from the agent surface.** Broad human/CI tokens design schemas and toolsets; toolset-bound tokens only call the curated tools and cannot reach past them. Name tools by action and cardinality (`book_slot`, `list_invoices`, `assign_payment`) so the name itself tells the agent what the tool does.

**Also:** keep data **canonical and self-describing** — declare datetime fields `format: date-time` and set the record type's `x-timezone` so every value carries its offset, and prefer readable enums over opaque codes, so a record can be reasoned about without outside context. And **optimize the common path deliberately** — make the single most frequent action one well-named tool call, accepting more friction on the rare one.

## Tool design principles

How to shape the tools an agent actually calls. The defaults above already implement these — the failure mode is *widening* a tool back out, so each rule is about what not to add. The cost of a loose surface is paid by the weakest model that will ever hold the token: an optional parameter is one it may fill with an invented placeholder (`null`, `none`, `sem_filtro`, `.*`), which compiles to a real filter that matches nothing, reads as "no results" rather than an error, and drives a retry loop.

1. **A tool is an intent, not an endpoint.** Name it for the job (`find_patient_by_phone`, `book_appointment`), and let it answer exactly one question. Two ways to look something up = two Actions, not one tool with two optional filters.
2. **Machinery stays hidden.** `filter`, `sort`, `limit`, `offset`, `fields` are off by default; the inputSchema is pure semantics. Opt one back in with `expose_<param>: true` only when the agent genuinely needs to drive it, and set `default_limit` / `default_fields` instead so the server decides.
3. **Declared parameters are required; optionality is a choice you defend.** A `filterable_fields` entry is the tool's question, so it is required by default. Add `optional: true` for a genuine narrowing filter — and if a tool accumulates several, that is the signal to split it by intent. (Range fields are always optional: their two bounds cannot be mandatory.)
4. **Every discrete string parameter gets a closed shape.** An `enum` (best declared on the record-type schema so writes validate too) or a `pattern` (one valid format, e.g. `^\+[1-9][0-9]{6,14}$`). An unconstrained optional string filter is where invented values come from.
5. **What the agent shouldn't decide is injected server-side.** A `base_filter` scopes what a read can see; a `precondition` guards a state-dependent write invisibly; `writable_fields` bounds what a write may touch; `external_source` / `binding` route it. None are agent-facing parameters.
6. **Rejections teach the next move.** The error message is the recovery channel (MCP clients drop `error.details`), so it must name the parameter and the fix. This is why a bad value must fail loudly rather than compile into a filter that returns zero rows.

**Counter-rule:** split by *intent*, never by combinatorics. Three clearly-named tools beat one five-parameter tool; fifteen near-identical variants are worse than either, because tool selection degrades too.

The same hierarchy — surface curation > value validation > prompt instruction — governs hub agent tools; see [`../agents/tool-principles.md`](../agents/tool-principles.md).

## Recipes

Principle → the feature that realizes it. The lookup from intent to implementation; each knob is detailed in [Per-Action grammar](#per-action-grammar).

| Intent | Feature |
|---|---|
| One tool = one intent; curate the surface | One Action per intent (its `id` is the tool name), even two Actions on one record type; a curated `filterable_fields` list |
| Hide machinery (filter / sort / limit / offset / fields) | Hidden by default; `expose_<param>: true` opts one back in, `default_*` sets the server-side value applied while it stays hidden |
| Make a filter optional | `filterable_fields[].optional: true` (declared fields are required by default; a `range` field's bounds already are, and `optional: false` on one is rejected) |
| Constrain a closed set | `filterable_fields[].enum`, or an `enum` on the record-type schema field — preferred, since writes validate against it too and the filter param derives it |
| Constrain a structured id or code | `filterable_fields[].pattern` (`^pat-[0-9]+$`); published to the tool schema and enforced at runtime |
| Require a value at all | Automatic: a declared `filterable_fields` entry is required unless `optional: true`, and a required param rejects blank / empty-selection input, so the model cannot fake compliance with `""` or `[]` |
| Fail loud and actionable, never silent | `x-fk` on write fields; the empty / `enum` / `pattern` rejections on read params (read/write parity) |
| Scope a tool to a subset without an agent-facing filter | `base_filter` on a `list` Action (invisible, always applied); `$now` where the boundary must stay current |
| Make a state-dependent write atomic and race-free | A `create`/`update` Action with a `precondition` (compare-and-set; invisible; 409 on conflict) |
| Make a multi-record intent one call | A [composite Action](#composite-actions) — ordered `steps[]`, one transaction, per-step preconditions |
| Bound what a write may touch | `writable_fields` on a `create`/`update` Action |
| Route one canonical record type's writes to several endpoints | `binding` on a write Action, selecting a named write binding of its source |
| Nudge the agent toward the right value | `filterable_fields[].description`: name the field's kind, source, and when to use it; placeholder shapes, never real data values |
| Check a tool surface against these principles | `wayai push bases/<base>` prints advisory tool-design warnings; never blocking |
| Least-privilege credential per agent outside WayAI (a hub's agents need none: [Base Toolset](../connections.md#base-toolset)) | A [toolset-bound token](#api-tokens), created by a person in the web app's **Tokens** tab |

**One gotcha:** an `enum` invites the agent to *pick* a value — right for a required parameter it should always fill, wrong for an `optional: true` one it should usually skip (a fixed set nudges it to choose rather than omit). On an optional filter prefer a `pattern`, or a plain free param; better still, if the field deserves an enum, ask whether it is really the tool's intent and should be required.
