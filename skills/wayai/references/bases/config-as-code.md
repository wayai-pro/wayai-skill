# Base config as code, environments, and seed fixtures

Open this when managing a base's config in git, moving config between preview and production, or
setting up hermetic data for agent evals. Concepts are in [README.md](README.md).

## Table of Contents
- [The workspace subtree](#the-workspace-subtree)
- [Environments: preview, production, promote](#environments-preview-production-promote)
- [Seed fixtures](#seed-fixtures)

## The workspace subtree

> A **Postgres base** (`storage: postgres` in `base.yaml`) has files of its own, SQL and YAML, and none of the kinds
> below: [postgres-bases.md](postgres-bases.md).

Nine config entity kinds — record types, relationship types, file types, inbound webhooks, triggers,
toolsets, Actions, shared query rules, seed fixtures — live as version-controlled YAML under `wayai-ws/bases/<base>/`, one
file per entity, so changes review cleanly in a pull request.

> **File types** are `file-types/<id>.yaml`: a file type's name, description, icon, color, `max_size`,
> `allowed_content_types`, `metadata_schema` and `shared` ([Shared file types](access.md#shared-file-types)). `push` writes them before toolsets, so one push can
> add a file type and a toolset whose file tools name it. The files inside a file type are data, not
> config: keep them as a folder with `wayai files pull`/`push`
> ([files.md](files.md#syncing-files-as-a-folder)), which write any base, production included.
>
> **A folder with no `file-types/` directory leaves the base's file types alone** — a folder pulled
> before the CLI wrote file types, say: `push` sends none, and neither the diff nor `--prune` touches
> them. Once the directory exists, its files are the whole desired set, like every other kind: a file
> type whose file you delete shows in the diff as a removal, and `push --prune` deletes it **and every
> file in it**. Git keeps no empty directory, so after you delete the last file in `file-types/`, a
> fresh checkout's push leaves the base's file types alone; delete the last one with
> `wayai file-types delete`. A file type's id is spelled as `pull` writes it, and must be letters,
> digits, `.`, `-` and `_` for the CLI to write it: `pull` skips one created under another spelling
> (`políticas` is stored as `pol%C3%ADticas`) with a warning, and `push --prune` keeps it.
>
> The base's config API carries the same section: `GET /v1/<base>/config` returns a `file_types` list,
> and its diff (`POST …/config/diff`) and apply (`PUT …/config`, previews only) take one. A config sent
> without `file_types` keeps the base's file types as they are; a list, `[]` included, is the whole
> desired set. An id in the list is spelled as the config returns it, and any other spelling is
> refused.
>
> A toolset's **file tools** are not file types: they are the toolset's `files` key in
> `toolsets/<id>.yaml`, which `pull` writes and `push` applies. **Unlike most of the toolset's keys,
> deleting `files` from the file removes nothing** — a push that omits it keeps the file tools the
> base has. To remove them all, write `files: []` — except on a toolset with no Actions, which
> needs at least one file tool: remove that toolset's file and `push --prune` instead. The file
> types they name must already exist on the base, or the push is refused.
>
> `customer_scope: true` is refused: [customer scope](toolsets.md#customer-scope) is removed. Delete the
> key from a toolset file that still states it.
>
> **Actions** are `actions/<id>.yaml`. A [query Action](toolsets.md#query-actions)'s file holds
> `params`, `limit`, `timezone` and `samples`, then `privileged` and
> `output` when it is privileged, and its `query` last. A file holding `sql` or `record_types` (a SQL
> Action) is refused: [convert it](toolsets.md#converting-a-sql-action) first. **Shared query rules** are `query-rules/<id>.yaml`: `id`,
> `description`, `params` and `steps` ([Shared query rules](toolsets.md#shared-query-rules)). A push
> checks every query Action and rule against the record types it leaves and is refused whole, naming
> every fault, when one would not fit; once applied, it prints each query Action it adds or changes
> (every one, when it changes a rule or a record type) tried with its `samples` on the preview's
> records ([the push report](toolsets.md#samples-the-push-report-and-the-promote-trial)).
> `push --prune` deletes toolsets first, then Actions, then shared rules (a rule after the rules that
> use it), then record types and the other kinds, so a rule or a record type goes only after the
> query Actions that read it.

```
wayai-ws/
├── wayai.yaml                        # Workspace manifest: the repo's organization_id:,
│                                     #   plus OPTIONAL repo defaults — declare AT MOST
│                                     #   ONE of default_hub: / default_base:
├── hubs/<hub>/                       # hub config-as-code (a different subtree, a different verb set)
└── bases/
    └── <base-id>/
        ├── base.yaml                 # base identity; `wayai use bases/<folder>` reads it
        ├── record-types/<id>.yaml
        ├── relationship-types/<id>.yaml
        ├── file-types/<id>.yaml
        ├── inbound-webhooks/<id>.yaml
        ├── triggers/<id>.yaml
        ├── toolsets/<id>.yaml
        ├── actions/<id>.yaml
        ├── query-rules/<id>.yaml     # steps several query Actions share (a `use:` step names one)
        └── seeds/<id>.yaml
```

```bash
wayai pull bases/<base>              # server config → files (also mirrors the linked production, read-only)
wayai push bases/<base> [--dry-run]  # apply local files to the PREVIEW base (--dry-run shows the diff only)
wayai push bases/<base> --prune      # also delete entities on the server that your files no longer declare
wayai use bases/<base>               # scope THIS git worktree to a base (--add widens instead of replacing)
wayai unbind bases/<base>            # drop that base from this worktree's scope (bare `wayai unbind` clears everything)
```

A pull leaves a file alone when it already reads as the same config, keys in the same order, so its
comments and quoting survive; a file whose config or key order changed is rewritten whole, and loses
its comments.

### `pull` / `push` route by subtree, and refuse a mixed invocation

`pull` and `push` are **one verb each**, and each resolves to exactly one subtree: `wayai pull --help`
gives the order a target is found in and the invocations refused as ambiguous or mixed (a bare
`wayai pull` in a workspace holding both a hub folder and a base folder is one). A refusal is never
a merge, and comes before any network call and before any file write.

### Rules that bite

- **Previews are the only edit target.** `push` writes preview bases only — config is never edited
  directly in production. Pulling a preview also writes the linked production config beside it as a
  **read-only, git-ignored mirror** so you can see the live config while iterating; `push` refuses that
  folder before any network round-trip, and bare auto-selection ignores it. Pulling a production base
  directly writes only that read-only mirror.
- **Auto-create a preview.** Scaffold `wayai-ws/bases/<name>/base.yaml` with
  `origin_base_id: <production-id>` and **no** `base_id`; `wayai push bases/<name>` creates the preview
  from that origin, writes the new id back, and applies your files. `--dry-run` **stops before any
  request** on that branch and says what a real push would create, rather than creating it — a dry run
  must not mint a base, and a CI pipeline re-running one would otherwise orphan a fresh base each time.
- **`base.yaml` describes the base; it does not reconfigure it.** Alongside `base_id`/`origin_base_id`,
  a pull records `name`, `description`, `environment`, `integrations` and `analytics` there so the
  folder documents what it targets. For a folder that already has a `base_id` those are purely
  descriptive — editing them changes nothing and the next pull overwrites them. Treat a surprising
  value as a signal to re-check the base, not to edit the file. **The auto-create branch is the
  exception**: there `name`, `description` and `analytics` are all forwarded to the base `push`
  creates — and `name` is load-bearing, because it becomes the new preview's id suffix
  (`<origin>--<name>`). `analytics` is the one you cannot change afterwards. No CLI flag sets the
  analytics tier, so that branch is the *only* place you can choose it — and it is a one-shot choice:
  the tier is fixed at creation, and a base minted on the wrong one can only be replaced, never
  corrected. Declare `analytics: standard` before the first push if the origin is a preview (whose
  clones default to `local`) and you want it on the `standard` tier; lists, query Actions and `wayai bases sql`
  on a preview answer on either tier ([querying.md](querying.md)).
- **The worktree scope is a routing guard.** Each git checkout carries one untracked scope file
  (`<git-dir>/wayai-scope`) holding a set of hubs, a set of bases, a set of communities and a set of case spaces; the base axis is what applies
  here. `pull`/`push` refuse to run against a base outside a non-empty set, and the axis is seeded
  automatically on the first successful pull/push into a checkout that has none. It is a routing
  tripwire for those two verbs only — no other command reads it. `wayai status` reports every axis.
  **If pull/push errors with a scope refusal, stop and ask the user before doing anything else** —
  it usually means the prompt was meant for a different worktree. A worktree legitimately serving
  several bases widens with `wayai use --add bases/<id>`, but do not run that, `wayai use`, or
  `wayai unbind` without explicit user instruction in the current session; widening the scope is as
  much a routing decision as clearing it. Full semantics:
  [CLI commands → Worktree scope](../cli-commands.md#worktree-scope).
- **Secrets are never written to files.** Inbound-webhook, trigger and external-source secrets are
  stripped on pull, and a push generates none: existing secrets are left untouched. A pushed webhook
  trigger that holds no secret delivers unsigned, and push names it; a push that moves a trigger holding a
  secret to another host or path is refused ([integrations.md](integrations.md#triggers)).
  A pushed inbound webhook is stored with no secret, or keeps the one it holds, and push names one that
  holds none; a push that switches one holding a secret between signing and a static header is refused
  ([integrations.md](integrations.md#inbound-webhooks)). Each secret is set on the base with
  `wayai triggers set-secret` or `wayai inbound-webhooks set-secret`, on production too.
  A push that carries an external source's inline secret is refused: storing one is unavailable for now. A
  source names a [base credential](toolsets.md#credentials-behind-a-bases-integrations) as
  `credential:<name>` instead. A push that would send a stored credential where its rule does not
  reach is refused, naming it; in a terminal, push offers to enter its value again and then pushes
  once more.
- **Deletions are opt-in.** Because deleting a record type also removes its records (and the files
  their [`cascade`](files.md) links owned, unless another owning link still holds them), and deleting
  a file type removes its files, `push` is additive by default: an entity on the server that your
  files no longer declare shows in the diff as a removal but is **kept** unless you pass `--prune`.
  The corollary bites when copying config between folders: an entity file you forgot to copy is one
  the push simply will not create, so check the diff rather than assuming a clean apply means a
  complete one.
- **Renaming a record type is re-seed, not in-place.** A record type's `id` is its identity and must
  equal its filename (`record-types/<id>.yaml`), so a rename means changing **both** the filename and
  the inner `id:` together (changing only one errors; or delete the inner `id:` so it defaults to the
  filename). Either way it is a **create-new + orphan-old**: the diff shows `+ <new>` / `- <old>`,
  push creates a new **empty** record type, and the old one keeps all its records. To rename and keep
  the data: push to create the new empty type, re-seed its records (`wayai records upsert`, or
  `wayai bases batch`), then `push --prune` to delete the orphan — which cascades its records, their
  links, and the files their [`cascade`](files.md) links owned. A file goes only with its last owning
  link, so link each file from the new records with a `cascade` link before the prune to keep it; a
  plain reference link from them does not. The same filename-is-`id` rule applies to every config
  entity.
- **A relationship type's `cascade` flag changes only while the type has no live links.** A push that
  would change it on a type with live links is refused and applies nothing, and so is a promotion or a
  rollback that would change it on production: the flag decides whether those links own their
  [files](files.md). Delete the type's links, push the change, and re-create them, or move the links
  to a new relationship type with the flag you want. A file goes with its last owning link, so give a
  file you keep another owning link before deleting its old ones.
- **Push prints advisory tool-design warnings** for the toolsets it applies (see
  [toolsets.md](toolsets.md)). They go to stderr and never block a push.
- **A preview base's memory is the `AGENTS.md` in its folder**, which the CLI does not seed: see
  [Workspace Memory](../../SKILL.md#workspace-memory).

## Environments: preview, production, promote

```bash
wayai bases create-preview <origin-id> --name <slug> [--description <d>] [--integrations enabled|disabled] [--create-only]
wayai bases list-previews <origin-id>
wayai bases update <preview-id> --integrations enabled|disabled
wayai bases promote <production-id> --from <preview-id> [--dry-run] [--record-types <ids>] [--triggers <ids>] [--inbound-webhooks <ids>] [--file-types <ids>]
wayai bases promotions <production-id> [--limit <n>]
wayai bases rollback <production-id> --promotion <promotion-id>
```

The preview's id is `<origin-id>--<slug>`; use that as `--base` for every schema command. The origin
may be a production base **or another preview** — cloning a preview links back to the preview it was
cloned from, so it promotes *through* that origin rather than straight to production.

Re-running `create-preview` re-applies config onto an existing preview and leaves its data alone.
Pass `--create-only` to fail instead — which is what you want for a throwaway per-run base, where
landing on someone else's would corrupt both runs.

Promote only on the user's yes to a dry run; roll back only on their yes after naming the promotion and what it reverts (`rollback` has no dry run) ([README.md](README.md#agent-guidelines-for-base-work)). A promotion carries config, never records or seed fixtures: records reach production by `wayai records export` and `wayai bases import run` ([records.md](records.md#bulk-import)). Promote selectively with `--record-types`/`--triggers`/`--inbound-webhooks`/`--file-types`:
each narrows its own kind, and a kind you do not name is promoted in full. `promotions` lists prior
promotions, newest first (`--limit <n>`: only the newest n), and `rollback` reverts one by id. Promotion is blocked if a
changed record type's new schema refuses a record production holds (its first 1,000 live records are always checked
against its JSON Schema, and every one after them up to a base's maximum size and 64 million characters of record data
shared fairly between the promotion's changed types; its `x-validate` rules run on the first 1,000; a dry run names the
failing records, and how many it did not reach), if it would break a published
toolset, remove a file type production still holds files of, change the `cascade` flag of a
relationship type production still has links of, switch an inbound webhook production holds a
secret for between signing and a static header ([integrations.md](integrations.md#inbound-webhooks)),
or move a webhook trigger production holds a signing secret for to another host or path
([integrations.md](integrations.md#triggers)), or if a query Action it writes would not fit production, or a call
of one, tried with its `samples` on production's records, passes a limit there or could not be run by the engine
([toolsets.md](toolsets.md#samples-the-push-report-and-the-promote-trial)) — a dry run lists the conflicts. It names each promoted inbound webhook production holds no secret for. A promotion
carries no credential, inline or `credential:<name>` ([`toolsets.md`](toolsets.md#credentials-behind-a-bases-integrations)),
and (including `--dry-run`) names every source, on a record type it adds or changes, that has no usable credential on production, and each use production's stored rule does not cover.

**Delete vs purge.** `wayai bases delete <id>` is a tombstone: the base stops being listed, but its
records, relationships, file metadata and config are retained, and recreating the id restores them.
`--purge` (preview bases only) destroys them permanently, and also starts a background deletion of
everything the base leaves outside itself — its analytical rows and its uploaded file contents — so
those stop occupying storage rather than lingering. Its records stop counting toward the organization's
record limit when it is purged. Deleting a production
base is the organization owner's alone (a 403 for any other member); a preview stays open to every member.
A connected [Postgres base](README.md#postgres-bases) deleted without `--purge` also keeps its login, until
`wayai bases disconnect <id>` erases it (for a production base, run by one of its
[admins](README.md#a-production-base)) or the base is brought back, which leaves it not connected. One that
[WayAI hosts](README.md#a-postgres-base-that-wayai-hosts) has no login: without `--purge` it keeps its records and its
connection, and `--purge` deletes the records for good.

A purged id is **retired while that deletion runs** — recreating it is refused, because the previous
base's rows are still out there and would otherwise be served to the new one — and **frees itself
once the deletion completes**. The deletion is asynchronous, so a run that needs a base right now
should derive a fresh id rather than wait for the old one to come back.

A freed id comes back as a **blank slate**: the new base takes its own name, description, settings
and tags, and it may be created in either environment. That last part is what makes the id worth
reclaiming rather than replacing — a preview you prototyped on can become the durable production
base under the same slug, once its data is gone. Nothing about the previous base carries over, so
state everything the new one needs; in particular, if you want the environment to change, say so
explicitly, because a recreate that omits it keeps the previous one rather than taking the usual
default.

Tokens do not survive the recycle. A token scoped to a purged base stops working on that id: when the
id is later reused, the new base is a different base as far as the token is concerned, and requests
carrying the old token are answered as though it were not there. Mint a token for the new base after
creating it — never reuse the previous run's.

### Eval mode (`--integrations disabled`)

A preview can run with its external integrations **disabled** (the default is `enabled`; production
bases are always `enabled`). When disabled, every external edge goes inert — record-type sources,
outbound `external_write` triggers, inbound-webhook hydration — and the preview serves its own
**seeded** data through the exact same schema, tools and field mappings, without calling the external
systems.

That makes a preview a deterministic, production-safe target for agent evals: exercise the agent's
policy against the same canonical surface without polluting a production-only upstream or hitting live
rate limits and PII. Seed it by writing records while disabled (writes to source-backed record types
land locally), flip to `enabled` to test the real integration, and re-clone from the origin to stay
drift-free.

This works *precisely because* the model is integration-agnostic — it is the canonical-first rule in
[integrations.md](integrations.md) seen from the other side, not a separate feature.

## Seed fixtures

A **fixture** is a named, reversible set of records and relationships you apply to a **preview** base
to give agent evals a clean, re-runnable starting state. The definition is config; the apply/reset/
clear verbs are preview-only data operations.

```yaml
# wayai-ws/bases/<preview-base>/seeds/demo.yaml
id: demo
description: Overdue-bills demo baseline
records:                       # author foreign-key targets BEFORE the records that reference them
  - record_type: customers
    external_id: cust-1
    data: { name: Ada }
  - record_type: bills
    external_id: bill-1
    data: { customer_id: cust-1, status: overdue, amount: 120 }
relationships:                 # endpoints reference records by external_id
  - rel_type: owes
    source: { record_type: customers, external_id: cust-1 }
    target: { record_type: bills, external_id: bill-1 }
exclusive_record_types: [bills]              # optional: reset also removes non-declared records of these types
adopt_record_types: [customers]              # optional: apply/reset may take over existing records of these (and exclusive) types
```

```bash
wayai push bases/<preview>                  # store the fixture with the rest of the config
wayai seed apply <name> --base <preview>    # write the fixture's records/relationships
wayai seed reset <name> --base <preview>    # restore the declared baseline (fixes rows a run mutated)
wayai seed clear <name> --base <preview>    # delete every row the fixture owns (teardown)
wayai seed list --base <preview>
wayai seed get <name> --base <preview>
```

- **Idempotent by `external_id`.** `apply` upserts each record by its external id, so re-applying
  updates in place and never creates a duplicate.
- **A record sharing a fixture row's external id refuses `apply` and `reset`.** When a record the
  fixture does not own (created by hand, by an import, by an agent, or by another fixture) has the same
  record type and `external_id` as one of its rows, `apply` and `reset` (and a lease's acquire) refuse
  with `SEED_FIXTURE_COLLISION` (409) and write nothing. The refusal names the records:
  `details.collisions` holds their `count`, their `record_types`, and the first 10 `records`. Two ways
  out: rename or remove those records, or list their record types in the fixture's
  `adopt_record_types` (an exclusive record type, below, is adopted too). The fixture's own rows from an earlier apply, reset or lease are never a
  collision. Give fixture rows external ids your real records never use (a `seed-` prefix, say).
- **`adopt_record_types` takes such records over on purpose, and so does `exclusive_record_types`.** For a listed record type, a record
  sharing a row's external id is overwritten with the fixture's data and becomes the fixture's: the
  next `clear`, and a lease's release, removes it with the fixture's own rows. `reset` counts it in
  `unowned_records.taken_over`. Opt-in, per fixture. A
  type in `exclusive_record_types` is taken over the same way without being listed here: the fixture
  already owns every record of that type (its reset removes all the others), so an agent re-creating a
  seeded record there never fails the next run.
- **`reset` restores the baseline.** It re-applies the declared records in place (fixing any a run
  mutated — a status a trigger flipped, say) and removes fixture-owned rows the fixture no longer
  declares, with the relationships pointing at a removed record and the files those relationships
  owned (a [`cascade`](files.md) link), whoever attached them, unless another owning link still holds
  them. Use it between runs for a
  guaranteed-clean start.
- **`exclusive_record_types` makes `reset` authoritative for whole record types.** Records an agent
  *creates* during a run carry no ownership marker, so a plain reset leaves them behind and they
  accumulate. A `clear`, and so a lease's release at the end of an eval session, leaves them too, in an
  exclusive type as in any other: only the next reset removes them. List the record types your evals write to and reset also removes every record of those
  types the fixture did not declare — regardless of who created it, including other fixtures' rows —
  plus relationships pointing at removed records and the files those relationships owned (a
  [`cascade`](files.md) link) that no other owning link still holds. A record referenced by one of the fixture's declared
  relationships always survives. Opt-in and reset-only; choose exclusive types deliberately on a
  shared preview, because the fixture becomes the single source of truth for them.
- **`clear` is teardown.** It deletes exactly the rows the fixture owns and nothing else — ownership
  is recorded via a reserved marker — so teardown never touches records the fixture did not write.
  The one exception is a record an `apply` or `reset` took over in an adopted or exclusive type (above):
  it became the fixture's, so teardown removes it.
- **`reset` says what it did to records the fixture did not own.** Its answer's `unowned_records`
  counts those it removed (`removed`, of an exclusive record type) and those it took over
  (`taken_over`, of an adopted or exclusive type), with a count per record type, so a run learns what
  it touched beyond its own rows.
- **Preview-only.** `apply`/`reset`/`clear` refuse production, and the *definitions* stay on the
  preview: a promotion never carries them and a rollback restores none. A preview created from
  another preview copies its fixtures; one created from production starts without them (the answer
  warns when it left some behind), so push them from your config files.
- **No trigger side-effects.** Applying or resetting a fixture is baseline setup and fires no
  triggers, so restoring data cannot cascade. Declare what a trigger would have written: a fixture's
  booked appointment needs its slot declared `busy`.

### Seed leases

For concurrent or outcome-unknown eval runs, use an actor-bound **lease** instead of calling `reset`
and `clear` separately.

```bash
wayai seed lease acquire <fixture> --base <preview> --lease-id <uuidv7> --owner-ref <safe-run-id>
wayai seed lease status --base <preview> [--lease-id <uuidv7>]
wayai seed lease release <fixture> --base <preview> --lease-id <uuidv7> --owner-ref <safe-run-id>
```

Acquire atomically resets the fixture **and** locks the whole preview's fixture-data operations;
release atomically clears the fixture-owned data and unlocks it. Generate a fresh UUIDv7 once and
persist the immutable tuple until release. `owner_ref` is only a safe run label and never grants
authority: it must be 1–200 characters, start with a letter or digit, and otherwise use only letters,
digits, or `._:@/+~=-` (no whitespace).

Only the same verified identity may retry, inspect, or release the tuple. Exact retries are no-ops,
released ids are never reusable, and another authorized actor learns only that the base is locked. If
an acquire times out with an unknown outcome, retry the **same** tuple. While any lease is active,
ordinary `apply`/`reset`/`clear` for *every* fixture on that base are refused; fixture-definition
config CRUD stays available. The permanent ledger is capped at 1,000 ids per preview (warnings begin
at 800 and 950) — replace the disposable preview when exhausted.

An acquire's body may also carry `accept_unowned_records`: the most records the reset may remove or
take over that the fixture does not own. A reset touching more is refused with
`SEED_RESET_UNCONFIRMED` (409) and writes nothing; the refusal's `details.unowned_records` holds the
counts, so a caller can show them, ask, and acquire again accepting them. It is not part of the
tuple: an exact retry runs no reset. A fixture whose rows collide with records it does not own is
refused `SEED_FIXTURE_COLLISION` first, whatever the acquire accepts (above).

**The hub side drives this for you.** An eval set or journey that declares `fixture:` and
`target_base:` has the platform acquire the lease before the session and release it after, so a
mutating eval starts from a known baseline every run. You rarely call these verbs by hand — see
[`../evals.md`](../evals.md).
