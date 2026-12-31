# Bases — the Data surface

Open this the moment a task involves a **base**: designing a schema, reading or writing records,
linking entities, storing files, wiring an integration, or building an agent-facing toolset. It is
the complete concept map for the Data surface; the sibling files carry the field-level grammar.

A **base** is an org-level data container — the system of record behind your hubs. Hubs hold
conversations; bases hold the structured data those conversations act on. They are separate entities
with separate commands: `wayai publish` promotes a **hub**, `wayai bases promote` promotes a **base**,
and `wayai pull`/`wayai push` route by workspace subtree (`hubs/` vs `bases/`). Never substitute one
for the other.

**A base holds at most 100,000 live records** (deleted ones do not count). Bases are for small systems of
record: one that outgrows this belongs in a database of the customer's own, connected to their agents
and pages. Writes that create records answer a warning (`meta.warning` and the
`X-Data-Base-Size-Warning` header) once the base holds 80% and again at 95%; at the maximum, creating a
record through the API, a toolset or an import is refused (409, `details.limit` `base_records`), while
updates, cancels and deletes still work. Like the plan's record cap, the maximum does not stop the
records a trigger or an inbound webhook writes.
A batch, a composite Action or a seed past it is refused whole; an import refuses the chunk that would
pass it and keeps the chunks before it. The number lines up with what one record type can be read at:
a query scans at most 120,000 rows, an indicator reads at most about 120,000 records of its type, and a
record's links are read up to 100,000. Two reads stop sooner: a `search`, and a toolset list of a type
with inherit entries, answer only while the type holds at most 10,000 active records
([search limits](querying.md#search-tuning)). Plan a type that will pass about 50,000 records of a few hundred
bytes each with care: a query reading it whole reaches the 20 MB scan limit first
([Limits](toolsets.md#limits-and-what-a-refusal-says)).

## The object model

```
Organization                       ← account boundary; base tokens
└── Base (production | preview)    ← one per app, domain, or tenant
    ├── CONFIG — edit in a PREVIEW, ship with PROMOTE (on the user's yes):
    │     record types (+ their external sources) · relationship types
    │     · triggers · inbound webhooks · Actions · toolsets · file types
    │     (seed fixture definitions are config too, but stay on the preview: never promoted)
    └── DATA — read/write on ANY base, production included:
          records · relationships · files · attachments · batch writes
          (seed apply/reset/clear and seed leases run only on previews)
```

**The one rule that routes every command:** config writes are rejected on a production base — make
them in a **preview** (`wayai bases create-preview`), then promote it with `wayai bases promote` once the
user approves its dry run.
Ordinary data writes work anywhere; seed-fixture and seed-lease operations are preview-only. If a
write unexpectedly fails with a preview/403 error, check whether it is config or eval-state work
aimed at production.

### Every primitive, one line each

Two schema→instance pairs anchor the model: **record type → record** and **relationship type →
relationship**. Files repeat the pattern (**file type → file**).

| Primitive | What it is | Commands / reference |
|---|---|---|
| **Base** | Top-level data container. `production` (config changes only via promote; metadata like name/tags/timezone stays editable) or `preview` (`<origin>--<slug>`, a config-editable clone that promotes back to its origin) | `wayai bases` |
| **Record type** | JSON Schema defining a kind of record — created at runtime, no migrations. Carries schema hints (`x-fk` foreign keys, `x-search` tuning, `x-archival` mode, `x-timezone`, `x-access` access dimensions — [access.md](access.md)) and optionally declares **external sources**. Display config is a top-level `ui` key *beside* `json_schema`, not a schema hint, and is config-as-code only | `wayai record-types` — [records.md](records.md) |
| **Record** | JSON row conforming to its record type. System-generated `id` plus your `external_id`/`external_source` for **idempotent upsert**. Can be **cancelled** (first-class state); stays in the base until deleted | `wayai records` — [records.md](records.md) |
| **Filter DSL** | The one condition language — `{field, op, value}` plus `and`/`or` groups — used by `records query`, trigger `--filter`, and Action `precondition` | [records.md](records.md) |
| **Relationship type** | Config defining a `rel_type` (its id IS the type) with an optional metadata schema and source/target record-type allowlists. Must exist before any relationship of that type | `wayai relationship-types` — [records.md](records.md) |
| **Relationship** | Typed, directed link between two records (an endpoint can also be a file), with validated metadata; traversable in both directions | `wayai relationships`, `wayai query-relationships` — [records.md](records.md) |
| **File type** | Bucket config for files: max size, allowed content types, optional metadata schema | `wayai file-types` — [files.md](files.md) |
| **File** | Versioned, path-addressed content (PDFs, images, documents). Per-version history and diff, S3-mountable; an upload can carry a compare-and-set version check, a label and metadata, and `wayai files pull`/`push` keep a file type as a local folder, a push leaving any file the base changed since your pull as a conflict — see [files.md](files.md) | `wayai files` — [files.md](files.md) |
| **Attachment** | Simple record-scoped upload — Files are the richer, versioned evolution | `wayai attachments` — [files.md](files.md) |
| **External source** | Declared **on a record type**: backs its CRUD operations with an external API through one bidirectional `field_mapping` contract | [integrations.md](integrations.md) |
| **Trigger** | Fires on record/relationship/file events. Its action: **webhook** out (signed once it holds a signing secret, set on each base apart from its config), **internal_write** (guarded patch to a related record), or **external_write** (push the change upstream through a source) | `wayai triggers` — [integrations.md](integrations.md) |
| **Inbound webhook** | Signed ingest URL an external system pushes to — payload stored raw, translated via a mapping, or **hydrated** (thin "id changed" notification → the base fetches the full record through a bound source). Created with no secret, which is set on each base apart from its config; it verifies no delivery until then | `wayai inbound-webhooks` — [integrations.md](integrations.md) |
| **Executor** | A small HTTP service **you** deploy for what the platform can't call directly (custom logic, mTLS, SOAP, binary creds); receives a webhook trigger's deliveries signed once its signing secret is set; a source's calls are not signed yet | [executors.md](executors.md) |
| **Action** | One record type + one operation, shaped and guarded (`filterable_fields`, `writable_fields`, `precondition`, `binding`) — or a **composite** of atomic multi-record steps, or a **query Action**: a fixed read-only query of named steps the base runs on its own records, with typed parameters the agent fills (the older **SQL Action** form is no longer accepted: [convert it](toolsets.md#converting-a-sql-action)). Its id is the agent-facing tool name | `wayai actions` — [toolsets.md](toolsets.md) |
| **Toolset** | A curated MCP server composed of Action references (plus relationship, file and batch tools), served at `https://data-mcp.wayai.pro/t/<slug>/mcp` | `wayai toolsets` — [toolsets.md](toolsets.md) |
| **Seed fixture / lease** | Named, reversible records+relationships baseline for hermetic agent evals. Definitions are config a preview keeps (a promotion never carries them); `apply`/`reset`/`clear` are preview-only data operations. An actor-bound lease exclusively resets, owns, and clears fixture state for one eval run | `wayai seed` — [config-as-code.md](config-as-code.md) |
| **Base API token** | `rec_…` credential: grant-scoped (bases × permissions) or **toolset-bound** (its authorization IS one toolset's tool surface) | Created by a person in the web app (the base's **Tokens** tab); `wayai bases tokens` lists and revokes — [toolsets.md](toolsets.md#api-tokens) |
| **Indicator source** | An organization's indicator whose values a base computes: one record type's records counted or measured per day, week or month, sliced by up to 3 fields, a slice under 5 records never named | [indicators.md](indicators.md) |
| **Credential** | A secret held by a base, such as an API key, that its sources name as `credential:<name>` and place in a request header. Written after the source that names it, and stored with a rule derived from those sources: where it may be sent. Write-only | `wayai bases credentials` — [toolsets.md](toolsets.md#credentials-behind-a-bases-integrations) |

**Identity rules.** Config slugs are permanent ids — the `id` of a base, record type, relationship
type, Action, and toolset *is* its identity and is **immutable**. There is no rename: to "rename" one
you create a new entity and migrate its data. Choose clear, stable, lowercase-slug ids up front
(`patients`, `treated_by`). Display names and descriptions stay editable. Always set `external_id` on
records that have a natural key — retries and re-imports then upsert instead of duplicating.

**Consistency & limits.** Single-record `get`s, every list and `search` reflect writes immediately, as do
`wayai bases query` and `wayai bases sql`: each is read in the base itself, up to its limits
([How large a list may be](records.md#filtering--search)). Record/relationship JSON is capped at ~1 MiB,
and at 1,000 levels of nested objects and arrays (a deeper write is refused, 400) — large or binary
content belongs in Files.

## Agent guidelines for base work

- Schema work (record types, relationship types, file types, inbound webhooks, triggers, Actions,
  toolsets, seed fixtures) only happens in **preview** bases. Create or select one before changing
  schema.
- **Promote on the user's yes.** When the schema is ready, run `wayai bases promote <prod> --from
  <preview> --dry-run`, show the user what it would change (and any conflict it lists), and ask; on
  their yes, run the same command without `--dry-run`. Never promote unasked. A rollback goes the same
  way: name the promotion (`wayai bases promotions <prod>`) and what it reverts, and run `wayai bases
  rollback` only on their yes.
- Base tokens are shown only **once on creation**. Tell the user to copy and store one before doing
  anything else.
- Once the config spans more than a couple of entities, prefer config-as-code
  (`wayai pull bases/<base>` / `wayai push bases/<base>`) over one-off commands, so changes are
  reviewable files. See [config-as-code.md](config-as-code.md).
- `wayai <command> --help` is the authoritative flag list at runtime. If a command, flag, or URL
  appears in neither these references nor `--help`, assume it does not exist — never guess one.

## Task → reference map

| You need to… | Use | Reference |
|---|---|---|
| Store & validate structured business data | record type schema + records | [records.md](records.md) |
| Change one field without resending the record | partial update (`patch`) | [records.md](records.md) |
| Prevent duplicates on retries and re-imports | upsert by `--external-id` | [records.md](records.md) |
| Link entities; traverse a graph | relationship type + relationships | [records.md](records.md) |
| Make a reference resolve to a real record | `x-fk` on the schema field | [records.md](records.md) |
| Find by approximate name/text | Filter DSL `search` operator | [records.md](records.md), tuning in [querying.md](querying.md) |
| Reports, aggregations, joins | `wayai bases query` (any base); `wayai bases sql` (a preview) | [querying.md](querying.md) |
| Several writes, all-or-nothing | `wayai bases batch` | [records.md](records.md) |
| Load historical data in bulk (backfill) | `wayai bases import run` (NDJSON; streams, resumes) | [records.md](records.md) |
| Store PDFs / images / versioned documents | file type + files; mount over S3 | [files.md](files.md) |
| Notify an external system on data change | trigger → webhook | [integrations.md](integrations.md) |
| "When A changes, update related B" | trigger → `internal_write` | [integrations.md](integrations.md) |
| Mirror native records out to an upstream API | trigger → `external_write` reusing a source | [integrations.md](integrations.md) |
| Accept pushes from outside | inbound webhook (+ optional mapping / hydration) | [integrations.md](integrations.md) |
| Read/write an external API as if it were native | external sources on the record type | [integrations.md](integrations.md) |
| Integrate something the platform can't call directly | executor | [executors.md](executors.md) |
| Give an LLM agent safe, domain-named tools | Actions + toolset + toolset-bound token | [toolsets.md](toolsets.md) |
| Make a state-dependent write race-free | Action `precondition` (compare-and-set) | [toolsets.md](toolsets.md) |
| Let each person, hub and agent reach only some records (a class, a region) | `x-access` on the record type + the organization's access dimensions and values (`wayai dimensions`, `wayai access explain`) | [access.md](access.md) |
| Least-privilege machine/CI access | grant-scoped tokens, created by a person in the web app's **Tokens** tab — a toolset-bound token calls only its toolset's tools, never the plain API | [toolsets.md](toolsets.md#api-tokens) |
| Store an integration's API key | write the source, then `wayai bases credentials create` (or the base's Credentials tab); production enters its own | [toolsets.md](toolsets.md#credentials-behind-a-bases-integrations) |
| Manage config in git / review in PRs | `wayai pull bases/<base>` / `wayai push bases/<base>` | [config-as-code.md](config-as-code.md) |
| Deterministic agent evals against known data | a preview with integrations disabled + seed fixtures | [config-as-code.md](config-as-code.md), and [`../evals.md`](../evals.md) for the hub side |
| Import/export provider tool definitions | provider adapters | [integrations.md](integrations.md) |
| See who changed what, and when | `wayai bases history` for the whole base, `history` subcommands for one record (admin-gated) | [records.md](records.md#a-bases-whole-history-wayai-bases-history) |
| Shape schemas/tools so agents succeed | modeling + tool-design principles | [toolsets.md](toolsets.md) |
| Decide native vs proxy vs mirror backing | the pattern catalog | [integrations.md](integrations.md) |

## Getting a base for the first time

You are already authenticated — one `wayai login` covers hubs and bases, and `wayai status --json`
reports it. There is no second CLI, no second login, and no second workspace.

```bash
wayai bases create <base-id> --name "<Display Name>" [--tags a,b] [--timezone <IANA>]
```

`--environment production` is the default, and what your plan bounds is **capacity** — records,
operations, import rows — not which environment you may create.

`--tags` names the organization's own tags — the same list hubs and credentials draw from, created
under Settings → Organization → Tags. A name that is not in that list is rejected rather than
created, so tags mean the same thing wherever they appear.

**Create production first for anything you intend to keep.** A base's environment cannot be changed
while it exists, and there is no step that links an origin-less preview up to production later — so
the durable name should be claimed by the production base at creation; then take a linked preview off
it for config work and promote from there. (The slug is recoverable if you get this wrong, but only
by destroying the preview's data and starting the base over on the same id — see below.)

```bash
wayai bases create <base-id> --name "<Display Name>"          # production — claims the durable id
wayai bases create-preview <base-id> --name "<Display Name> (dev)"
# …edit record types, triggers, toolsets in the preview…
wayai bases promote <base-id> --from <preview-id>
```

Create a base **directly** as a preview only when it is ephemeral — an eval run or a throwaway
sandbox under a derived, unique id:

```bash
wayai bases create <eval-run-id> --name "Eval run" --environment preview
```

A preview created that way has **no production origin**, so it cannot be promoted directly, and
`environment` cannot be changed on a base that exists. That is the trap to avoid for a durable base:
there is no later step that links it up. The way back is to destroy the preview's data — delete it
with purge — and, once that deletion completes, create the same id again as production: a freed id
is a blank slate and may be created in either environment. Nothing carries over, so it is a fresh
start on the slug rather than a promotion; see [config-as-code.md](config-as-code.md).

Then define the first record type in a preview, write test records, and iterate (a
[Postgres base](#postgres-bases) takes no record types):

```bash
wayai bases create-preview <base-id> --name dev
wayai record-types upsert <slug> --base <base-id>--dev --name "<Display Name>" --schema @schema.json
wayai records upsert <slug> --base <base-id>--dev --data '{...}'
```

Set `WAYAI_BASE=<id>` in the shell to stop passing `--base` on every command. **`wayai use bases/<id>`
is not an alternative** — the worktree scope is a routing tripwire for `pull`/`push` only, and every
other command still resolves its target from `--base` or `WAYAI_BASE` and errors out without one.

When the schema is right, dry-run the promotion ([Agent guidelines](#agent-guidelines-for-base-work)):

```bash
wayai bases promote <base-id> --from <base-id>--dev --dry-run
```

A promotion carries config only. Records the preview holds reach production through `wayai records
export` and `wayai bases import run` ([records.md](records.md#bulk-import)).

## Postgres bases

A base keeps its records in WayAI (a **built-in base**, the default) or in the customer's own Postgres on
Neon (a **Postgres base**), or in a Postgres that WayAI hosts for it ([below](#a-postgres-base-that-wayai-hosts)), each only where WayAI has turned that on for the organization: elsewhere a create
and a connect are refused. **It is an early preview: work with invented data until WayAI has also opened [production bases](#a-production-base) for the organization.** It can be created and its
preview connected, its tables, access and tools are published from files, and an agent of a hub can call
its tools, those that change records too. **To build one, read [postgres-bases.md](postgres-bases.md)**: it goes from nothing to an
agent that answers. The record, file and toolset commands do not work on it, and `wayai bases promote` only [rehearses](#a-production-base) and says how a publish stands.

```bash
wayai bases create <base-id> --name "<Display Name>" --storage postgres [--preview-name <slug>]
wayai bases connect <base-id>--dev --neon     # makes the database at Neon and connects it; --dry-run first
wayai bases connect <base-id>--dev            # with a database that is there: asks for the login, masked; or --login-stdin
wayai bases connect <base-id>--dev --for-changes   # then the second login, the one that pushes
wayai bases connection <base-id>--dev         # the connection and the published tools, never the login
wayai push bases/<base-id>--dev               # rehearses the files in the database, shows it, asks, publishes
wayai pull bases/<base-id>--dev               # the files that are live
wayai bases reset <base-id>--dev [-y]         # deletes every record of the preview, and loads the invented ones again
wayai bases disconnect <base-id>--dev [-y]    # cuts it off and erases the login WayAI holds
```

- **Create** makes two empty bases: the production one and a preview linked to it, `<base-id>--dev` unless
  `--preview-name` names it. The storage is chosen here and never changes. If the preview is refused, the
  production base stays: make the preview with `wayai bases create-preview`, which copies no config.
- **Work on the preview.** When a production base can be connected, and how: [A production base](#a-production-base).
- **`--neon` makes the database.** The person installs Neon's command line (`npm install -g neon`) and signs in
  there themselves (`neon login`). The command names the Neon organization and the cost and asks once; pass
  `--yes` only after the person has agreed to what `--dry-run` says. It installs the kernel and gives WayAI both
  logins, shown to nobody. If it stops half way, or the kernel is older than the CLI's, run it again. It works
  only in a project that it made itself and says why it refuses another. A base that has both logins keeps them;
  `--new-passwords` makes new ones and stops the old, so ask first. All its options: `wayai bases connect --help`.
- **The login**, where the database is there already, is the connection string Neon shows for the role
  `wayai_run`, on the direct host, not the pooler, of a database in `us-east-1` or `sa-east-1`. It is never a
  command argument: a person types it at the prompt, or a script pipes it to `--login-stdin`. Never ask for it
  in a chat. Pushing takes a second login, of the role `wayai_publish` and the same database: `--for-changes` reads
  it the same way, on a base that is connected. Connecting again forgets it.
- **WayAI asks the database what it is before keeping the login.** It is refused, and the login erased, unless
  WayAI's kernel (the access code installed in the database) is there in version 5 to 15, on Postgres 18.7 or a
  later 18, and was installed as a preview's. Tools that change records need version 9: below it they are refused,
  and `wayai bases connect <preview-id> --neon` offers the upgrade of a database it made.
- **Its tools in a hub.** Give a preview hub's **Base Toolset** connection the toolset `tools`, the one
  every Postgres base has, and bind it to the preview base
  ([`../connections.md`](../connections.md#base-toolset)). A tool sync then asks the database for its
  published tools and their arguments. A tool that writes says "Changes records in the base." at the start
  of its description. A production hub is bound to the production base, once
  WayAI has opened it ([A production base](#a-production-base)). An organization connection bound to one serves the organization's [apps](../pages.md#a-page-over-a-postgres-base) alone, never a hub.
  A `chat` hub with such a connection keeps one open conversation per person on each channel, not one in all.
- **Which calls are served.** An agent's call of a tool, while it answers one person's own
  message, sent in the WayAI app by that person signed in, with nobody else in the conversation; and, by hand,
  a tool [as an invented person](postgres-bases.md#call-a-tool-as-an-invented-person); and an agent's call in an
  [eval that names a `test_person`](../evals.md#play-an-invented-person-of-a-postgres-base-test_person), as that invented person; and, once WayAI opens it, an [automation's run](people-outside.md#an-automation) on a preview hub, for itself, and there [an agent that works alone](people-outside.md#an-agent-that-works-alone); and, once WayAI opens it, a [page of a hub or of an organization's app](../pages.md#a-page-over-a-postgres-base), for the person who looks at it. Every other
  call is refused before it is sent, nothing is read or changed, and no approval is asked for it: an agent on a person's own AI plan, a message from another channel, one in a conversation an automation moved to another channel, a voice call, a delegated task, a
  consult and an eval that names no `test_person`. A tool the sync did not record as only reading counts as one that writes: sync again
  after a change in the base.
- **What each person sees** is decided by the base, by who they are and the values they hold:
  `wayai access explain` shows both ([access.md](access.md#wayai-access-explain)). An answer names what was left out, and why.
- **An approval rule holds a call as it holds any other tool's.** Approved, it is made once, for the person whose message
  asked for it. It is not made when somebody else has written in the conversation since, an automation has moved it to another channel, or the
  person may no longer make it.
- **A change is never made twice.** WayAI gives each one an id and writes it down before it sends it, and the base does one id
  once. When no answer comes, WayAI asks again under the same id. Still without one, the agent is told that it is
  not known, never done or not done, and so is the team. The agent finds out by making exactly the same call again,
  within a day and in the same conversation. When an approval rule holds that call by then, it is not sent and nobody is
  asked: look for the change in the base. The same call of a tool marked `irreversible` goes to your team instead. A read without an answer is asked once more.
- **After a change that was made**, the same call again in the same turn is refused as already done, unless the agent asks for
  [another copy](../agents/custom-tools.md#if-the-agent-repeats-a-call); in a later turn it is a new change.
- **What a change answers** says how many records it changed, and names up to 50 of them.
- **Read what the sync warns about.** It names a column the base limits records by that is no dimension of
  the organization, or for which the hub has no value (those tables will give nothing), each role that has
  `all` on such a table, and tools an agent still has that the base no longer does. It also compares the
  access file with the hub, and names each agent the file does not have and each tool an agent has that the
  file does not give it, for people or for its work alone: those calls are refused. For an agent whose tools are `as_person` it does **not**
  check that the people it acts for have a role with the tool, and says so. It compares what agents have at
  that moment, and a push syncs before it assigns: sync again after giving an agent a tool.
- **Publishing the hub** copies no binding. Until its production connection is [bound to the production base](#a-production-base),
  its tools are refused there.
- **Another database cuts the hubs off.** Connecting again with a new password of the same database (the same
  host and database name) keeps every binding. Any other database cuts off everything bound to the base, also
  after a `disconnect`: `connect` says how many hubs that is, never which, and asks. A script passes the number
  it was told, `--cut-bindings <n>`. Each hub is then bound again by somebody who may change it.
- **What it does not have** is refused, and the refusal is not charged and says what to do instead: WayAI's record
  calls, files and attachments, imports, triggers, webhooks, stored credentials, seed fixtures, indicators and promotions.
- **Delete** keeps the login of a connected base unless it purges, and says so: run `wayai bases disconnect`
  to erase it, before the delete or after. A base that is brought back is not connected, and its login is
  erased: connect it again. (One that [WayAI hosts](#a-postgres-base-that-wayai-hosts) keeps its records and its connection.) Disconnecting a production base takes one of its admins.

### A Postgres base that WayAI hosts

Where WayAI has turned it on for the organization, WayAI can host the Postgres itself: no Neon account, no login.
It is **for invented data only**, and only its preview can be used: its production base cannot be connected yet.

```bash
wayai bases create sales --name "Sales" --storage postgres --host wayai   # makes sales and its preview sales--dev, which is ready
```

- It needs `@wayai/cli` 0.3.589 or later. **[Every step, and what differs from a base at Neon](postgres-bases.md#when-wayai-hosts-the-database)**.
- Its `base.yaml` also says `host: wayai`. Files that say so are refused by a base in your own Postgres.
- If the command says that the preview is not connected, run `wayai bases connect sales--dev`, which asks for nothing.
- It cannot be disconnected. A delete without `--purge` keeps its records, and bringing it back brings them back;
  a delete with `--purge` deletes them for good.

### A production base

A production base is for real records, in a database of its own, never the preview's. **WayAI opens
them for an organization; until then none can be connected or used.** To tell, run `wayai bases connection <base-id>`: it says so
while production databases can't be connected, and so does the base's page in the app. The database needs version 13 of WayAI's kernel or a later
one. Never tell a person that their production base is ready before that command says that it is connected and on. How it works once it is open:

| Act | Who | Where |
|---|---|---|
| Name and remove the base's admins | The organization's owner | The app, with a two-step code |
| Make the database at Neon and connect it | An admin of the base, who is an admin of the Neon organization too | `wayai bases connect <base-id> --neon`, with a two-step code |
| Connect a database that has WayAI's kernel already | An admin of the base | `wayai bases connect <base-id>`, with a two-step code |
| Try a change on a copy of its database | Anyone who may push to its preview, signed in themselves: no API token | `wayai bases promote <base-id> --dry-run` ([how](postgres-bases.md#rehearse-a-change-of-production)). It publishes nothing |
| Read a change and approve it, which publishes it | An admin of the base | The app alone, on the base's Approvals page, with a two-step code ([how](postgres-bases.md#publish-a-change-to-production)) |
| Turn it on, or from off to read-only | An admin of the base | The app, with a two-step code |
| Make it read-only, or turn it off | Anyone who manages the whole organization | The app, or `wayai bases stop <base-id> [--read-only]` |
| Cut it off | An admin of the base | The app, or `wayai bases disconnect <base-id>`, with a two-step code |

- **Its admins** are the organization's owner and up to 50 members whom the owner names. The app shows them on the
  base's page (Settings → the organization → Bases → the base), and `wayai bases connection <base-id>` lists them.
- **The two-step code** is asked even where the organization does not require one. In a terminal the person runs
  `wayai 2fa verify` first. It is theirs to enter: never ask for it in a chat.
- **Off, read-only, on.** Off, WayAI sends nothing to the database. Read-only, records can be read and none changed.
  On, both. **A database that was just connected starts off**, and an admin of the base turns it on in the app. A new
  password of the same database leaves the state as it was.
- **Its hubs.** A production hub uses the production base, and a preview hub the preview base, never the other way round. The order: publish the base,
  turn it on, publish the hub, then bind its production connection, in the app or with `wayai bind-toolset-connection --hub <production-hub>
  --connection "<name>"`. Binding reads the base's tools. Which calls are served is as on a preview, without the invented people:
  an agent, while it answers one person's own message in the WayAI app. From another channel, from an automation, from an agent
  that works alone or from a page they are refused.
- **When something goes wrong, `wayai bases stop <base-id>`** turns it off at once, with no question and no code. The
  connection stays, so it can be turned on again in the app. The command never opens a base further.
- **Cutting off** stops WayAI's use of the database and erases the login. The database and its records stay as they
  are. When the login cannot be erased at once, WayAI keeps trying and both the app and `connection` say so until it
  is done; to be sure sooner, change the password in the database. For a key of the Neon project that can take up to
  seven days; to be sure sooner, end it at Neon.
- **Connecting and turning on need the Solo or the Team plan.** Closing and cutting off work on every plan.
- **`--neon` makes the production database, and only a person runs it**, in a terminal of their own: it takes no `--yes`
  and no `--json`. First it asks WayAI whether this person may connect the base and whether WayAI can keep the project's
  key, and stops there with nothing changed when not. The person then signs in to Neon in the browser. That sign-in is
  for this run alone: the command asks Neon to end it, checks, and says so when Neon did not. It asks where the records
  are to be stored, which never changes (the United States, or São Paulo where they must stay in Brazil), says what it
  will make and what to know first, and asks once. Then it makes a **new** Neon project, never the preview's, with an
  empty database, and gives WayAI the daily login and a key of that one project. The login of the database's owner
  never reaches WayAI, and neither WayAI nor the command keeps the password of the login that
  changes tables.
- **Stopped half way, run it again.** It finds the project by its name and goes on, or says which option finishes it.
  Before it gives WayAI a new daily login of a project that is there already, with `--new-passwords` too, it says in
  which Neon organization the project is, and asks whether that is the person's own: anybody can give a project that name.
  `--new-passwords` makes the daily login and the key anew.
- **Connecting again takes the key again**, even to the same database: `--neon` gives it by itself, right after the
  login. After a `connect` without it, WayAI has no key until `--neon` runs. A change that passed its rehearsal counts
  no more once the base is connected again or its key is replaced: rehearse it again.
- **Its kernel is updated by the same command.** It is refused until a preview of the base has that version. Then it is
  tried on a copy of the database at Neon, which is deleted after it, and only then done.
- **The key opens the whole Neon project** and has no end. WayAI keeps it in its vault, for rehearsing a change and,
  later, publishing it.
  `wayai bases connection <base-id>` says whether WayAI has one, or still has to erase one that the base no longer uses.
  To take it back, end it at Neon (the organization's Settings → API keys).
- **What no approval in WayAI stops:** whoever can sign in to that Neon organization can read, change and delete every
  record there. So can a coding agent in a browser that is signed in to it. Keep that sign-in to few people, and have
  two admins there: WayAI cannot let anybody in. WayAI makes no backup of the database.
- **`--for-changes` is for previews.**
- **Deleting the base** touches nothing in the database, and WayAI keeps the login: cut it off before the delete, or
  after it with `wayai bases disconnect <base-id>`.

## Connecting a hub to a base

Two paths work today, and neither is the same thing as the hub's own config:

- **Agent tools** — build a toolset ([toolsets.md](toolsets.md)) and add it to the hub as a
  **Base Toolset** connection, bound to the base with no token
  ([`../connections.md`](../connections.md#base-toolset)). Agents, hosted ones included, then see your
  domain tools (`book_appointment`, `list_invoices`), not generic data operations, and the connection
  holds the rules a customer-facing agent's toolset must meet.
- **Eval seeding** — an eval set or journey names a `fixture:` and a `target_base:`, and the hub's
  seed connection, bound to that base with no token, reaches it. See
  [`../evals.md`](../evals.md).

An organization's documents live in a base, its knowledge base, as files ([files.md](files.md));
skills stay in the hub ([`../skills.md`](../skills.md)).
