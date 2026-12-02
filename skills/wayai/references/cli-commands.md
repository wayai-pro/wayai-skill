# CLI commands

Every `wayai` command, one line each, the worktree scope that `pull`, `push`, `publish` and `relabel` check, and a hub's preview and production. Plain paths in it (`references/…`) are from the skill's folder.

## Table of Contents
- [Common CLI Commands](#common-cli-commands)
- [Worktree scope](#worktree-scope)
- [Preview and production](#preview-and-production)

## Common CLI Commands

```bash
wayai update            # Update CLI (run before any operation)
wayai login             # OAuth — or `wayai login --token` for headless/CI
wayai logout            # Sign out and clear stored credentials
wayai whoami            # Show the authenticated identity
wayai 2fa verify        # Enter a two-step code for this session, when a command asks for one (--recovery for a recovery code)
wayai org create        # Create a new organization (you become its owner): `wayai org create "<name>"` [--region <r>] [--json]
wayai org pull          # Org-as-code: fetch org-level shared skills → wayai-ws/org/
wayai org push          # Org-as-code: apply local org skills to the platform (fans out to linked hubs); `wayai org diff` previews
wayai create-credential # Create org credential (--name, --service <connector name> (required; a create without one is refused), --type only when the service takes several, --org, --stdin; REST API, External Resources and MCP Server keys are entered on the connection instead)
wayai update-credential # Rotate/edit an org credential (--name <cred>; --stdin/--secret rotates the secret, --rename, --description, --tag, --environment)
wayai bind-seed-connection  # Bind a preview hub's eval seed connection to the base its evals seed — --connection <name> --base <base_id>, the base's write:seeds token on --stdin (or prompted). The token is used once and never stored; see references/evals.md
wayai set-connection-credential  # Set a connection's credential directly — --connection <name> + either --org-credential <name> (link) or --field <f> --stdin (raw secret: unlinks only that field's org credential). Works on preview + production (the sanctioned production-credential write)
wayai init              # Scope this repo to an org in wayai-ws/wayai.yaml (interactive — creates an org inline if you have none); --org <uuid> to skip prompt
wayai migrate           # Move a legacy workspace/ + root org/ layout to wayai-ws/, and copy a root .wayai.yaml org binding into wayai-ws/wayai.yaml (the root file is KEPT — older CLIs still need it)
wayai pull              # Pull hub config from platform (-y skips confirmation; auto-binds worktree on first pull). Also writes the linked production hub as a read-only mirror folder. A YAML file that reads as the same config, keys in the same order, is left as it is, comments included; one whose config or key order changed is rewritten whole, without them
wayai push              # Push local changes (-y skips confirmation; auto-pulls IDs back). Auto-creates a lone new folder; a multi-hub workspace needs --hub or `wayai create`
# `pull`/`push` are ONE verb each, routing by workspace subtree: `hubs/<hub>` (above), `bases/<base>` (the Data surface)
#   `communities/<community>` (references/communities.md) — a community only by the flag, a positional or its folder as cwd —
#   or `cases/<space>/<type>` (references/cases.md) — a case type only by a positional or its folder as cwd.
# The target resolves in this order: the `--hub`/`--base`/`--community` flag → a positional → the folder you are cd'd into →
#   `wayai-ws/wayai.yaml`'s `default_hub`/`default_base` → the sole folder across the hubs and bases subtrees.
# So in a workspace holding BOTH a hub folder and a base folder, a bare `wayai pull` is refused as ambiguous.
# Name the subtree — `wayai pull bases/crm`, `wayai push hubs/support` — or declare ONE default in wayai-ws/wayai.yaml.
# An invocation naming a target in BOTH subtrees is refused, never merged; run the two it prints, one at a time.
wayai pull bases/<base> # Pull a base's config into wayai-ws/bases/<base>/ (-y skips the overwrite confirm; auto-binds; mirrors a production origin read-only)
wayai push bases/<base> # Push a base folder to its PREVIEW base (--dry-run to stop after the diff; --prune to apply removals). Production is `wayai bases promote`, never push
wayai create [folder]   # Explicitly create a new hub from an idless folder, then push (--label names the preview). The discoverable verb when a workspace has more than one hub folder
wayai diff              # Dry-run diff of local files vs preview (read-only); --production diffs vs the linked production hub
wayai replicate [hub]   # Clone a hub (preview or production) into a new sibling preview; --label <l> names it. Pulls the new preview into its own folder
wayai relabel <label>   # Set a preview hub's label (--clear removes it; --hub to target). Renames the local folder. The server-owned way to change preview_label
wayai publish           # Promote the preview to production (alias: wayai sync). Auto-detects first-publish (clones preview → new production) vs sync (pushes changes to the linked production); shows the preview→production diff and confirms (-y skips). Paid plans only. `wayai push` first — promotes the pushed preview state
wayai use <selector>    # Scope this worktree to a hub, base, community or case space (UUID, folder name, hubs/<n>, bases/<n>, communities/<n>, cases/<space>, --hub/--base/--community). Replaces that axis; `--add` widens it instead
wayai unbind [<sel>]    # Drop one entry from the worktree scope; bare, it clears the whole scope (every axis)
wayai send-message      # Test message to a hub (preview or production). -c <id> continues a conversation
                        # `-f, --file <path>` attaches a file (repeatable, max 20, ~7 MB/request) delivered exactly as a real channel does — this is how image/document behaviour gets exercised in the dev loop. Message text is optional when a file is attached (an attachment-only send mirrors a photo with no caption). Images reach the model as a signed URL, not base64
wayai alerts            # Active connection/credential alerts for a hub (Status & Notices). RUN THIS FIRST when a hub misbehaves (audio/TTS not delivered, agent not replying, a tool failing) — an invalid/expired provider key shows as `connection_auth` (usually 401) here instead of forcing a guess from code. --hub <uuid|name>, --json
wayai conversations     # List or inspect conversations (default text view omits message_id — use --json or `observability` to discover ids)
                        # `--status <agent|team|ended>` combines with `--period 7d` / `--from` / `--to`, which bound LAST ACTIVITY: `--status team --to <date>` is the idle human-queue check ("waiting on a person, nothing since <date>"). Without `--status` AND without `--org`/`--all`, a bare `--period`/`--from`/`--to` reads the analytics history instead, which bounds conversation START and covers ended conversations only
                        # `--org <organization_id>` / `--all` list across the hubs `wayai list` enumerates plus the production hubs those name as parents — one command instead of a loop. These always read the live listing (open + ended, windowed on LAST ACTIVITY), with or without `--status`. A production PARENT you cannot read is named as skipped and does not fail the run. A production hub whose PREVIEW you cannot see is not enumerable anywhere, so it is NOT covered and NOT reported at all — reach it with `--hub <id>`. `--limit`/`--offset` are per hub; a hub in scope that refuses is named and the command exits non-zero rather than reporting a smaller queue, and an empty scope is reported as such, never as an empty queue
                        # `wayai conversations <id> observability` — list LLM turns with message_id, latency, tool_calls (assistant turns only)
                        # `wayai conversations <id> observability --message-id <id>` — full record for one turn (prompt, completion, tool calls, tokens; --json for raw)
                        # `wayai conversations <id> annotate --set key=value [--type numeric|categorical|text]` — set a post-hoc business outcome (e.g. customer_purchased=true) on an ended conversation as an analytics dimension; repeat --set for multiple keys (needs the hub within its conversation_retention_days window)
wayai delete-history    # Clear conversation history (testing). Full history (no --conversation-id) ALSO clears the user's user-scoped hub state, so the next send-message is a true cold-open; --conversation-id <id> deletes just one conversation and never touches state
wayai sync-skills       # Sync skills to provider connections; --connection-id <uuid> to scope
wayai sync-mcp          # Re-discover an MCP or Base Toolset connection's tools (refresh stale schemas); --connection <name|uuid>; --check reports drift read-only (CI, exit 1 on drift)
wayai analytics         # Summary + per-variable aggregates; --metric, --filter, --period, --json
wayai analytics query   # Structured ClickHouse query (multi-variable, group_by, correlations)
wayai analytics sql     # Raw single-SELECT SQL over `conversation` (one row per conversation) and `message` (per-message tokens/cost/operations — the surface for cost analysis); --schema prints both catalogs + the message-grain rules (`data.*` paths need `toFloat64OrNull(toString(...))` for numerics, `toString(...)` for grouping); --limit, --json
wayai evals             # List eval scenarios for the hub (--enabled / --disabled)
wayai evals sql         # Raw single-SELECT SQL over the hub's eval result rows ("SELECT …"; --schema prints the column + eval-score-path catalog; --limit, --json)
wayai run-eval          # Run a scenario set's enabled evals (sole set by default; --set to pick on multi-set hubs; repeatable --eval <name> runs ONLY those scenarios and --runs 2,6 only those repetitions of one; --pacing conservative|balanced|fast|<ms> to throttle run dispatch; --call-mode runs every turn the way a live voice call runs it; waits inside --timeout for a fixture held by another session or for transient base write backpressure — --no-queue fails fast and --no-wait implies it; asks before a fixture reset removes or takes over records the fixture does not own, and -y, CI or a pipe proceeds and prints the counts (with --json and no -y it never asks: such a reset is confirmation_required); a fixture row colliding with a record the fixture does not own stops the launch, naming the records, unless the fixture lists its type in adopt_record_types or exclusive_record_types; exits 1 if --timeout expires with the session still running)
wayai eval-results      # Inspect eval results (--session <id> or --eval <name>; --runs for per-run detail, --json for raw)
wayai eval capture      # Capture production conversation as eval YAML (<conversation_id> [--set <name>])
wayai eval journey capture  # Capture a conversation's FULL transcript as a journey (<conversation_id> [--name <n>]); then `wayai pull` to sync it to journeys/<slug>.yaml
wayai eval session stop     # Cancel a running eval session (<session_id>) — recovery when a run-eval died without cancelling its own session
wayai eval session delete   # Delete an eval session + its run history (<session_id>, or --all for every session on the hub; -y to skip confirm)
wayai eval call         # Place scored voice calls for a journey whose responder is the pilot_voice agent (--journey <name|id>, --runs, --clips <dir> or OPENAI_API_KEY, cost caps); needs `npm install -g @roamhq/wrtc@0.10` once — see references/evals.md
# Journeys are hub-as-code: edit journeys/<slug>.yaml and `wayai push` (pull after first create to sync step ids)
wayai list              # List organizations and hubs
wayai dimensions        # An organization's access dimensions and values (changes: organization admins): list, create <dim> --label, relabel, add-value <dim> <value> --label, relabel-value, retire-value, restore-value (never delete); --org, --json. See references/bases/access.md
wayai access explain    # The access set a hub agent's toolset calls send for a person, which layer removed each value, and the persons each call is for (person ids to organization admins only): --agent <agent_id> [--hub <uuid|folder>] [--user <user_id> — anyone but yourself needs an organization admin] [--json]
wayai communities       # An organization's communities (owners and admins; browser `wayai login` only): list, join-link get|rotate|off <community>, stats <community>, access list|add|set-tiers|remove <community> [<email>…] (the access list: whom an invite-only community admits, and the tiers each entry gives; add [--tier <name>]… gives the emails' entries tiers, set-tiers <email> <tier>…|--none replaces an entry's tiers and removes no one, remove takes out the members the email admitted); rooms <community>; read <community> <room> [--post <post_id>] [--before <n>]; send <community> <room> <text>|--body-file <path|-> [--title <t>|--reply-to <post_id>] [--image <path>] (as you; an announcement notifies every member and asks first); --org, --json, -y. See references/communities.md
wayai contacts          # Browser `wayai login` only. Person links and the deny list (every hub toolset call reads them): link-person <person_id> --to <person_id|contact_id> / unlink-person (org:write), person-links <person_id>, lookup-person <person_id>, deny-person / undeny-person <person_id|contact_id>, denied-persons [--cursor] [--limit] (organization admins) (references/bases/access.md#person-links-and-the-deny-list); --org, --json
wayai cases connect     # Connect this machine's code agents to ONE case (browser `wayai login` only; you approve it in the web app). Working the case — connect, clone, the work commands — is the operator skill `wayai-cases`, installed in the case's clone; inside a clone the CLI refuses your sign-in for every command but login, logout and cases connect. See references/cases.md
wayai cases type        # A case type as files in a type folder: `type pull <org_id> <space_id> <type_id>`, `type diff`, `type push`, `type skills add|remove|refresh` (linked organization skills) (a space administrator, your own sign-in). See references/cases.md#case-types-as-files
wayai pull communities/<community_id|folder>   # A community's settings, rules, join link state, rooms and courses as files (named explicitly, never by a bare pull); push applies them to the LIVE community (asks first; --dry-run, --theirs on pull)
wayai pull cases/<space>/<type>                # A case type as files in wayai-ws/cases/<space>/<type>/ (a space administrator, your own sign-in; named explicitly, never by a bare pull; first pull: cases/<space_id>/<type_id>); push sends it as a draft a person publishes in the web app. See references/cases.md#case-types-as-files
wayai status            # Show workspace status
wayai report create     # Create platform bug report (--title, --description, --hub, --conversation, --error). With --hub, auto-attaches the hub's active alerts so triage sees a credential/connection cause up front — check `wayai alerts` yourself first, it's often not a platform bug
wayai report edit       # Amend your own pending report (<id> --title/--description/--error/--steps/--context)
wayai report list       # List your reports (newest first; --status <s>, --json)
wayai report get        # Show a report's status + message thread (<id>, --json)
wayai report accept     # Accept a shipped fix (<id>) → addressed
wayai report contest    # Contest a shipped fix or a dismissal (<id> --reason "...") → back to triage

# Bases — the Data surface. A base is org-level and a separate entity from a hub.
# `use`/`unbind` are local (this worktree's scope file) and DEPRECATED — prefer
# `wayai use bases/<id>` / `wayai unbind bases/<id>`; every other command below
# reaches the platform. Full grammar: references/bases/.
wayai bases list        # List bases (--tag to filter)
wayai bases get <id>    # Show one base
wayai bases create <id> --name "<name>"        # Create (--environment preview|production)
wayai bases update <id> --name/--tags/--timezone/--settings/--integrations
wayai bases rename <id> --name "<name>"        # Display name only — the id/slug is immutable
wayai bases tag <id> --tags a,b                # Replaces the existing tags; names must exist as organization tags
wayai bases delete <id>                        # Tombstone (a production base: the org owner only); --purge (preview only) destroys storage
wayai bases create-preview <origin-id> --name "<name>"   # Clone config into a new preview
wayai bases list-previews <origin-id>
wayai bases promote <production-id> --from <preview-id>  # NOT `wayai publish`, which promotes a HUB
wayai bases rollback <production-id> --promotion <id>
wayai bases promotions <production-id>
wayai bases use <base>  # Deprecated alias of `wayai use bases/<id>` (see Worktree scope)
wayai bases unbind      # Deprecated alias — clears only the base axis of the worktree scope
wayai bases import run <record_type> --file <rows.ndjson> --base <id>   # Bulk load: one {external_id, data} per line, 1,000 rows a chunk, idempotent by external_id, resumable, undone with `bases import rollback`; triggers do not fire; needs write:imports
wayai records export <record_type> --base <id> [--out <file>]   # That NDJSON from a base's records (keyed by external_id) — how records reach production: export from the preview, import into production; promote carries config only
wayai records query <record_type> --base <id> --search <field>=<text>   # Fuzzy match, ranked by closeness (shorthand for the Filter DSL `search` operator; --filter for the rest)
wayai bases batch --operations <json|@file> --base <id>   # Up to 1,000 record/relationship operations in one all-or-nothing transaction; triggers fire as for single writes
wayai bases tokens|secrets|sql|providers ...   # namespaced — each names a concept WayAI already owns

# Everything INSIDE a base is its own top-level namespace, each taking --base <id>:
wayai records | record-types | relationships | relationship-types | query-relationships
wayai files | file-types | attachments | toolsets | actions | triggers | inbound-webhooks | seed
wayai files pull|push <file_type> --base <id> [--folder <path>]   # A file type's files as a local folder (knowledge as code). DATA, not config: writes any base, production included. Push shows the diff; a file changed, deleted or created on the base since your pull is a conflict, not written (a new file is sent create-only — references/bases/files.md)
wayai knowledge refresh-preview --org <id> --base <knowledge base>   # Copy the knowledge base's production files into its preview, after creating it and whenever it should be current again (references/bases/files.md)
```

`wayai bases --help` (and `wayai <namespace> --help`) prints the full tree; the grammar for every command above is in [`references/bases/`](bases/README.md). Two collisions worth holding onto: `wayai use`/`wayai unbind` maintain **one** worktree scope covering hubs, bases, communities and case spaces (the selector says which — `wayai use bases/crm` vs `wayai use <hub-uuid>`), so `wayai bases use`/`wayai bases unbind` are deprecated aliases for the base axis alone; and `wayai publish` promotes a hub while `wayai bases promote` promotes a base. Hubs and bases are different entities — never substitute one for the other.

**Closing the loop on a report you filed.** After triage escalates and the fix ships, your report
moves to `shipped` — you'll get an email, and `wayai login`/`wayai status` remind you once (or find it
with `wayai report list --status shipped`). Read `wayai report get <id>` (status + the fixer's note in
the thread), then `accept` if it works or `contest --reason "..."` if it doesn't. You can also `contest` a `dismissed` report you believe is real — it routes back to triage.
Contests are bounded (a cap, and triage may mark a dismissal final); past those, contact support.

Most commands accept `--hub <uuid|folder>` to disambiguate when multiple hubs live in `wayai-ws/hubs/`.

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

**How it is enforced.** `wayai pull`, `wayai push`, `wayai publish` and `wayai relabel` refuse to run against a hub outside a non-empty `hubs` set; `wayai pull bases/<base>` and `wayai push bases/<base>` refuse a base outside a non-empty `bases` set; `wayai pull communities/<x>` and `wayai push communities/<x>` refuse a community outside a non-empty `communities` set; `wayai pull cases/<space>/<type>` and `wayai push cases/<space>/<type>` refuse a case type whose space is outside a non-empty `cases` set. Creating a *new* hub or base in a checkout already scoped on that axis is refused the same way.

**Changing it.**

```bash
wayai use <selector>          # replace that axis with this one target
wayai use --add <selector>    # widen: add one target to that axis
wayai unbind <selector>       # drop one entry
wayai unbind                  # clear the whole scope, every axis
```

A selector names the axis the same way `pull`/`push` do: a bare UUID is a hub, `bases/<id>` and `--base <id>` are a base, `hubs/<name>` and `--hub <x>` a hub, `communities/<folder|id>` and `--community <x>` a community, `cases/<space folder|space_id>` a case space, and a bare folder name is looked up in the hubs and bases subtrees (present in both → refused, never guessed; never a community or a case space). `wayai status` shows the current scope; `status --json` carries it as `worktree_scope`.

## Preview and production

A hub's two environments and the commands that move between them.

| Environment | Description |
|-------------|-------------|
| `preview` | Default. Editable workspace for configuring and testing |
| `production` | Read-only. Serves live traffic. Changes flow from preview via publish/sync |

**Lifecycle:**
1. New hubs start as `preview` — edit freely. `wayai create --label <l>` (or `wayai push --label <l>` on auto-create) names the first preview at creation. An API token creates a hub only when its grants cover every hub of the organization in preview with `hub:write`, otherwise `403`. `wayai create` / `wayai push` send no tags when they create the hub, so a token limited by tag cannot create one through the CLI — use an org-wide token or the UI
2. **Publish** (CLI `wayai publish`, or UI) — first promotion creates a `production` hub cloned from preview
3. **Sync** (CLI `wayai publish` / alias `wayai sync`, or UI) — pushes subsequent preview changes to the linked production. The one command auto-detects first-publish vs sync; it confirms by default (shows the preview→production diff) and `-y` skips the prompt. Promotes the pushed **preview** state, so `wayai push` first
4. **Replicate Preview** (CLI `wayai replicate [hub] --label <l>` or UI) — creates a new sibling preview (from a preview or production) for experimentation
5. **Relabel** (CLI `wayai relabel <label>` / `--clear`, or UI) — set/clear a preview's `preview_label` (the sibling disambiguator). NOT editable via `hub.yaml` + push — it's server-owned

Production is read-only — all config mutations flow through preview. Multiple previews can link to the same production (many-to-1).

Publishing and syncing write the production hub, so an API token (`wayai login --token`) publishes only when its grants cover that hub with `hub:write`. Once the preview is published, the preview→production diff `wayai publish` shows first reads that hub, so the token also needs `hub:read` on it. A token limited to the preview, by hub or to the `preview` environment, is refused with `403`. A first publish creates the production hub, so the token needs access to every hub of the organization in production (and, if it is limited by tag, to the preview's tags). A sync leaves the preview's tags on the production hub, so a token limited by tag needs `hub:write` there at both the tags the production hub has now and the preview's. Signed-in people publish as before.

WhatsApp/Instagram/Telegram channels can be exercised on a preview before publishing — register a tester via a `#test CODE` claim code ([connections.md → Testing a channel on a preview before publishing](connections.md#testing-a-channel-on-a-preview-before-publishing)).

Only preview hubs are editable. `wayai pull` also writes the linked production hub as a **read-only mirror** folder (bare slug — no `--<label>` suffix — with a marker comment in `hub.yaml`) so the live production config is browsable alongside the preview; `wayai push` refuses it and it's excluded from auto-select. Use `wayai diff --production` for a clean preview-vs-production diff.
