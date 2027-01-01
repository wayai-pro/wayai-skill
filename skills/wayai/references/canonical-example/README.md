# Canonical Example

A complete, minimal hub: **Customer Support** with one pilot agent that reads the organization's documents from a skill, two states, a kanban workflow, and one eval. Read this **once** before generating a new hub — it shows how the per-domain references fit together. The per-domain refs (`references/connections.md`, `references/agents/*`, `references/states.md`, `references/bases/*`, `references/evals.md`) describe each piece in isolation; this file shows the **wiring between them**.

This is **reference content** — it is not a template to copy. Use the shapes and cross-reference patterns; pick names and content that fit the user's actual hub.

## Layout

```
canonical-example/
├── hub.yaml                              # config + states + connections + skills
├── agents/
│   ├── support-pilot.yaml                # agent config (connection and skill refs, tools)
│   └── support-pilot.md                  # instructions w/ {{...}} placeholders
├── skills/
│   └── company-faq/                      # the organization's FAQ, as a skill
│       ├── SKILL.md                      # says what is here and when to read it
│       └── references/
│           ├── refunds.md
│           └── billing.md
├── evals/
│   └── refund-eligible.yaml              # one scenario testing the refund path
└── journeys/
    └── refund-flow.yaml                  # a happy-path transcript, one eval per agent turn
```

## Cross-references (this is the part you can't get from per-domain refs)

### 1. Agent → Connection
`agents/support-pilot.yaml` field `connection: openai-main` matches the entry in `hub.yaml` `connections:` with `name: openai-main`. On `wayai push`, that connection auto-creates linked to the org's one API Key credential created for OpenAI (`wayai create-credential --service OpenAI`). With none, or several, it is created without its key and the push warns: add `credential: "<name>"` to pick one, or enter the key on the connection. OAuth connections (WhatsApp, Instagram, MCP OAuth) must already exist in the UI; the agent file references them by name only — see `references/connections.md`.

### 2. Agent → State (two paths)
**Tool path:** `agents/support-pilot.yaml` `tools.native` lists `get_state`, `update_state`, `set_state_path`. At runtime the agent calls these with `state_slug` matching a slug in `hub.yaml` `states[]` (e.g., `ticket_intake`, `customer_profile`). Scope is derived from the state definition — the agent passes only the slug.

**Placeholder path:** `agents/support-pilot.md` (and the `additional_context_template` in the YAML) reads state values via `{{state(<scope>, <slug>)}}` — `{{state(conversation, ticket_intake)}}`, `{{state(user, customer_profile)}}`. The scope and slug **must** match a `hub.yaml` `states[]` entry. A mismatch leaves the placeholder unresolved — the literal `{{state(...)}}` text lands in the prompt (placeholder rule from `references/agents/instructions.md`).

Note where each lives: stable identity in `instructions` (system prompt — cached), high-churn reads in `additional_context_template` (per-turn — outside the cache). This split is what makes Anthropic/OpenAI prompt-cache hits possible. See `references/agents/instructions.md#additional-context-cache-friendly`.

