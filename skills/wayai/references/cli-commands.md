# CLI commands

An index of the `wayai` commands: what each is for and when to reach for it. Then how to read a result (`--json`), the worktree scope that `pull`, `push`, `publish`, `relabel` and `open-to-admins` check, and a hub's preview and production. Plain paths in it (`references/…`) are from the skill's folder.

## Table of Contents
- [Common CLI Commands](#common-cli-commands)
- [Asking about an update](#asking-about-an-update)
- [Reading a result](#reading-a-result)
- [Testing past an escalation](#testing-past-an-escalation)
- [Worktree scope](#worktree-scope)
- [Preview and production](#preview-and-production)

## Common CLI Commands

**Flags, grammar and rules are in each command's own help:** `wayai <command> --help` prints its usage, flags, rules and examples, and runs nothing; `wayai --help` lists every command by job. Read a command's help before you first run it in a session. Help carries these rules from CLI 0.3.457. A sub-command's `--help` prints its own help where it has one (`wayai bases promote --help`), otherwise its parent's, which lists the sub-command's flags (`wayai eval capture --help` prints `wayai eval`'s). For the data namespaces, `wayai <namespace> --help` prints the tree and [`references/bases/`](bases/README.md) holds each command's grammar.

**Every session, setup and sign-in**
- `wayai update` — update the CLI, on the person's yes ([Asking about an update](#asking-about-an-update)).
- `wayai status` — the sign-in, the organization this repo is scoped to, the workspace and the worktree scope; `--json` is the state snapshot setup branches on.
- `wayai login` · `logout` · `whoami` — sign in, sign out, and who is signed in.
- `wayai 2fa verify` — when a command asks for a two-step code.
- `wayai init` — scope this repo to an organization.
- `wayai org` — `org create` a new organization (you become its owner); `org pull|diff|push` its shared skills as code, a push reaching every hub that links them.
- `wayai list` — your organizations and their hubs.
- `wayai migrate` — move a legacy layout onto `wayai-ws/`.

**Keys and connections**
- `wayai create-credential` · `update-credential` — an organization key, created or rotated by name.
- `wayai set-connection-credential` — set one connection's credential directly, on a preview or a production hub ([connections.md](connections.md)).
- `wayai bind-seed-connection` — bind a preview's eval seed connection to the base its evals seed, with no token ([evals.md](evals.md)).
- `wayai bind-toolset-connection` — bind a preview's or production's Base Toolset connection to its base's toolset, with no token; a push lists the ones it left unbound ([connections.md](connections.md#base-toolset)).
- `wayai bases bindings list` · `revoke` — a base's bindings: the hub and organization connections bound to it with no token, and cutting one off (an organization connection's cuts off every hub and app using it in that environment) ([connections.md](connections.md#base-toolset)). It also lists the indicators whose values the base computes ([indicators.md](bases/indicators.md)).
- `wayai sync-skills` — after a push changed skills, sync them to the Anthropic and OpenAI connections.
- `wayai sync-mcp` — re-discover an MCP or Base Toolset connection's tools when they changed; `--org-connection <id|name>` an organization's Base Toolset connection's, for every hub and app using it, and `--check` only reports what changed ([connections.md](connections.md#referencing-an-organization-connection)).
- `wayai call-toolset-tool` — call one catalogued tool of a preview hub's bound Base Toolset connection as yourself, with no data token, to try a toolset you are building; it takes your own sign-in or an API token of yours, and the access binding the connection takes, held by that credential itself: hub write and org-wide `org:write` ([connections.md](connections.md#base-toolset)). Each call is for you alone, a token's for its owner, and reaches the records your own set reaches: the hub's values ∩ yours ([A person's kind](bases/access.md#a-persons-kind): an org member's are their org member values, so assign yourself some), with no agent's values; the base records a sign-in's writes as yours (`user:<your id>`) and a token's as that token (`token:<token id>`). The preview of a Postgres base takes no call as yourself: `--as <person>` calls a tool as somebody its `people.yaml` invents, with your own sign-in; one that changes records changes the preview's, and a tool an approval rule holds for agents is called only after you say yes, or with `--yes` ([postgres-bases.md](bases/postgres-bases.md#call-a-tool-as-an-invented-person)).
- `wayai runner` — answers a person's own agents on their own Claude plan, on their computer, while it runs; `doctor`, `link`, `unlink` and `links` go with it. The person runs it themselves ([own-ai-plan.md](own-ai-plan.md)).

**Hub config**
- `wayai pull` · `push` — one verb each, routed by subtree: `hubs/<hub>`, `bases/<base>`, `communities/<community>` ([communities.md](communities.md)), `cases/<space>/<type>` ([cases.md](cases.md)). `wayai pull --help` gives the order a target is found in and what is refused; `wayai push --help` what a push does to each. A hub's push is per entry, not all or nothing: an entry it refuses is listed under Errors and not written, the rest is applied (a team, a connection), and the command exits 1; fix the entry and push again.
- `wayai create` — a new hub from a folder with no `hub_id`, then its first push; the verb when the workspace has more than one hub folder. `--personal` makes a hub only you can change ([own-ai-plan.md](own-ai-plan.md#personal-hub)).
- `wayai diff` — what a push would change, read-only (`--production`: against the live hub). Against the preview, what the push would refuse is listed under Errors, as the push lists it, and the command fails (exit 1); warnings alone do not fail it, nor does anything `--production` finds.
- `wayai automations` — a hub's automations: `list`, `show <id>`, `runs <id>` (of one that runs no tool of its own: its fires, and, for a hub admin, why contacts failed or were skipped; `--page <n>` for the next), `run-now <id>` (once, for real, on a preview hub only; `--inputs <file.json>`), and `pause`/`resume <id>`, which a production hub takes from its admin, as in the app; defining one stays `hub.yaml`'s ([automations.md](automations.md#enabling-pausing-and-run-now)). For one that runs a tool of its own, or [has a source](automations.md#an-automation-with-a-source) (whose `runs` lists the runs its record keeps, resumes among them, and with `--page 1` its fires): `approval`, `record`, `runs`, `run`, `items`, `timeline`, `open-items`, `test-run` (`--sample <n>`: its function Steps ask only the first n items), `run-open-items` and `release` ([automations.md](automations.md#an-automation-that-runs-a-tool-of-its-own)); an approval and a person's word on an unknown item are given in the app only.
- `wayai publish` (alias `sync`) — make the preview live, only on the person's yes ([Preview and production](#preview-and-production)).
- `wayai replicate` · `relabel` — clone a hub into a new sibling preview; set or clear a preview's label.
- `wayai open-to-admins` — let the organization's other admins change your personal hub, for good, only on the person's yes ([own-ai-plan.md](own-ai-plan.md#personal-hub)).
- `wayai use` · `unbind` — this checkout's worktree scope ([Worktree scope](#worktree-scope)).
- `wayai page` — write a starter hub page, or check one in the real pages shell ([pages.md](pages.md)); `--app` checks an app's page.
- `wayai app` — `app list|create|rename|status|pull|diff|push|publish`: the organization's apps, pages that belong to no hub ([pages.md → Apps](pages.md#apps)). Who opens an app, its connections, the hubs it reads, its access values and deleting it are in the web app's Settings › Apps.
- `wayai knowledge refresh-preview` — copy a knowledge base's production files into its preview ([bases/files.md](bases/files.md)).

**Testing and diagnosis**
- `wayai send-message` — the test message that verifies a change (a preview or a production hub); a file attached to it tests what the agent does with an image or a document. Whether the model sees an image depends on its provider: on a Google AI Studio connection it gets only a text reference to it.
- `wayai function test` — run a function of the preview hub on the sample inputs kept beside it, and see its answer or its exact error ([functions.md](functions.md#testing-a-function)).
- `wayai alerts` — the first stop when a hub misbehaves (a reply, audio or a tool not arriving): a provider key it rejects shows here, before you read code or file a report.
- `wayai conversations` — list or inspect conversations; `observability` shows what the agent actually received on a turn, `annotate` records a business outcome on an ended one. `claim`, `handback` and `close` handle one the AI escalated while you test a preview hub ([Testing past an escalation](#testing-past-an-escalation)). `cancel-lists [--run <run_id>]` cancels its [lists that go on after their turn](agents/native-tools.md#run_list), with `close`'s limits.
- `wayai delete-history` — reset test conversations, for a cold start; it cannot be undone.

**Evals** ([evals.md](evals.md)) — `wayai evals` (list scenarios, or SQL over results), `wayai run-eval` (spends LLM usage: a full run asks first, per [Decide vs ask](../SKILL.md#decide-vs-ask)), `wayai eval-results`, and `wayai eval` (capture a conversation as a scenario or a journey, stop or delete sessions, place scored voice calls; `eval call` asks first too). Journeys are hub-as-code: edit `journeys/<slug>.yaml` and push; pull after a first create to sync step ids.

**Analytics** — `wayai analytics`: a summary, structured queries, and read-only SQL over conversations and per-message cost; the SQL rules are in [analytics.md](analytics.md#raw-sql--cost-analysis).

**Organization data and people**
- `wayai dimensions` — the organization's access dimensions and values ([bases/access.md](bases/access.md)).
- `wayai access explain` — the access set a hub agent's toolset calls send for a person, and why.
- `wayai communities` — browser sign-in only: join links, the access list and tiers, stats, rooms, reading and posting, and a member's course reads ([communities.md](communities.md)).
- `wayai contacts` — browser sign-in only: person links and the deny list ([bases/access.md](bases/access.md#person-links-and-the-deny-list)).
- `wayai cases` — `cases connect` this machine's code agents to one case (browser sign-in only); working it is the `wayai-cases` skill in the case's clone, where the CLI uses your sign-in only for `login`, `logout` and `cases connect`. `cases type` creates a case type, inactive until a person turns it on in the web app, and holds one as files ([cases.md](cases.md#case-types-as-files)).

**Reports** — `wayai report`: file a platform bug and follow up on it (`get`, `accept`, `contest`). Run `wayai alerts` first: a misbehaving hub is often a key or a connection, not a platform bug.

**Bases — the Data surface** ([bases/README.md](bases/README.md) first). A base belongs to the organization and is a separate entity from a hub: never substitute one for the other. `wayai bases` manages bases themselves (create, previews, promote, rollback, promotions, delete, tokens, credentials, query, sql, import, batch, providers, and `connect`, `connection`, `stop`, `disconnect` and `reset` for a [Postgres base](bases/README.md#postgres-bases)); everything inside a base is its own namespace taking `--base <id>`: `records`, `record-types`, `relationships`, `relationship-types`, `query-relationships`, `files`, `file-types`, `attachments`, `toolsets`, `actions`, `triggers`, `inbound-webhooks`, `seed`.
- `wayai publish` promotes a hub; `wayai bases promote` promotes a base.
- `wayai use`/`unbind` keep one scope for hubs, bases, communities and case spaces (`wayai use bases/crm`); `wayai bases use`/`unbind` are deprecated aliases for the base axis alone.
- `wayai records export` writes a record type's records as the NDJSON `wayai bases import run` loads: how records reach production, since a promotion carries config only. `wayai files pull|push` keeps a file type's files as a local folder, data not config, so it writes any base, production included ([bases/files.md](bases/files.md)).

## Asking about an update

When [the check](../SKILL.md#checking-for-updates) finds the CLI or the skill behind, ask one question for both, leaving out the part that is current:

> WayAI has updates: the command line tool (`<installed>` → `<newest>`) and the skill (`<installed>` → `<newest>`). Updating the skill rewrites its files in this project. Update now? **Yes**, **not now**, **always update**, or **only when I ask**.

- **Yes:** run `wayai update` if the CLI is behind. If the skill is, run the action of [state-machine row 1b](../SKILL.md#state-machine) as written, from its `mkdir -p` step to re-reading the refreshed `SKILL.md`. If an update fails, tell the person the error and continue on the installed version (row 1b's halt is for a first install).
- **Not now**, or nobody there to answer (an unattended run): continue on the installed versions, and do not ask again this session.
- **Always update** and **only when I ask** are standing answers: the first updates now, and in later sessions without the question; the second updates nothing, and later sessions skip the check. Keep one only in the person's own user-level agent memory or instructions, never in a repository file, where it would answer for every teammate. If your harness has no such place, it holds for this session.

If a later step fails because the installed version is too old, say so and ask then, even after a "not now" or an "only when I ask".

## Reading a result

Where you read a command's outcome to decide your next step, add `--json`. Eight commands carry this contract: `diff`, `create`, `publish` (alias `sync`), `send-message`, `run-eval`, and `push` and `pull` on a hub (on a base, a community or a case type, `--json` is refused). With `--json`:

- **Success** is exactly one JSON document on stdout: the result. Every other line (progress, warnings, the reply's text) goes to stderr. A warning the platform gave is in the document too: a hub's `push` and `create` carry it in `diff.warnings` and `push.warnings`.
- **Failure** is `{ "error": { "code", "message" } }` on stdout and a non-zero exit. `code` is the platform's own error code, or one of `confirmation_required`, `not_signed_in`, `invalid_input` and `error`.
- **It never asks.** A question it would ask without `-y` is the error `confirmation_required`, and nothing was done (`run-eval` excepted: its session is created, not started). Run it again with `-y` only where [Decide vs ask](../SKILL.md#decide-vs-ask) lets you take the step yourself: a push to a preview, yes; a publish, only on the person's yes.
- **Bad news can still exit 0:** `send-message` exits 0 whatever its `status` (`replied`; `processing`, the reply is still coming: wait, do not resend; `skipped`; `empty_response`; `error`; `quota_exceeded`), and a finished `run-eval` exits 0 whatever its evals scored. Read the document, not the exit code.
- **Minimum CLI: 0.3.450,** the first version in which all eight carry it. An older CLI lacks it on some of them: [offer the update](#asking-about-an-update).

Other commands also take `--json` (`status`, `list`, `alerts`, `conversations`, `analytics`, the data namespaces, …) and print their data as JSON, outside this contract.

## Testing past an escalation

When the AI hands your test conversation to the team, `wayai send-message` stores the message and answers `skipped`, unless the hub has a Copilot: the AI no longer answers that conversation, and on a chat hub every further message goes to it. Act on it yourself, on the preview hub:

| To | Run |
|----|-----|
| Go on testing the AI in the same conversation | `wayai conversations <id> handback` |
| End it, so a chat hub's next message starts a new conversation | `wayai conversations <id> close` |
| Take it as a team member would, to check the claim itself | `wayai conversations <id> claim` |
| Erase it | `wayai delete-history --conversation-id <id>` |

Replying as the team has no command: do it in the [Support inbox](support-inbox.md), where a production hub's conversations are handled too.

## Worktree scope

Each git checkout (main or linked worktree) carries a **scope**: a set of hubs, a set of bases, a set of communities and a set of case spaces, in one file at `<git-dir>/wayai-scope` (per-checkout, never tracked).

```yaml
hubs: [11111111-1111-1111-1111-111111111111]
bases: [crm, billing]
communities: [6b1e0000-0000-4000-8000-000000000001]
cases: [22222222-2222-4222-8222-222222222222]
```

It is a routing tripwire, not a concurrency lock (it does not coordinate concurrent edits) and not authorization (grants are the security boundary). It never *selects* a target either — it only refuses one.

**How it fills up.** Each axis is seeded independently by the first successful pull/push/create into a checkout whose set for that axis is empty. After that it only grows on purpose: an automatic bind never appends to a non-empty set.

**How it is enforced.** `wayai pull`, `wayai push`, `wayai publish`, `wayai relabel` and `wayai open-to-admins` refuse to run against a hub outside a non-empty `hubs` set; `wayai pull bases/<base>` and `wayai push bases/<base>` refuse a base outside a non-empty `bases` set; `wayai pull communities/<x>` and `wayai push communities/<x>` refuse a community outside a non-empty `communities` set; `wayai pull cases/<space>/<type>` and `wayai push cases/<space>/<type>` refuse a case type whose space is outside a non-empty `cases` set. Creating a *new* hub or base in a checkout already scoped on that axis is refused the same way.

**Changing it.** `wayai use` and `wayai unbind` (their help gives each form). A bare folder name as a selector is looked up in the hubs and bases subtrees (present in both → refused, never guessed; never a community or a case space). `wayai status` shows the current scope; `status --json` carries it as `worktree_scope`.

## Preview and production

A hub's two environments and the commands that move between them.

| Environment | Description |
|-------------|-------------|
| `preview` | Default. Editable workspace for configuring and testing |
| `production` | Read-only. Serves live traffic. Changes flow from preview via publish/sync |

**Lifecycle:**
1. New hubs start as `preview` — edit freely. An API token creates a hub only when its grants cover every hub of the organization in preview with `hub:write`, otherwise `403`. `wayai create` / `wayai push` send no tags when they create the hub, so a token limited by tag cannot create one through the CLI — use an org-wide token or the UI
2. **Publish** (CLI `wayai publish`, or UI) — first promotion creates a `production` hub cloned from preview
3. **Sync** (CLI `wayai publish` / alias `wayai sync`, or UI) — pushes subsequent preview changes to the linked production
4. **Replicate Preview** (CLI `wayai replicate [hub] --label <l>` or UI) — creates a new sibling preview (from a preview or production) for experimentation. A preview that has never been published has no production hub for the sibling to link to, so it is refused (`400`): publish it first
5. **Relabel** (CLI `wayai relabel <label>` / `--clear`, or UI) — set/clear a preview's `preview_label` (the sibling disambiguator)

Production is read-only — all config mutations flow through preview. Multiple previews can link to the same production (many-to-1).

Publishing and syncing write the production hub, so an API token (`wayai login --token`) publishes only when its grants cover that hub with `hub:write`. Once the preview is published, the preview→production diff `wayai publish` shows first reads that hub, so the token also needs `hub:read` on it. A token limited to the preview, by hub or to the `preview` environment, is refused with `403`. A first publish creates the production hub, so the token needs access to every hub of the organization in production (and, if it is limited by tag, to the preview's tags). A sync leaves the preview's tags on the production hub, so a token limited by tag needs `hub:write` there at both the tags the production hub has now and the preview's. Signed-in people publish as before.

WhatsApp/Instagram/Telegram channels can be exercised on a preview before publishing — register a tester via a `#test CODE` claim code ([connections.md → Testing a channel on a preview before publishing](connections.md#testing-a-channel-on-a-preview-before-publishing)).

Only preview hubs are editable. `wayai pull` also writes the linked production hub as a **read-only mirror** folder (bare slug — no `--<label>` suffix — with a marker comment in `hub.yaml`) so the live production config is browsable alongside the preview; `wayai push` refuses it and it's excluded from auto-select. Use `wayai diff --production` for a clean preview-vs-production diff.
