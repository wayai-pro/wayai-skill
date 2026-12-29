# `hub.yaml` and agent YAML shapes

The annotated shapes of a hub folder's `hub.yaml` and `agents/<slug>.yaml`. Plain paths in their comments (`references/…`) are from the skill's folder; section names without a file ("see Skills") are sections of SKILL.md.

## Table of Contents
- [`hub.yaml` Shape](#hubyaml-shape)
- [`agents/<slug>.yaml` Shape](#agentsslugyaml-shape)
- [Hub settings](#hub-settings)
- [Teams](#teams)

## `hub.yaml` Shape

```yaml
version: 1
hub_id: "abc-123-def"           # set by `wayai pull` — do not edit
hub_environment: preview         # set by `wayai pull` — do not edit
preview_label: experiment-a      # server-owned, set by `wayai pull` — do not edit (only on previews; sets the hub folder's `--<label>` suffix). Editing here is IGNORED on push (push warns); change it with `wayai relabel <label>` / `--clear`, or set it at creation with `wayai create --label` / `wayai replicate --label` / `wayai push --label`

hub:
  name: Customer Support
  # description: Handles refunds, order status, and billing questions   # optional, human-facing
  hub_type: chat                 # chat | task
  ai_mode: pilot+copilot         # pilot | copilot | pilot+copilot | turned_off
  timezone: America/New_York
  non_app_permission: everyone
  # tags: [retail, vip]          # org tag slug names (create in UI first); gate which org credentials this hub can resolve. Omit to leave unchanged; [] clears; only an org admin may change them. See references/connections.md#organization-tags
  # auto_close_inactive_days: 7  # force-close a conversation after N days of inactivity (see Hub settings below)
  # conversation_retention_days: 7  # keep an ended conversation's DO alive N days for post-hoc `annotate` (see Hub settings below)
  # display_names: { en: Customer Support, pt: Atendimento ao Cliente, es: Atención al Cliente }   # end-user name per app language (see Hub settings below)
  # welcome_messages: { en: "Hi! How can I help?", pt: "Olá! Como posso ajudar?", es: "¡Hola! ¿Cómo puedo ayudar?" }
  # starter_questions: { en: ["Where is my order?"], pt: ["Onde está meu pedido?"], es: ["¿Dónde está mi pedido?"] }   # up to 4 per language
  # end_user_daily_message_limit: 50   # messages one end user may send in the app per 24 hours; null removes it (see Hub settings below)
  # reaction_turns: always       # an end user's emoji reaction may start the agent's reply; the default is never (see Hub settings below)
  # sandbox_internet_hub_data: true   # hub data may be copied into a code sandbox with internet access; the default is false (see Hub settings below)
  kanban_statuses:               # full field specs + constraints: references/kanban.md
    - slug: new
      name: New
      order: 0
      color: "#22c55e"
      isInitialStatus: true
      allowed_next_statuses: [in_progress, waiting_for_customer, resolved]
    - slug: in_progress
      name: In Progress
      order: 1
      color: "#3b82f6"
      triggersAgentResponse: true   # transition fires an agent turn; can carry additional_context_schema + additional_instructions (see references/kanban.md)
      allowed_next_statuses: [waiting_for_customer, resolved]
    - slug: waiting_for_customer
      name: Waiting for Customer
      order: 2
      color: "#f59e0b"
      allowed_next_statuses: [resolved]
      followups:
        - order: 0
          type: inactivity
          threshold: 30
          timeUnit: minutes
          instructions: "Hi! Just checking in — do you still need help?"
    - slug: resolved
      name: Resolved
      order: 3
      color: "#ef4444"
      isTerminalStatus: true         # at most one terminal status per hub
      outcomes:                      # terminal-transition policy; selected slug → data.meta.outcome
        - { slug: resolved, name: Resolved, color: "#22c55e", from_statuses: [in_progress, waiting_for_customer] }
        - { slug: canceled, name: Canceled, color: "#ef4444" }
        - { slug: abandoned, name: Abandoned, color: "#a0aec0" }

states:
  - id: "state-uuid-789"          # set by pull
    slug: order_tracking           # immutable identifier; auto-derived from name if omitted
    name: order_tracking
    scope: conversation            # conversation | user
    description: Tracks current order
    json_schema:
      type: object
      properties:
        order_id: { type: string }
        status: { type: string, enum: [pending, shipped, delivered] }
    initial_value: { status: pending }  # must validate against json_schema

connections:
  - name: anthropic
    type: Agent
    service: Anthropic
    # sync_credentials_to_production: true   # default; false keeps production's credential separate (set it via `wayai set-connection-credential`). See references/connections.md#credential-propagation-to-production-sync_credentials_to_production
  - name: my-api-connection           # a push creates it without its key, which is entered on the connection (`wayai set-connection-credential`)
    type: Tool
    service: REST API
    authentication_type: api_key
    base_url: https://api.example.com   # Its credential is only sent to this origin: required for custom tools while it holds one
  - name: elevenlabs-tts
    type: TTS
    service: ElevenLabs TTS
    settings:            # Per-connection params (voice/model/language, etc.); keys = connector_settings_schema. See references/connections.md
      voiceId: pNInz6obpgDQGcFmaJgB
      modelId: eleven_multilingual_v2
```

`hub.yaml` also holds `skills:`, `automations:`, `contact_lists:`, `approval_rules:`, `approval_types:` (with the setting `free_form_asks:`) and, on a task hub, `route_accepts:` blocks. See the per-domain references for full schemas ([approvals.md](approvals.md) for `approval_rules:` and `approval_types:`, [automations.md](automations.md#accepting-another-hubs-automations-route_accepts) for `route_accepts:`).

## `agents/<slug>.yaml` Shape

```yaml
id: "agent-uuid-123"               # set by pull
name: Pilot Agent
role: pilot
connection: anthropic              # connection display name
# own_plan_evals:                  # only on a "Your own AI plan" connection: {connection, settings}, what its evals run on (see references/own-ai-plan.md#evals)
# instructions resolved by convention from agents/<slug>.md
# additional_context_template:     # per-turn context, emitted as an <additional_context> tag on the last user message (same {{...}} syntax as instructions). Put high-churn placeholders ({{now()}}, {{state()}}) HERE, not in instructions, to keep the system prompt cache-stable (see references/agents/instructions.md#additional-context-cache-friendly)
# response_format:                 # {schema_name, schema_json} — force structured JSON output instead of free text (see references/agents/roles-and-settings.md#response-format-structured-output)
# enabled: true                    # default; omitted
# include_message_timestamps: false  # default; when true, appends [timestamp, weekday, daypart] to user messages
# access_values:                  # this agent's access values per dimension ({class: {read: [7A, 7B], write: [7A]}}), and optionally every person's records ($person: {read: ['*'], write: ['*']}, never on a customer-facing role: the roles are in references/bases/access.md); omitted keeps them, null clears them (narrows nothing); needs hub:admin; with code_execution_enabled, sandbox_scope must be agent (see references/bases/access.md)
# previous_conversations_count: 3  # off by default (max 20); this user's N most recent ended conversations, prepended to the FIRST user message and frozen at the first agent turn that uses it. Foreground roles only; `0` clears it (omitting the key on update leaves it as-is); summaries come from the conversation_evaluator (see references/agents/roles-and-settings.md#previous-conversations-context)
settings:
  model: claude-sonnet-5-5
  max_tokens: 4096
  # temperature (only sampling knob): Sonnet 5+ / Haiku 5.5 / Opus 4.7+ / Fable strip a non-default value — set it only on Opus 4.6 / Sonnet 4.6 & older
  # reasoning per provider: Anthropic thinking_enabled + effort · OpenAI/OpenRouter/xAI reasoning_effort · Gemini reasoning_level (see roles-and-settings.md)
  # file_handling_mode: no longer changes what the model receives (earlier files are always announced by path, never re-attached); metadata_only still auto-enables read_file, unless the agent holds it disabled. max_attachment_size_mb is inert (see roles-and-settings.md#file-handling-all-llm-connectors)
  # max_tool_rounds: 10              # default (25 where run_script is offered); rounds of tool calls one turn may make, 1 to 50 (see roles-and-settings.md#tool-rounds-per-turn-all-llm-connectors)
  # allowed_providers: [deepinfra]   # OpenRouter only; which of its providers may serve the agent, beside ignored_providers, deny_data_collection and zdr (see roles-and-settings.md#openrouter-providers-openrouter-only)
  # deliver_preamble: true           # default; pre-tool "let me check…" text is delivered as its own message (voice: own TTS clip; ignored on email). false = only the final reply (see roles-and-settings.md#pre-tool-preamble-delivery-all-llm-connectors)
  # copilot_trigger: every_message   # copilot-track only; on_demand suppresses the automatic per-message suggestion — the team pulls one via the "Suggest reply" button (cost/noise lever; see roles-and-settings.md)
tools:
  native:
    - update_kanban_status
    - get_state
    - { name: update_state, callable_from_code: true }   # a script (run_script) may call it: agents/native-tools.md#who-may-call-a-tool-from-code
  delegation:
    - type: agent
      tool: transfer_to_agent
      target: Specialist - Billing
    - type: team
      tool: transfer_to_team
      target: Tier 2 Support
    # Ask a team a question; its answer is information, never an approval (agents/native-tools.md#ask_team).
    - type: team
      tool: ask_team
      target: Finance
      options: [Approve, Decline]   # optional; also deadline_hours, end_turn
    # Hub-as-agent: hand a self-contained request to ANOTHER hub in this org.
    # `target` is a PRODUCTION (published) hub name. context_boundary is required
    # reading — see references/agents/native-tools.md#delegate_to_hub.
    - type: hub
      tool: delegate_to_hub
      target: Billing Hub
      context_boundary: summary   # instruction | summary | transcript
  custom:
    - name: check_order_status
      description: Check order status by email
      method: post
      path: /api/orders/status
      body_format: json
      connection: my-api-connection
      config:
        name: check_order_status
        description: Check order status by email
        parameters:
          type: object
          properties:
            email: { type: string, description: Customer email }
          required: [email]
skills:
  - name: Order Management         # links a hub skill by name (see Skills)
    skill_id: "skill-uuid"         # set by pull
    priority: 0
```

For full agent options (settings per connector, `additional_context_template`, `response_format`, file handling, native tool params, custom tool fields, `composed_tools`, placeholders), see [`references/agents/`](agents/).

**Functions** (`functions/<slug>.yaml` + `.md`, and an agent's `tools.functions`): see [`references/functions.md`](functions.md).

**Automations an agent may start** (an agent's `tools.automations`, each naming the automation and the team a held start waits for): see [`references/automations.md`](automations.md#an-agent-that-starts-an-automation).

**Evaluation variables** — `conversation_evaluator` / `message_evaluator` agents carry an `evaluation_variables` list (the structured fields they emit per conversation/message, which become `data.variables.*` in Analytics), round-tripped via pull/push. See [`references/agents/roles-and-settings.md`](agents/roles-and-settings.md#evaluation-variables). A `monitor` declares the fields its `flag_conditions` and `rules` read in the same list; those feed its conditions only, never Analytics ([Monitor Configuration](agents/roles-and-settings.md#monitor-configuration-monitor-only)).

## Hub settings

Each is a key under `hub:` in `hub.yaml`. Leaving a key out keeps the hub's current value: deleting a line never resets it to its default, so write the default to go back (`non_app_permission: everyone`). `description` is the exception: leaving it out clears it.

| Setting | Values | Default | Description |
|---------|--------|---------|-------------|
| `non_app_permission` | `everyone`, `require_permission`, `not_allowed` | `everyone` | Who can reach hub via external channels |
| `timezone` | IANA timezone | — | For scheduling and display |
| `language` | `en`, `pt`, `es` | `en` | Language for hub-sent text (e.g. the pending-access notice on `require_permission` channels) |
| `access_approval_role` | `admin`, `team` | `admin` | Who may approve/block a pending contact: hub admins only, or also support team members |
| `access_request_message` | string | — | Optional override for the "your access is pending approval" auto-reply (else a localized default by `language`) |
| `display_names` | map of `en` / `pt` / `es` → string (≤120 chars) | — | The hub's name as its end users see it, per app language. Team and admin views keep `name` |
| `welcome_messages` | map of `en` / `pt` / `es` → string (≤1000 chars) | — | The greeting an end user sees before their first message, per app language |
| `starter_questions` | map of `en` / `pt` / `es` → list of up to 4 strings (≤120 chars each) | — | Suggested first messages an end user can tap to send, per app language |
| `auto_close_inactive_days` | `1`–`180` | `7` | Days of inactivity (no user/team message) before a conversation is force-closed. Every hub has one. A task an automation opened for an item it handed to a team (`hand_off`, [automations](automations.md)) is never force-closed |
| `conversation_retention_days` | `1`–`30` | `7` | Days an ended conversation is kept for post-hoc `annotate` — and an eval call's page ([evals.md → Call evals](evals.md#call-evals-voice-calls)) — before cleanup (archival still happens at close) |
| `ended_index_retention_days` | `1`–`730` | `365` | Days an ended conversation stays in the Ended tab, and how far back `{{previous_conversations(N)}}` reaches. Past it, the conversation is listed under Archived while its archive is kept |
| `eval_retention_days` | `0`–`3650`, or `null` | platform default (90) | Days a finished eval session (its runs, results and eval conversations) is kept before retirement. `0` keeps sessions forever. **Omitting the field leaves the current value unchanged** — write `eval_retention_days: null` to clear an override and go back to the platform default. Retirement deletes transcripts permanently — eval scores in Analytics are kept until the hub's storage retention ends |
| `end_user_daily_message_limit` | `1`–`10000`, or `null` | no limit | Messages one end user may send the hub in the WayAI app in a 24-hour window, which starts with their first counted message. Past it, their sends are refused until the window ends, and the app tells them why. Only end users are counted — never your team's messages, nor your organization's members or the hub's admins. Other channels are not limited. An emoji reaction in the app that may start the agent's reply (`reaction_turns`) counts as a message, given back when the reaction starts no turn (a turn that starts and is then dropped, or ends with no reply, keeps it); past the limit the reaction is still shown but starts none. **Omitting the field leaves the current value unchanged**; `null` removes the limit |
| `reaction_turns` | `always`, `never` | `never` | Whether an end user's emoji reaction on a message may start the agent's reply, on WhatsApp, Instagram, Telegram and the WayAI app. `always`: a reaction may, on a conversation the agent is answering with its own model (not a hosted agent, nor one running on a person's own AI plan), on WhatsApp and Instagram within 24 hours of the end user's last message, at most twice on one message (a platform limit) and never twice for one emoji; never on the end user's own message, nor while another reply is running or an end user's message waits for its answer. `never`: a reaction only shows on its message, and the agent sees it on its next reply either way. A reaction's reply bills as a turn, even when a `user_message` monitor, which judges it as any end-user message, ends it without a reply (`end_without_reply`, [`agents/roles-and-settings.md`](agents/roles-and-settings.md#rules-and-fallback)). pull writes the field only when it is `always`. Being rolled out: until it reaches your hub, a reaction starts no reply under either value |
| `sandbox_internet_hub_data` | `true`, `false` | `false` | "Allow hub data in sandboxes with internet access": whether documents of a base, results files of lists, what scripts save, and files made in a sandbox that held any of these may enter a code sandbox whose `sandbox_network` is `allowlist` or `web`. It does not cover what a tool opened with `callable_from_sandbox` answers a program there. Turned on, code in such a sandbox could send that data out of WayAI; `wayai push` and `wayai diff` warn of it. What is refused while it is off: [`agents/roles-and-settings.md`](agents/roles-and-settings.md#hub-data-and-the-internet). **Omitting the field leaves the current value unchanged**; `false` turns it off |

**End-user presentation** (`display_names`, `welcome_messages`, `starter_questions`): each viewer gets the entry for their app language, else the hub's `language`, else any language the map holds — so set every language your end users use, or a missing one shows another language's entry; the name falls back to `name` only when `display_names` is empty. Locales other than `en`, `pt` and `es` are refused. Omitting a map leaves it unchanged; `null` or `{}` clears it. They change only what end users see in the app: the agent's instructions, `name` and the `ai_*` notices are not translated by them. The web and mobile apps show the name on the end user's Chat list (search finds either name) and thread header, and the welcome and starter questions on a thread with no message yet; tapping a question sends it as the first message. Support, Kanban and every team or admin view keep `name`. Hub admins can also edit all three per language in the web app's hub settings (Overview → End-user presentation).

**Contact access control** — with `non_app_permission: require_permission`, unknown channel contacts are held `pending` (localized auto-reply, overridable via `access_request_message`) until approved/blocked by the role in `access_approval_role`.

## Teams

People entities (hub users, team members, hub admins) are managed in the app, on the hub's Users tab, never in YAML. A team's own settings, not its members, also appear in `hub.yaml` under `teams:`, which `wayai pull` writes. A file with no `teams:` key (or a key with no value) leaves the hub's teams and their members as they are. `teams: []` deletes every team and everyone's membership, except a team that an [approval rule or type](approvals.md), an automation's `hand_off` or `hand_to_team` ([automations](automations.md)), a `route_accepts:` entry's `receive_team`, or an agent's `tools.automations` the push keeps names, which is not deleted, and the push says so (point the rule or type at another team, or remove it, in the same push; remove the automation in the same push, or point its `hand_off` or `hand_to_team` at another team in a push before; name another team in that agent's `tools.automations`, or remove the start, in a push before); when no team is left, the hub gets a new, empty Support team, again on each push of it. `wayai diff` and `wayai push` list a team the list adds, changes or deletes, by name, and a change to the list alone is pushed. A push never deletes a team a list of entries leaves out: it keeps it and its members and warns, naming it — remove a single team in the Users tab. A team renamed in the file keeps its row only when its entry carries the team's `id`, as `wayai pull` writes it; renamed with no `id`, the push creates a team of the new name and keeps the old one.

Team members are grouped into **Teams** (e.g. "Tier 2 Support") that `transfer_to_team` targets by name, and an AI handoff reaches only that team — a push is refused when `target` names a team neither the hub nor the file's `teams:` holds.

### Organization teams

An organization's admins can keep a team once, as an **organization team** (a name, the people's email addresses, and the hub tags it is offered to), and link hub teams to it. A linked hub team copies the organization team's members, and keeps copying them as the admins add or remove people: its members are changed in the organization team, never in the hub, and the hub's Users tab shows them as copied.

- **Who keeps the teams, and where.** The organization's owners and admins, in the web app: `https://app.wayai.pro/settings/organizations/<org_id>/teams`. There they create a team (its name, the hub tags it is offered to, and **Production hubs only**, the default, or **Production and preview hubs**), add and remove people by email address, set each person's access values, see the hub teams linked to it, and delete it, with two-step verification where the organization asks for it. Creating or editing an organization team cannot be done from the CLI or with an API token.
- **Where a link is set.** On a preview hub only, with the same two-step verification as any change to its teams. In the web app, on the hub's Teams screen (`https://app.wayai.pro/settings/organizations/<org_id>/hubs/<hub_id>/users?subtab=teams`), an owner or admin of the organization links a hub team, and anyone who may change the hub's teams ends a link; production shows its links read-only. The CLI sets no link. The WayAI API does, with an API token that may write the hub (`PUT /api/setup/hubs/{hub_id}/teams/{team_id}/org-team` with `{"org_team_id": …}`, or `null` to end the link). One hub team links to at most one organization team, and an organization team to at most 50 hub teams. Ending the link removes the copied members from the hub team.
- **What is refused.** An organization team offered to other hub tags than the hub's, or one the organization does not hold. A hub team that already has members of its own: remove them first, since a link never removes people added by hand.
- **Publishing.** A publish or sync carries each team's link to production, as it carries the team. That admits every member of the organization team to the team's production conversations, so the publish lists each link it adds, changes or ends, with the organization team's name and member count, before anything is written (`wayai publish` prints it under "Organization team links"). A sync is refused, before it changes anything, when a production team that would be linked has members of its own; remove them from the production team, then sync again. A linked team is not deleted on production by hand: delete it on the preview, then publish.
- **When a link ends by itself.** A link ends, and the hub team's copied members are removed, when the organization team's tags no longer include one of the hub's tags, when the hub's tags change so that none of the team's remain (a push of `hub.tags` included), and when the organization team is deleted; the hub team stays, with no members, ready to be linked again. An organization team offered to production hubs only keeps its link on a preview, with no copied members there, so a publish still carries the link to production. A person who leaves the organization leaves every organization team, and every hub team copying it; a deleted account leaves every organization team copied into a hub it was on.
- **Access values.** Each member's access values are set once in the organization team and carried by every linked hub team ([who sets each layer](bases/access.md#who-sets-each-layer)).
- **Apps.** An organization team can also open the organization's [apps](pages.md#apps), with no hub and no link: an owner or admin adds it to either side of an app.
- **People who are not members of the organization.** An address with no WayAI account, or whose account is not a member of the organization, is listed without an account and gets one invitation per organization, however many of its teams list the address; until its person accepts, it is copied into each linked hub team as a member with no account, which gives nobody access. Signing up, or signing in with that address, gives the account every organization team place the address holds, and the copies in each linked hub follow. Removing the address from the organization's last team that lists it, or deleting that team, cancels the invitation.