### 3. Agent → Skill (the organization's documents)
The FAQ is a skill of the hub, `company-faq`: a folder with a `SKILL.md`, whose description says when to read it, and the documents under `references/`. `hub.yaml` `skills:` declares it, its `skill_name` names the folder, and `agents/support-pilot.yaml` `skills:` links it to the agent by its `name`. On `wayai push` the files go with the hub, and a publish takes them to production. See [`references/bases/files.md`](../bases/files.md#put-documents-into-a-skill) and [`references/skills.md`](../skills.md).

The agent holds the native `list_files` and `read_file`, and reads a file at `skills/company-faq/references/refunds.md`, the same path as on disk. The instructions cite that path, and it survives publishing, which regenerates every hub id. An agent only reads a skill; a person changes the file and pushes. This one talks to customers, so nothing in the folder is a secret from them.

### 4. Kanban slug invariant
`agents/support-pilot.md` instructs the agent to call `update_kanban_status` with slugs: `in_progress`, `waiting_for_customer`, `resolved`. These **must** match `hub.yaml` `hub.kanban_statuses[].slug` exactly — the slug is the stable identifier and the tool's only accepted wire value (`references/agents/native-tools.md#update_kanban_status`); display names appear only as descriptive labels in the tool description.

Allowed transitions: `hub.yaml` declares `allowed_next_statuses` per status. The native tool rejects transitions that violate the list or that originate from `isTerminalStatus: true`.

### 5. Followup → Status
`hub.yaml`'s `waiting_for_customer` status declares an inactivity followup (24 hours). When the agent moves the conversation into that status and the customer goes quiet, the platform fires the followup message automatically — no agent action needed. The followup's `instructions` field also supports `{{...}}` placeholders.

### 6. Delegation → Team
`agents/support-pilot.yaml` `tools.delegation` targets `Tier 2 Support` by name. Teams and their members are managed in the platform UI under **Hub → Users → Teams**; each team's own settings, not its members, also appear in `hub.yaml` under `teams:`, which `wayai pull` writes. This example's `hub.yaml` has no `teams:` key, which leaves the hub's teams as they are, so the team must already be on the hub: a push is refused when `target:` names a team that neither the hub nor the file's `teams:` holds. To make the team from the file, add `- name: Tier 2 Support` under `teams:`: that push creates it and warns that the tool waits, and the next push writes the tool. [hub-and-agent-yaml.md → Teams](../hub-and-agent-yaml.md#teams) says what a push does with a list that leaves a team out, and with `teams: []`.

### 7. Eval → Agent + Tools + State
`evals/refund-eligible.yaml` `agent: Support Pilot` matches the agent's `name` in `support-pilot.yaml`. The `expected.tool_calls` list only the deterministic outcome calls (`set_state_path`, `transfer_to_team`) — the FAQ-consultation step lives in `evaluator_instructions` instead, because the agent may reach `refunds.md` with `list_files` first or straight with `read_file`, so the exact call shape can't be statically asserted. All four tools are still declared in the agent's `tools.native` and `tools.delegation`; the eval just doesn't pin their exact call shape. The `expected` response and the agent's actual response (text + tool calls) are compared automatically; the `evaluator_instructions` only layer on the FAQ-consultation criterion that can't be statically asserted, as extra guidance for the hub's `message_evaluator` agent (a separate background-role agent, not shown here — see `references/agents/roles-and-settings.md`).

## What is intentionally NOT in this example
- **`hub_id`, `hub_environment`, per-entity `id`** — set by `wayai pull`. Never author them. New hubs ship without these fields; they appear on the first pull after `push`. **One exception — followup `id`:** it is the only per-entity id the server never assigns (the web editor mints one for followups it creates; `wayai pull` only echoes an id that already exists). Author it by hand on any `before_event` an `inactivity_after_before_event` followup links to via `after_followup_id` — the link has nothing else to name. See [`references/kanban.md`](../kanban.md#followups).
- **Channels other than `app`** — the `app` channel auto-creates with the hub. WhatsApp / Instagram / Email / Telegram / API ([API Channel](../connections.md#api-channel)) require channel connections set up via the UI (OAuth) or by adding a Channel-type entry to `connections:` (API-key channels). See `references/connections.md`.
- **Custom tools, `composed_tools`, `response_format`, MCP tools, automations, scheduling, branched preview hubs.** Each has a dedicated reference — load them when the user's hub requires them.
- **Multiple agents (specialist, advisor, copilot, evaluators).** This example has one pilot. Multi-agent patterns are covered in `references/agents/roles-and-settings.md` (`Delegation Flow`, `Role Reference`).

## When to consult this file
- **State 8 of cold-start** — generating a new hub from a user's description. Read the README once for wiring, then the per-domain refs for the specific shapes you need.
- **When unsure how two entities reference each other** — e.g. "how does an agent read the organization's documents?", "what's the right placeholder for state?". The cross-reference section above is the answer.
- **After producing a hub that doesn't behave as expected** — check this file's invariants (slug must match, scope+name must match, a `skills/` path must name the skill and the file's full path, etc.) before debugging deeper.
