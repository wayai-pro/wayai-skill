# Querying & search

Deep how-to for reading a base: a one-off query in a query Action's format (`wayai bases query`, the one ad hoc read of a production base), SQL on a preview base (`wayai bases sql`, SQLite's dialect), worked examples of each, `search`-field tuning (`x-search`), and datetime/timezone configuration. Open it when a read needs more than a single filter, when approximate matching returns the wrong things, or when datetimes come back in an unexpected zone. The entity model and the Filter DSL operators live in [`README.md`](README.md) and [`records.md`](records.md); the day-to-day commands are indexed in [`../cli-commands.md`](../cli-commands.md#common-cli-commands).

## Table of Contents

- [Reading a base ad hoc](#reading-a-base-ad-hoc)
- [One-off queries](#one-off-queries)
- [On a preview base: SQLite](#on-a-preview-base-sqlite)
- [Search tuning](#search-tuning)
- [Datetime configuration](#datetime-configuration)

## Reading a base ad hoc

Two commands read one base's own records for a report, an aggregation or a join:

- **`wayai bases query`**, on any base: a [query Action](toolsets.md#query-actions)'s query, run once on the base's live records ([below](#one-off-queries)). On a production base it is the only one.
- **`wayai bases sql`**, on a preview base: SQLite ([further down](#on-a-preview-base-sqlite)). A production base takes no SQL: it answers 400, naming `wayai bases query` with a short example.

The base comes from `--base` or `WAYAI_BASE`. `--json` is declared on the `bases` namespace and is accepted on either side of the subcommand.

**Not for an agent.** An agent never writes either: it reads records through its toolset's Actions. For a fixed query an agent calls, write a [query Action](toolsets.md#query-actions) — the query you ran with `wayai bases query`, unchanged. A base no longer accepts SQL Actions: [convert one](toolsets.md#converting-a-sql-action) still in your files.

Distinct from `wayai analytics sql`, which reads conversation analytics (`conversation`, `message`) — see [`../analytics.md`](../analytics.md). Different store, different tables, different questions; nothing you learn about one transfers to the other.

**One at a time, mostly**: one caller (a person, or a data token) runs only a few `wayai bases query` and `wayai bases sql` calls at once, counted together across every base. A call past that number is not run: it answers 429 with `Retry-After` (`details.limit` `sql_concurrency`), and the CLI prints that it was not run and to try again in a few seconds; it does not retry on its own. Run queries one after another rather than in parallel batches.

**Warming up**: the store behind a base's list of its previews (`wayai bases list-previews`), its usage breakdown, and an organization's first list of its bases sleeps after a quiet period and takes up to about a minute to wake. A read that meets it waking is refused with a 503 whose message says the data store is warming up and to retry in about 30 seconds (`details.reason` `ANALYTICS_WARMING`, `details.retryable` `true`); nothing was read or changed, so retrying is safe. An agent calling the data MCP server's `manage_base` (`list`, `list_previews`) gets that message as its result: an agent that can wait retries it once after a short pause, and otherwise tells the person the data is a moment away. The `wayai` CLI waits and retries a read that meets it on its own for up to a minute in all, saying so on its error output; when that runs out it prints the message and exits with an error. A write is never retried: it prints the message at once. The web console says the store is warming up and offers **Try again**. A toolset's tool calls never meet it, and neither do `wayai bases query` and `wayai bases sql`: they read the base itself.

**Eval clones**: a preview cloned from another preview runs on the `local` analytics tier, whose records do not count toward your organization's records count and whose writes add no per-record rows to the usage breakdown. Records stay in their base on every tier, and change history is the base's own and answers there as anywhere. `wayai bases query` and `wayai bases sql` on the clone run inside the base, as on any preview. The tier is fixed at creation and there is no CLI flag for it — the only way to choose `standard` on such a clone is the config-as-code auto-create branch, which is also your one chance to set it (see [`config-as-code.md`](config-as-code.md)). Lists and query Actions run in the base on every tier, so eval assertions built on them hold on the clone.

## One-off queries

```bash
wayai bases query --base <base> --file query.yaml [--param name=value ...]
wayai bases query --base <base> '<YAML or JSON>' [--param name=value ...]
```

The input is what a query Action file holds: `query` (its steps and an `answer` step, in [the query format](toolsets.md#the-query-format)), and beside it `params`, `timezone` and `limit` ([Parameters, `timezone` and `limit`](toolsets.md#parameters-timezone-and-limit)). Every other key (`id`, `description`, `samples`, …) is read as nothing, so an Action's own `actions/<id>.yaml` runs as it is.

- **Values go inline**: `--param name=value`, read as the type `params` declares (`Int64` and `Float64` as numbers, `Bool` as `true`/`false`, a list as JSON: `--param ids='["a","b"]'`). A parameter `params` does not declare is text.
- **It reads what the base holds live**, as a query Action does: never a deleted record, nor relationships, change history or usage. It answers as of the call, never behind the latest write. A toolset's access rules and review do not hold it: it reads every live record of the types it names, to a caller holding `read:records` on the base.
- **The same limits as a query Action's call** ([Limits](toolsets.md#limits-and-what-a-refusal-says)): one past any is refused whole, 400 with the limit in `details.limit` and what the call used in `details.used`. At most `limit` rows come back (default 50, at most 200); when more matched, `meta.truncated` is `true` and the CLI says so on stderr.
- **A query that does not fit the base is refused** before it runs, 400 naming every fault in `details.faults` — a record type the base does not hold, a value outside an `enum`, an expression it cannot type.
- **The answer** is `{ "data": [ …each row, the answer step's columns… ], "meta": { "rows": n, "truncated": false, "used": { …how much of each limit… } } }`; the CLI prints the rows as a table, and the whole answer with `--json`.
- It bills as one `wayai bases sql` query does.

Each example below runs, as written, on a base whose `invoices` declare `number`, `status` (an `enum`), `customer_id`, `total` and `issued_at` (`format: date-time`), and whose `customers` declare `name`:

```yaml
# issued.yaml — rows of one type, with a parameter
params:
  - { name: status, type: String }
query:
  answer:
    records: invoices
    where: data.status = $status
    columns: { number: data.number, total: data.total }
    order: [number]
```

```bash
wayai bases query --base billing --file issued.yaml --param status=issued
```

```yaml
# by-status.yaml — counted and summed by a field: a group key is answered only when a column names it
query:
  answer:
    records: invoices
    group: { s: data.status }
    columns: { status: s, invoices: count(), total: sum(data.total) }
    order: [status]
```

```yaml
# biggest.yaml — joined to another type, a local day in the query's zone, the two largest
timezone: America/Sao_Paulo
limit: 2
query:
  customers: { records: customers }
  answer:
    records: invoices
    join:
      customer: { with: customers, on: { external_id: data.customer_id } }
    columns: { number: data.number, customer: customer.data.name, day: date(data.issued_at) }
    order: [{ by: data.total, direction: desc }]
```

```bash
# One row: a count, inline
wayai bases query --base billing 'query: { live: { records: invoices }, answer: { columns: { invoices: count(live) } } }'
```

## On a preview base: SQLite

```bash
wayai bases sql "<query>" --base <base> [--param key=value ...] [--file query.sql]
```

One statement, `SELECT` or `WITH … SELECT` (a trailing `;` is taken), over two tables, the base's own:

| Table | Columns |
|---|---|
| `records` | `id`, `record_type`, `data`, `external_id`, `external_source`, `version`, `created_by`, `updated_by`, `created_at`, `updated_at`, `deleted`, `cancelled` |
| `relationships` | `id`, `rel_type`, `source_record_type`, `source_id`, `target_record_type`, `target_id`, `source_kind`, `target_kind`, `data`, `external_id`, `external_source`, `version`, `created_by`, `created_at`, `updated_at`, `deleted` |

- **No scoping predicates**: the base holds only its own rows. Add `deleted = 0` (`deleted` and `cancelled` are `0`/`1`), since a deleted row stays in the table.
- **Every record is here**: records never leave a base by themselves. There is no `archived` column.
- **`data` is JSON text.** Read a field with `data ->> '$.field'` (a value: text, number or null), a nested one with `'$.a.b'` or `'$.items[0].amount'`, and spread an array into rows with `json_each(data, '$.items')`, whose `value ->> '$.amount'` reads each element. `SELECT data` answers the JSON as a string.
- **Parameters** are `:name`, given with `--param name=value`. The CLI sends every value as text, and in SQLite text never equals a number and compares above every one: `data ->> '$.total' > :min` with `--param min=100` answers nothing. Cast it: `CAST(:min AS REAL)` or `CAST(:n AS INTEGER)`.
- **At most 1,000 rows and 4 MiB** in an answer. Past either, the rows so far come back with `meta.has_more: true`: narrow the query or page it with `LIMIT`/`OFFSET`. A single row over 4 MiB is refused. A statement is at most 10 KiB.
- **What is refused**, each with a 400 whose message names it: a second statement; any statement but a read (`INSERT`, `UPDATE`, `DELETE`, `REPLACE INTO`, `CREATE`, `DROP`, `ALTER`, `ATTACH`, `PRAGMA`, `RETURNING`, `EXPLAIN` and the rest, also inside a `WITH`); any table but the two, among them the base's own settings tables (`record_types`, `files`, `triggers`, …) and SQLite's (`sqlite_master`, `pragma_table_info(…)`, …), however it is named or quoted; ClickHouse's syntax (`{name:Type}`, `data.field.:Type`); and `?`, `@name` or `$name` parameters. A statement that writes all the same is undone, and refused.
- **SQLite's functions, not ClickHouse's**: `count(*)`, `sum`, `avg`, `group_concat`, `strftime`, `coalesce`, `instr`, `replace`, `json_*`. There is no fuzzy match (`jaroWinklerSimilarity` has no counterpart), and `lower`, `upper` and `LIKE` fold ASCII letters only, so `'São' LIKE 'sao'` is false: for approximate text use `wayai records query --filter` with `{op: search}` ([search tuning](#search-tuning)).
- **Change history** is not here: `wayai records history` reads a record's, and `wayai bases history` (`GET /v1/<base>/audit`) the base's ([records.md](records.md)).
- The statement comes from the positional argument **or** `--file <path>` — an empty file and a missing statement are both refused, so a query is never silently run as blank. `--param key=value` binds `:key`; it is repeatable and also accepts several pairs after one flag, and splits on the **first** `=` only, so a value may itself contain `=`.

```bash
# Simple query
wayai bases sql "SELECT data ->> '$.invoice_number' AS num, data ->> '$.status' AS status FROM records WHERE record_type = 'invoices' AND deleted = 0" --base my-base

# Aggregation
wayai bases sql "SELECT data ->> '$.status' AS status, count(*) AS cnt FROM records WHERE record_type = 'invoices' AND deleted = 0 GROUP BY status" --base my-base

# Sum an array's elements per record
wayai bases sql "SELECT r.data ->> '$.invoice_number' AS num, sum(li.value ->> '$.amount') AS total FROM records r, json_each(r.data, '$.line_items') li WHERE r.record_type = 'invoices' AND r.deleted = 0 GROUP BY r.id" --base my-base

# Explode array elements across records
wayai bases sql "SELECT li.value ->> '$.description' AS item, sum(li.value ->> '$.amount') AS revenue FROM records r, json_each(r.data, '$.line_items') li WHERE r.record_type = 'invoices' AND r.deleted = 0 GROUP BY item ORDER BY revenue DESC" --base my-base

# CTE joining records with relationships
wayai bases sql "WITH inv AS (SELECT id, data ->> '$.invoice_number' AS num, data ->> '$.total' AS total FROM records WHERE record_type = 'invoices' AND deleted = 0), pay AS (SELECT target_id, sum(data ->> '$.allocated') AS paid FROM relationships WHERE rel_type = 'payment_for' AND deleted = 0 GROUP BY target_id) SELECT inv.num, inv.total, coalesce(pay.paid, 0) AS paid, inv.total - coalesce(pay.paid, 0) AS balance FROM inv LEFT JOIN pay ON pay.target_id = inv.id ORDER BY balance DESC" --base my-base

# With parameters (a number is cast: the CLI sends text)
wayai bases sql "SELECT id FROM records WHERE record_type = 'invoices' AND deleted = 0 AND data ->> '$.status' = :status AND data ->> '$.total' > CAST(:min AS REAL)" --base my-base --param status=issued --param min=100
```

## Search tuning

The Filter DSL `search` operator matches a field by **approximate** value — use it when you have a near-correct string but not the exact stored one (e.g. a model name, a place, a plan name, a SKU with a possible typo). Results come back **ranked by closeness**, each carrying a `_search_score` (0–1, higher = closer):

```jsonc
// "find vehicles whose model is close to 'honda civic', only active ones"
{ "and": [
  { "field": "data.status",    "op": "eq",     "value": "active" },
  { "field": "data.car_model", "op": "search", "value": "honda civic" }
] }
```

Pass it with `wayai records query <record_type> --base <base> --filter '<json|@file>'`. Every field is searchable by default — `search` needs no setup. Exact filters and `search` compose in one query: put exact conditions alongside the `search` leg so the exact ones narrow the set and `search` ranks within it. To **tune** how a field is matched, set an optional `x-search` hint on that field in the record type schema:

```jsonc
"car_model": { "type": "string", "x-search": { "mode": "name" } }
```

- `mode: "name"` — short proper nouns (people, brands, plan/model names); favors close, prefix-aligned matches.
- `mode: "text"` — free-text / multi-word fields; matches on shared word fragments.
- `mode: "fuzzy"` — codes / SKUs / IDs where typos dominate.
- `threshold` (0–1) — minimum closeness to return; `searchable: false` — forbid searching a field (e.g. a large free-text blob you never want scanned).

Tuning is optional — unset fields use a sensible default. `x-search` hints apply to **top-level fields**; `search` still works on nested paths (e.g. `data.address.city`) using the default behavior, they just aren't individually tuned. Search runs inside the base, on its active records, so a record written a moment earlier is found by the very next search.

**Limits.** A search reads every active record of its record type (the exact conditions beside it narrow what it ranks, not what it reads), so:

- a record type holding more than **10,000** active records refuses a search with 409 `SEARCH_ROW_CAP`, however narrow its other conditions; list it with exact filters instead (`eq`, `in`, `ilike`, ranges), which are held to a list's own limits ([How large a list may be](records.md#filtering--search));
- a search comparing more text than one list may (a long search text against long fields, about 2 × 10⁸ byte comparisons in all) is refused with 409 `SEARCH_WORK_LIMIT`: shorten the text, narrow with exact filters, or search a shorter field. A field over 64 KiB scores 0 under `name` and `fuzzy` (and over 32 KiB under `text`);
- a search that runs past the time a list may take is refused with a retryable 503 `SEARCH_SCAN_BUDGET`: try it again;
- a filter may hold at most **16** `search` conditions (a 400 past that);
- no list names `archived` (a 400).

A search of a few thousand records answers in tens of milliseconds; of 10,000, in about a tenth of a second.

**Pick `threshold` deliberately.** Everything above the cutoff is returned, ranked — so a value that doesn't exist can still come back as a confident near-match of something else. `mode: "name"` compresses scores high when many values share a prefix token (hundreds of plans all starting `AMIL`), which is exactly when a default cutoff under-discriminates. If "no match" needs to be a trustworthy signal in your workload, raise `threshold` on that field.

**A few words against a long field score low.** Closeness is measured against the whole field, so a short query scores low against a long title or text even when the field contains its words: under the default threshold, `roteador` finds no record titled `Luz LOS vermelha no roteador`, and under `mode: "text"` the score of one word against a text field falls as the text grows (`roteador` scores about 0.03 against a 400-character text that contains it). Several `search` legs joined by `and` must each clear their own threshold (under `or`, any one of them), and the results are ranked by the average score of all the legs. To rank a short list by closeness without dropping anything, set `mode: "text"` with `threshold: 0` on those fields: every record the rest of the filter keeps is returned, best match first.

**Exposing search to an agent:** these hints only affect a toolset's generated tool if the `list` Action declares `match: search` on that field in `filterable_fields` — the only match that compiles to the `search` operator ([`toolsets.md`](toolsets.md)). A `searchable: false` field is rejected there at config-write.

Omit `--sort` when using `search` to keep the relevance ranking.

## Datetime configuration

Declare datetime fields in the record type schema with `"format": "date-time"` (or `"format": "date"` for date-only). A base stores them in a single canonical form: a naive value (no offset) gets the record type's timezone attached, so `2026-06-11T13:00:00` is stored and returned as `2026-06-11T13:00:00-03:00` — the same shape from a list query and a single-record read, with no UTC math required of you.

Set the timezone with `"x-timezone": "America/Sao_Paulo"` on the record type schema, or set a base-wide default that every record type without its own `x-timezone` inherits. Resolution order: record type `x-timezone` → base `settings.timezone` → UTC.

```bash
wayai bases create <base-id> --name "My Base" --timezone America/Sao_Paulo
wayai bases update <base-id> --timezone America/Sao_Paulo
```

The value must be a valid IANA timezone (invalid names are rejected server-side). `--timezone` **alone** on `update` is a read-modify-write — it merges into the existing `settings` and preserves keys you never mentioned. `--settings <json|@file>` **replaces** the whole `settings` object, so send it complete; passing both applies `--timezone` on top of the object you supplied. Omitted top-level fields (`name`, `description`, `tags`) are left unchanged, and `update` refuses an invocation that carries no flags at all. Base settings tracked in the workspace folder are covered in [`config-as-code.md`](config-as-code.md).

**Filtering and sorting are instant-aware:** `eq`/`neq`/`in`/`not_in` and the range operators match datetimes by point-in-time, so the exact representation you pass (`T` vs space, with or without offset) doesn't change the result — `{ "field": "data.starts_at", "op": "eq", "value": "2026-06-11T13:00:00" }` matches the stored value regardless of how it was written. A sort on a datetime field orders by point in time, and a date bounding a range on one (`{ "field": "data.starts_at", "op": "gte", "value": "2026-06-12" }`) is the start of that day in the timezone, as in a query. Use `eq` for an exact datetime, not `like` (which is plain substring matching). Raw `wayai bases sql` is **not** rewritten this way — match the canonical stored form, or prefer `wayai records query --filter` for datetime conditions.
