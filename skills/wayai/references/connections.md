# Connections

Setup guide for WayAI hub connections. Non-OAuth connections are **auto-created by `wayai push`** from organization credentials, except REST API, External Resources and MCP Server connections, whose key is [entered on the connection](#keys-entered-on-the-connection-rest-api-external-resources-mcp-server). OAuth connections require **UI** setup.

For the canonical, programmatic source of connector definitions (auth schemas, settings schemas, model lists), inspect `packages/core/src/catalog/connectors.ts` in the WayAI platform monorepo — this reference reflects that catalog and is updated alongside it.

## Table of Contents
- [Organization Credentials](#organization-credentials)
- [Organization Tags](#organization-tags)
- [Creating Connections via CLI](#creating-connections-via-cli)
- [Connector Types](#connector-types)
- [Agent](#agent)
- [Channel](#channel)
- [Tool](#tool)
  - [Native variant](#native-variant)
  - [Custom variant (REST API)](#custom-variant-rest-api)
  - [MCP variant (MCP Server)](#mcp-variant-mcp-server)
- [STT](#stt)
- [TTS](#tts)
- [Realtime](#realtime)
- [Quick Reference](#quick-reference)

---

## Organization Credentials

Organization credentials store API keys, tokens, and passwords at the organization level. Instead of entering credentials per-connection, you create a credential once and reference it when adding connections to any hub.

**Supported auth types:** API Key, Bearer Token, Basic Auth

Each credential names its **service** when it is created: the catalog connector it is for (OpenAI, Anthropic, Telegram, …). The service is required, and the credential's value is held in the credentials vault under it. A credential for a service binds only to that service's connections, and its service never changes. One created before credentials named a service shows none. REST API, External Resources and MCP Server credentials are entered on the connection itself, not as a credential for that service.

**Setup (UI):**
1. Settings → Organization → Credentials tab
2. Click "+ Add Credential"
3. Enter a name and description, pick the **Service**, then the auth type it takes and the credential fields
4. Save — credentials are stored securely in vault

Every service a credential can name takes an API key, so a new credential is an API Key one. A bearer token, or a username and password, goes on the connection that uses it (REST API, External Resources, MCP Server).

**Setup (CLI):** `wayai create-credential --name <name> --service <connector name> --stdin`. `--service` is required (a create without one is refused), and the auth type follows from it.

**Using with CLI (`wayai push`):**

Add connections to `hub.yaml` and push — `wayai push` auto-creates them, linking the org credential created for each one's service ([Binding an organization credential](#binding-an-organization-credential)):
```yaml
connections:
  - name: anthropic
    type: Agent
    service: Anthropic
```

A REST API, External Resources or MCP Server connection takes its key on the connection instead ([Keys entered on the connection](#keys-entered-on-the-connection-rest-api-external-resources-mcp-server)).

**Benefits:**
- **No duplication** — same API key used across multiple hubs
- **CLI-compatible** — agents can create connections via files + push (no raw secrets needed)
- **Easy rotation** — update one credential, all connections use the new value

**Rotating, revoking and deleting:**
- **Rotation.** Saving a credential with a new value rotates it. Every hub connection linked to it is updated in the same save, and one it could not update is listed in the answer (`rotation_failures`) and keeps the old value.
- **The old value stays valid until nothing uses it.** An organization connection that signs in with the credential keeps a copy on each hub and app that uses it, and each copy gets the new value in the background, retried until it lands. The old value is erased only once every copy has the new value, no connection names the old one, and no app is still waiting for a change to an MCP Server connection or for the removal of a connection it no longer uses. The answer's `rotation_pending` counts the copies sent the new value (`org_connection_copies`, one per organization connection per hub or app) and the old values kept until then (`retired_entries`).
- **Revoke, to end the old value at once** (for a leaked key): `POST /api/setup/organization-credentials/<id>/revoke?organization_id=<org>`, by an organization admin, with two-step verification where the organization asks for it. It erases every old value a rotation kept, never the current one, and answers how many it erased (`revoked`) and how many copies are still owed the new value (`org_connection_copies_pending`): those fail until it lands. A `503` erased only some: run it again.
- **Delete** is refused while a connection uses the credential, and with a `503`, deleting nothing, while a hub's connections cannot be read to check: try again shortly. Deleting erases the value, unless an app is still waiting for a change to an MCP Server connection, or for the removal of one: the value then stays valid until the app has it, and no revoke reaches it once the credential is deleted. So for a leaked key, rotate, revoke, then delete.

---

## Organization Tags

Org tags are organization-scoped labels used to organize hubs and credentials, gate which credentials a hub can resolve and which of the organization's contacts it (and its automations) can reach, and scope API tokens.

**Tag shape:** lowercase slug (`^[a-z0-9]+(-[a-z0-9]+)*$`, max 50 chars), optional display name, optional color. Unique per organization.

**The slug is permanent.** It is fixed when the tag is created and cannot be changed afterwards — it is the identity `hub.yaml` `tags:` lists and `--tag` flags resolve against, and nothing rewrites those references. Editing a tag changes only its display name and color. To change a slug, create a new tag, re-point the references to it, then delete the old one.

**Where tags attach:**
| Entity | How it's tagged | Effect |
|--------|----------------|--------|
| Org credential | UI: Credentials tab → tag picker | Restricts which hubs can use the credential (see matching rule below) — leave untagged to make it available to every hub |
| Hub | `hub.yaml` (`tags: [...]`) **or** UI: Org → Hubs tab — changing them takes an organization admin (below) | Unlocks the tagged org credentials sharing those tags (untagged credentials are always available) |
| API token (scope) | API only (`hub_tags` in a grant scope), by tag **id** — the token UI scopes by org and hub, not by tag | Token applies only to hubs carrying one of those tags. It cannot read or change the organization, its admins, tags or credentials, manage its organization skills or open their files, use its bases (`wayai bases` and the other base commands), or run org-as-code (`wayai org pull/push`): those take a grant over every hub with no tag or environment limit |
| Contact (scope tags) | UI: Organization → Contacts, or the contact-book API, chosen at create and import | Restricts which hubs see the contact, by the same rule as credentials plus the contact's environment — "all hubs" makes it visible to every hub ([contact book](automations.md#visibility)) |

**Hub tags in `hub.yaml`:** declare a list of slug names — `wayai push` resolves them against `org_tag` and rejects unknown names with `Unknown org tag(s): …`. Tags must be **created in the platform UI first** (Settings → Organization → Tags); the CLI does not auto-create org-level entities. Credentials are only taggable in the UI.

```yaml
# hub.yaml
name: My Hub
description: ...
tags:
  - retail
  - vip
```

Omit the `tags:` field to leave hub tags unchanged on push (matches `kanban_statuses` semantics). Use `tags: []` to clear all tags.

**Only an organization admin changes a hub's tags.** A hub's tags decide which tag-restricted org credentials it can use and which scope-tagged contacts it sees, so adding or removing one takes an owner or admin of the organization, or an API token whose grants carry `org:admin` over every hub of the org. A token whose `org:admin` grant is limited to some tags, or to one environment, changes only those tags, on hubs of that environment.
- A push, a settings save or a publish that leaves the hub's tags as they are passes this rule for everyone, hub admins and CI tokens included.
- One that adds or removes a tag is refused with `403`, naming the tags it would add and remove. If a push is refused because its `hub.yaml` lists tags the hub no longer has, `wayai pull` first.
- A token limited by tag needs `hub:write` on the hub at the tags a change leaves, as it does at the tags the hub has now: a settings save or `wayai push` that moves the hub off every tag the token writes, or clears its tags, is refused with `403`. A CI sync into a branch preview asks this of the production hub the sync is for.
- Publishing a preview whose tags differ from its production hub's carries a tag change to production, so only an organization admin can publish it. Until then, a hub admin's publish is refused: an organization admin publishes it, or sets the preview's tags back to production's.

**Credential ↔ hub matching rule** (enforced in `OrgDO.listCredentialsForHub`):

| Credential tags | Hub tags | Visible to hub? |
|-----------------|----------|-----------------|
| empty | empty | ✓ |
| empty | has tags | ✓ |
| has tags | empty | ✗ |
| has tags | has tags | ✓ if any tag overlaps |

The rule is **asymmetric**, and the credential's tags are the side that gates: an **untagged credential is global** — every hub can use it, tagged or not. Only a **tagged** credential is restricted, and it needs the hub to share at least one of its tags. A hub's own tags never hide a global credential. An additional **environment filter** layers on top — a credential's `environment` (`preview` | `production` | `all`) must be `all` or match the hub's environment.

**Why this matters for `wayai push`:** auto-creation looks up org credentials by `service` + auth type, but **only among credentials visible to this hub** under the rule above. If `wayai push` says no credential the hub sees was created for the service while the credential clearly exists in the org, there are two causes. **The credential names no service, or another one:** a push never picks it. Name one with no service in `credential:` (only if it holds this service's key). One created for another service never links to this one, so create a credential for this service instead ([Binding an organization credential](#binding-an-organization-credential)). **The credential carries tags the hub doesn't share** (or an environment mismatch): have an organization admin add the tag to the hub (`hub.yaml` `tags`), or clear the credential's tags in the UI to make it global.

**Tag deletion** is blocked while any credential or hub still references the tag, or while a contact's scope tags, an org list's filter or a hub list's filter (a hub's `contact_lists:`) use it (`OrgTagReferencesError`, which counts each kind). Untag references first, then delete.

---

**Supported connectors (non-OAuth, auto-created from an org credential):**
- All Agent connectors (OpenAI, Anthropic, Google AI Studio, OpenRouter, xAI, TypeSafe)
- Channel connectors with API Key auth (Resend, Telegram)
- STT (Groq STT, OpenAI STT, ElevenLabs STT)
- TTS (Groq TTS, ElevenLabs TTS, Google AI Studio TTS; OpenAI TTS is [retired](#openai-tts))
- Realtime (OpenAI GPT-Live — voice calls; see [Realtime](#realtime))

**Key entered on the connection (no org credential):**
- Tool / custom variant (REST API), Tool / native variant (External Resources) and Tool / mcp variant (MCP Server — Bearer Token auth): created by `wayai push` without its key, then the key set with `wayai set-connection-credential` (or in the console), in the steps [Keys entered on the connection](#keys-entered-on-the-connection-rest-api-external-resources-mcp-server) gives
- Tool / native variant (Base Toolset): created by `wayai push`, then bound to its base with `wayai bind-toolset-connection` or by saving it in its form; it takes no key ([Base Toolset](#base-toolset))

**Not supported (OAuth — requires UI):**
- Channel connectors (WhatsApp, Instagram)
- Tool / mcp variant (MCP Server — **OAuth** auth only; Bearer Token MCP connections are auto-created, and take their token on the connection)

OAuth setup is UI-only for all of the above. Hand the user the connections deeplink for the connector — `…/connections?connector=<slug>` with `<slug>` ∈ `whatsapp`, `instagram`, `mcp-server` (full path with org + hub; see [navigation.md](navigation.md) and SKILL.md → Connections & Credentials → OAuth connection handoff) — then `wayai pull` once they finish.

---

## Creating Connections via CLI

Non-OAuth connections are auto-created by `wayai push`, linked to the organization credential created for their service ([Binding an organization credential](#binding-an-organization-credential)). Add them to the `connections` section of `hub.yaml`:

### YAML Format

```yaml
connections:
  - name: anthropic           # Display name for the connection
    type: Agent               # Connector type (see Quick Reference)
    service: Anthropic        # Connector name (the card label in the UI)
  - name: my-custom-api       # created without its key, which is set on the connection: see "Keys entered on the connection"
    type: Tool
    service: REST API
    authentication_type: api_key        # REST API takes api_key, basic_auth or bearer
    base_url: https://api.example.com   # Required for custom tools when it holds a credential
  - name: mcp-server          # its token is set on the connection: see "Keys entered on the connection"
    type: Tool
    service: MCP Server
    base_url: https://mcp.example.com/mcp   # Streamable HTTP endpoint (required for MCP)
  - name: elevenlabs-tts
    type: TTS
    service: ElevenLabs TTS
    settings:                 # Per-connection parameters (keys from the connector's connector_settings_schema)
      voiceId: pNInz6obpgDQGcFmaJgB
      modelId: eleven_multilingual_v2
      languageCode: pt
```

> **`service:` is the connector name** — the card label shown in the UI and the **Connector Types** tables below (`Anthropic`, `MCP Server`, `REST API`, `Google AI Studio`, `OpenAI`, …). The internal `service_name` (e.g. `Other`, `Openai`) is also accepted, but prefer the connector name. (`REST API` was formerly named `User Tool`, which still resolves for backward compatibility.)

> **`settings:`** carries per-connection parameters (voice, model, language, etc.) and round-trips via `wayai pull`/`push` — the same values you can set on the connection form in the UI. The valid keys per connector are its `connector_settings_schema`: see each STT/TTS connector's **Settings** line below (or inspect `packages/core/src/catalog/connectors.ts`). Keys the connector doesn't recognize are persisted as-is but ignored at runtime.

> **`headers:`** are taken only on a REST API, External Resources or MCP Server connection, the only connectors whose requests send them. On any other connector a push, or a console or API save, that brings a header is refused (`This connection sends no connection headers on any request…`); an empty `headers: {}` clears them. A header such a connection already stores is kept and may be sent back unchanged. A request with no `User-Agent` set goes out as `User-Agent: WayAI`, since some servers refuse one without it; to send another, set it here or, on a REST API connection, in the tool's own headers.

### Referencing an organization connection

An organization can hold an MCP Server or Base Toolset connection once, for its hubs and [apps](pages.md#an-apps-connections) to reference. A hub or app that references one holds the organization's copy of it, which only the organization changes: a change, a new sign-in or a revoked binding reaches every one of them. In `hub.yaml` a reference is a `connections:` entry with the connection's `org_connection_id`, and with its `name` and `type`, nothing else. `wayai pull` writes one for each reference:

```yaml
connections:
  - name: ERP                  # the organization connection's name: its tools name it
    type: Tool
    org_connection_id: 3f6c2a1e-0b7d-4c55-9e1a-2d8f4b6a9c10
```

- **A push adds and removes references to match the file.** An entry it adds makes the hub reference the connection. The copy arrives with the push, so the same push can give an agent its tools (`tools.mcp`, `connection: ERP`). A file that leaves an entry out removes the reference, as it deletes a connection it leaves out: only when nothing the file keeps uses the copy (an agent's tool, an automation, a page), or the copy has not arrived in the hub yet. The copy then leaves the hub. To replace a reference with a connection of the hub's own of the same name, push without the reference and without anything that uses the copy, then add the connection once the copy has left the hub. A file with no `connections:` key changes no reference.
- **What is refused, before anything is written:** an entry with any other field (the connection's address, settings and credential are changed in the organization), a name that is not the connection's, an id that names no connection of the hub's organization, and a connection whose (or whose credential's) tags or environment do not admit the hub. A reference is judged by the tags the hub holds before the push: to add one that only new tags admit, push the tag change first, then the reference.
- **`wayai diff`** lists each reference a push adds (`+ ERP (organization connection)`) or removes (`-`), and writes nothing.
- **Publish and sync** give production the preview's references, and the copy reaches production from the organization, never from the preview.
- **Signing in once for every hub (MCP Server with OAuth).** An organization admin, in a web app session (a `wayai` CLI sign-in cannot reach it), signs the organization's MCP Server connection in to its server once: `POST /api/setup/organizations/<org>/connections/<id>/sign-in` (two-step verification where the organization asks for it; `confirm: true` once shown the hubs and apps that reference it; `client_id`, and `client_secret`, only for a server that registers no client for WayAI) answers the server's sign-in page (`oauth_url`). Signing in there stores the sign-in as an organization credential named after the connection (`<name> sign-in`), which the connection then uses and every hub and app that references it gets. The sign-in renews itself, but one only apps reference [renews when an app's page uses it](pages.md#an-apps-connections), so it can lapse unused; signing in again replaces it for all of them at once, and the old sign-in is erased once each has the new one. Only signing in names that credential: no other connection takes it, it takes no typed value, and the connection's custom header names (their values may change) stay as they were at sign-in until its credential is cleared. A sign-in that finds the connection changed meanwhile (deleted, or given another credential) saves nothing: sign in again.
- **Each person signing in with their own account (MCP Server).** An organization admin, in a web app session, can mark an MCP Server connection as one each person signs in to themselves, with the switch on the connection's page in the console, which first shows where people will sign in and what stops, or with `PUT /api/setup/organizations/<org>/connections/<id>/person-sign-in` (two-step verification where the organization asks for it; `confirm: true` once shown the hubs and apps that reference it). Members of the organization and of its teams may then each sign in to the server with their own account: once for every production hub and app, and separately for a preview. They connect, choose whether pages may use their account (allowed once they connect, until they turn it off) and whether agents may (off until they turn it on), and disconnect under Settings → Account → Your connections (`/settings/account/connections`); an admin does none of it for them. That page offers every marked connection of their organizations, except one kept to previews; a preview's account is signed in to again there, and first connected there from the link an agent's card or a page's prompt gives. A page uses them through its tools declared `credential: viewer` ([Each Person's Own Account](pages.md#each-persons-own-account)).
  - **What the server says of each tool.** At each **Sync tools** WayAI keeps what the server says of every tool: that it only reads, that it can change things, or nothing. Until a sync has read it, no tool of the connection is called as a person to read, by an agent or a page: sync the connection's tools after marking it, after converting it from a hub's own, and once on a connection last synced before WayAI kept this. A server that says nothing of a tool does not stop it.
  - **What an agent reads as a person.** An agent calls a tool of a marked connection only as the person whose own conversation it is, with their account, once they allow agents, and only a tool its hub marks as one that only reads (`kind: read`, [MCP Tools](agents/native-tools.md#mcp-tools)), unless the tool's server said at the connection's last **Sync tools** that the tool can change things, or no sync has read what it says (above). Every other call is refused with nothing sent, and none ever uses the organization's credential. When the person can fix it (connect, allow agents, sign in again), WayAI shows them a card that opens their account page on that connection; in a conversation that holds others' messages, or that an automation moved to another channel (its WhatsApp message or email to the person goes into their open conversation, whose later answers may go there), they are told to start a new one. What the agent reads stays in the conversation: the hub's team who can open it can see it.
  - **What marking fixes.** It records the server's sign-in addresses as the server publishes them now; if they change, people are refused until an admin turns the marking off and on again. Those addresses, and so the page where people give their consent, are chosen by whoever runs the MCP server: mark only a server you would let your people sign in to. People are asked for the permissions (scopes) the server's own document lists, plus `offline_access` where its sign-in service offers it, and never for everything that service offers; the answer shows them (`person_sign_in.scopes`).
  - **The organization's own credential stays on the connection**, for syncing its tools and nothing else. On a marked connection a page's tool with `credential: hub` is refused when it is called, with nothing sent, and an agent's tool runs only as above: take off the agents and pages the tools that need the organization's account before marking. Without a credential the server takes, the tools cannot be synced, so there is nothing to call.
  - **What is refused (nothing is marked):** a connection with custom headers (one may carry the shared credential, so none is ever sent as a person), one the vendor calls directly (`vendor_direct`), a server that does not publish its sign-in addresses or does not register WayAI by itself, and a Base Toolset. A marked connection takes no custom header and no `vendor_direct`.
  - **Unmarking** (`DELETE` on the same address, `?confirm=true` while a hub or app references it or anyone is signed in) ends every person's sign-in. No call of theirs ever moves to the organization's credential.
- **Syncing a Base Toolset's tools after its toolset changes.** The organization's catalog keeps the tools as they were at its last **Sync tools**: every hub and app using the connection calls those, and a page's call that sends the toolset's new parameters is refused (`VALIDATION_ERROR`, nothing sent) until it is synced. So a change that reaches the toolset is not finished until the connection is synced:
  - **`wayai push` of the base** warns for each organization connection bound to it whose tools now differ (a tool added, removed, or with other parameters or description), naming it, the tools, and how to sync it. It writes nothing to the connection.
  - **The connection's page** says the toolset changed, lists the tools that differ, and marks each hub and app using it *Toolset changed: sync tools* instead of up to date; when the tools could not be checked (the toolset was removed or renamed, say), it says why and marks each one unknown.
  - **From the CLI**, an organization admin syncs it with `wayai sync-mcp --org-connection <id>` (its `org_connection_id`, or its name as a pulled `hub.yaml` references it), with two-step verification where the organization asks for it (`wayai 2fa verify`); `--check` only reports what differs, exiting non-zero when anything does, and asks for no code. A `wayai` CLI sign-in syncs a Base Toolset only: an MCP Server connection signs in to its server with the organization's credential, so it is synced in the web app.
  - **A sync turns off** each tool the toolset no longer offers, and says how many: it stays in the catalog, off, so what names it keeps its id, and is turned on again if the toolset offers it again.
- **Converting a hub's own MCP Server connection (one at a time; no CLI path).** First an organization admin, in a web app session, makes the organization connection from it: `POST /api/setup/organizations/<org>/connections/from-hub` with `hub_id` (a preview hub of the organization) and `connection_id` (and optionally `connection_name`, `tags`, `environment`); two-step verification where the organization asks for it. It takes the connection's address, custom headers, settings and tools (a tool turned off stays off). A bearer key held in the credentials vault becomes an organization credential (`<name> key`) naming the same stored key: nothing is copied or erased, only that organization connection may use it, it takes no typed value yet (rotating it comes later), and the connection's custom header names stay fixed while it does. An OAuth connection is made with no credential (`sign_in_required: true`): sign it in (above) before a hub joins it. Then whoever writes the preview hub joins it: `POST /api/setup/hubs/<hub>/connections/<connection>/convert` with `org_connection_id` (two-step verification as above). The hub then references the organization connection, its agents' tools move onto the copy by tool name, and its own connection goes, with any key only it held. Refused (409, `details.reason`), writing nothing: `address_mismatch` (another address), `credential_mismatch` (the copy would not sign in as the hub's connection did: another key, a key held outside the vault, or an OAuth connection not yet signed in; or the connection keeps production's credential apart, `sync_credentials_to_production: false`: turn it on and sync first), `unsupported_connector` (only an MCP Server or a Base Toolset connection, into one of its own type), `credential_unsupported`, `is_copy`, `unmapped_tools` (a tool the hub uses is missing or off in the organization's catalog: sync it), `renamed` (a page names the connection by a name the organization connection does not have), `copy_undelivered`. Production converts when the preview is synced: its own connection goes, its tools on its copy.
- **Converting a hub's own Base Toolset connection.** Not one on a Postgres base: there an organization connection serves apps alone, and the hub keeps its own. The same two requests, with a bind between them, since a Base Toolset holds no key: what it reaches is its binding.
  1. `…/connections/from-hub` makes the organization connection with the hub connection's toolset, base and tools, bound to no base.
  2. The admin binds it: `PUT /api/setup/organizations/<org>/connections/<id>/bindings/preview`, and `…/bindings/production` where the hub is published. Each takes a `base`: name the base the hub's connection of that environment is bound to. The console's **Bind** does the same. Syncing the tools needs the preview binding.
  3. `…/convert` on the preview hub. It is refused (`base_mismatch`), writing nothing, unless the organization connection's preview binding is to the same toolset and base as the hub's own connection, so a conversion never changes what the hub reaches; a hub connection bound to no base is refused too. It is also refused while a customer-facing agent or user page of the hub may not use what the toolset reaches now (`customer_facing`, below). The hub's own binding is revoked at the base once its agents are on the copy.
  4. Publish or sync the preview. It is refused (`base_mismatch`), writing nothing, until the organization connection's production binding is to the base production's own connection is bound to, and (`customer_facing`) while a customer-facing agent or a user page of the preview uses the connection and may not use what that binding's toolset reaches: take it off them in the preview, or change what the toolset reaches, and sync again. Production's own binding is then revoked.

  Any hub that the organization connection's tags and environment admit may reference it, and so reach the bound base: give it `tags` in step 1 to keep it to the hubs meant to. Tags do not limit an app: an organization admin decides which apps reference it.
- **Customer-facing agents and user pages (Base Toolset).** What a customer-facing agent or a user page may not use ([Base Toolset](#base-toolset), *Customer-facing agents*) is checked on every hub before the organization's connection changes: binding it to a base, syncing its tools, renaming it (a page names a connection by its name), adding a reference to it, by `wayai push` and publish too, and converting a hub's own connection. The change is refused, with nothing written, and the answer (409, `customer_facing`) names each hub with those agents and pages: take the connection off them, or change what the toolset reaches. A publish or sync is judged by the preview's agents and pages, which production is left with, and a push by the pages it leaves the hub: one that production or the hub still has, and that the same change removes, changes or gives another role, refuses nothing. A user page that stops using the connection this way leaves production just before the connection arrives, and its new version, if it has one, follows in the same publish. A push still refuses a customer-facing agent's tool by itself, after the reference is added. A hub that cannot be checked refuses it too (`hubs_unchecked`): try again. An app is not checked: its pages are team pages only.
- **In the console.** An organization's owners and admins hold its connections under Settings → Organization → Connections: add, edit, delete, sync tools, sign in, bind a Base Toolset to a base per environment, and rotate or revoke the credential it uses. A connection's page lists the hubs and apps that reference it, each copy marked up to date, behind (a change is still on its way), never delivered, or unknown. On a connection each person signs in to, it lists who is connected, since when, and who has to sign in again: never what they read. It also shows the active alerts of the credential the connection signs in with: refused calls ([an app's](pages.md#an-apps-connections), or those of a hub's own connection that links the same credential), or a credential near or past its expiry date. A call refused on a hub's copy of the connection shows on that hub's Status & Notices instead. A write that reaches any first lists them and asks. **Sync tools** reads a Base Toolset's tools through its preview binding, so bind its preview environment first; every hub and app takes the tools it finds, and the sync says how many it turned off because they are no longer offered. While a Base Toolset's tools differ from its toolset, its page says so and marks no copy up to date ([Syncing a Base Toolset's tools](#referencing-an-organization-connection)). What the toolset reaches in production is recorded again with **Bind again** on the production environment. On a preview hub, Connections → Add from organization lists the connections the hub may reference, and shows one its tags or environment refuse, disabled, with the reason. An app takes one on its own page, under Settings → Organization → Apps ([An App's Connections](pages.md#an-apps-connections)). A copy opens read-only, linking to the organization's connection.

### How Auto-Creation Works

1. `wayai push` reads the `connections` section from `hub.yaml`
2. For each connection not yet on the hub, it finds a matching connector by `type` + `service`
3. It looks up an organization credential of its auth type created for the connector's service (or for the same provider's other connectors), except for a [Base Toolset](#base-toolset) connection or one [to WayAI's data service](#connections-to-wayais-data-service), which take none. A credential naming no service, or one created for another service, is never picked; `credential:` still links one naming no service. A REST API, External Resources or MCP Server connection is created without its key, which is [entered on the connection](#keys-entered-on-the-connection-rest-api-external-resources-mcp-server) instead: a push never picks an org credential for one, and links one only when `credential:` names it
4. Creates the connection automatically — no secrets needed in the repo

### Binding an organization credential

The raw secret never goes in YAML (anti-pattern for git). Instead, a connection **references** an org credential by name. An org credential created for a service (`wayai create-credential --service <connector name>`, or the console's Service picker) binds only to connections of that service, or of the same provider's other connectors (an OpenAI key serves OpenAI, OpenAI STT, OpenAI TTS and OpenAI GPT-Live), and its service never changes. Auto-creation resolves the binding in this order:

| Field | When to use | Behavior |
|-------|-------------|----------|
| _(none)_ | The hub sees exactly one credential of the auth type created for this service | Auto-bound implicitly. Only credentials created for the connection's service count: one naming no service (created before credentials named one) is never picked, and one created for another service is ignored. With **none or several**, the connection is created without its key, and the push warns: add `credential: "<name>"` (in place of the `no_auth: true` the next pull writes for it), or [enter the key on the connection](#setting-a-connections-credential-directly-wayai-set-connection-credential) and pull again. Never for a REST API, External Resources or MCP Server connection: it is created without its key, with a warning naming where the key is entered. An [API Channel](#api-channel) with none or several is created with a generated signing secret instead, as the console's form left blank is, and with no warning |
| `credential: "<name>"` | Pin a specific org credential by its display name | Binds that credential. Errors if the name doesn't resolve among the hub-visible credentials of the chosen auth type, or if it was created for another service. One naming no service (created before credentials named one) still binds: name one only if it holds this service's key |
| `access_token_credential: "<name>"` | Dual-credential connectors (API Key auth **plus** a Bearer Token access token) | Binds the named **Bearer Token** credential as the secondary secret. Requires `authentication_type: api_key`. **Push-only** — not echoed on pull (see Round-trip note) |
| `no_auth: true` | Deliberately unauthenticated connection on an **optional-auth** connector (e.g. a no-auth MCP server), or a REST API or External Resources connection to an API that takes no key | The value is `true` or `false`, and a push refuses anything else. Creates the connection with no bound credential and **no warning**. On an existing connection it clears the org credential it uses and its secret; a [Base Toolset](#base-toolset) connection keeps reaching its toolset, so to cut it off revoke its binding at its base. A connection holding a secret [set directly](#setting-a-connections-credential-directly-wayai-set-connection-credential) is refused instead, and left as it is: a `hub.yaml` pulled before its secret was set, or before pulls told the two apart, may say `no_auth: true` for it, so pull again or remove the line. On an [API Channel](#api-channel) naming no org credential, it is a no-op: its signing secret stays. Cannot be combined with `credential:`; rejected if a catalog connector mandates a secret (a REST API or External Resources connection takes it) |

```yaml
connections:
  # Pin a specific org credential by name
  - name: openai-main
    type: Agent
    service: OpenAI
    credential: openai-prod-key             # org credential display name

  # Deliberately no-auth MCP server (optional-auth connector)
  - name: public-mcp
    type: Tool
    service: MCP Server
    base_url: https://public.example.com/mcp
    no_auth: true
```

> **An MCP Server token is a Bearer Token.** It is sent to the server as `Authorization: Bearer <token>`, the connector's only non-OAuth auth type, and the connection's token field is labeled "Bearer Token" for that reason. It is [entered on the connection](#keys-entered-on-the-connection-rest-api-external-resources-mcp-server), not as an org credential.

> **No silent unbound connections.** If a REST API, External Resources or MCP Server connection is created with **no** key and you didn't set `no_auth: true`, `wayai push` still creates it but prints a yellow **warning** saying so, with the `wayai set-connection-credential` command for its key. Set its key on the connection next, or make the no-auth intent explicit with `no_auth: true` — never leave it ambiguous. Until its key is set, its calls go out without one (a call whose address or body takes the key is [refused](agents/custom-tools.md#a-placeholder-with-no-value)).

> **Round-trip.** `wayai pull` writes the bound credential back as `credential: "<name>"` (or `no_auth: true` for an intentional no-auth endpoint: one that names no org credential and stores no credential; a connection whose secret was [set directly](#setting-a-connections-credential-directly-wayai-set-connection-credential), and a [Base Toolset](#base-toolset) connection that reaches its toolset, by a push's binding or a saved token, get neither line: leaving `no_auth: true` out of the next push changes nothing there) so the binding is visible in review and GitOps diffs. The secret itself is never exported. **Only the primary `credential` round-trips** — a dual-credential connection's secondary `access_token_credential` is push-only (the connection stores a single credential reference), so re-add it by hand if you recreate such a connection from a pulled file. `headers` likewise remain write-only (may carry an `Authorization` value) and are not echoed on pull; the console and the API show each header's value hidden unless it is only placeholders ([Reading values back](agents/custom-tools.md#reading-values-back)).

### Credential propagation to production (`sync_credentials_to_production`)

A hub starts as a `preview`; publishing clones it to a `production` hub and later changes flow via sync. By default a connection's credential is **copied into production** on publish/sync — fine when preview and production share the same secret.

The value is `true` or `false`, and a push refuses anything else, naming the connection and the value. Before that refusal, a file saying `sync_credentials_to_production: no` left the flag on, so a publish or sync copied the credential into production: if such a file was published, write `false` and set production's own credential.

Set `sync_credentials_to_production: false` on a connection to **keep production's credential separate** — the preview credential is not copied, and production's credential is set directly on the production connection instead (via `wayai set-connection-credential` or the UI; production hubs are otherwise read-only). Until a production credential is set, that connection raises a "production credential missing" alert.

```yaml
connections:
  - name: openai
    type: Agent
    service: OpenAI
    credential: openai-sandbox-key          # preview uses the sandbox key…
    sync_credentials_to_production: false    # …production uses its own, set separately
```

- **Default is `true`** (copy on publish/sync) — omit the field to keep that behavior.
- **Base Toolset connections ignore it:** they hold no credential, and their binding is never copied, whatever the flag says ([Base Toolset](#base-toolset)).
- **A hosted agent connection's webhook signing secret is never copied either**, whatever the flag says: it belongs to the endpoint registered for its own hub, so production sets its own ([Claude Agent (Managed)](#claude-agent-managed)). Its API key follows the flag as usual.
- **Non-secret config field:** it lives in `hub.yaml`, is set by `wayai push`, and round-trips on `wayai pull` (emitted only when `false`). It is **not** a secret — the credential itself never goes in YAML.
- **Publish and sync name what they leave without a credential.** A production connection that needs a credential, isn't given one by the copy, and has none of its own is listed before you confirm (`wayai publish`'s diff, the console's confirmation), as far as the diff can tell, and again after the publish or each sync, until its own is set: `wayai publish` prints the command that sets each, and the API answers them as `credential_warnings` (`connection_name`, `service_name`, and a Base Toolset connection's `toolset`, `bound_base` (the production base it was bound to; null for none) and `bind_base` (the base a bind naming no `base` would take; null means name `base`), each absent when it could not be read, or `storage: postgres` when the preview is on a [Postgres base](bases/README.md#postgres-bases) and WayAI has not opened [production bases](bases/README.md#a-production-base) for the organization). The same connections raise the production hub's missing-credential alert, except one that says `storage: postgres` and whose production was not bound to a base.

### Setting a connection's credential directly (`wayai set-connection-credential`)

Besides binding an org credential in YAML (above), you can set a **connection-specific** credential imperatively — for a one-off secret, or for a **production** connection whose `sync_credentials_to_production` is off. Works on preview and production hubs. Two modes (exactly one), mirroring the UI's "Org Credential / Direct Input":

```bash
# Link an organization credential by name (recommended for shared/rotatable secrets):
wayai set-connection-credential --hub <id|name> --connection "OpenAI" --org-credential "openai-prod-key"

# Set a raw secret directly — read from stdin, NEVER an argument or YAML:
echo "$OPENAI_KEY" | wayai set-connection-credential --hub <id|name> --connection "OpenAI" --field api_key --stdin
```

- `--field` takes the fields `wayai set-connection-credential --help` lists. A Telegram connection's webhook secret is generated when its webhook is enabled: a production write of `webhook_secret_token` on one is refused. On a production hub, a field the connection's service keeps no value of is refused, naming it (`field_not_held`), with nothing changed: for example `api_key` on a WhatsApp connection, `refresh_token` on a REST API one, or `access_token` on an LLM's. On a preview hub, a field the connection's form does not take is not stored, and one it takes that its service keeps no value of (an `access_token` on an LLM's API Key connection) is refused the same way. Set only the fields the connection's form shows.
- The command routes by the hub's environment: preview → the standard connection edit; production → the sanctioned production-credential write (`hub:admin`). An org-linked production connection rotates automatically when you `update-credential` the linked org credential.
- **Org credentials stay the default** for a catalog service's secrets shared across connections/hubs or that you want to rotate once and fan out; use a connection-specific credential for one-off / decoupled-production secrets. A REST API, External Resources or MCP Server connection's key is always connection-specific ([Keys entered on the connection](#keys-entered-on-the-connection-rest-api-external-resources-mcp-server)). Secrets are never written to YAML or passed as arguments.
- **A raw secret switches that field to Direct Input**, on preview and production, whether it comes from `--field`, the UI's Direct Input or the API. The org credential that supplied that field is unlinked from the connection, so its next rotation no longer overwrites the secret you set. Only that field's link goes: a connection that takes its API key from one org credential and its access token from another keeps the other one linked. The org credential itself, and its links to other connections, stay.
- **Linking an org credential to a field replaces that field's link the same way**: from `--org-credential`, the UI, or a push's `credential:` / `access_token_credential:`. A field the write leaves alone keeps its link.
- **A preview's `hub.yaml` that still names the old credential links it again on the next `wayai push`.** After setting a secret directly, remove the line that names its credential: `access_token_credential:` for a token, or `credential:` for the connection's own secret (and with it `access_token_credential:`, which needs a `credential:`; a token linked that way keeps its link).

### Keys entered on the connection (REST API, External Resources, MCP Server)

These connectors reach a host you choose, so their key is entered on the connection itself, never as an organization credential: a credential cannot name REST API, External Resources or MCP Server as its service (`wayai create-credential --service` and the console's Service picker refuse them), and a credential with no service is only for a base, or one an organization MCP Server connection holds: its sign-in, or the key it took from the hub connection it was made from (see [Referencing an organization connection](#referencing-an-organization-connection)).

- **REST API and External Resources:** declare the connection in `hub.yaml` with no `credential:` (a REST API connection also names its `authentication_type`: `api_key`, `basic_auth` or `bearer`) and `wayai push`: it is created without its key, with a warning, and its calls go out without one until the key is set (a call whose address or body takes the key is [refused](agents/custom-tools.md#a-placeholder-with-no-value)). Custom tools on it push in the same run. Or add it in the console: hub → **Connections** → **Add Connection** → the connector's card, with its key typed in (**Direct Input**), then `wayai pull`: a REST API connection only, since the console sets no External Resources connection's headers, and a key no header places is refused ([External Resources](#external-resources)). Later pushes leave its key as it is.
- **MCP Server (Bearer Token):** declare the connection in `hub.yaml` with no `credential:` and `wayai push`: it is created without its token, with a warning. Set the token, and only then add its tools under `tools.mcp` and push again, since discovering them needs the token. The console's form takes the token too.
- **Until its key is set, `hub.yaml` says `no_auth: true` for it**: the pull after a push writes that for a connection holding no key. After setting the key, `wayai pull` again (or remove the line) before the next push, which otherwise refuses to clear the key.
- **Set or rotate the key** with [`wayai set-connection-credential`](#setting-a-connections-credential-directly-wayai-set-connection-credential), one field per call: `--field api_key` (and `--field access_token` for an API Key connection's second credential, sent on calls of its own: one call carries one credential), `--field username` and `--field password` for Basic Auth, `--field access_token` for a Bearer Token, an MCP Server's included. On a production hub, the same command sets production's own.
- **An MCP Server OAuth connection's tokens come from connecting it** in the console ([MCP Server](#mcp-server)). Once the platform holds MCP Server credentials in its credentials vault, the access token and the refresh token are stored together, and the refresh token renews the access token: tokens set directly must come in one save, so `wayai set-connection-credential` (one field per call) is refused for `--field refresh_token`, and for `--field access_token` on a connection that holds a refresh token. A refresh token set directly is also refused on a connection whose authorization recorded no `https` token endpoint on the default port. Connect the connection again instead. Connecting itself is refused, with the reason named on the connections page, when the vault could not hold what the server gave: a server URL or token endpoint that is not `https` on the default port of a public domain name, or a token outside the characters the vault takes. A token entered on an MCP Server connection of neither Bearer Token nor OAuth authentication is refused (`mcp_oauth`).
- **A connection already linked to an organization credential keeps it**, and a `hub.yaml` whose `credential:` names it pushes unchanged. Setting its key directly unlinks that credential from it; then remove the `credential:` line.
- **Where a REST API key may go is fixed when it is set.** Once the platform holds REST API keys in its credentials vault, a key is stored for the requests its connection sends: the base URL's origin and path (any path below it), any method, the way the connection places the key (a connection header holding `{{api_key}}` or `{{access_token}}`, a `{{placeholder}}` in the base URL, or a Bearer Token or Basic Auth connection's own `Authorization`), and the connection's other headers, together with what its custom tools send when it is set. So give the connection its key's header before the key: an API Key connection whose key only a custom tool's header or query parameter would carry is refused when it is created, with a message saying to add a connection header holding `{{api_key}}` (such as `X-API-Key: {{api_key}}`; an underscore is taken as well, as in Asaas's `access_token: {{api_key}}`). A key is also refused, with the reasons named, when the connection or one of its custom tools sends it in a way it can never be held: in a request body, the host or the fragment; beside a second credential in the same request (an API Key connection sending both `{{api_key}}` and `{{access_token}}` on one call); with no base URL or one without a fixed `https` host; or in a header or query parameter it cannot take. Correct the connection or the tool, then set the key.
- **A custom tool that sends the key somewhere it was not stored for clears it.** A tool saved (in the console or by `wayai push`) with a path off the base URL's, another way of placing the key, or a header the connection does not send is saved, and the connection's directly entered key is removed in the same save: the console says which connection, and a push warns with the `wayai set-connection-credential` command for it. Enter the key again: it is then stored for what the connection and its tools send. Until then the connection's calls go out without it (a call whose address or body takes the key is [refused](agents/custom-tools.md#a-placeholder-with-no-value)). A tool that places the key where it can never be held (in a request body, the host or the fragment, or beside a second credential) is refused instead, and the key stays. A key that comes from an organization credential is never cleared this way: the tool is refused, so unlink the credential from the connection, enter the key on the connection directly, and save the tool again.

```bash
echo "$MCP_TOKEN" | wayai set-connection-credential --connection mcp-server --field access_token --stdin
```

### Moving a connection's base URL

A connection's credential only ever goes to its base URL's origin: the scheme, host and port. So moving the base URL to another origin, in the UI or with `wayai push`, does not take the credential along:

- **The stored credential is cleared**, and so is a linked organization credential's link. The organization credential itself stays, and so do its links to other connections. An OAuth connection's authorization is cleared too.
- **A key typed into a custom header is removed too**: a header whose value reads as a credential (an `Authorization` value such as `Bearer …`, or a key-shaped value under a name such as `X-API-Key`), whether or not the save or push sends it back. Other headers stay, and so does a header holding a `{{placeholder}}`. A different key typed in the same save or push as the move is that write's own and is kept; the same key typed again is removed, so set it again after the move.
- **A path-only change keeps both**, for example `https://api.example.com/v1` → `https://api.example.com/v2`.
- **In the UI**, the connection form asks for the credential again as soon as the host changes, and says a key typed into a custom header is not kept either. An OAuth connection can't be authorized again in place: add the new host as a new connection and authorize that.
- **With `wayai push`**, a connection whose `hub.yaml` names `credential:` (and `access_token_credential:`) gets those organization credentials linked again in the same push. Any other credential stored on it, such as a directly-entered access token, is cleared, and the push warns which. A connection that names none is left without a credential, and the push warns too. A push that removes a key from a custom header says which header, whatever the connection's authentication. Set what it names with [`wayai set-connection-credential`](#setting-a-connections-credential-directly-wayai-set-connection-credential), or add `credential:` and push again. An OAuth connection gets the same warning: add the new host as a new connection.
- **On production**, a sync that moves a connection's base URL clears production's own credential too, unless the sync copies the preview's credential (`sync_credentials_to_production`). Its custom headers are the preview's, as the sync copies them. Until production's credential is set again, the connection raises the "production credential missing" alert.
- **Base Toolset connections are not affected:** they hold no credential.

### Connections to WayAI's data service

A connection whose URL is on WayAI's data service takes no credential: the data API's host (`data.wayai.pro`), the data MCP server's (`data-mcp.wayai.pro`), or WayAI's own data path (`https://api.wayai.pro/api/data/…`). Typing one, linking an org credential, `wayai set-connection-credential` and a push's `credential:` are refused, and a push picks none for it. Connect a base's toolset with a [Base Toolset](#base-toolset) connection instead, bound to its base with no token.

- **An eval seed connection takes none either.** It is bound to the base its evals seed instead, with no token: name it with `seed_connection:`, then `wayai bind-seed-connection` ([evals.md](evals.md)). A token typed on it or pushed with `credential:` is refused, with that advice.
- **A connection holding one already keeps it,** and works as before: its calls, publish and sync (which copy what the preview holds), and a `wayai pull` → `wayai push` of an unchanged `hub.yaml`. Saving it again with the same linked org credential is accepted. A new value is refused, a rotation of its linked org credential included: the rotation lists that connection among those it could not update. Clear its credential, or delete the connection.
- **A path-only change onto WayAI's own data path** keeps the stored credential (the origin is the same), so it is refused too.

### Requirements

- Organization credential must exist (`wayai create-credential`, or in UI: Settings → Organization → Credentials). A new credential names its catalog service (the console's Service picker, or `--service`). A REST API, External Resources or MCP Server connection takes none: its key is [entered on the connection](#keys-entered-on-the-connection-rest-api-external-resources-mcp-server)
- The credential's auth type must match one of the connector's `authentication_types` (e.g., API Key for OpenAI)
- With no `credential:`, the credential must have been created for the connector's service (or the same provider's other connectors), and be the only such one the hub sees ([Binding an organization credential](#binding-an-organization-credential))
- The credential must be **visible to this hub** under the [Organization Tags](#organization-tags) matching rule (untagged, or sharing ≥1 tag with the hub — plus environment)
- OAuth connections (WhatsApp, Instagram, MCP OAuth) cannot be auto-created — use UI (see OAuth connection handoff in SKILL.md)

### Example: Full Hub Setup via CLI

```
1. User creates hub in platform UI
2. wayai init --org <org-id>                    → scope repo to the hub's organization
3. wayai pull --hub <hub-id> -y                 → sync local files
4. Edit hub.yaml and agents/*.yaml — add connections, agents, tools
5. wayai push -y                                → auto-creates connections, agents, tools
```

### Troubleshooting connection health (`wayai alerts`)

When a hub misbehaves at runtime — audio/TTS not delivered, the agent goes silent, a tool fails — the cause is often an **invalid or expired provider credential**, not a platform bug. The platform raises a Status & Notices alert for these, surfaced by:

```
wayai alerts [--hub <uuid|name>]   # active connection/credential alerts for the hub
```

The **category**, not the HTTP status, says what to fix. A rejected key shows as `connection_auth`, usually at HTTP 401/403 (e.g. `OpenAI TTS · 401`); Google answers an invalid Google AI Studio TTS key with HTTP 400, which is still filed `connection_auth` (`Google AI Studio TTS · 400`). A rate/quota limit (402/429) shows as `connection_quota`; an expired channel token as `channel_token`. A **request/config rejection** (HTTP 400 — e.g. an unsupported `response_format` on the model) shows as `connection_config`: the credential is fine, so re-entering it won't help — fix the connection's model or settings instead (the alert carries a `detail` like `invalid_request_error · response_format`). A `no_allowed_provider` detail names the agent's OpenRouter provider settings that left no provider for its model ([OpenRouter providers](agents/roles-and-settings.md#openrouter-providers-openrouter-only)). A hub still on OpenAI TTS after January 6, 2027 shows `openai_tts_retired` (warn): voice replies go out as text until it switches to another TTS connector ([OpenAI TTS](#openai-tts)). **Run this FIRST** — before reading source or filing `wayai report create`. For the credential categories the fix is to re-enter the credential (`wayai set-connection-credential`, or the UI), which auto-resolves the alert.

---

## Connector Types

| Type | Description |
|------|-------------|
| `Agent` | LLM providers for AI agents (OpenAI, Anthropic, Google AI Studio, OpenRouter, xAI), and TypeSafe's decisions models |
| `Channel` | Messaging channels (WhatsApp, Instagram, Resend, Telegram), and API Channel for your own systems |
| `Tool` | Agent tools. One type with three variants (disambiguate with `service:`): **native** — platform built-ins (Wayai, External Resources, Base Toolset); **custom** — your own API integrations (REST API); **mcp** — external MCP servers (MCP Server) |
| `STT` | Speech-to-text services (Groq STT, OpenAI STT, ElevenLabs STT) |
| `TTS` | Text-to-speech services (Groq TTS, ElevenLabs TTS, Google AI Studio TTS; OpenAI TTS, retired) |
| `Realtime` | The voice of live AI voice calls (OpenAI GPT-Live) |

---

## Agent

LLM providers for AI functionality. **At least one Agent connection required before creating agents.**

### Available Connectors

| Connector | connector_id | Auth | Description |
|-----------|--------------|------|-------------|
| OpenAI | `0cd6a292-895b-4667-b89e-dd298628c272` | API Key | LLM provider for OpenAI GPT models. |
| Anthropic | `b3c4d5e6-f7a8-9012-bcde-f12345678902` | API Key | LLM provider for Anthropic Claude models. |
| Google AI Studio | `c4d5e6f7-a8b9-0123-cdef-234567890123` | API Key | LLM provider for Google Gemini models. |
| OpenRouter | `4d7e9f23-1a2b-4c3d-9e8f-5a6b7c8d9e0f` | API Key | Multi-provider LLM gateway with access to OpenAI, Anthropic, Google, xAI, DeepSeek, MiniMax, Kimi, GLM, Qwen, and Xiaomi models. |
| xAI | `59b0864f-55ec-4284-9af3-62ebd82e33ce` | API Key | LLM provider for xAI Grok models. |
| TypeSafe | `0da558b0-e4b6-43f4-b945-aeaf432965e2` | API Key | Decisions models from TypeSafe (Jev) for closed-set monitors and automation gates. |
| Your own AI plan | `bbf939c5-d28c-4dd3-adff-ff07d9ed1caf` | None | Each hub admin is answered on their own Claude plan (Beta), on their own computer. |

### OpenAI

**Prerequisites:** OpenAI API key from [platform.openai.com](https://platform.openai.com)

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **Agent** group, click the **OpenAI** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **API Key** (required): Your OpenAI API key
4. Click Save

### Anthropic

**Prerequisites:** Anthropic API key from [console.anthropic.com](https://console.anthropic.com)

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **Agent** group, click the **Anthropic** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **API Key** (required): Your Anthropic API key
4. Click Save

### Google AI Studio

**Prerequisites:** Google AI Studio API key from [aistudio.google.com](https://aistudio.google.com)

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **Agent** group, click the **Google AI Studio** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **API Key** (required): Your Google AI Studio API key
4. Click Save

### OpenRouter

**Prerequisites:** OpenRouter API key from [openrouter.ai](https://openrouter.ai)

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **Agent** group, click the **OpenRouter** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **API Key** (required): Your OpenRouter API key
4. Click Save

### xAI

**Prerequisites:** xAI API key from [console.x.ai](https://console.x.ai)

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **Agent** group, click the **xAI** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **API Key** (required): Your xAI API key
4. Click Save

Direct access to Grok models (grok-4.7 default). Reaches xAI's API without the OpenRouter hop; Grok is also available via the OpenRouter connector (`x-ai/grok-*`).

### TypeSafe

**Prerequisites:** TypeSafe API key from [console.typesafe.ai](https://console.typesafe.ai)

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **Agent** group, click the **TypeSafe** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **API Key** (required): Your TypeSafe API key
4. Click Save

Direct access to TypeSafe's decisions models: `jev-latest` (default), `jev-1.16.0`, `jev-1.14.0`, `jev-1.13.0`. A decisions model answers typed questions and writes no text, so a TypeSafe connection serves only a closed-set `monitor`, `conversation_evaluator` or `message_evaluator`, or an automation gate. The agent editor offers it to no other role, and a turn on it with a model that is not a decisions model fails with the `model_connector_mismatch` diagnostic rather than running. Enabling it binds no agent on its own, and it cannot be a hub's fallback connection. Jev is also available via the OpenRouter connector (`jev-latest`, `typesafe/jev-1.16`, `typesafe/jev-1.14`, `typesafe/jev-1.13`); a monitor moved from OpenRouter onto TypeSafe keeps working with any of these ids.

### Claude Agent (Managed)

A hosted agent connection (Beta): Anthropic's Managed Agents runs the agent loop, keyed by your Anthropic API key. A turn runs in the background and its reply is posted when the session finishes, which Anthropic reports by webhook. Without the webhook, a finished turn's reply is picked up only by a check every 5 minutes.

**Webhook setup** (once per connection, and again on the production hub after publish — each hub has its own endpoint and secret, and publish and sync never copy the secret):
1. Create the connection with its API key, and note the hub's id and the connection's id (`GET /api/setup/connections?hub_id=<hub id>` lists each connection's `connection_id`).
2. In the Claude Console, open **Settings → Webhooks** for the workspace the API key belongs to and add an endpoint:
   - **URL:** `https://api.wayai.pro/webhooks/managed-agents/<hub id>/<connection id>`
   - **Events:** `session.status_idled` and `session.status_terminated`
3. Copy the endpoint's signing secret (`whsec_…`, shown once) into the connection's **Webhook Signing Secret** field, or set it with `wayai set-connection-credential --field webhook_secret_token --stdin` (on a production hub this writes the production credential).

Deliveries are verified against that secret and wake only the conversation whose session the delivery names; a delivery for a session the hub did not start is acknowledged and ignored.

**Repository access** (for an agent whose **Repository URL** is set, `https://github.com/<owner>/<repo>`): the connection holds your organization's own GitHub App — never a personal access token. Each session gets a token for its one repository, with only **Contents** and **Pull requests** write access, valid for an hour and renewed while a long turn runs. The token goes to Anthropic for that session only; the App's private key stays in WayAI.
1. On GitHub, create a GitHub App owned by your organization, with repository permissions **Contents: Read and write** and **Pull requests: Read and write** (and no others), and no webhook. Generate a private key (a `.pem` file).
2. Install the App on the repositories your agents work on.
3. Set the App on the connection: **GitHub App ID** (the App ID on the App's settings page) and **GitHub App Private Key** (the `.pem` contents), or with `wayai set-connection-credential --field github_app_id --stdin` and then `--field github_app_private_key --stdin`. Set the App ID first: the key is kept with the App it belongs to, so a new App ID entered on its own can clear the stored key, which is then entered again.
4. Protect each repository's default branch (branch protection or a ruleset that requires a pull request): the token can push to any branch of its repository, so the protection is what keeps an agent's changes behind review.

**Pull requests:** an agent holding the native tool [`open_pull_request`](agents/native-tools.md#open_pull_request) opens the pull request for a branch it pushed. WayAI runs the call with a token it mints for that call from the same App, for the agent's own repository only, with the same two permissions; that token never leaves WayAI.

A turn whose repository the App is not installed on, or whose connection has no App, does not start: it is handled as any hosted turn that cannot start, and it is not retried.

**Branch or commit** (the agent's `repo_checkout` setting, optional): the branch, or the full commit hash, each session clones. Unset or empty clones the repository's default branch. A full commit hash (40 or 64 hex characters) is read as a commit, anything else as a branch name; a value that is neither a valid branch name nor a full commit hash is refused when the agent is saved or pushed. A session keeps the checkout it started with: changing `repo_url` or `repo_checkout` starts the conversation's next turn in a new session.

**Tools.** The platform runs the custom tools ([custom-tools.md](agents/custom-tools.md#hosted-agents)), [Base Toolset](#base-toolset) tools, MCP tools and [functions](functions.md#when-an-agent-calls-one) a hosted agent is assigned, with their credentials kept in WayAI, as it runs a model-connection agent's: no connection's credential is written to Anthropic. The one exception is an MCP server whose connection has the vendor call it directly ([MCP Server](#mcp-server), *Called by the vendor directly*), which holds no credential.

For a ready-made agent that works on a repository (it reads the repository's `AGENTS.md` first, pushes only a branch of its own and opens its pull request), copy the [repository agent template](repository-agent/README.md).

### Your own AI plan

An agent connection (Beta) that answers each hub admin on that person's own Claude plan, with Claude Code on their own computer. It takes no key, and only an admin of the organization adds it, in the app or by a push. Setup, limits and the `wayai runner` command: [own-ai-plan.md](own-ai-plan.md).

---

## Channel

Messaging channels for talking with end users.

Channels are never authored in YAML. The `app` (in-app chat) and `system` (internal) channels are created automatically with the hub; a WhatsApp, Instagram, Email (Resend), Telegram or API channel is provisioned automatically when its Channel connection is created. Channel uniqueness (phone / page / inbound address) is enforced across **production** hubs only: a preview can share endpoints with its production, and is tested through [tester registration](#testing-a-channel-on-a-preview-before-publishing).

### Available Connectors

| Connector | connector_id | Auth | Description |
|-----------|--------------|------|-------------|
| WhatsApp | `5fb214cb-aaa8-4b3d-8c65-c9370b3e7c85` | OAuth | WhatsApp via Meta Business API with embedded signup. |
| Instagram | `f9e8d7c6-5b4a-3210-9876-543210fedcba` | OAuth | Instagram Direct Messages via Meta Business API. |
| Resend | `a1b2c3d4-e5f6-4a89-b012-3e5e0d000001` | API Key | Send and receive emails via Resend API with email forwarding. |
| Telegram | `a1b2c3d4-e5f6-4a89-b012-3e5e0d000002` | API Key | Send and receive Telegram messages via Bot API. |
| API Channel | `a1b2c3d4-e5f6-4a89-b012-3e5e0d000003` | Caller's API token | Start and continue hub conversations over REST; receive replies as signed webhooks. |

### Testing a channel on a preview before publishing

You can exercise a WhatsApp/Instagram/Telegram channel on a **preview** hub before publishing it to production — even a channel that exists only on the preview (no production counterpart yet).

1. Add the channel connection to the preview hub.
2. In **Settings → Hub → Users → Test Identities**, generate a claim code for the channel and share the `#test CODE` message with your tester.
3. The tester sends `#test CODE` to the channel. They're registered as a tester, and their subsequent messages route to the preview hub's AI.

Only registered testers reach a preview-owned channel — all other inbound is dropped, so this never touches production traffic. Publish/sync when ready (see SKILL.md → Hub Environments).

### Instagram

**Prerequisites:**
- Instagram Business or Creator account
- Connected to Facebook Page
- Meta Business account

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **Channel** group, click the **Instagram** card
3. Click "Connect with Meta"
4. Authorize Instagram messaging permissions
5. Select Instagram account
6. Connection created automatically

**Features:** Instagram DMs. The connection's token lasts 60 days and is renewed automatically a week before it expires; one that expires anyway can't be renewed, and Instagram must be connected again.

### WhatsApp

**Prerequisites:**
- Meta Business account (or create one during signup)
- Phone number for WhatsApp Business (can be new or existing)

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **Channel** group, click the **WhatsApp** card
3. Click "Connect with Meta" → Meta embedded signup opens

**Step 1 - Welcome Screen:**
- Review the connection benefits (Cloud API for messaging at scale)
- Click **Continue**

**Step 2 - Select Business Portfolio:**
- Choose an existing Business portfolio from the dropdown, or
- Click **Create a Business portfolio** if you don't have one
- Click **Next**

**Step 3 - Select WhatsApp Business Account:**
- Choose an existing WhatsApp Business account, or
- Click **Create a WhatsApp Business account** to create new, or
- Click **Connect a WhatsApp Business App** to migrate existing app
- Click **Next**

**Step 4 - Select Facebook Page:**
- Choose an existing Facebook Page from your portfolio, or
- Click **Create a Facebook Page** to create new
- Click **Next**

**Step 5 - Select Pixel (optional):**
- Choose an existing Meta Pixel or create new
- Select an Ad Account for conversion tracking
- Click **Next**

**Step 6 - Add WhatsApp Phone Number:**
- **Use a display name only**: Send messages showing only your business name
- **Use a new or existing WhatsApp number**: Register a phone number (verification required)
- **Add a phone number later**: Skip and configure in Meta Business Settings
- If adding a number: enter phone number and choose verification method (Text message or Phone call)
- Click **Next**

**Step 7 - Review Permissions:**
- Review what WayAI will access (WhatsApp Business account, Ad account, Facebook page, Dataset)
- Click **Confirm**

**Step 8 - Complete:**
- "Your account is connected to Wayai" confirmation appears
- Optionally click **Add payment method** for WhatsApp conversations billing
- Click **Finish**

**After Setup:** Connection created automatically in WayAI.

**Features:** Automatic token refresh (7 days), CTWA + Conversions API.

**Message templates:** managed from the WhatsApp connection's page in the app (create, submit to Meta for approval, check status, send a test) on a preview hub; publish and sync copy them to production, where they are read-only ([automations.md](automations.md#message-templates)). Sent by an automation's `send_message`, by a WhatsApp `run_agent` automation to open a conversation whose 24-hour window is closed, and by kanban follow-ups outside the 24-hour window.

### Resend

Email send + receive via [Resend](https://resend.com). Resend uses an API key tied to your verified domain and supports email forwarding for inbound.

**Prerequisites:**
- Resend account with a verified domain
- Resend API key from [resend.com/api-keys](https://resend.com/api-keys)
- A `from` email address on your verified domain (e.g., `support@yourdomain.com`)

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **Channel** group, click the **Resend** card
3. Fill the form:
   - **Account ID** (required): Your `from` email address (e.g., `support@yourdomain.com`)
   - **Connection Name** (required): A name to identify this connection
   - **Resend API Key** (required): Format `re_xxxxxxxxxx` from resend.com/api-keys
4. Click Save

**Features:** Outbound email send via Resend; inbound email handling via Resend webhooks (Svix-signed).

**Replies on a task hub:** while a task is open, a reply in its email thread continues it only when it comes from the person who opened it. Anyone else who replies, such as a colleague in copy, opens a task of their own. So does the same person from another address, unless both addresses are known as one WayAI account's.

### Telegram

Send and receive Telegram messages via the [Bot API](https://core.telegram.org/bots/api).

**Prerequisites:**
- A Telegram bot created via [@BotFather](https://t.me/BotFather)
- The bot's API token (from `/newbot` in BotFather)

**Setup:**
1. In Telegram, message [@BotFather](https://t.me/BotFather), send `/newbot`, follow the prompts, and copy the resulting token
2. Settings → Organizations → Hub → Connections
3. In the **Channel** group, click the **Telegram** card
4. Fill the form:
   - **Account ID** (required): Bot username (e.g., `@my_bot`)
   - **Connection Name** (required): A name to identify this connection
   - **Bot Token** (required): The token from BotFather
5. Click Save

The bot answers in private chats only: what is written in a group, supergroup or channel it was added to is ignored, and nothing is sent there. To stop people adding it to groups, send `/setjoingroups` to [@BotFather](https://t.me/BotFather) and choose **Disable**.

**Features:** Outbound and inbound messages, secret-token webhook signature verification (`X-Telegram-Bot-Api-Secret-Token`).

### API Channel

Your own system talks to the hub over HTTPS: it posts a message, and the hub's replies come back as signed webhooks to your endpoint. No messaging provider is involved.

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **Channel** group, click the **API Channel** card
3. Fill the form:
   - **Connection Name** (required)
   - **Webhook URL** (required): your `https` endpoint for deliveries; private and internal addresses are refused
   - **Delivery events**: any of `message.created`, `conversation.status_changed`, `conversation.ended` (default: all)
   - **Webhook Signing Secret**: enter your own. Left blank, one is generated and never shown, so your endpoint cannot check signatures until you set one by editing the connection
4. Click Save. The connection gets its own `api` channel: `GET /api/setup/connections/<connection id>/channel-info?hub_id=<hub id>` returns its `channel_id` (`GET /api/setup/connections?hub_id=<hub id>` lists each connection's `connection_id`). A production hub has its own hub id and channel id, so read them again there after publishing.

**Sending:** `POST https://api.wayai.pro/channels/api/<hub id>/<channel id>/message` with `Authorization: Bearer <token>`, an API token (`/settings/account/api-tokens`) whose grants include `hub:admin` on the hub (otherwise `403`); a `wayai login` sign-in is refused.

```json
{
  "message": { "text": "Order 1042 is delayed", "attachments": [{ "file_name": "label.pdf", "file_binary": "<base64>" }] },
  "external_ref": "order-1042",
  "user": { "id": "cust-77", "name": "Ana", "email": "ana@example.com" },
  "client_message_id": "evt-9f2c"
}
```

- **`message`** needs `text` or at least one attachment (at most 20; the whole request at most 10 MiB).
- **`external_ref`** (task hubs): the first call with a ref opens a task, later calls continue it, and once that task ends the same ref opens a new one. Refs are per connection. On a chat hub it does not choose the conversation.
- **`conversation_id`** continues that conversation instead (not with `external_ref`); an ended one answers `409 conversation_ended`. One that is unknown or not this sender's answers `400`, the same either way.
- **`user`** is the person the message is from, by your system's id, kept per connection. Only `id` says who they are: `name` and `email` are kept as their details, and an `email` someone in the hub already has does not make them that person. A chat hub requires it (`422 user_required`) and keeps one active conversation per user. On a task hub, leave it out to send as the connection itself.
- With neither `external_ref` nor `conversation_id`, each task-hub call opens a new task.
- **`client_message_id`** makes retries safe: a repeat returns the first `message_id` and is not answered again. With it a failed store answers a retryable `503`; without it, `400`.

The answer is `202` with `conversation_id` and `message_id`; replies arrive only by webhook. An unknown hub, or a channel that is not this hub's enabled API channel, answers `404`.

The hub's [`non_app_permission`](hub-and-agent-yaml.md#hub-settings) gates this channel as it gates every channel but the app. With `not_allowed`, every send answers `400` with `details.reason: "channel_not_allowed"` and a message naming the setting, and nothing is stored: set it to `everyone` to use the channel. `require_permission` holds none of the API channel's senders, because the integration's are approved, but a contact someone blocked stays blocked.

**Webhooks:** each delivery is a JSON `POST` of `event_id`, `event_type`, `hub_id`, `channel_id`, `conversation_id`, `external_ref`, `data` (the conversation, and for `message.created` the message), `created_at` and `preview` (`true` from a preview hub). `message.created` fires for each message sent to the user. To verify one, compute HMAC-SHA256 with the signing secret over `<x-wayai-timestamp>:<raw body>` and compare its lowercase hex with `x-wayai-signature` after its `v1=`; the timestamp is the delivery time in Unix seconds. Answer with a 2xx: anything else, a redirect, or no answer within 10 seconds is retried, and repeated failures raise a connection alert ([`wayai alerts`](#troubleshooting-connection-health-wayai-alerts)).

---

## Tool

Agent tools — one connector type (`type: Tool`) with three delivery **variants**, chosen by the `service:` (connector name) in YAML: **native** (platform built-ins), **custom** (your own REST APIs), **mcp** (external MCP servers). The stored `connector_type` is always `Tool`; the variant is a catalog property, not a stored field.

### Native variant

Platform-provided tool integrations that extend agent capabilities.

See [agents/native-tools.md](agents/native-tools.md) for available tools and their parameters.

#### Available Connectors

| Connector | connector_id | Auth | Status | Description |
|-----------|--------------|------|--------|-------------|
| **Wayai** | `b17d9f3a-4e1b-46c9-b648-a2f0c3611aa4` | None | **Auto-enabled** | Native tools for conversation management, file handling, skills, and tool orchestration. |
| External Resources | `e8f9a0b1-2c3d-4e5f-6789-0abcdef12345` | API Key | Enabled | Connect to external file storage services. |
| Base Toolset | `2cf279bf-29ae-4983-a67f-bf619e391586` | None | Enabled | Give agents one toolset of a base, through the connection's binding to that base's toolset. |

#### Wayai (Auto-enabled)

> **Important:** The Wayai connection is **automatically created and enabled** when a hub is created. No manual setup required.

`hub.yaml` does not have to list it: `wayai pull` writes its block into `connections:`, and a push of a file without that block leaves the connection in place.

This is the core native toolset providing:
- **Conversation management:** Close conversations, transfer to team, update kanban status, schedule followups
- **Agent orchestration:** Transfer to agent, consult agent
- **File handling:** Get files, send files from conversations
- **Skill and document access:** Browse files by path (`list_files`), read file contents (`read_file`)
- **Tool orchestration:** Get tool schema, execute tool dynamically
- **Skills:** Read skill, read skill file

**Agent tools:** `close_conversation`, `transfer_to_team`, `update_kanban_status`, `schedule_followup`, `transfer_to_agent`, `consult_agent`, `read_file`, `send_files`, `list_files`, `get_tool_schema`, `execute_tool`, `read_skill`, `read_skill_file`

#### External Resources

Connect to external file storage services for agent file access.

The key is sent only in a connection header holding `{{api_key}}` (such as `Authorization: Bearer {{api_key}}`), which the console's form does not set, so set the connection up from `hub.yaml`: declare it with that header as `headers:` and no `credential:`, `wayai push`, then set the key with [`wayai set-connection-credential`](#setting-a-connections-credential-directly-wayai-set-connection-credential) (or in the console, below). The platform holds External Resources keys in its credentials vault, so a key entered on a connection no header of places is refused (`no_placement`), since it would go nowhere.

**In the console** (a create there holds no header, so its key is refused; editing a connection pushed with its header keeps the header):
1. Settings → Organizations → Hub → Connections
2. In the **Tool** group, click the **External Resources** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **Storage API URL** (required): External storage service API endpoint (e.g., `https://storage.example.com/api`). The API key is only sent to this URL's origin: a redirect to another origin fails the request, and changing the URL to another origin clears the key
   - **API Key** (required): Your storage service API key, typed into the connection: it is not an organization credential ([Keys entered on the connection](#keys-entered-on-the-connection-rest-api-external-resources-mcp-server))
4. Click Save

**Agent tools:** `get_external_files`, `send_external_files`

#### Base Toolset

Connects the hub to one [toolset](bases/toolsets.md) of a base, through a binding the base holds for the connection, with no token. A save naming the base binds it, and so does `wayai bind-toolset-connection`, when the person may change the whole organization: the base records the binding, and the connection records which binding it is. The connection takes no token: one entered in its form, through the API or with `wayai set-connection-credential` is refused, and the refusal names the bind. A connection given a [toolset-bound token](bases/toolsets.md#api-tokens) before reaches its toolset only through the binding it was moved onto (*A connection standing on a token*, below). Agents never see the binding: they call the toolset's tools through the platform, which confines every call to that toolset.

**Hosted agents** ([Claude Agent (Managed)](#claude-agent-managed)) get a toolset's tools the same way: assigned like any agent's, and each call run by the platform as a model-connection agent's is, naming the people its turn is for and held to the same rules (*Customer-facing agents*, below). Nothing the binding stands on reaches the hosted agent's vendor.

**Setup:**
1. Settings → Organizations → Hub → Connections → in the **Tool** group, click **Base Toolset**
2. Fill the form:
   - **Connection Name** (required)
   - **Toolset** (required): the toolset's slug, as in its MCP URL (`…/t/<slug>/mcp`)
   - **Base**: the id of the base whose toolset it reaches, in this hub's environment. Saving binds the connection to that base's toolset with no token, when the person saving may change the whole organization; anyone else's save leaves it bound to nothing
3. Click Save

```yaml
connections:
  - name: support-knowledge
    type: Tool
    service: Base Toolset
    settings:
      toolset: support
      base: clinic   # the base whose toolset it reaches, as `wayai pull` writes it
    # a push binds nothing: it lists the connection as unbound; bind it then (below)
```

**Binding from the CLI.** `wayai bind-toolset-connection --hub <hub> --connection "<name>"` binds a connection to the base its settings name; `wayai push` lists each connection it left unbound with this command. It takes hub write and `org:write` over the whole organization, and on a production hub, hub admin too. A production connection is bound only this way, or with **Bind** on its connection in the console, never by publish or sync: to the production base `--base` names, or with none, to production's own base or the production base its preview's base was cloned from; when neither stands, it asks for `--base`.

**No credential.** The connection takes no token and no organization credential. Entering a token (in its form, through the API, or with `wayai set-connection-credential`) is refused, and so is linking an org credential (`--org-credential`, a push's `credential:` or `access_token_credential:`); each refusal names the bind, and the form offers neither. A push creates a new Base Toolset connection unbound, reaching nothing until it is bound, and lists it. A connection an org credential was linked to before reaches its toolset only through the binding it was moved onto. The credential's rotation no longer reaches it, and lists it among the connections it could not update. `wayai pull` still writes its `credential:` line, and pushing that back unchanged changes nothing.

**Giving agents its tools.** Binding a preview's connection catalogs the toolset's tools: their names, descriptions and parameters, as the toolset publishes them, except its `get_url` and `put_url` tools ([URL tools and hub agents](bases/toolsets.md#url-tools-and-hub-agents)). Assign them to agents like an MCP server's tools: in the UI (hub → **Agents** → the agent → **Add tool**), or under an agent's `tools.mcp` with the connection's name ([MCP tools](agents/native-tools.md#mcp-tools)). Only these catalogued tools can be on the connection, each under its catalogued name: any other tool on it, a custom tool included, is refused, and so is a call to a tool the toolset has since dropped. After the toolset changes (a promote adds or reshapes a tool), click **Sync toolset tools** on the connection or run `wayai sync-mcp --connection "<name>"` to refresh the catalog; `wayai push` also catalogs a tool it doesn't know yet.

**After an update changes every toolset's tools.** A platform update can change the tools every toolset publishes, with no promote: a new parameter, such as the `cursor` a relationship `list` tool pages with, or a new generated tool, such as [`describe_graph`](bases/toolsets.md#navigating-the-graph). The catalog keeps the tools it last recorded until the connection records them again: agents keep calling them without the new parameter, and a new tool can't be assigned. After such an update, click **Sync toolset tools** on each preview hub's connection (or run `wayai sync-mcp --connection "<name>"`), then publish or sync each preview to its production hub, which can't sync and takes its catalog from its preview. The preview and production toolsets changed alike, so the warning a sync shows when production's tools differ doesn't point at it. Then assign `describe_graph` to every agent holding a relationship `list` tool on the connection: it goes with the relationship tools, and tells the agent what they reach.

**Documents as files.** For an agent on a model connection that also holds `list_files` and `read_file`, the file types its assigned `list` and `get` tools reach are mounted under `data/<file-type>/` in those file tools: `list_files` lists them and `read_file` reads them, with their version, through the same toolset tools ([Skill & File Tools](agents/native-tools.md#skill--file-tools)). The agent is then offered `list_files` and `read_file` in place of those `list` and `get` tools. An agent that also holds `write_file` and `edit_file` writes them there too, by their `data/` paths, through its assigned `put` tools and their version check, and is offered those two in place of those file types' `put` tools. Without both of them, a file type the agent holds a `put` tool for isn't mounted and keeps all its toolset tools as they are; so does one it holds a `delete` tool for, since the mount doesn't delete. A `put` for a file type the agent can't `list` or `get`, or on a connection to another base than the one the mount reads, stays offered as it is. A file type on several bases is mounted from one: the first connection's, by connection id, among those the agent can `list` or `get` it on. An agent holding only one of `list_files` and `read_file` keeps the toolset's tools as they are. A relationship tool names a file it reaches by its file type, path and `get` tool, and `describe_graph` names each folder's tools; for a mounted file type, whose tools the agent isn't offered, `read_file` and `list_files` name the tools each mount stands in for, and tell the agent to open those under `data/<file-type>/` instead. A file names no base, and file tools take the same names on every base by default, so when the agent holds tools on connections to two bases that both have a file type of that id, neither tool points it at `data/` for that file type. Give that file type's tools distinct names on each base's toolset (`name` or `names` on its [file tools](bases/toolsets.md#file-tools)): a relationship tool names the `get` tool that reads each file it reaches, the mount hides only its own base's tools, and an agent offered another base's tool under the same name reads that base's file instead. The mount follows the file tools the connection last recorded: sync it after the toolset's file tools change. A production hub can't sync, and publishing doesn't record anything there, so its mount follows the file tools recorded when production's connection was last bound. Bind it again (`wayai bind-toolset-connection`, or **Bind** on its connection) after a promote changes them; a connection last bound before the mount existed has none until then. A hosted agent ([Claude Agent (Managed)](#claude-agent-managed)) is never given `list_files`, `read_file`, `write_file` or `edit_file`, so nothing is mounted for it: it calls the toolset's own file tools it holds, `list`, `get`, `put` and `delete` alike.

**Another hub's moved knowledge is refused.** A file type a hub's knowledge resource moved into,
before knowledge resources were retired, belongs to that hub: a Base Toolset on another hub of the
organization can't reach it. Binding the connection, syncing the toolset's tools, and publishing or syncing
a preview whose toolset reaches one are refused, naming the file type. The organization's own
moved file types, the hub's own, and any file type that isn't moved knowledge are reached as usual.

```yaml
# agents/<agent>.yaml
tools:
  mcp:
    - name: list_files              # the toolset's tool name
      connection: support-knowledge # the Base Toolset connection's name
```

**If the base was deleted and created again.** A call is refused when the toolset's base was deleted and created again since the connection was bound. The agent gets a tool error, and the connection raises a tool credential alert. Bind the connection to the new base again (`wayai bind-toolset-connection`, or its form), with no token.

**A connection standing on a token.** A connection given a token before bindings stood on records, and not moved onto a binding at its base, reaches nothing: each call is refused, the agent gets a tool error naming the bind, and the connection raises a tool credential alert. Syncing its tools is refused the same way. Bind it to its base (`wayai bind-toolset-connection`, or its form), with no token.

**A connection moved onto a binding.** The platform moved connections standing on a token onto a binding at their base, as a tokenless bind makes, keeping the old token's id on the connection; the base's bindings list shows the connection's binding. The token reaches nothing for it: revoking the token, or letting it expire, leaves the connection working, and only revoking its binding cuts it off (*If its binding is revoked*, below).

**If its binding is revoked.** A connection bound to its base with no token, or moved onto a binding, is cut off by revoking its binding at the base, or by deleting the connection, which revokes its binding: each call is refused from then on. Connecting a [Postgres base](bases/README.md) to another database revokes every binding it has. The base lists the bindings it holds, and revokes one, on its **Bindings** tab in the console or with `wayai bases bindings list` and `wayai bases bindings revoke <record_id>` (`--base <base_id>`). Bind the connection anew with `wayai bind-toolset-connection`, or save it in its form again. An organization connection's binding, revoked there, unbinds that environment for every hub and app using the connection until an org admin binds it again.

**Pointing it elsewhere.** Pointing the connection at another toolset or base ends its binding: the same save binds it again when it names its base and the person saving may bind it, and otherwise it reaches nothing until it is bound again.

**Customer-facing agents.** A pilot, pilot specialist or pilot advisor can hold a tool on this connection whatever records its toolset reaches: the base holds every one of its calls to its [customer-facing rules](bases/access.md#customer-facing-calls), so each call reaches a record type only when the type declares person or [inherit](bases/access.md#inherit-entries) entries in `enforce`, by the people the call is for, or `x-access: [{ shared: true }]`. Declare one of them on every record type such an agent must reach; a type with none holds nothing for it. What the toolset may not expose is fixed by the hub: never `batch`; no file `put`, `delete` or `put_url`, since customer-facing agents are read-only on documents; never a toolset whose tools reach a [reviewed](bases/records.md#reviewed-records-x-review) record type that names it among its `writers` (through an Action, a composite step, a relationship tool or `batch`), since a writer reads the type's drafts; and never a kind of tool WayAI does not classify. Any other agent, such as a consultant or a copilot, may hold `batch`, but the base refuses it in an end user's conversation, a team member's consult there included, and in a task an agent starts from there. It runs elsewhere, such as in a task an automation opens or a team member's own conversation: `wayai push` and `wayai diff` warn of it once the connection exists. A [query Action](bases/toolsets.md#query-actions) is served to such an agent's call only when every record type its query reads holds `{ shared: true }`, or when it is [privileged](bases/toolsets.md#privileged-query-actions): then over any record type, answering one row of the scalars it declares. A reviewed type that only its relationship tools or `batch` reach is judged from the connection's next bind or its tools' next sync: a connection recorded before then keeps its earlier verdict until it is synced or bound again. A write that would break this is refused, publish and sync included. That covers attaching the tool, changing the agent's role, and binding the connection to a toolset that reaches more. Syncing the connection's tools re-reads what the toolset exposes first: if it now reaches more than this while a customer-facing agent holds its tools, the sync is refused and catalogs nothing. Every call of such an agent is checked again against what the connection records the toolset reaching, and refused without reaching the toolset when the rule refuses it, the connection raising a tool credential alert. When every record type the toolset reaches is a reviewed `shared` type it only reads, each call first re-reads what the toolset reaches, and is refused the same way once the toolset is named among a type's `writers`. A connection recorded before its file tools' writes, or whether it writes a reviewed record type, were recorded counts as reaching more on those writes (attaching a tool, changing an agent's role) until its tools are synced or it is bound again; a production hub can't sync, so there bind it again (`wayai bind-toolset-connection`). Its calls are still served, the base itself refusing a customer-facing call's file writes and writes of a reviewed record type. A customer-facing agent reaches a base only through a Base Toolset connection: a tool on any other connection whose server URL is on the data MCP server's host (`data-mcp.wayai.pro`, any path, `/t/<slug>/mcp` and `/mcp` alike), such as an MCP Server connection, or on the data API's host (`data.wayai.pro`) or under WayAI's own API's data path (`https://api.wayai.pro/api/data/…`), such as a REST API connection, is refused on the same writes, and so is moving such a connection's URL onto either while a customer-facing agent holds its tools. The rule holds at call time too: a tool such a connection gave a customer-facing agent before it was enforced stays where it is, but each of that agent's calls to it is refused before anything is sent to the server. A customer-facing agent's custom (HTTP) tool is refused the same way whenever its request would go to either host or that data path, whatever its connection's URL: a path under it, a full URL in its path, or a host or path filled in from its arguments; a redirect there that a call carrying the connection's credential would follow is not followed, the agent told that the call before it was sent. The agent gets a tool error, and the connection raises no alert. Move the agent's tools to a Base Toolset connection to restore them. A [user page](pages.md#user-pages) is held to the same rule, its calls for the person using it, and at call time also to the facts its connection was recorded before: until its tools are synced or it is bound again, each of its calls is refused.

**Who a call is for.** An agent's call names the people its turn is for ([Person entries](bases/access.md#person-entries)), the conversation's end user among them. The end user has a person id only while their own messages come on a channel that verifies its sender: the app, WhatsApp (a sender writing from a username, with no phone, included), Instagram or Telegram. So a patient writing from a WhatsApp username or on Telegram reaches the records whose person fields name them. Email, API and every other channel give the end user no person id, so they reach no record a person entry rules. Each person is named by their person set: their person id and the ids the organization [links](bases/access.md#person-links-and-the-deny-list) to them, a contact among them only where the hub sees it, so an end user linked to a contact also reaches the records naming that contact. Nothing else in the contact book stands for the end user: a contact's link to their account and a contact's customer record play no part, and no contact needs linking to a record. On a call for team members, every answer of the toolset's tools, a refusal included, tells the agent those people's person ids under `wayai_persons`, so it can write them into person fields — a doctor's agent filling `doctor_id`. Each is named by which of the turn's people it is, which differs by kind of turn, so an agent's instructions take the id whatever its `party` ([the turn table](bases/access.md#person-entries)). A customer-facing call's answers never name anyone ([Person entries](bases/access.md#person-entries), *What a hub agent is told*).

**Customer-scoped toolsets.** Bases no longer have [customer scope](bases/toolsets.md#customer-scope). A connection that recorded its toolset as customer-scoped before keeps refusing an agent's calls, with nothing sent, and raises a tool credential alert, until it records the toolset again: sync its tools, or on a production hub, which can't sync, bind it again (`wayai bind-toolset-connection`). An eval run is refused the same way: its call names no customer either (the [persons it declares](evals.md#declare-the-persons-person) are whom its calls are for). Declare person or inherit entries or `{ shared: true }` on the record types an agent serves end users from first ([Customer-facing calls](bases/access.md#customer-facing-calls)).

**Access dimensions.** Every call also carries the access set its turn works out from the values assigned to the hub, the people the turn is for and the agent ([Access dimensions](bases/access.md#how-a-turns-set-is-formed)). A base holds a call to it only on record types whose `x-access` is in `enforce` mode; a type in `report` mode is not filtered by it.

**Publish, sync and new previews.** The binding stays in its own hub. Publishing, syncing and creating a preview from a hub never copy the binding, a token or org credential link a connection holds from before, or what it reaches, whatever `sync_credentials_to_production` says. Bind production's connection (*Binding from the CLI*, above). Until then, the connection raises a "production credential missing" alert. When the preview is on a [Postgres base](bases/README.md#postgres-bases), production has nothing to bind, and raises no alert, until WayAI has opened [production bases](bases/README.md#a-production-base) for the organization, unless the sync took away the base production was bound to. If the preview names a different toolset, or moves to a base cloned from a production base other than both the one production reaches and the one its previous base came from, the next sync copies the preview's settings and clears production's binding, because it reaches the old ones. Any other change of the preview's base leaves production's own base and binding as they are.

**When production's tools differ.** After a sync, each toolset connection that reaches the same toolset in both hubs, and that the sync did not repoint, has its tools compared. When the sync could not read a base, it keeps production's connection as it is, compares nothing, and warns that its tools could not be compared. If production's toolset lacks a tool the preview's has, or has one the preview's lacks, the sync still completes and shows a warning (a toast in the UI, a line in `wayai publish`'s output). Promote the base (`wayai bases promote`) so production's toolset matches. **On a [Postgres base](bases/README.md#postgres-bases) that production hubs can use it is stricter:** while an agent or a page of the preview uses a tool that the production base lacks, or has with other arguments, the publish or sync is refused and nothing changes. [Publish the base's change](bases/postgres-bases.md#publish-a-change-to-production) first, then the hub. It is refused too while WayAI cannot read that base or its tools: try again.

### Custom variant (REST API)

Custom API integrations you create. Connect agents to your own APIs or third-party services. A custom-variant (REST API) connection is **required** before creating custom tools — each tool must reference a connection for authentication.

See [agents/custom-tools.md](agents/custom-tools.md) for how to create custom tools.

#### Available Connectors

| Connector | connector_id | Auth | Description |
|-----------|--------------|------|-------------|
| REST API | `b15fb991-63e1-4a79-a174-d10aa66f4414` | API Key, Basic Auth, Bearer Token | Connect custom REST APIs using API key, basic auth, or bearer token authentication. |

#### REST API

Connect to any REST API using API key, basic auth, or bearer token authentication.

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **Tool** group, click the **REST API** card
3. Choose an authentication type:
   - **API Key** — provide an API key (and optional access token)
   - **Basic Auth** — provide username and password
   - **Bearer Token** — provide a bearer token
4. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **Base URL**: Base URL for the API (e.g., `https://api.example.com`). The connection's credential is only ever sent to this URL's origin (scheme, host and port), never past a redirect off it, so a connection that holds a credential takes no custom tool without one, and a tool's full-URL path must stay on that origin. A base URL needs a fixed host and scheme: one with a `{{placeholder}}` host, or without an `https://` or `http://` scheme, has no origin, and the credential is sent nowhere. Changing it to another origin clears the stored credential ([Moving a connection's base URL](#moving-a-connections-base-url))
   - Auth credentials (varies by type — see above), typed into the connection (**Direct Input**): they are not an organization credential ([Keys entered on the connection](#keys-entered-on-the-connection-rest-api-external-resources-mcp-server))
   - **Custom Headers** (optional): Additional headers for this connection's tools. Like the credential, they are only sent to the Base URL's origin (if the Base URL is blank or fixes no host, to the host a tool's URL fixes, never one an agent fills in) and never follow a redirect off it. A request that leaves the origin goes without them.
5. Click Save

**Usage:** A custom-variant (REST API) connection is required before creating custom tools. Each custom tool must reference a connection for authentication.

**Calls per minute in a list** (`calls_per_minute`; in `hub.yaml`, `settings: { calls_per_minute: 30 }`): how fast [`run_list`](agents/native-tools.md#run_list) calls this connection's tools, in each conversation: a whole number from 1 to 600, 60 when unset. Set it below the API's own limit. It counts only a list's rows, not the calls an agent makes one by one, and each conversation keeps its own count. Any other value is refused. The connection's other settings keys are kept as they are.

### MCP variant (MCP Server)

Connect external MCP (Model Context Protocol) servers to extend agent capabilities.

#### Available Connectors

| Connector | connector_id | Auth | Description |
|-----------|--------------|------|-------------|
| MCP Server | `f1a2b3c4-d5e6-7890-abcd-ef1234567890` | Bearer Token, OAuth | Connect to external MCP servers with a Bearer Token or OAuth 2.0 authentication. |

#### MCP Server

Connect to external MCP servers with a Bearer Token or OAuth 2.0 authentication. MCP's authorization standard is OAuth 2.1; the non-OAuth fallback is a static token sent as `Authorization: Bearer <token>` — a **Bearer Token**, not an API Key.

**Prerequisites:** MCP server URL (Streamable HTTP endpoint)

**A base's toolset:** give an agent one through a [Base Toolset](#base-toolset) connection, a hosted agent included, not an MCP Server pointed at `https://data-mcp.wayai.pro/…`: a pilot, pilot specialist or pilot advisor can't hold a tool on an MCP Server connection to that host, nor a custom tool calling `https://data.wayai.pro/…` or `https://api.wayai.pro/api/data/…` ([Base Toolset](#base-toolset), *Customer-facing agents*).

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **Tool** group, click the **MCP Server** card
3. Choose an authentication type:
   - **Bearer Token** — provide a bearer token (or leave empty for no auth), typed into the connection: it is not an organization credential ([Keys entered on the connection](#keys-entered-on-the-connection-rest-api-external-resources-mcp-server))
   - **OAuth** — complete OAuth 2.0 authorization flow (RFC 9728)
4. Fill the form:
   - **Connection Name** (required): A friendly name for this MCP connection
   - **MCP Server URL** (required): The Streamable HTTP endpoint (e.g., `https://mcp.example.com/mcp`). The token and custom headers are only sent to this URL's origin: a redirect to another origin fails the request, and changing the URL to another origin clears the token ([Moving a connection's base URL](#moving-a-connections-base-url))
   - For **Bearer Token**: **Bearer Token** (optional), **Custom Headers** (optional)
   - For **OAuth**: **OAuth Client ID** (optional), **OAuth Client Secret** (optional) — leave empty unless the server cannot register a client for us. A client you registered yourself must carry the hub-specific redirect URI `https://api.wayai.pro/oauth/callback/mcp/<hub id>` (the hub id is in the settings URL); there is no longer one shared platform callback URI
5. Click Save → Tools auto-discovered (OAuth connections complete authorization flow first)

**After setup:** Use the Sync button to refresh available tools when the MCP server is updated.

**Calls per minute in a list** (`calls_per_minute`; in `hub.yaml`, `settings: { calls_per_minute: 30 }`): how fast [`run_list`](agents/native-tools.md#run_list) calls this server's tools, in each conversation: a whole number from 1 to 600, 60 when unset. Set it below the server's own limit. As for a [REST API](#rest-api) connection, only a list's rows count, in each conversation, and any other value is refused.

**Hosted agents** (`Claude Agent (Managed)`): assign the server's tools to a hosted agent as to any agent ([`tools.mcp`](agents/native-tools.md#mcp-tools)). WayAI runs each call with the connection's own credential (an OAuth token is refreshed when it is about to expire, as for every agent), so no MCP credential ever reaches Anthropic; on a connection [each person signs in to](#referencing-an-organization-connection) a call is made only as the person whose own conversation it is, on a tool marked `kind: read`, as for every agent. A hosted agent always gets the connection's synced tool catalog, never the server's live schema, so re-sync (`wayai sync-mcp --connection <name>`, or **Sync MCP tools**) after the server changes a tool.

**Called by the vendor directly** (the connection's `vendor_direct` setting, off by default; in `hub.yaml`, `settings: { vendor_direct: true }`, with `no_auth: true` to say the server takes no token): a hosted agent's vendor calls this server itself, for the vendor's own MCP features and less latency, instead of WayAI running its tools. Only the agent's assigned tools of it are enabled. Its calls are outside WayAI: they are recorded in the conversation as the agent's own work, with no replay protection, and native agents ignore the setting. Only for a server that needs no credential: saving or pushing it on a connection that has a token, OAuth, an organization credential or custom headers is refused (`An MCP Server connection is called by the vendor directly only while it holds no credential…`), and a server that holds one anyway (a publish that lands the setting over production's own token) is left out of the agent's tools at its next turn.

> **MCP OAuth is UI-only.** `wayai push` auto-creates only the **Bearer Token** MCP variant; OAuth MCP needs the one-time UI flow. Hand the user the `…/connections?connector=mcp-server` deeplink and follow **SKILL.md → Connections & Credentials → OAuth connection handoff** (Add Connection → MCP Server → OAuth), then `wayai pull`.

**Features:** OAuth connections include automatic token refresh (1 hour). The authorization and every refresh send their code, verifier, client secret or refresh token only to the authorization server's token endpoint: a redirect to another origin fails the exchange instead of resending them.

---

## STT

Speech-to-text services for transcribing voice messages.

The app's composer offers the voice-message button, to end users and team alike, only on a hub with an enabled STT connection.

### Available Connectors

| Connector | connector_id | Auth | Description |
|-----------|--------------|------|-------------|
| Groq STT | `78328cbf-19d5-4310-9c37-fea2d792f356` | API Key | Fast speech-to-text transcription using Groq's Whisper implementation. |
| OpenAI STT | `c3d4e5f6-7a8b-4c9d-0e1f-2a3b4c5d6e7f` | API Key | Speech-to-text transcription using OpenAI gpt-transcribe. |
| ElevenLabs STT | `8a1a1917-3559-4858-bdef-313991341277` | API Key | Speech-to-text transcription using ElevenLabs Scribe v2 (state-of-the-art accuracy across 90+ languages). |

### Groq STT

**Prerequisites:** Groq API key from [console.groq.com](https://console.groq.com)

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **STT** group, click the **Groq STT** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **API Key** (required): Your Groq API key
4. Click Save

**Settings** (`settings:` in `hub.yaml`, or the connection form): `model` (`whisper-large-v3` / `whisper-large-v3-turbo`), `language` (ISO-639-1, empty = auto-detect), `prompt` (context/vocabulary hints, ≤224 tokens).

**Usage:** Transcribes voice messages to text using Whisper models.

### OpenAI STT

**Prerequisites:** OpenAI API key

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **STT** group, click the **OpenAI STT** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **API Key** (required): Your OpenAI API key
4. Click Save

**Settings** (`settings:` in `hub.yaml`, or the connection form): `model` (`gpt-transcribe`; a connection set to `whisper-1`, `gpt-4o-transcribe` or `gpt-4o-mini-transcribe`, which OpenAI shuts down on 2027-02-26, is sent as `gpt-transcribe`), `language` (ISO-639-1, empty = auto-detect), `prompt` (context/vocabulary hints).

**Usage:** Transcribes voice messages to text.

### ElevenLabs STT

**Prerequisites:** ElevenLabs API key from [elevenlabs.io](https://elevenlabs.io)

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **STT** group, click the **ElevenLabs STT** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **API Key** (required): Your ElevenLabs API key
4. Click Save

**Settings** (`settings:` in `hub.yaml`, or the connection form): `model` (`scribe_v2`), `language` (ISO-639-1, empty = auto-detect), `tagAudioEvents` (annotate `(laughter)`-style events in the transcript; default on).

**Usage:** Transcribes voice messages to text using the Scribe v2 model.

---

## TTS

Text-to-speech services for generating voice responses.

**Spoken replies (all TTS connectors):** `voice_reply_enabled` (toggle, default **on**) controls whether the agent replies with synthesized audio when a user sends a **voice message**. On by default; turn it off to always reply in text — no audio is generated and no TTS operation is billed. Audio is only ever delivered on channels that support it (WhatsApp, Instagram, Telegram, the app); replies to text messages are always text. Rides `settings:` in `hub.yaml` like the other connector settings.

**Consistent voice (all TTS connectors, always on):** every spoken reply is a separate generation, so the same voice could otherwise come out louder or quieter from one reply to the next. Each reply is normalized to the same loudness (-16 LUFS) before it is sent, whatever the provider and channel. With ElevenLabs, each reply is also generated with the conversation's previous spoken reply as context, so tone and pacing carry over — on the `eleven_flash_v2_5`, `eleven_turbo_v2_5` and `eleven_multilingual_v2` models (and their v2 variants); not on `eleven_v3` or a custom model id. Neither needs configuration; the voice settings you choose (e.g. ElevenLabs **Stability** — higher is steadier) still apply to every reply.

### Available Connectors

| Connector | connector_id | Auth | Description |
|-----------|--------------|------|-------------|
| OpenAI TTS | `b2c3d4e5-f6a7-4b89-c012-3456789abcdf` | API Key | **Retired** — OpenAI shuts down its text-to-speech models on January 6, 2027. No new connection can be added. |
| Groq TTS | `d7e8f9a0-1b2c-4d3e-8f40-5a6b7c8d9e0f` | API Key | Expressive text-to-speech using Canopy Labs Orpheus models via Groq (Preview). |
| ElevenLabs TTS | `a1b2c3d4-e5f6-4789-a012-3456789abcde` | API Key | High-quality text-to-speech with custom voice cloning. |
| Google AI Studio TTS | `54448ab4-7457-436d-ae1a-4d7713130cb9` | API Key | Expressive text-to-speech with Gemini TTS models (30 voices, style prompts, 100+ languages). |

### OpenAI TTS

**Retired.** OpenAI shuts down every model this connector uses (`gpt-4o-mini-tts`, `tts-1`, `tts-1-hd`) on **January 6, 2027**, and its speech service offers no replacement. A new OpenAI TTS connection can no longer be added (in the UI, or by `wayai push` creating one); an existing one keeps working until that date and can still be edited and published.

**From January 6, 2027:** a hub's OpenAI TTS connection no longer synthesizes. A voice message is answered in text (the reply itself is unchanged), no request is sent to OpenAI, and the hub shows one Status & Notices alert, `openai_tts_retired` (a warning — no email), naming the replacement connectors. It clears on its own a day after the last reply it affected.

**Switch:** add a [Google AI Studio TTS](#google-ai-studio-tts), [ElevenLabs TTS](#elevenlabs-tts) or [Groq TTS](#groq-tts) connection (each needs that provider's API key), then remove the OpenAI TTS connection.

**Settings** (existing connections, until the date): `voice_reply_enabled`, `voice` (alloy, ash, ballad, coral, echo, fable, nova, onyx, sage, shimmer, verse), `model` (`gpt-4o-mini-tts` — supports `instructions` for a speaking style —, `tts-1`, `tts-1-hd`), `speed`, `instructions`.

### Groq TTS

Expressive text-to-speech via Groq using Canopy Labs Orpheus models. **Preview** — model availability may change.

**Prerequisites:** Groq API key from [console.groq.com](https://console.groq.com)

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **TTS** group, click the **Groq TTS** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **API Key** (required): Your Groq API key
4. Click Save

**Models:** `canopylabs/orpheus-v1-english` (default), `canopylabs/orpheus-arabic-saudi`

**Voices:** English: `troy`, `hannah`, `austin`. Arabic: see [Groq docs](https://console.groq.com/docs/text-to-speech). Default voice: `hannah`.

### ElevenLabs TTS

**Prerequisites:** ElevenLabs API key from [elevenlabs.io](https://elevenlabs.io)

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **TTS** group, click the **ElevenLabs TTS** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **API Key** (required): Your ElevenLabs API key
4. Click Save

**Settings** (`settings:` in `hub.yaml`, or the connection form): `voice_reply_enabled` (see the TTS-group note above), `voiceId`, `modelId` (`eleven_v3` / `eleven_flash_v2_5` / `eleven_turbo_v2_5` / `eleven_multilingual_v2`), `stability`, `similarityBoost`, `style`, `useSpeakerBoost`, `speed`, `languageCode`.

**Usage:** High-quality voice synthesis with custom voices.

### Google AI Studio TTS

Text-to-speech with Google's Gemini TTS models.

**Prerequisites:** Google AI Studio API key from [aistudio.google.com](https://aistudio.google.com) — the same kind of key a Google AI Studio agent connection uses.

**Setup:**
1. Settings → Organizations → Hub → Connections
2. In the **TTS** group, click the **Google AI Studio TTS** card
3. Fill the form:
   - **Connection Name** (required): A name to identify this connection
   - **API Key** (required): Your Google AI Studio API key
4. Click Save

**Settings** (`settings:` in `hub.yaml`, or the connection form): `voice_reply_enabled` (see the TTS-group note above), `model`, `voice`, `instructions`.

**Models:** `gemini-3.8-flash-lite-tts` (default — fast and low-cost, for everyday speech in major languages; 101 languages), `gemini-3.8-flash-tts` (highest fidelity and expressiveness; 130 languages). The language is detected from the reply text.

**Voices:** `Achernar`, `Achird`, `Algenib`, `Algieba`, `Alnilam`, `Aoede`, `Autonoe`, `Callirrhoe`, `Charon`, `Despina`, `Enceladus`, `Erinome`, `Fenrir`, `Gacrux`, `Iapetus`, `Kore` (default), `Laomedeia`, `Leda`, `Orus`, `Pulcherrima`, `Puck`, `Rasalgethi`, `Sadachbia`, `Sadaltager`, `Schedar`, `Sulafat`, `Umbriel`, `Vindemiatrix`, `Zephyr`, `Zubenelgenubi`. `voice` also takes the ID of a voice from Google's Extended Voice Library or one you designed in Google AI Studio.

**`instructions`:** the speaking style applied to every reply — emotion, delivery, pacing, volume (e.g. `warm and unhurried, like a friendly receptionist`). The reply text itself is always spoken verbatim.

---

## Realtime

The voice of live AI voice calls ([calls.md](calls.md)). While WayAI has voice calls turned off, the connector is not offered when adding a connection, and creating a Realtime connection or turning one on is refused (`Voice calls are not enabled for this platform, so a Realtime connection cannot be created or turned on`). `wayai push` refuses a new one before writing anything, and `wayai diff` reports it; turning an existing one back on is refused only when the push applies it, after its other changes. What stays allowed, and why: [calls.md → When Voice Calls Are Off](calls.md#when-voice-calls-are-off).

A Realtime connection is not an LLM connection: no turn runs on it, and it binds only a `pilot_voice` agent, which binds only a Realtime connection ([roles-and-settings.md → Voice Agent](agents/roles-and-settings.md#voice-agent-pilot_voice-only)). The voice's settings are that agent's, not the connection's; the connection has no `settings:`.

### Available Connectors

| Connector | connector_id | Auth | Description |
|-----------|--------------|------|-------------|
| OpenAI GPT-Live | `01e7b19c-bc94-43f4-a780-ad5a22fb7127` | API Key | Live voice calls on OpenAI GPT-Live (`gpt-live-1.1`): a voice that talks with callers and asks your hub's agent for answers. |

### OpenAI GPT-Live

**Prerequisites:** an API key of the OpenAI project your calls run in, from [platform.openai.com](https://platform.openai.com). The provider's call minutes are billed by OpenAI to that project (bring your own key). Only WayAI uses the key: a caller's browser never receives it.

**CLI (`wayai push`):** create the key once as an org credential for OpenAI, then declare the connection. With no `credential:`, a push links the one API Key credential created for OpenAI; pin it by name when the hub sees none or several ([Binding an organization credential](#binding-an-organization-credential)):

```bash
echo "$OPENAI_PROJECT_KEY" | wayai create-credential --name openai-voice --service OpenAI --stdin
```

```yaml
connections:
  - name: voice
    type: Realtime
    service: OpenAI GPT-Live
    credential: openai-voice
```

**UI:** the hub's Connections tab → **Add Connection** → **OpenAI GPT-Live**; fill **Connection Name** and **Project API Key**, then Save. Not shown while WayAI has voice calls turned off.

---

## Quick Reference

| Connector | connector_id | Type | Auth |
|-----------|--------------|------|------|
| OpenAI | `0cd6a292-895b-4667-b89e-dd298628c272` | Agent | API Key |
| Anthropic | `b3c4d5e6-f7a8-9012-bcde-f12345678902` | Agent | API Key |
| Google AI Studio | `c4d5e6f7-a8b9-0123-cdef-234567890123` | Agent | API Key |
| OpenRouter | `4d7e9f23-1a2b-4c3d-9e8f-5a6b7c8d9e0f` | Agent | API Key |
| xAI | `59b0864f-55ec-4284-9af3-62ebd82e33ce` | Agent | API Key |
| TypeSafe | `0da558b0-e4b6-43f4-b945-aeaf432965e2` | Agent | API Key |
| Your own AI plan | `bbf939c5-d28c-4dd3-adff-ff07d9ed1caf` | Agent | None |
| WhatsApp | `5fb214cb-aaa8-4b3d-8c65-c9370b3e7c85` | Channel | OAuth |
| Instagram | `f9e8d7c6-5b4a-3210-9876-543210fedcba` | Channel | OAuth |
| Resend | `a1b2c3d4-e5f6-4a89-b012-3e5e0d000001` | Channel | API Key |
| Telegram | `a1b2c3d4-e5f6-4a89-b012-3e5e0d000002` | Channel | API Key |
| API Channel | `a1b2c3d4-e5f6-4a89-b012-3e5e0d000003` | Channel | Caller's API token |
| **Wayai** | `b17d9f3a-4e1b-46c9-b648-a2f0c3611aa4` | Tool | None (auto-created) |
| External Resources | `e8f9a0b1-2c3d-4e5f-6789-0abcdef12345` | Tool | API Key |
| Base Toolset | `2cf279bf-29ae-4983-a67f-bf619e391586` | Tool | None |
| REST API | `b15fb991-63e1-4a79-a174-d10aa66f4414` | Tool | API Key, Basic Auth, Bearer Token |
| MCP Server | `f1a2b3c4-d5e6-7890-abcd-ef1234567890` | Tool | Bearer Token, OAuth |
| Groq STT | `78328cbf-19d5-4310-9c37-fea2d792f356` | STT | API Key |
| OpenAI STT | `c3d4e5f6-7a8b-4c9d-0e1f-2a3b4c5d6e7f` | STT | API Key |
| ElevenLabs STT | `8a1a1917-3559-4858-bdef-313991341277` | STT | API Key |
| OpenAI TTS | `b2c3d4e5-f6a7-4b89-c012-3456789abcdf` | TTS | API Key |
| Groq TTS | `d7e8f9a0-1b2c-4d3e-8f40-5a6b7c8d9e0f` | TTS | API Key |
| ElevenLabs TTS | `a1b2c3d4-e5f6-4789-a012-3456789abcde` | TTS | API Key |
| Google AI Studio TTS | `54448ab4-7457-436d-ae1a-4d7713130cb9` | TTS | API Key |
| OpenAI GPT-Live | `01e7b19c-bc94-43f4-a780-ad5a22fb7127` | Realtime | API Key |
