# Agent Roles & Settings

Deep reference for choosing an agent role, structuring delegation, and configuring connector-specific settings. The shapes of `agents/<slug>.yaml` and the basics of agent fields are covered in `SKILL.md` and [`hub-and-agent-yaml.md`](../hub-and-agent-yaml.md#agentsslugyaml-shape) — this file goes beneath that surface.

## Table of Contents
- [Role Tracks](#role-tracks)
- [Role Reference](#role-reference)
- [Choosing a Role](#choosing-a-role)
- [Delegation Flow](#delegation-flow)
- [Agent Settings](#agent-settings)
- [Per-Connector `settings`](#per-connector-settings)
- [Response Format (Structured Output)](#response-format-structured-output)
- [Evaluation Variables](#evaluation-variables)
- [Summarizer (`summarizer` only)](#summarizer-summarizer-only)
- [Voice Agent (`pilot_voice` only)](#voice-agent-pilot_voice-only)
- [Monitor Configuration (`monitor` only)](#monitor-configuration-monitor-only)
- [`enabled` Behavior](#enabled-behavior)
- [`include_message_timestamps` Behavior](#include_message_timestamps-behavior)

---

## Role Tracks

WayAI agents operate on three tracks. The conversation's `current_responder_type` (`agent` | `team` | `system`) plus the hub's `ai_mode` (`pilot` | `copilot` | `pilot+copilot` | `turned_off`) determine which track is active for a given message.

| Track | Active When | Roles |
|-------|-------------|-------|
| **Pilot** | AI talks to the end user | `pilot`, `pilot_specialist`, `pilot_advisor` |
| **Copilot** | AI suggests responses to the team | `copilot`, `copilot_specialist`, `copilot_advisor` |
| **Background** | Always (no message routing) | `monitor`, `conversation_evaluator`, `message_evaluator`, `summarizer` |
| **On-demand** | Only when explicitly consulted | `consultant` |

The Pilot agent's response is delivered through the channel; the Copilot agent's response surfaces in the team UI as a suggestion (no channel delivery). The `consultant` role is track-independent but foreground: it runs only when people (or agents) consult it in visible threads, and its turns bill as normal operations.

### AI modes and the conversation

Hub-level `ai_mode` sets what the AI does:

| Mode | Behavior |
|------|----------|
| `pilot` | AI handles end users autonomously |
| `copilot` | AI suggests responses to the support team (no channel delivery) |
| `pilot+copilot` | Switches dynamically based on who currently responds |
| `turned_off` | AI disabled; humans only |

`copilot` and `pilot+copilot` need an enabled `copilot` agent. Without one, **Suggest reply** is hidden, and the hub's settings and `wayai push` warn; nothing is refused, so the agent can be added after the mode.

A **conversation** is the runtime session between an end user and the hub (config entities define behavior; conversations and messages are what they act on):

- `conversation_status`: `agent` (AI handles it) | `team` (human team handles it) | `ended` (closed + archived)
- Status selects the active agent **track**: status `agent` → **Pilot** track replies to the end user through the channel; status `team` (with `copilot`/`pilot+copilot` mode) → **Copilot** track drafts suggestions the team sees in `/support`
- Track switches: the `transfer_to_team` tool (agent → team) or a handback (team → agent): a team member's in the support UI, or on a preview hub `wayai conversations <id> handback`. `transfer_to_agent`/`consult_agent` move between agents *within* a track
- Close paths: the agent's `close_conversation` tool, transitioning into an `isTerminalStatus` kanban status (any surface — agent or harness tool, team drag-drop, REST), the team UI, [`send_back`](native-tools.md#send_back) or **Send back** on a task another hub sent, **Send to…** on one that came back, on a preview hub `wayai conversations <id> close`, or the hub's `auto_close_inactive_days`. Ended conversations are archived and listed in the Ended tab; within `conversation_retention_days` they still accept post-hoc `wayai conversations <id> annotate`

Kanban status is orthogonal to all of this: it tracks *workflow stage* (custom slugs like `qualified`), not who is responding.

`pilot_voice` is the voice of live calls (see [`../calls.md`](../calls.md)). It speaks on the pilot track's behalf, but it is not a responder: no text turn, eval run or transfer ever runs it, and the hub's pilot answers every question it hands over. See [Voice Agent](#voice-agent-pilot_voice-only).

---

## Role Reference

| Role | Per Hub | Receives Conversation | Returns Control | Notes |
|------|---------|-----------------------|-----------------|-------|
| `pilot` | 1 | Yes (primary on Pilot track) | n/a | Main AI agent for end users; also a valid `transfer_to_agent` target — a specialist can route back to it (hub-and-spoke router) |
| `copilot` | 1 | Yes (primary on Copilot track) | n/a | Main AI assistant for the support team; also a valid `transfer_to_agent` target |
| `pilot_specialist` | Multiple | Yes (full transfer) | No | Domain expert; receives `transfer_to_agent` |
| `copilot_specialist` | Multiple | Yes (full transfer) | No | Copilot-track specialist |
| `pilot_advisor` | 1 | No (advisory only) | Yes (back to caller) | Receives `consult_agent`; runs once and returns |
| `copilot_advisor` | 1 | No (advisory only) | Yes (back to caller) | Copilot-track advisor |
| `monitor` | 1 per firing trigger | No (silent observer) | n/a | Excluded from message routing. At most one ENABLED monitor on each trigger except `manual`, `automation_fire` and `automation_item`, which take any number — see [One enabled monitor per trigger](#one-enabled-monitor-per-trigger) |
| `conversation_evaluator` | 1 | No (async) | n/a | Scores entire conversation after close. A push never deletes one its file does not name, and that one keeps its connection, its tools' connections and its skill links |
| `message_evaluator` | 1 | No (async) | n/a | Scores each message. A push never deletes one its file does not name, and that one keeps its connection, its tools' connections and its skill links |
| `summarizer` | 1 | No (async post-turn) | n/a | Auto-provisioned with the first pilot/copilot, on its connection — not when that is a hosted agent connection, where a summarizer never runs (add one on a model connection); rolling `conversation_summary` state (see [Summarizer](#summarizer-summarizer-only)). A push never deletes one its file does not name: set `enabled: false` to turn it off |
| `consultant` | Multiple | No (consulted on demand) | n/a | Track-independent; consulted by people (and agents) in visible consult threads. **An advisor advises an AI mid-turn and is invisible; a consultant is consulted by people (and agents) in visible threads.** Never a track responder and never a `transfer_to_agent`/`consult_agent` target. The support team consults one by tagging it in the support composer ([support-inbox.md](../support-inbox.md#consulting-a-consultant)) |
| `pilot_voice` | Multiple (one answers calls) | No (the voice of live calls) | n/a | Talks with the caller on a live voice call and, as its instructions tell it, hands questions to the conversation's pilot-track agent. Binds only a Realtime connection. Never a text responder, eval responder or delegation target. Calls use the earliest-created enabled one on a usable connection — see [Voice Agent](#voice-agent-pilot_voice-only) |

Background roles (`monitor`, evaluators, `summarizer`), `consultant` and `pilot_voice` are excluded from delegation flows — they cannot be the target of `transfer_to_agent` or `consult_agent`.

**`transfer_to_agent` targets any agent on the same track** — the entry `pilot`/`copilot` *or* a `*_specialist` (status `agent` → pilot track; status `team` → copilot track). Targeting the entry pilot enables the **hub-and-spoke router** pattern: the pilot dispatches to specialists, and a specialist can transfer back to the pilot to re-dispatch a request that belongs to a different domain. Cross-track agents and advisor/background roles are never transfer targets. (Within one turn an agent can't be delegated back to an agent already in the chain — the reinvoke cycle guard bounds ping-pong; across turns, re-routing is unrestricted.)

---

## Choosing a Role

| You want… | Use |
|-----------|-----|
| Single AI handling all end users autonomously | `pilot` only |
| AI helping a human team write replies (no channel delivery) | `copilot` only |
| AI handles end users; team can take over and AI shifts to suggesting | `pilot+copilot` mode + `pilot` + `copilot` |
| A specialized handler for billing / refunds / specific intents | Add a `pilot_specialist` (or `copilot_specialist`); transfer to it |
| A domain expert that answers a question and hands back | Add a `pilot_advisor` (or `copilot_advisor`); consult it |
| A dispatcher that routes to domain specialists and re-dispatches | `pilot` as the entry router + `pilot_specialist`s; a specialist transfers back to the `pilot` to re-route a cross-domain request |
| Conversation quality scoring | `conversation_evaluator` and/or `message_evaluator` |
| Silent monitoring/logging | `monitor` |
| A domain expert your support team (or agents) consult in visible threads | Add a `consultant` |
| Live AI voice calls on a chat hub | Add a `pilot_voice` agent on a Realtime connection; the `pilot` still answers — see [`../calls.md`](../calls.md) |

---

## Delegation Flow

Three delegation patterns, all expressed as native tools assigned to the calling agent. The routing effect is only half the story — the harness handles each tool's **return** differently, and that dictates **who writes the next user-facing message**. Your agent instructions must match, or the user sees a redundant message or none at all.

| Tool | Tool result | Who writes the next user-facing message | Prompt rule |
|------|-------------|-----------------------------------------|-------------|
| `transfer_to_agent` | **Skipped** — the harness does not give the caller a reply turn; it reinvokes the target in the same turn | The **target specialist** (immediately) | Call it **silently** — no message at all |
| `consult_agent` | **Returns to the caller** | The **caller** (advisor output is internal) | Use the advice, then reply normally |
| `transfer_to_team` | **Returns to the caller** | The **caller** (one final confirmation) | Call it, **then confirm** — never pre-announce |

**`transfer_to_agent`** — full transfer to a specialist. The harness **skips the tool return to the caller** and **reinvokes the target agent immediately in the same turn**; the specialist produces the next user-facing message. The conversation then stays with the specialist until it transfers back or ends — the user does **not** need to send another message for the specialist to engage.

- **Prompt rule:** call it **silently** — no user-facing text. Any text the caller emits alongside the call **is delivered** to the user, and the specialist then replies in the same turn, so a pre-announcement ("I'll forward you to…") lands as a redundant message in front of the specialist's response. (The harness only skips the caller's *post-result* reply turn — it never reinvokes the caller after the transfer — but that turn is not where a pre-announcement lives.)
- **In evals:** a `transfer_to_agent` scenario is scored as the **complete handoff** — the specialist's continuation, not the intermediate transfer turn (the transfer call + the specialist's final reply). See [`../evals.md`](../evals.md) → "Delegation evals".

```yaml
tools:
  delegation:
    - type: agent
      tool: transfer_to_agent
      target: Specialist - Billing      # display name of the target agent
```

**`consult_agent`** — one-shot advisory. The advisor runs once with the question, **its result returns to the caller**, and control stays with the caller agent, which writes the next user-facing message. The user does not see the advisor's output directly.

```yaml
tools:
  delegation:
    - type: agent
      tool: consult_agent
      target: Compliance Advisor
```

**`transfer_to_team`** — agent-to-team handoff. Switches the conversation's `current_responder_type` to `team` (with `ai_mode: pilot+copilot`, the active track shifts Pilot → Copilot). Unlike `transfer_to_agent`, **the tool result returns to the calling agent** — so the caller writes the next user-facing message itself. The conversation lands, unclaimed, on one team: the delegation's `target`, or on a hub whose `support_model` is `account`, the end user's own team. On a conversation-based hub with a default team, a call whose team cannot hold it stays on the team it is on (the default team until someone transfers it), else goes to the default team, and to the queue only when nobody on either can answer. Only that team's members and hub admins on no team then see it and are notified. A team that has been deleted, or that has no enabled member who has joined, cannot hold it, so it goes to the hub's unassigned queue, which every team sees; so does anything still unclaimed on a team when its last such member leaves. A copilot's call, made with the conversation already on the team track, stays on the team only if the conversation is already on that team's list; otherwise it goes to that queue too, except on an account-mode hub, where it stays on the list it is on while someone on that team can answer, and on a hub with a default team, where it stays on the list it is on, else goes to the default team, and to the queue only when nobody on either can answer. The tool's result names where it landed, whichever `team_name` the call passed, so have the agent tell the end user from the result.

- **Prompt rule:** call the tool, **then confirm** to the user ("You're now with our team — someone will help you shortly."). Do **not** pre-announce before the call.

```yaml
tools:
  delegation:
    - type: team
      tool: transfer_to_team
      target: Tier 2 Support
```

> **Limbo footgun.** The two transfer tools have *opposite* announcement rules. Pre-announcing a `transfer_to_agent` adds a redundant "I'll forward you" before the specialist's immediate reply. Pre-announcing a `transfer_to_team` — then staying silent because the agent "already said it" — leaves the user in limbo: the team has been notified, but the user never gets a closing confirmation. Rule of thumb: **`transfer_to_agent` → say nothing; `transfer_to_team` → say it *after*.**

See [native-tools.md](native-tools.md) for the full parameter list.

### Handoff context engineering

When a conversation changes hands — `transfer_to_agent` or `transfer_to_team` — whoever resumes rebuilds history from scratch, where **every prior agent's turns appear as undifferentiated `assistant` messages** and the human team's turns appear unattributed (the model can't tell which turns it authored vs. inherited). The runtime closes that gap automatically — author your agents to cooperate with it:

- **The runtime persists a durable custody marker** (`This conversation was handed off from X to Y.`) on each `transfer_to_agent` and `transfer_to_team`, and delivers a **one-time continuation note** to a receiving *agent's* first turn (agent→agent only — a team handoff has no AI receiver to brief). You don't write these — so **don't** put "you were just transferred this conversation" framing in an agent's instructions; it's handled and would double up.
- **Always open each agent's instructions with its identity** — `You are <Agent Name>, the <role/purpose>…`. The runtime reinforces identity at the handoff moment, but the system prompt is the strongest signal and the only one present on every steady-state turn; the custody marker ("…to Y") only lands if the agent knows it *is* Y.
- **A specialist must do work, not bounce.** The runtime **blocks** delegating back to any agent that already held the conversation earlier in the same turn (A→B→A and longer revisits) — the transfer is refused with an error telling the agent to complete the task, transfer to a *different* agent, or return control to the user. So don't write a `*_specialist` whose instructions reflexively hand the conversation back to its delegator; it'll just hit the guard. (The chain resets each user turn, so re-routing to an earlier agent on a *later* turn is fine.)

---

## Agent Settings

Top-level `agents/<slug>.yaml` fields that affect agent behavior (independent of the LLM `settings` block):

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `true` | Whether the agent is active for new conversations, transfers, and consultations. Disabled agents are skipped during routing |
| `include_message_timestamps` | boolean | `false` | When `true`, appends `[2026-04-30 14:30:00 (America/New_York), Thursday, afternoon]` to user messages (same line, after the content) in the LLM history. Useful when temporal context affects responses |
| `response_format` | object | omitted (text) | Structured output. When set: `{ schema_name: "...", schema_json: {...} }` (both required). Omit for plain text. An evaluator keeps the schema it has when its entry omits the key, unless the entry names a decisions model, which must name its schema too; `response_format: null` clears it |
| `connection` | string | required | Display name of the agent's `Agent` connection (LLM provider). A hosted agent connection (`Claude Agent (Managed)`) serves only a `pilot`, a `copilot` or their specialists; every other role — the advisors, the evaluators, `monitor`, `summarizer`, `consultant` — takes a model connection, as its own or in an experiment arm. Every surface refuses otherwise (`A hosted agent connection serves only a pilot, a copilot or their specialists: an agent of any other role runs only on a native model connection`). An agent of such a role that a hub held on a hosted agent connection before the rule was left with no connection, its other settings kept: like any agent of these roles without a connection, it is refused before it runs, and runs again once it has a model connection. A pull writes `connection: null` for an agent with no connection, and that file pushes back unchanged: a push leaves a stored agent's connection as it is and creates a new agent with none, so a push cannot remove an agent's connection. A file with no `connection` key is refused, naming the agent, before anything is written |
| `settings` | object | varies | Connector-specific settings (model, temperature, max_tokens, etc.) — see [Per-Connector `settings`](#per-connector-settings) |

Default omission: `enabled: true` is omitted in pulled YAML. `include_message_timestamps: false` is omitted. `response_format` is omitted when the agent is text-only.

---

## Per-Connector `settings`

The `settings` block under each agent is connector-specific — it mirrors the `agent_settings_schema` declared by the connector. Common shapes:

**Anthropic** (`Agent` connection — service: Anthropic):
```yaml
settings:
  model: claude-sonnet-5-5
  max_tokens: 4096
  # temperature only on Opus 4.6 / Sonnet 4.6 & older — Sonnet 5+ / Haiku 5.5 / Opus 4.7+ / Fable strip it (see below)
  thinking_enabled: true        # extended thinking on/off (Claude 4+) — WayAI toggle mapping to the Anthropic `thinking` param; default false (off)
  effort: high                  # reasoning effort: low|medium|high|xhigh|max (Opus 4.5+/Sonnet 4.6+/Haiku 5.5/Fable)
```

**OpenAI** (service: OpenAI):
```yaml
settings:
  model: gpt-6.1-sol
  max_tokens: 4096
  # temperature omitted — GPT-6.1 Sol is a reasoning model and strips it (set temperature only on non-reasoning OpenAI models)
  reasoning_effort: medium      # reasoning models: low|medium|high|xhigh|max|none (xhigh needs gpt-5.2+, max needs gpt-5.6+; the GPT-6 Astra models, GPT-6.1 Sol and GPT-6.2 Sol have no none; minimal is legacy gpt-5/5.1 only)
```

**Google AI Studio** (service: Google AI Studio):
```yaml
settings:
  model: gemini-3.8-flash
  # temperature omitted — Gemini 3.5 Flash, 3.5 Flash-Lite and newer models ignore it
  max_tokens: 4096              # up to 32768; includes the tokens spent reasoning
  reasoning_level: high         # dynamic|low|medium|high
```

**OpenRouter** (service: OpenRouter):
```yaml
settings:
  model: openai/gpt-6.1-sol
  temperature: 0.7
  max_tokens: 4096
  reasoning_effort: medium      # minimal|low|medium|high|xhigh|max|none (OpenRouter maps to the nearest level each model supports)
  image_input: false            # decisions models (jev-*) only — see TypeSafe below
  # allowed_providers: [deepinfra]   # which of OpenRouter's providers may serve the agent — see OpenRouter providers below
```

**OpenAI GPT-Live** (a `Realtime` connection — `pilot_voice` agents only): `speaker_voice`, `language`, `max_call_minutes`, `inactivity_timeout_seconds`, `delegation_timeout_seconds`, `record_calls`, `progress_cues`, and the wording of the voice's fixed lines (`greeting_text`, `first_progress_cue_text`, `second_progress_cue_text`, `please_repeat_text`, `turn_failed_text`, `timed_out_text`) — see [Voice Agent](#voice-agent-pilot_voice-only).

**xAI** (service: Xai):
```yaml
settings:
  model: grok-4.7
  temperature: 0.7
  max_tokens: 4096
  reasoning_effort: none        # low|medium|high|none (none omits the param; direct Grok, not via OpenRouter)
```

**TypeSafe** (service: TypeSafe — closed-set `monitor`, `conversation_evaluator` and `message_evaluator` agents only):
```yaml
settings:
  model: jev-latest             # jev-latest|jev-1.16.0|jev-1.14.0|jev-1.13.0 — a decisions model
  image_input: false            # true sends images end users and team members attached — see below
```

`image_input` reaches the model on an idle monitor's decision and a conversation evaluator's, with the newest images (up to 4) end users and team members attached. A `user_message` monitor, which the end user waits for, is sent one: the newest image attached to the end user's messages it judges (those since the last reply, a team member's message or a handoff), never an earlier one or a team member's, and only if it is ready within part of the monitor's few seconds; otherwise the monitor judges without it. A monitor that fires on `assistant_reply`, `manual` or `call_utterance` is sent none. Each image is resized or converted to what the model accepts; one it cannot take is left out, and the model is told how many were. The provider bills images as input tokens.

### Reasoning / thinking by provider

Each provider exposes one or more reasoning controls, named to match its schema. The key name must be exact — a mismatched key (e.g. a nested `thinking:` object on Anthropic, or `max_output_tokens` on Gemini) is **silently stripped on `wayai push`**.

| Connector | Setting | Values | Maps to |
|---|---|---|---|
| Anthropic | `thinking_enabled` (boolean, default `false`) | `true` / `false` | WayAI's on/off toggle for the Anthropic `thinking` param. `true` → adaptive thinking (Claude 4.6+) or a fixed budget (Sonnet 4.5 / Haiku 4.5 / Opus 4.5). `false` → thinking off — sent as an explicit off setting on models that reason by default (Sonnet 5, Sonnet 5.5, Haiku 5.5), so "off" means off. **Exception:** Sonnet 5.5 and Haiku 5.5 can't turn thinking off at `effort` `xhigh`/`max` — there the effort wins and they keep thinking. On Sonnet 5.5, "off" still returns short progress notes between tool calls (delivered as pre-tool messages). Temperature/top_p are ignored when on. **Fable and Opus 5.5 always think** — the toggle is hidden there and can't turn thinking off (depth is still shaped by `effort`). |
| Anthropic | `effort` | `low` / `medium` / `high` / `xhigh` / `max` | `output_config.effort` (Opus 4.5+, Sonnet 4.6+, Haiku 5.5, Fable). `xhigh` = Opus 4.7+/Sonnet 5+/Haiku 5.5/Fable; `max` excludes Opus 4.5; Sonnet 4.5/Haiku 4.5 reject it. Levels the model can't use clamp down. |
| OpenAI | `reasoning_effort` | `low` / `medium` / `high` / `xhigh` / `max` / `none` | `reasoning.effort` (pairs with `verbosity`). `none` = no reasoning (the GPT-6 Astra models, GPT-6.1 Sol and GPT-6.2 Sol have no `none` level — they run at `low`). `xhigh` needs gpt-5.2+ (clamped to `high` below); `max` needs gpt-5.6+ (clamped to `xhigh` below). `minimal` is a legacy level only gpt-5 / gpt-5.1 accept — kept as a deprecated value but clamped to `low` on gpt-5.2 and newer. A model OpenAI has shut down runs as OpenAI's replacement from its shutdown date (gpt-5.2-chat-latest → GPT-5.6 Sol on 2026-08-10; gpt-5 → GPT-6.2 Sol, gpt-5-mini → GPT-6.1 Terra, gpt-5-nano → GPT-6 Luna on 2026-12-11; gpt-4.1 / gpt-4.1-mini → GPT-6 Luna on 2027-01-14; gpt-5.1 → GPT-6.2 Sol and gpt-5.4-nano → GPT-6 Luna on 2027-04-01), and every setting here applies as for the replacement — e.g. `minimal` on gpt-5 then runs at `low`. |
| Google Gemini | `reasoning_level` | `dynamic` / `low` / `medium` / `high` | `thinkingLevel` (Gemini 3 and newer) or `thinkingBudget` (Gemini 2.5). `dynamic` = model default: medium on Gemini 3.8 Flash and Gemini 4 Carbon, high on Gemini 4 Neon and Gemini Helium. Reasoning bills as output. |
| OpenRouter | `reasoning_effort` | `minimal` / `low` / `medium` / `high` / `xhigh` / `max` / `none` | `reasoning.effort`. `none` disables the override. OpenRouter maps the level to the nearest one each model supports. |
| xAI | `reasoning_effort` | `low` / `medium` / `high` / `none` | Top-level `reasoning_effort` (OpenAI-standard chat-completions form). `none` omits the param. Models without reasoning control ignore/reject a non-none value. |

**Temperature on newer Anthropic models.** `temperature` is the only sampling knob the Anthropic connector exposes (no `top_p`/`top_k`). Sonnet 5+, Haiku 5.5, Opus 4.7+, and Fable **strip a non-default `temperature`** before the call (silently ignored, not an error) — set it only on Opus 4.6 / Sonnet 4.6 / Sonnet 4.5 / Opus 4.5 / Haiku 4.5. It's also ignored on any model whenever `thinking_enabled` is on.

**Choosing thinking & effort (Anthropic).** Thinking is **off by default** (`thinking_enabled: false`) on every controllable model — including Sonnet 5, Sonnet 5.5 and Haiku 5.5, which won't reason unless you set `thinking_enabled: true` (despite reasoning by default at the raw API; at `effort` `xhigh`/`max` Sonnet 5.5 and Haiku 5.5 keep thinking). **Fable and Opus 5.5 always think** and have no toggle: thinking tokens bill as output, so for simple agents on them lower `effort` rather than looking for an off switch — or pick Sonnet 5.5 / Haiku 5.5. When setting up an agent:
- **Simple agents** (FAQ, routing, intent classification, short replies) — leave thinking off; optionally set `effort: low`/`medium` to trim tokens.
- **Reasoning-heavy agents** (multi-step problem solving, complex tool orchestration, evaluators) — set `thinking_enabled: true` and/or raise `effort` to `high`/`xhigh`.
- `effort` shapes total token spend (text + tool calls) with or without thinking, so it's the lever even when thinking is off (and the only one on Fable and Opus 5.5).

### File handling (all LLM connectors)

A conversation's **earlier** files are announced to every agent as a text annotation naming each file by path — `[Attached files: conversation/report.pdf (Type: application/pdf, Size: 2048 bytes)]` — and never re-sent as content, in any mode, with one exception: a decisions model (OpenRouter Jev or TypeSafe) with `image_input` on is sent the newest images end users and team members attached on each idle monitor's or conversation evaluator's decision, and the newest image on the end user's messages a `user_message` monitor judges (see `image_input` above). Re-attaching them cost a download and a block of context per file on every turn, for content the agent can ask for by path in one call. The current message's own attachments are unaffected: they are always sent in full.

| Setting | What it still does |
|---|---|
| `file_handling_mode` | No longer changes what the model receives. `metadata_only` still auto-enables `read_file` for the agent, unless the agent holds a disabled `read_file` — the one way, besides assigning the tool, to let it open a path it was told about. Not on a `user_message` monitor, which is offered no tools at all (see `trigger`). |
| `max_attachment_size_mb` | Nothing. There is no attachment to cap. |

Which agents see the annotations: the pilot/copilot track, `monitor`, and `conversation_evaluator` — the roles whose context is assembled from turn history. Three roles are not, so instructions that key on `[Attached files: …]` never match for them: `message_evaluator` (dispatched with a single synthesized instruction message), `summarizer` (reads its own synthesized message list), and `consultant` (its end-user transcript is rendered by hand, text-only, into a `<customer_conversation>` frame). Any of them can still hold `read_file`: the auto-append gate is the per-agent `metadata_only` setting and carries no role check, so an evaluator configured that way gets the tool even though nothing in its context names a path. One exception to holding it and being able to USE it: a monitor on the `user_message` trigger is offered no tools, so the tool is on the agent and never reaches the model.

### Pre-tool preamble delivery (all LLM connectors)

Models often write a short user-facing message *before* calling tools ("Let me check that, one moment…"). `deliver_preamble` controls what happens to it:

| Setting | Values | Default | Effect |
|---|---|---|---|
| `deliver_preamble` | boolean | `true` | Deliver the pre-tool text immediately as its own message — the user sees/hears it during the tool-execution wait, then the final reply arrives as a separate message. `false` = only the final reply is delivered; the pre-tool text is discarded (from the user AND from the model's context, so the final answer is always self-contained — except on Claude Fable / Opus 5.5 / Sonnet 5.5, whose progress update stays in the model's context; see below). |

Notes:
- Applies to **every** tool-loop round — a multi-step turn can deliver several progress messages before the final answer.
- **Claude Fable, Opus 5.5 and Sonnet 5.5** write their pre-tool narration as a short progress update (Sonnet 5.5 also with `thinking_enabled: false`). The Anthropic connector delivers it as the preamble; other connectors serving these models (OpenRouter, the Claude harness) don't yet. The update is part of the model's own reasoning, so it stays in the model's context even when not delivered.
- **Email is exempt**: each preamble would be a separate email, so the setting is ignored on email channels (pre-tool text is discarded there).
- **Voice conversations**: each delivered preamble is synthesized as its own TTS audio clip — the "preamble technique" that avoids dead air while tools run — **when spoken replies are enabled** (the TTS connector's `voice_reply_enabled`, on by default; see Connections › TTS). With it off, preambles deliver as text only.
- Billing: each delivered preamble is a normal delivered message (+1 operation; +1 TTS operation on voice turns when spoken replies are enabled).
- Set `deliver_preamble: false` for agents that shouldn't narrate progress or whose channel UX wants exactly one message per turn (only pilot-track agents deliver to users; copilot/background roles never deliver preambles regardless).

### OpenRouter providers (OpenRouter only)

OpenRouter serves most models through several providers and picks one for each call. These settings narrow its choice. All are optional, and an agent that sets none leaves the choice to OpenRouter and to the organization's OpenRouter account.

| Setting | Values | Default | Effect |
|---|---|---|---|
| `allowed_providers` | list of 1 to 256 provider names | — (any) | Only these providers may serve the agent. |
| `ignored_providers` | list of 1 to 256 provider names | — | These providers never serve it, beside any the OpenRouter account ignores. |
| `deny_data_collection` | `true` / `false` | `false` | Only providers that do not collect the data sent, by the policy OpenRouter records for each. |
| `zdr` | `true` / `false` | `false` | Asks for endpoints with zero data retention. **Not a guarantee by itself**: endpoints that keep data only to prevent abuse (OpenRouter's "Safety Retention") can still serve a call, unless the OpenRouter account is set to "ZDR only". |

```yaml
settings:
  model: deepseek/deepseek-v4-pro-0813
  allowed_providers: [deepinfra, google-vertex/us-east5]
  deny_data_collection: true
```

Notes:
- A name is OpenRouter's own for the provider, copied from the model's page there. A bare name (`google-vertex`) covers all its regions and variants; a longer one picks one region, variant or service tier (`google-vertex/us-east5`), **which can cost more**.
- **Nothing outside the settings is ever tried.** When no provider they allow can serve a call, the call fails. The connection's alert (`wayai alerts`) then shows `no_allowed_provider` with the settings in use: a 404 at once, a 503 (none available now) only when WayAI gives up on retrying it, for the summarizer its third failure in a row in one conversation. A reply that fails this way normally hands the conversation to the team, whose diagnostic says so; an idle monitor's 404 does the same. A consultant's call gives the team the diagnostic and leaves the conversation where it is. On a 503, an idle monitor's call and a voice call's (tried once more first) only raise the alert. After an advisor's or the summarizer's call, or a `user_message` monitor's, the conversation goes on without its result. `model_or_provider_settings` in the alert means OpenRouter found no provider and did not say why: check the model's name as well. A 404 is never retried, and a retry always keeps the same settings. The fewer providers a list names, the likelier an outage stops the agent.
- The OpenRouter account's own provider and privacy settings still apply on top, and can leave none too.
- They apply to every chat call the agent makes: each tool round, each retry, and its work as a background agent, an evaluator or an advisor. A **decisions model** (`jev-*`) does not apply them. Each agent has its own: set them on every agent that needs them, the summarizer included. A hosted agent has none, so an OpenRouter model that answers in its place when it fails is not limited by them.
- A push or a save refuses an empty list (leave the setting out to allow any provider), a longer list, a name outside letters, digits, spaces and `. _ / -`, and a value that is not `true` or `false`.

### Tool rounds per turn (all LLM connectors)

| Setting | Values | Default | Effect |
|---|---|---|---|
| `max_tool_rounds` | whole number, `1` to `50` | `10`; `25` for an agent offered [`run_script`](native-tools.md#run_script), which happens only on a hub where scripts run | How many rounds of tool calls the agent may make in one turn. |

Notes:
- A **round** is one step of the model that calls tools, whatever number it calls at once: three tools called together are one round, three called one after another are three.
- Past the limit the turn ends without running the next calls, and its reply is the text the model wrote beside them, or else a fixed sentence in the hub's language: it reached its limit of steps, and part of the work may not be done. The team sees a notice that the limit was reached, and the conversation stays with the agent. An agent whose long jobs end that way needs a higher limit.
- Keep the default for an end-user chat. Raise it for back-office jobs that read and write many records, and prefer instructions that call tools together, which spend fewer rounds.
- A higher limit does not extend the turn's own time limit: a turn still running then is stopped and handed to the team. A longer turn also bills more operations for its time, uses more model tokens (each round re-sends the turn so far), and, with `deliver_preamble` on, can send a message per round.
- A push or a save of an agent that has a connection refuses a value outside the range. One stored another way, such as in an experiment arm, runs at 50 when it is above 50, and at the default when it is not a whole number of at least 1.
- An advisor answering `consult_agent` and a monitor on `user_message` run inside another agent's turn and always keep the default. A hosted agent's rounds are its provider's: `Claude Agent (Managed)` has no such setting.

### Closing with open list rows (all LLM connectors)

| Setting | Values | Default | Effect |
|---|---|---|---|
| `check_lists_before_close` | `true` / `false` | `false` | Refuses the agent's close while rows of its lists ([`run_list`](native-tools.md#run_list)) are unknown or not sent. |
| `check_lists_guarded_outcomes` | list of outcome slugs, at most 20 | none | The closing outcomes it refuses; none named, every close. |
| `check_lists_block_on_refused` | `true` / `false` | `false` | Refused rows keep the close refused too. |

```yaml
settings:
  check_lists_before_close: true
  check_lists_guarded_outcomes: [stock_updated]   # a success outcome; a failure outcome still closes
```

Notes:
- WayAI counts the rows, as the agent's lists left them: a row whose outcome is unknown, one never sent, and, with `check_lists_block_on_refused`, one the other system refused. A row a later call settled no longer counts, nor a row of a list a person canceled: what it did not send is left to the team.
- A refused close writes nothing: the agent is told what is open and how to finish it (`run_list` again with the same file, or one direct call of the same tool), or else to transfer the conversation to a person. From its second refusal in a turn it is told only to transfer. An agent without `transfer_to_team` is told instead to tell the end user that a person will close the conversation.
- A close with no outcome is checked only when `check_lists_guarded_outcomes` names none.
- Only the agent's own close in a native turn is checked. A person's close, a close for inactivity and a hosted agent's close are not. Every close that leaves rows open, checked or not, leaves the team a note with the counts.
- A push or a save refuses an outcome that is not one of the hub's kanban outcomes ([kanban.md](../kanban.md#outcomes)), and a value of the wrong type. An outcome the setting already names stays when a later edit of the kanban drops it: it just never matches, and a save or push of the agent keeps it.

### When a list ends after its turn (all LLM connectors)

When a list ([`run_list`](native-tools.md#run_list)) goes on after its turn, these say how the end user hears of its end.

| Setting | Values | Default | Effect |
|---|---|---|---|
| `list_end_turn` | `true` / `false` | `false` | When a list this agent left to go on ends, the agent gets a turn to tell the end user and finish the rows not done. |
| `list_end_template_id` | an approved WhatsApp template's id, at most 64 characters | none | Sent, with no variables, when such a list ends after the 24-hour window has closed. |

```yaml
settings:
  list_end_turn: true
  list_end_template_id: "1234567890"   # a template with no variables
```

Notes:
- **Off** (the default), WayAI tells the end user itself, in the hub's language: that all the items are done; how many of the total are done, and that the team will look at the rest; or, with none done, that the items could not be processed and the team will look at them. Done counts rows sent and accepted, rows accepted by an earlier list, and rows a look-up found. When one turn left several lists to go on, each message says which it is: "(list 2 of 3)". With rows not done, the conversation goes to the team.
- **On**, the agent's turn is told how the list ended, by WayAI's count, with its results file and how to finish the rest. It runs only while that agent still holds the conversation and the channel takes a message now; otherwise WayAI tells the end user as when off. If the conversation goes to the team before the turn runs (another list's end, say), the turn is not run or billed, and the team's note says the end user was not told. A list the agent sends in that turn and leaves to go on may give it one more such turn: two in a row at most, after which WayAI tells the end user and the conversation goes to the team.
- Rows whose result is unknown go to a person, as WayAI's message says, unless the tool declares a look-up ([`list_lookup`](custom-tools.md#a-look-up-of-a-lost-answer)) that can settle them. Then the agent's turn is given as for any other rows not done, and its next `run_list` over the same file looks them up first.
- **Outside the 24-hour window**, WhatsApp gets the template, and the next turn after the end user's reply is told how the list ended. With no template, on Instagram, and on email, the end user is not told and the conversation goes to the team, as it does when a message cannot be sent.
- Nothing is said when a close, a transfer, a claim, a cancel or the organization's used-up operations ended the list.
- The team gets a note of what the end user was told. WayAI's message and the template bill nothing more than the list did; the agent's turn bills as a turn.

### Code sandbox (all LLM connectors)

Lets the agent run code with the sandbox native tools, `bash`, `copy_to_sandbox`, `copy_from_sandbox` and `run_list` (add them under the agent's tools; see [Native Tools › Code Sandbox Tools](native-tools.md#code-sandbox-tools)). With them the agent edits the files end users send (spreadsheets, Word and PowerPoint documents, PDFs and images), and the documents of its Base Toolset, through Python libraries the sandbox already has, with no network needed: WayAI copies each file in and out, and a document goes back through the toolset with its version check. The sandbox is a disposable Linux container: the conversation's, or the agent's own (`sandbox_scope`, below). It starts on the first command, keeps its files between commands, and ends after 10 minutes without use, 60 minutes in all, or when the conversation closes. The next command then starts a new one with the files under `/workspace` from the last save (those of [another end user's turn](#one-end-user-per-sandbox) and [hub data](#hub-data-and-the-internet) aside; made at the end of each turn that ran a command, and when a sandbox stops), but nothing that was running (see [Native Tools › bash](native-tools.md#bash) for what is kept).

| Setting | Values | Default | Effect |
|---|---|---|---|
| `code_execution_enabled` | `true` / `false` | `false` | The sandbox tools run only while this is on, on every LLM connector. |
| `sandbox_network` | `none` / `allowlist` / `web` | `none` | What code in the sandbox can reach (below). |
| `sandbox_allowed_hosts` | list of host names | — | Under `allowlist`, the exact hosts the sandbox may reach (`api.example.com`): no wildcards, IP addresses, ports or paths; at most 50. |
| `sandbox_scope` | `conversation` / `agent` | `conversation` | Whose sandbox the agent uses (below). |

What each scope means:
- **`conversation` ("Conversation", shared with the conversation's other agents)**: the conversation's sandbox, shared by every agent in it whose scope is `conversation`. Every agent sharing it sees its files, so delegations and file handoffs between those agents work through it. It has only the [skills](native-tools.md#bash) that every enabled agent sharing it has.
- **`agent` ("Agent", private to this agent)**: the agent's own sandbox in the conversation. No other agent sees its files, whatever that agent's scope, and its saved files are restored only into its own next sandbox. It has all of the agent's enabled skills. Set an agent that handles files others must not see to `agent`, such as a copilot working with internal documents its Base Toolset reaches. An agent with its own [access values](../bases/access.md#assigning-values) (`access_values`) must use `agent` while `code_execution_enabled` is on: an agent write that would leave it sharing the conversation's sandbox is refused.

What each network setting allows:
- **`none` ("No network")**: nothing leaves the sandbox, save what a program sends with a tool opened to it ([`callable_from_sandbox`](native-tools.md#calling-tools-from-a-program)).
- **`allowlist` ("Allowlist")**: HTTP and HTTPS to the listed hosts only, through WayAI. No DNS or other protocol leaves, but data can still be sent to those hosts.
- **`web` ("Web")**: HTTP and HTTPS to any public host, through WayAI. Data can be sent to any of them.

WayAI adds no credentials to the sandbox's requests, and no credential is ever placed inside the sandbox. A host the allowlist cannot hold (a wildcard, an IP address, a URL) makes every command fail until it is fixed, and the agent is told why.

Under `allowlist` or `web`, one sandbox may make up to 1,000 requests and send up to 100 MB (its requests' addresses, headers and bodies) over its life; what it downloads is never limited. Past either limit a request is refused with a 403 that names it (`request_cap` or `byte_cap`), and a streamed upload that runs past the byte limit is cut. A new sandbox (after 10 minutes without use, 60 minutes in all, or a new network setting) starts with its own limits. The count is kept in memory, so a sandbox running while WayAI restarts its servers (a release) starts it over.

Notes:
- **Who can use it**: only the pilot and copilot tracks' responders (`pilot`, `pilot_specialist`, `copilot`, `copilot_specialist`) can hold the sandbox tools; background, advisor, consultant and voice agents cannot.
- **One network setting per sandbox**: the sandbox runs under one network setting for its whole life. When an agent with a different setting runs a command or copies a file in (after a transfer, or once the setting changes), it starts over as a new sandbox with the `/workspace` files kept ([hub data](#hub-data-and-the-internet) aside), so nothing started under one setting reaches the network under another. Copying a file out reads the running sandbox whatever the setting. So agents sharing the conversation's sandbox need the same network setting, or a command from one ends the sandbox and starts a new one, without what it was running.
- **Each agent sandbox is its own container**: it counts toward the organization's limit on running sandboxes beside the conversation's (a conversation whose agents run their own sandboxes holds several at once), and it ends with the conversation.
- **Billing**: a command runs inside the agent's turn, so its time is the turn's time, billed like any tool's; a sandbox waiting between turns is not billed.
- Each command runs for at most 9 minutes (2 by default) and never past the turn's own time limit; long output keeps only its first and last parts.

#### One end user per sandbox

A sandbox keeps its files between turns for the same person, equally verified. In a turn for someone else it starts empty, whatever the settings, and the agent is told so in the first result. `copy_from_sandbox` and `run_list` read no file of someone else's sandbox. No setting changes this.

- **When it happens**: in one conversation, an end user who is signed in or writes from WhatsApp, Instagram or Telegram, and then a message on a channel that does not verify its sender (an email, an API call) that names the same end user; and the other way round. What each left is not brought back later either, once the new sandbox was saved. A channel that never verifies (a conversation all by email) keeps its files as before.
- **Copilots** follow the end user of the conversation they help with: they keep their files while the end user's verification stays the same.
- **With no end user** (a team's conversation, a delegated task or one an automation opened for no person, an eval), files are kept from turn to turn.
- **What to do**: a file attached to the conversation can be copied in again with `copy_to_sandbox`. Work that must last goes to the conversation (`copy_from_sandbox`) or a base, not only to `/workspace`.

#### Hub data and the internet

While the hub's `sandbox_internet_hub_data` is off, the default ([Hub settings](../hub-and-agent-yaml.md)), hub data does not enter a sandbox under `allowlist` or `web`:

- **Hub data** is a base's documents, the results files of lists, what a script saves with [`output_file`](native-tools.md#run_script), and any file made in a sandbox that held one of them. So is a file whose origin WayAI does not know, such as one copied out of a sandbox before this rule, or one an agent sent. What the end user or the team attached, the agent's skills, and what code downloads are not hub data.
- `copy_to_sandbox` refuses such a file, copying nothing, and says why. The agent still reads it with its other tools.
- Saved `/workspace` files that hold hub data are not brought back under `allowlist` or `web`: the sandbox starts empty, and the agent is told. This happens when an agent without network shares the conversation's sandbox with one that has it, when an agent's `sandbox_network` is widened, and when the setting is turned off again. What the new sandbox saves then replaces the earlier files, so results worth keeping are copied out first with `copy_from_sandbox`.
- A hub that needs both gives the work with hub data to an agent with `sandbox_network: none`, and the work on the internet to another agent with `sandbox_scope: agent`.
- **Whatever the setting**, a list's results file is read, copied or sent only in a turn for the people the list was made for, or for the team. A turn for someone else, such as an unverified sender writing into the conversation, is refused it.
- **What this does not stop**: an agent can type a value it has read into a command, and a tool [opened with `callable_from_sandbox: true`](native-tools.md#calling-tools-from-a-program) gives its answers to the program, in any network setting: opening it is the consent for what it reads. Open no tool that reads such data to an agent whose sandbox has internet access. Give an agent that must not send data out `sandbox_network: none`.

### Performance (all LLM connectors)

| Setting | Values | Default | Effect |
|---|---|---|---|
| `performance_areas` | list of area ids | — | The organization's Performance areas this agent reaches with the [`performance`](native-tools.md#performance) tool, at most 5. Read from the published hub. Only a production hub whose agents list an area can be given that area's plans and indicators. |

### Copilot suggestion trigger (all LLM + harness connectors)

Controls *when* a Copilot-track agent drafts its suggestion. Consulted **only** for an agent running on the Copilot track (status `team` under `copilot` / `pilot+copilot`); ignored for Pilot and background agents.

| Setting | Values | Default | Effect |
|---|---|---|---|
| `copilot_trigger` | `every_message` / `on_demand` | `every_message` | `every_message` drafts a suggestion automatically on every inbound message (today's behavior). `on_demand` suppresses the automatic suggestion — the support team pulls one explicitly with the "Suggest reply" button in `/support`. |

Notes:
- A **cost + noise lever**: a Copilot bills a foreground operation per drafted suggestion, so `on_demand` avoids paying for suggestions on messages the team can already handle.
- `on_demand` changes only *when* the suggestion fires — the suggestion itself is the same internal, team-facing draft (never delivered to the end user).
- No effect on Pilot agents; a Pilot always responds to the end user regardless of this setting.

When the agent's connection changes, existing `settings` are sanitized against the new connector's schema — unknown keys are dropped. To see the exact schema for a specific connector at any time, run `wayai pull` and inspect a freshly pulled agent's `settings` block.

---

## Response Format (Structured Output)

Force the agent to return structured JSON instead of free text:

```yaml
response_format:
  schema_name: order_extraction
  schema_json:
    type: object
    properties:
      order_id: { type: string }
      items:
        type: array
        items:
          type: object
          properties:
            sku: { type: string }
            quantity: { type: integer }
    required: [order_id]
```

JSON Schema property order is also the model's structured-output emission order. For evaluator or rubric schemas, declare rationale fields before conclusion fields so the model reasons before committing to its verdict:

```yaml
response_format:
  schema_name: response_evaluation
  schema_json:
    type: object
    properties:
      notes: { type: string }
      response_match: { type: boolean }
    required: [notes, response_match]
    additionalProperties: false
```

Both `schema_name` and `schema_json` are required when `response_format` is set. The `wayai pull` includes `type: json_schema` for informational consistency — the platform sets it automatically.

Agents with `response_format` set behave like API endpoints — the response is the JSON object, not a chat reply. Useful for evaluators, structured intent classification, and data-extraction agents called via `consult_agent`.

---

## Evaluation Variables

`conversation_evaluator`, `message_evaluator` and `monitor` agents declare the structured fields they emit — their **evaluation variables** (stored as agent parameters). An evaluator's are surfaced as Analytics columns; a monitor's feed only its own `flag_conditions` and `rules` (see [Monitor Configuration](#monitor-configuration-monitor-only)), so `label`, `category` and `is_summary` do nothing on a monitor. They round-trip via `wayai pull` / `wayai push` under an `evaluation_variables` list on the agent:

```yaml
# agents/conversation-evaluator.yaml
name: Conversation Evaluator
role: conversation_evaluator
connection: anthropic
evaluation_variables:
  - name: conversation_summary
    type: string
    label: Conversation Summary
    description: A concise summary of the conversation.
    category: quality
    is_summary: true            # rolling-summary field (type: string only)
  - name: user_sentiment
    type: enum
    label: User Sentiment
    enum: [positive, negative, neutral]
    category: satisfaction
  - name: goal_achieved
    type: enum
    enum: [yes, no]
    required: false
```

| Field | Type | Default | Notes |
|-------|------|---------|-------|
| `name` | string | required | Variable name the agent writes — unique per agent |
| `type` | enum | `string` | `string` \| `number` \| `boolean` \| `integer` \| `enum` |
| `description` | string | `""` | What the variable measures (guides the evaluator) |
| `label` | string | omitted | Display label (Analytics columns, UI) — evaluators only |
| `enum` | string[] | omitted | Allowed values — required when `type: enum`, ignored otherwise |
| `required` | boolean | `true` | Whether the evaluator must populate it |
| `category` | string | omitted | Analytics grouping: `quality` \| `satisfaction` \| `compliance` \| `categorization` — evaluators only |
| `is_summary` | boolean | `false` | Marks the rolling conversation-summary field; honored only for `type: string` |

**An evaluator entry in a new hub's file.** A push does not create an evaluator: a new pilot on a model connection seeds both, on a hub without them. An entry that differs from the row its push seeded is reported (`this push created the agent with its defaults, and its entry in this file differs`), the push exits 1 and leaves your folder as it was, and pushing the same file again applies it, including a new name: a hub's evaluator of that role is the entry's whatever it is called. An entry with no row to reach (a copilot-only hub, a pilot on a hosted agent connection, a second entry of the role) is reported the same way and stays unapplied until the file or the hub changes.

**Replace semantics:** the list is authoritative. Omit the `evaluation_variables` key to leave the agent's current variables untouched; include it (even as `[]`) and `push` makes the platform match it exactly — added entries are created, missing ones deleted. Default-valued fields are omitted on pull, so a pulled-then-pushed file is a no-op.

---

## Flag Conditions (`conversation_evaluator` only)

`flag_conditions` is a setting on the **`conversation_evaluator` agent** — conditions evaluated after a conversation closes (against its system metrics + evaluation variables). Any match (OR semantics) flags the conversation for review in the support sidebar. Round-trips via `wayai pull` / `wayai push` as a top-level key on the evaluator agent:

```yaml
# agents/conversation-evaluator.yaml
name: Conversation Evaluator
role: conversation_evaluator
connection: anthropic
flag_conditions:
  - variable: goal_achieved      # system metric or evaluation-variable name
    operator: "="                # "=" | "!=" | ">=" | "<=" | ">" | "<"
    value: no
  - variable: user_sentiment
    operator: "="
    value: negative
```

New hubs seed the two defaults above onto the evaluator agent automatically. Omit the key to leave the current value untouched; set `flag_conditions: []` to clear it. Configurable from the UI in the evaluator agent's detail view (Agents tab) and through `wayai pull` / `wayai push`. (Previously a hub-level Overview setting — relocated to the evaluator agent.)

**Operators.** `=` and `!=` compare the value as written. `>=`, `<=`, `>` and `<` are how
you threshold a numeric evaluation variable:

```yaml
  - variable: satisfaction_score
    operator: "<"
    value: 3
```

They compare numerically when both the variable's value and the condition's `value` are
numbers (a number written as a string counts); when neither side is a number they compare
as text, and when only one side is a number the condition does not match. Any operator
outside this list is refused when you save, on every path.

---

## Summarizer (`summarizer` only)

The summarizer keeps a rolling JSON summary of older messages, stored as conversation state with reserved slug `conversation_summary`. Non-background agents see the summary as a `<conversation_summary>` block and can call `expand_summary(section_id)` to fetch original messages. Edit `agents/summarizer.yaml` to change its model or system prompt.

**The summary's schema** is user-editable and round-trippable like any other state; extra fields beyond the anchors are allowed, but the anchors are load-bearing. It must satisfy the anchor invariant:

- Every section must require each of `sections[].id`, `message_id_start` and `message_id_end`, all three listed in `required` at `properties.sections.items`; a keyword that only implies them (`dependentRequired`, `minProperties`, one branch of a `oneOf`) is refused.
- The root must be held to type `object`, `sections` to `array`, each section to `object`, and each of the three to `string` with a `minLength` of at least 1, declared at `properties.sections.items.properties`: a type that also takes `null`, no type, an anchor under `additionalProperties`, or a `pattern` in place of `minLength` is refused.
- The schema is judged as stored, where an object node without `additionalProperties` takes only the properties it lists: each section must also take the `topic` and `summary` the summarizer writes, so list them in its `properties` as the seeded schema does, and an `allOf`, `anyOf` or `oneOf` member that gives only `type: "object"` takes no field.
- A `$ref` is judged where it points, so a node it names is held to these rules and closed the same way, and a keyword the check does not support (`prefixItems`, `patternProperties`, `if`, `not`, …) is refused there too.
- The schema may hold at most 10,000 subschemas, counting each `$ref` as what it names every time it is used and every `anyOf` and `oneOf` branch; a recursive one (a `$ref` that reaches a node holding it, or `$recursiveRef`) is refused.

**In the hub folder:** `hub.yaml` need not name this state: a push never removes it, and an entry for it edits the one the first pilot/copilot seeds, in the push that seeds it. Nor need `agents/` name this agent: a push leaves it and warns. To turn it off, set `enabled: false` in its entry; removing its files does not delete it, and a pull writes them back. To delete it, use the agent's settings; a new pilot or copilot seeds it again.

### Summarization threshold

`summarization_threshold_tokens` is a setting on the **`summarizer` agent** — the rolling summarizer fires async post-turn once a turn's effective input tokens (input + cache_read + cache_creation) reach this value. Default 120000; min 1000, max 1000000. Round-trips via `wayai pull` / `wayai push` as a top-level key on the summarizer agent:

```yaml
# agents/summarizer.yaml
name: Summarizer
role: summarizer
connection: anthropic
summarization_threshold_tokens: 120000   # lower for testing, raise for very long conversations
```

New hubs seed the default onto the summarizer agent automatically. Omit the key to leave the current value untouched; an empty value (`summarization_threshold_tokens:`) clears it back to the 120000 default. Configurable from the UI in the summarizer agent's detail view (Agents tab) and through `wayai pull` / `wayai push`. (Previously a hub-level Overview setting — relocated to the summarizer agent.)

---

## Previous Conversations Context

`previous_conversations_count` gives an agent the user's most recent **ended** conversations as context, without any prompt engineering. `0` disables it; the maximum is 20.

Push semantics match every other optional agent key: **absent on create** means off, **absent on update leaves the stored value alone**, and `0` is what clears one. So removing the key from an agent's YAML does not turn the feature off — set it to `0`.

```yaml
# agents/support-pilot.yaml
name: Support Pilot
role: pilot
connection: anthropic
previous_conversations_count: 3   # this user's 3 most recent ended conversations
```

The block is prepended to the conversation's **first user message** as `<previous_conversations>`, carrying `conversation_id`, `ended_at`, and `summary` for each. That placement is deliberate: putting the same content in `instructions` would make the cached system prefix — which covers the instructions AND every tool schema, shared across the whole hub — different for every user, so each conversation pays to write that prefix to cache instead of reading a shared one. On the first user message it sits inside the reusable history prefix instead.

**It is resolved once and frozen.** The set is read at the first agent turn that actually needs it — the first turn whose agent has the setting on — and replayed unchanged afterwards. For a conversation that starts with the feature already enabled, that is its first turn, so the context is "as of when this conversation started", and a conversation ending later does not appear until the *next* one begins. Enabling the setting on a hub whose conversations are already open is the exception: those conversations have no snapshot yet, so each freezes on its next turn and can include a conversation that ended after it started. Once frozen, it stays frozen either way. This is what keeps the injected bytes stable; re-resolving mid-conversation would rewrite the first message and invalidate the whole cached history. Raising the setting takes effect on conversations already open; lowering it applies immediately.

**Summaries come from the Conversation Evaluator.** `summary` is that agent's post-close output. A hub without an enabled `conversation_evaluator` — or a conversation that ended before one existed — yields an entry with an ID and `ended_at` but no summary. The IDs remain useful: an agent with the `get_conversation` tool assigned can read the full transcript of any of them.

Nothing fails when that chain is broken — the block simply arrives without summaries — so the agent's settings page checks the hub and says which link is missing. The conditions, in the order it reports them:

| Reported | Meaning |
|---|---|
| `no_conversation_evaluator` | The hub has none. Auto-provisioning fires on **pilot** creation, on the pilot's connection, so a copilot-only hub never gets one, and neither does a hub whose pilot is on a hosted agent connection (an evaluator runs only on a model connection — add one by hand). |
| `evaluator_disabled` | It exists but is switched off. |
| `evaluator_no_connection` | It has no connection, so its run at every conversation close is refused and writes no summary — provisioned, but no more useful than absent. An evaluator a hub held on a hosted agent connection before the rule was left without one. Give it a model connection. |
| `evaluator_on_hosted_connection` | It is on a hosted agent connection (`Claude Agent (Managed)`), where an evaluator never runs: its run at every conversation close is refused. Give it a model connection. |
| `evaluator_summary_not_emitted` | The evaluator no longer emits the summary field — free-text output, a cleared schema, or a schema whose properties dropped that name. The close path reads that key out of the evaluator's structured output, so it finds nothing. The settings UI shows an agent's response format read-only, so this one is fixed through `wayai push`. |
| `no_system_channel` | The evaluator turn is dispatched on the hub's system channel; without one it never runs. |

The setting is **not** blocked on any of these — a hub that wants ids plus `get_conversation` is a legitimate configuration.

Ignored on background roles (`monitor`, `conversation_evaluator`, `message_evaluator`, `summarizer`), which never address the end user.

Rows age out with the hub's retention settings — a conversation past the hub's retention cutoff is dropped from the frozen block and erased from the stored snapshot, so the context does not outlive the window the operator configured. Pruning is best-effort per turn: if the platform retention config can't be read on a given turn it is skipped rather than guessed at (guessing short would erase rows that are still live, which nothing can undo) and retried on the next turn.

Configurable from the UI in the agent's detail view (Agents tab) and through `wayai pull` / `wayai push`.

**Not the same as `{{previous_conversations(N)}}`.** That placeholder resolves the same rows but renders wherever you put it, re-resolving every turn. Prefer this setting; see [instructions.md](instructions.md) for the placeholder.

---

## Voice Agent (`pilot_voice` only)

A `pilot_voice` agent is the voice of the hub's live calls (see [`../calls.md`](../calls.md) for what a call is and how to set a hub up). It talks with the caller and, as its instructions tell it to, hands questions to the conversation's pilot-track agent, which answers from its own instructions and tools; the voice says the answer. While WayAI has voice calls turned off, creating a `pilot_voice` agent, turning one on, or changing an agent's role to it is refused (`Voice calls are not enabled for this platform, so a pilot_voice agent cannot be created or turned on`); what stays allowed is in [`../calls.md` → When Voice Calls Are Off](../calls.md#when-voice-calls-are-off).

```yaml
# agents/voice.yaml
name: Voice
role: pilot_voice
connection: voice                 # a Realtime connection (service: OpenAI GPT-Live)
settings:
  speaker_voice: bossa
  language: pt
  max_call_minutes: 10
  inactivity_timeout_seconds: 60
  delegation_timeout_seconds: 30
  record_calls: false
  progress_cues: true
  greeting_text: "Olá! Aqui é a Clínica Aurora. Como posso ajudar?"   # empty = WayAI's greeting
```

**The binding rule, both ways.** A `pilot_voice` agent binds only a **Realtime** connection, and a Realtime connection binds only a `pilot_voice` agent — refused otherwise on every surface (`A pilot_voice agent can use only a Realtime connection`, `A Realtime connection can be used only by a pilot_voice agent`). The voice agent's model is the connector's own; there is no `model` setting.

**Its settings** (`settings:` in YAML, or the agent editor):

| Setting | Values | Default | What it does |
|---|---|---|---|
| `speaker_voice` | `bossa`, `tempo`, or another built-in GPT-Live voice id | `bossa` | The voice the caller hears. `bossa` and `tempo` are Brazilian Portuguese voices |
| `language` | empty, `caller`, `pt`, `en`, `es` | empty | The language the voice speaks. Empty uses the hub's `language`; `caller` uses the language in the caller's profile, or the hub's `language` when they have none (an eval call's caller has none) |
| `max_call_minutes` | 1–119 | 10 | A call ends when it reaches this length. 119 minutes is the provider's own session limit |
| `inactivity_timeout_seconds` | 10–600 | 60 | A call ends after this many seconds in which neither side speaks. A wait for the hub's agent to answer, up to `delegation_timeout_seconds`, does not count |
| `delegation_timeout_seconds` | 5–120 | 30 | How long the voice waits for the hub's agent to answer one question. Past it, the caller hears that it is taking longer than expected, and a late answer reaches the voice silently, to use if the caller asks again |
| `record_calls` | `true` / `false` | `false` | Records the calls that run on this agent: each live call whose caller chose to go on past the recording warning, for your team to play from the conversation, and each eval call, with no warning, for your team to play from its call page ([`../evals.md` → Call evals](../evals.md#call-evals-voice-calls)) — see [`../calls.md` → Recording Calls](../calls.md#recording-calls) |
| `progress_cues` | `true` / `false` | `true` | While the hub's agent works on an answer, the voice says a short "still checking" line about 5 and 10 seconds after the caller stops speaking. `false`: that wait is silent unless the voice's instructions fill it; the timeout line still plays |
| `greeting_text` | text, up to 300 characters | empty | What the voice says when the call starts. Empty: WayAI's greeting, which names the hub |
| `first_progress_cue_text`, `second_progress_cue_text` | text, up to 300 characters | empty | What the voice says at the first (about 5 s) and second (about 10 s) progress cue. Empty: WayAI's line |
| `please_repeat_text` | text, up to 300 characters | empty | What the voice says when it has no words for the caller's question and asks them to repeat it. Empty: WayAI's line |
| `turn_failed_text` | text, up to 300 characters | empty | What the voice says when the hub's agent could not produce an answer. Empty: WayAI's apology |
| `timed_out_text` | text, up to 300 characters | empty | What the voice says when an answer is not back within `delegation_timeout_seconds`. Empty: WayAI's apology |

**Its fixed lines** are the six texts above. An empty one is WayAI's line, in the call's language; a set one is said as written whatever the call's language, so write it in the language the calls use. The voice says each in its own voice, so its wording can vary a little. A text over 300 characters is refused on save. Placeholders (`{{…}}`) are not filled. They are read when a call starts: edits reach the next call, and a call in progress keeps the wording it started with.

**Its call openings** (`call_openings:` in YAML, or the agent editor's **Call opening** section): the audio a caller hears before the voice connects — the notice that they are talking to an AI — per app language, each with the caption the call bar shows while it plays. A language left out plays WayAI's opening. See [`../calls.md` → The Call's Opening](../calls.md#the-calls-opening).

**Its instructions** (`agents/<slug>.md`) say how the voice talks — tone, pace, greeting, how it reads back a number — and what it hands to the hub's agent, not what the business knows. They are the only rules the voice follows: WayAI adds just one line after them, the language to speak (from `language`). Start from the rules in the example in [`../calls.md` → Setting Up a Hub for Calls](../calls.md#setting-up-a-hub-for-calls): without them, the voice may answer a question, quote a price or confirm an action on its own. They are fixed when a call starts and used as written: placeholders are not filled, very long text is cut, and edits reach the next call.

**Text turns never run it.** No text message, eval run, `send-message` or transfer reaches a `pilot_voice` agent: it is never a responder, never a `transfer_to_agent` or `consult_agent` target, and a text eval naming it as responder is refused (`voice_agent_responder`). A voice agent's own tools, `response_format` and `additional_context_template` have no effect: the voice only hands questions over. Its only eval is a call eval ([`../evals.md` → Call evals](../evals.md#call-evals-voice-calls)).

**Experiment arms do not apply to it.** A call's conversation still runs under its arm — the pilot that answers follows the arm's overrides — but the voice is the same for every arm.

---

## Monitor Configuration (`monitor` only)

`monitor_config` is a setting on the **`monitor` agent** — it controls **when** the monitor evaluates a conversation and which conditions flag it. `flag_conditions` use OR semantics (any match flags the conversation). Unlike the evaluator/summarizer, the monitor is **not** auto-provisioned — create it explicitly. Round-trips via `wayai pull` / `wayai push` as a top-level key on the monitor agent:

```yaml
# agents/monitor.yaml
name: Monitor
role: monitor
connection: anthropic
monitor_config:
  trigger: idle                 # when this monitor runs; defaults to idle
  delay_seconds: 300            # idle only: inactivity wait before it runs; >= 10
  flag_conditions:
    - variable: user_sentiment  # a field this monitor declares below
      operator: "="             # same operators as the evaluator's flag_conditions
      value: negative
evaluation_variables:           # the fields of this monitor's own answer its conditions read
  - name: user_sentiment
    type: enum
    enum: [positive, neutral, negative]
```

**What a condition can read.** A monitor's `flag_conditions` and `rules` read the monitor's OWN answer — never another agent's — through the fields it declares in its `evaluation_variables`: the same list, with the same types, an evaluator carries (see [Evaluation Variables](#evaluation-variables)). Declare every field a condition names, including a `{field}_confidence` one (`type: number`) on a decisions model — except on an `automation_fire` or `automation_item` gate, whose conditions read its answer directly ([An automation's fire gate](#an-automations-fire-gate--automation_fire)). A monitor's declarations are read up to about two million characters of names and enum values in all; any past that are left out. A `boolean` field compares as `true` or `false`. A monitor's variables feed its own conditions only; they are not Analytics columns.

### `trigger`

| Value | When the monitor runs |
|---|---|
| `idle` (default) | After the conversation has been quiet for `delay_seconds`. This is what a monitor does when `trigger` is omitted. |
| `user_message` | Right after the end user's message, before the answering agent replies. The end user waits for it, so it is meant for a fast, closed-set monitor. |
| `assistant_reply` | After the answering agent has drafted its reply, before any of it is sent — the **reply gate**. See [The reply gate](#the-reply-gate--assistant_reply). |
| `manual` | Never on its own — it runs only when another monitor calls it with `run_monitor`. A hub may have any number. |
| `call_utterance` | On a live voice call, while the call's transcript grows — it can **steer** the voice. See [Steering a live call](#steering-a-live-call--call_utterance). Refused while WayAI has voice calls turned off. |
| `automation_fire` | Before each run of an automation that names it as its gate — never on a conversation. See [An automation's fire gate](#an-automations-fire-gate--automation_fire). A hub may have any number. |
| `automation_item` | Before each contact of a run of an automation that targets a contact list and names it as its gate — never on a conversation. See [An automation's item gate](#an-automations-item-gate--automation_item). A hub may have any number. |

**Every trigger runs.**

A `user_message` monitor runs **inside** the end user's turn rather than as a turn of its own. Its `flag_conditions` are evaluated and the conversation flagged exactly as an idle monitor's are, and it writes no message of its own.

**A reaction that starts a reply is judged too.** When an end user's emoji reaction starts the agent's reply (the hub's [`reaction_turns`](../hub-and-agent-yaml.md)), the monitor runs on it as on any end-user message: the reaction is the newest line of its window, as `[Customer reacted 👍 to: "…"]`. It is sent no image on that turn.

**The model is offered no tools.** A monitor judges the window it is given: whatever tools it holds — assigned, or `read_file` auto-enabled by `metadata_only` — are not offered to the model on this trigger, so it cannot look anything up mid-judgement. The same agent on `idle` does run its tools, because that is a turn of its own. A monitor that needs a tool to reach its verdict belongs on `idle`. Its `rules` can still CALL a tool once the verdict is in — see [`rules` and `fallback`](#rules-and-fallback) — and that is a different thing: the model chooses values, and your configuration chooses what they mean.

**It adds its own latency to every reply.** The end user waits for it, so keep it on a fast model and a small window. It cannot change the reply; a rule can end the turn before the agent answers (`end_without_reply`, below). If its model is misconfigured, fails, or returns nothing usable, the monitor is skipped and the turn proceeds without it; if the model is merely slow, its call is abandoned after a few seconds and the turn proceeds without waiting for it.

**Only the model call is abandoned.** Reading the conversation and resolving the monitor's own instructions happen first and are not. Placeholders in a monitor's instructions are resolved for a `user_message` monitor exactly as they are for an `idle` one — so a monitor whose instructions pull in file or skill content (`{{file_content(…)}}`, `{{files()}}`, `{{previous_conversations(N)}}`) fetches that content on every end-user message, before its model is called. Prefer a monitor that judges the conversation it is handed; move one that needs to look things up to `idle`.

### One enabled monitor per trigger

**A hub runs at most one enabled monitor on each trigger except `manual`, `automation_fire` and `automation_item`**, and saving a second one is refused. `manual` is not limited — nothing fires it on its own, so any number of monitors can wait there to be called — and neither are the two automation gates: each automation names its own gate.

What each surface does with the rule:

| Surface | Behaviour |
|---|---|
| The agent editor, and `POST`/`PATCH` on the agents API | Refuses a save that would put a second enabled monitor on a trigger another enabled monitor holds, naming the agent in the way. Only a save that changes the monitor's trigger, its `enabled` flag or its role is judged — renaming one, editing its conditions or uploading instructions is not. |
| `wayai push` and `wayai diff` | Judged on the configuration the push would produce, not one agent at a time — so two monitors can SWAP triggers in a single push, and a push that replaces a monitor with another on the same trigger lands. A push that would leave two enabled monitors sharing a trigger is refused, with no agent change applied; `wayai diff` reports the same refusal before you push. |
| Publishing a preview to production, and syncing preview → production | Not re-checked. These copy a configuration that was already accepted where it was authored. |

**A monitor with no `monitor_config` holds `idle`.** An absent `trigger` *is* `idle`, and that is true of a monitor carrying no `monitor_config` at all — so such a monitor takes the hub's idle slot, and having no `delay_seconds` to run on, it schedules nothing there. It counts for this rule: a second `idle` monitor beside it is refused naming it. Give it a `delay_seconds` and it becomes the hub's working idle monitor; otherwise move it to another trigger, disable it, or delete it.

**A hub that already has two.** Nothing limited monitors before this rule, so a hub can still hold a pair — most often a monitor that predates `monitor_config` sitting beside a working one. The rule never blocks a save or a push that does not make it worse, including the one that repairs it by disabling or moving one of them. Until then only the first of the pair is reachable, and if that one is the monitor with no `monitor_config`, nothing runs on that trigger at all. `wayai pull` lists them.

### `history_messages` and `include_tool_results`

These shape what a monitor on any trigger but `idle` and the automation gates READS, and are refused on an `idle` monitor, which runs as a full turn and takes the ordinary history window, and on an `automation_fire` or `automation_item` gate, which reads no conversation.

| Key | Meaning |
|---|---|
| `history_messages` | How many of the newest messages the monitor sees. Default 10, maximum 100. Tool calls and their results do not count toward it: the ones made among those messages come along, up to the 50 most recent calls with their results. Keep it small — a closed-set monitor's accuracy falls as unrelated content grows. |
| `include_tool_results` | `false` by default: the monitor's window shows each tool call — that a tool ran, and with what — but not what it returned (a harness-backed agent's tool activity is not shown). `true` also shows what a tool that keeps its calls in history (its `keep_in_history`) returned; on a reply gate it shows what every tool returned while the draft was written, up to the 50 most recent results (see [the reply gate](#the-reply-gate--assistant_reply)). Set `true` only when the monitor's judgement depends on a tool's output. |

**`delay_seconds` belongs to `idle` and is required for it.** An `idle` monitor — one that says so, or one that omits `trigger` entirely — must declare a delay of at least 10 seconds, and a push without one is refused. The other triggers do not use a delay and may omit it.

### `rules` and `fallback`

A `user_message` monitor can act on what it found, and so can an `assistant_reply` one (the reply gate), a `manual` one when another monitor runs it, and a `call_utterance` one on a live call. `rules` is an ordered list: the first rule whose conditions ALL hold selects an action, and `fallback` supplies one when no rule matched. Both are refused on `idle`, which has nothing to interpret them, and `fallback` is refused on `call_utterance` too (see [Steering a live call](#steering-a-live-call--call_utterance), which also narrows what its rules may do).

```yaml
monitor_config:
  trigger: user_message
  history_messages: 10
  rules:
    - when:                                   # every condition must hold (AND)
        - variable: urgency
          operator: "="
          value: high
        - variable: urgency_confidence        # a confidence — see "Conditions are the same conditions" below
          operator: ">="
          value: 0.8
      action:
        kind: call_tool
        tool_name: notify_ops                 # an external tool assigned to THIS monitor
        args:
          level: { from_variable: urgency }   # a value the monitor produced
          note:  { const: escalate }          # a value you wrote
  fallback:
    kind: none                                # the default: do nothing
```

**Rules need structured output, on every trigger.** A rule reads variables, and a variable comes only from a structured answer — so a monitor with `rules` must set a [`response_format`](#response-format-structured-output) whose schema carries the variables its rules read (`urgency` and `urgency_confidence` above), each declared in its `evaluation_variables`. The examples in this section show only `monitor_config`. On text output no rule could ever match: a `user_message` or `manual` monitor would never run a rule's action, and a reply gate would send every reply unjudged. The settings view shows the response format read-only, so set it with `wayai push`. A `fallback` alone needs none.

- **Creating such a monitor, or turning one into it, is refused** — in the agent editor, on the agents API, and by `wayai push`. That includes adding rules to a monitor on text output, dropping the `response_format` of a monitor with rules, and moving a text-output monitor with rules onto another trigger.
- **A monitor saved before this rule still saves** in the editor and on the agents API, on the trigger it was saved on — renamed, disabled or otherwise edited — and publishing or replicating its hub copies it as it is. The editor flags it beside its rules, and each run whose rules could not decide is recorded as unjudged; a reply gate also logs each reply it lets through that way.
- **`wayai push` refuses its declaration** until the YAML sets a `response_format` or drops the rules, and nothing else in that push is applied until it does. `wayai pull` of such a hub gives you exactly that YAML, so fix it before your next push.
- **A rule on a variable nothing declares** (a typo, or one deactivated since) can never match, and is not reported as unjudged — declare it.

**Conditions are the same conditions.** `when` uses the operators `flag_conditions` uses, over the same variables. The difference is quantification: every condition in a `when` must hold, while `flag_conditions` flags on any single match. A threshold is just a condition on a `{field}_confidence` variable — there is no separate threshold setting. A decisions model reports a calibrated `{field}_confidence` for every field of its answer (declare it in `evaluation_variables` as a number — a fire gate needs no declaration — and leave it out of `schema_json`, which it cannot answer); on any other model, a `{field}_confidence` number exists only if your `schema_json` asks for it, and then it is the model's own estimate.

**The model never names a tool or an argument.** It produces values. Your rule decides which tool runs and which argument each value fills — either `from_variable` (something the monitor decided) or `const` (something you wrote). A value coming back as text is passed to the tool as a value and nothing else; it is validated by that tool's own schema exactly as the answering agent's tool calls are.

**One call per message.** First match wins; later rules are not tried, and a monitor makes at most one tool call per end-user message.

**The tool must be assigned to the monitor itself.** A rule naming a tool the monitor does not carry is refused when you save it, and refused again at run time if the tool is unassigned later. Assigning it to another agent is not enough — a monitor reaches only its own tools. The order is: create the monitor, assign its tools, then add the rule. A rule naming a tool you have disabled on the monitor still saves, but the tool does not run: the run is recorded as a failed call, and the end user is answered as usual. The rule did match, so its `fallback` does not run.

**Available actions.** `call_tool`, and `none` (evaluate and flag, but do nothing) — which is also the default `fallback`. On `user_message`, also `end_without_reply`: the end user's turn ends before the answering agent replies, nothing is sent, and the conversation stays with the agent for the end user's next message — a way to let a 👍 or a "thanks" pass without an answer. Refused on every other trigger. Holding a reply (`hold`) and asking for one revision of it (`rewrite`) belong to the reply gate (`assistant_reply`) — see [The reply gate](#the-reply-gate--assistant_reply) — and are refused on every other trigger. `steer` belongs to `call_utterance` alone, `run` and `run_with_agent` to `automation_fire` alone ([An automation's fire gate](#an-automations-fire-gate--automation_fire)), `start` and `start_with_agent` to `automation_item` alone ([An automation's item gate](#an-automations-item-gate--automation_item)), and `skip` to those two.

**What a rule can call.** `update_state`, `schedule_followup`, `insert_note`, `run_monitor`, `transfer_to_agent`, `transfer_to_team`, and this hub's own external HTTP and MCP tools. Nothing else — the list is what rules may call, not what they may not, so a tool is unavailable to a rule unless it is named here. A `call_utterance` rule may call fewer — see [Steering a live call](#steering-a-live-call--call_utterance).

Why the others are not on it. `close_conversation` and `update_kanban_status` (a move to a status you marked terminal ends the conversation) decide whether the conversation is still open, which this turn settled before the monitor ran — so the call would change the conversation record without changing the reply the end user is about to get. `consult_agent` would run a second model call inside the end user's wait. Assign any of them to the answering agent instead, which can act on them mid-reply.

#### Briefing the answering agent — `insert_note`

A monitor judges the end user's message before the answering agent replies. `insert_note` is how it passes what it found forward: **you** write the sentence, the monitor's variables are filled into it, and the answering agent reads it as context for that one reply.

```yaml
# on the monitor agent
tools:
  native:
    - insert_note

# in the monitor's rules
      action:
        kind: call_tool
        tool_name: insert_note
        args:
          template:
            const: "This customer is {{urgency}} urgency and sounds {{sentiment}}. Lead with an apology and skip the upsell."
```

**You write the note, not the model.** `template` must be a constant you wrote — it cannot come from a variable. The answering agent reads the note as guidance, so its sentences have to be yours; a note whose whole text came from a model would be instructions written by whoever sent the message being judged. Variables go *inside* your sentence as `{{variable_name}}`, where they arrive as data. A rule whose template comes from a variable is refused when you save it, and refused again at run time.

**It reaches this reply only.** The note is gone once the reply is written — it is not part of the conversation and the agent never sees it again. That is what makes it safe to say something true only of this message. To leave something durable instead, use `update_state`, which the answering agent reads through `{{state(slug)}}` from the end user's *next* message onward.

**Keep a copy for your team.** Add `keep_in_history: { const: true }` and the note is also recorded in the conversation for the support team to read. **The end user never receives it or sees it**, on any channel or in any app view. It still does not come back to the agent on later replies.

**Only a monitor can hold this tool.** Assigning `insert_note` to a pilot, a specialist or any other agent is refused — in the editor, in `wayai push`, and through the API. Nothing else has a reply to brief.

**One note per message**, like every rule action: the first matching rule wins. A variable the monitor did not produce this run comes out as nothing rather than cancelling the note, and the names it could not fill are recorded with the run. A very long note is shortened.

**Unlike every other tool a rule can call, this one costs nothing to run** — no waiting, no external call, and no operation on your bill. It does make the answering agent's prompt slightly longer.

#### Chaining monitors — `run_monitor`

One monitor can run another. The caller judges every message cheaply; on the rare path its rule calls `run_monitor`, and a second monitor — one you keep on `trigger: manual` — takes a closer look and acts on **its own** rules.

```yaml
# the caller, on every end-user message
monitor_config:
  trigger: user_message
  rules:
    - when: [{ variable: urgency, operator: "=", value: high }]
      action:
        kind: call_tool
        tool_name: run_monitor
        args:
          monitor_name: { const: Refund Judge }   # ← a manual monitor on this hub

# the callee
monitor_config:
  trigger: manual
  rules:
    - when: [{ variable: refund_risk, operator: ">=", value: 4 }]
      action:
        kind: call_tool
        tool_name: transfer_to_team
        args: { team_name: { const: Tier 2 Support } }
```

**The callee acts on its own rules, and tells the caller nothing.** What it found is recorded against the callee, not returned to the caller — so a cascade cannot be used to let a caller do something its own rules may not. The callee's rules go through the same list of what a rule can call.

**The callee must be `manual`.** That is what keeps it from also running on its own, and it is checked when you save the rule *and* again each time the rule fires — because a monitor can be renamed, disabled, deleted, re-roled or moved to another trigger long after the rule was written. When any of that has happened the run is skipped and the reason is recorded; the end user is answered exactly as if no rule had matched.

**`monitor_name` names a monitor, and must be a `const` you write.** It chooses which monitor runs, so it cannot come from a variable. It is a *name*, not an id, which is why a cascade keeps working after `wayai push`, `wayai pull`, publishing a preview, syncing, or replicating a hub — the name means the same thing on the far side. Rename the callee and you must update the rule, exactly as you would after renaming a tool a rule calls.

**Limits, so one message cannot spend an unbounded amount of work.** A chain may be **three** callees deep, and a monitor already in the current chain cannot be called again — so a loop is refused rather than run. Those two bound it completely: a monitor takes at most one action per run, so a cascade is a single chain and never branches. Each limit records which one stopped it.

**Each run is recorded separately.** Every monitor in the chain writes its own entry, carrying its depth and which run invoked it, so you can read the whole cascade back afterwards.

**The callee is told what the caller found.** The caller's variables are passed to it as context, so the callee can look closer at a judgement already made rather than re-deriving it. It still produces its **own** variables, and its rules read those — not the caller's.

**What it costs.** Each callee is another model call inside the same end user's wait — a cascade of two monitors is two calls before the reply begins. No callee starts a turn of its own, so none of them adds a *turn* to your bill — but the time they add is part of the same turn, and a turn is billed for how long it runs as well as for starting. A cascade that makes a reply take noticeably longer costs noticeably more. Prefer a cheap closed-set caller that only cascades on the rare path.

**Handing the conversation over is the one thing a rule can change about who writes this reply.** The two transfer tools are on the list precisely because changing who responds is what they are for, and a rule's transfer takes effect on the SAME message rather than the next one:

- `transfer_to_team` — the conversation becomes a person's, and the AI says nothing at all on this message. This is the escalation judge: your monitor reads the end user's message, decides it needs a human, and no AI reply is sent.
- `transfer_to_agent` — the AI you named answers instead of the one that would have. It answers from its own instructions, its own context and its own tools, not the original agent's.

Both are declared under `tools.delegation` and assigned to the monitor — that is the only place these two tools can be declared, for a monitor exactly as for a pilot. **Where each one gets its destination differs, and it is the same difference a pilot sees:**

- `transfer_to_team` goes to the team you pinned as the delegation's `target`. The rule must still pass `team_name` — the tool requires it — but that value does not choose the team: the conversation, the handoff note and the tool's result all follow the pin. Declare one delegation per destination team and let the rule pick which one to call.
- `transfer_to_agent` goes to the agent the CALL names, not to the delegation's `target`. So `agent_name` is what decides, and the rule must supply it.

```yaml
# on the monitor agent
tools:
  delegation:
    - type: team
      tool: transfer_to_team
      target: Tier 2 Support          # ← this is where a transfer_to_team rule goes
    - type: agent
      tool: transfer_to_agent
      target: Refunds Specialist

# in the monitor's rules
      action:
        kind: call_tool
        tool_name: transfer_to_team
        args:
          team_name: { const: Tier 2 Support }        # ← matches the target above
      action:
        kind: call_tool
        tool_name: transfer_to_agent
        args:
          agent_name: { const: Refunds Specialist }   # ← this is what routes it
```

A team handoff puts the conversation in that team's queue, unclaimed — one of its members picks it up in the support UI, exactly as for a handoff from a pilot. Other teams no longer see it. A team that is deleted or has nobody on it leaves the conversation in the hub's unassigned queue instead, or, on a hub with a default team, on the team the conversation is on, else on the default team, going to the queue only when nobody on either can answer ([`transfer_to_team`](#delegation-flow)).

> **On an account-mode hub, neither the pinned target nor `team_name` chooses the team.** When the hub's `support_model` is `account`, every `transfer_to_team` — from a rule or from a pilot — lands on the end user's own assigned team, falling back to the hub's default team, and fails if the hub has neither. Set the end user's team (or a hub default) rather than expecting the delegation's `target` to route the escalation.

A transfer that cannot be carried out — an agent that is disabled, on the other track, or named by something that resolves to nothing — is recorded as a failed call and changes nothing: the original agent answers as it would have. The usual transfer rules still apply; a rule is simply another caller.

**What a transfer costs.** The end user waits for two replies' worth of work rather than one: the monitor's own call, then the incoming agent's. A team handoff has no second model call — nothing answers. Neither adds an operation of its own to your bill; what they add is the time the conversation spends being handled, which is metered as one continuous stretch rather than twice over. And the monitor judges once per end-user message — it does not run again on the message it handed over.

**An argument that is not a plain value.** A rule's arguments are text, numbers and true/false. A tool that expects an object or a list still works — write the value as JSON in a constant and it is read back as the shape the tool declares:

```yaml
      action:
        kind: call_tool
        tool_name: update_state
        args:
          state_slug: { const: triage }
          updates:    { const: '{"urgency":"high"}' }
```

**A tool's own follow-on actions do not run from a rule.** If you have configured a tool with composed actions — a chain that fires after it succeeds — that chain is skipped when a rule calls it. It still runs normally when the answering agent calls the same tool. Without that, a chain ending in "close the conversation" would reach from a rule the very thing the list above excludes.

**Telling the answering agent what the monitor found.** Not on this turn. The agent's instructions and its state block are both assembled before the monitor runs, so a state a rule writes is read on the end user's NEXT message. A rule is for acting — writing state, notifying a system, scheduling a follow-up, handing the conversation over — not for briefing the reply the end user is waiting for. (A transfer is the exception that proves it: the incoming agent assembles its own instructions and state from scratch, so it sees what the rule wrote.)

**One reply per message, from whoever owns the conversation.** Every rule but a transfer and `end_without_reply` leaves the reply exactly as it was: the tool succeeds, fails or is refused, and the end user is answered once, by the agent this turn had already chosen. A transfer changes WHO answers, never HOW MANY times — after a handoff to an agent the end user gets one reply, from the new agent; after a handoff to a team, none. After `end_without_reply` the end user gets none either, and the agent still owns the conversation. What every rule costs is time: its tool call adds its own wait to the reply, bounded at a few seconds, after which the call is abandoned and the turn goes on without it — and a transfer abandoned that way is treated as not having happened, so the original agent still answers.

**Where to see what happened.** A run records which rule matched, which tool it named, and whether the call was refused or failed, beside the monitor's own output.

Omit the key to leave the current value untouched; set `monitor_config: null` to clear it. Configurable from the UI in the monitor agent's detail view (Agents tab) and through `wayai pull` / `wayai push`. (Previously a hub-level Overview setting — relocated to the monitor agent.)

---

## `enabled` Behavior

When `enabled: false`:
- The agent is skipped during conversation routing
- Existing conversations already attached to this agent stay attached (the agent is not re-routed automatically)
- Delegation tools targeting this agent will fail at runtime
- Pull continues to round-trip the agent (it's still part of the hub config)

Use `enabled: false` to take an agent offline without deleting it — its config, instructions, and history stay intact.

---

## `include_message_timestamps` Behavior

When `true`, every user message in the LLM history is augmented — the stamp is **appended to the same line** after the message content, space-separated:

```
The user's actual message text [2026-04-30 14:30:00 (America/New_York), Thursday, afternoon]
```

The hub's `timezone` setting determines the timezone shown; the weekday and the `daypart` (`morning` before 12:00, `afternoon` until 18:00, `night` after) are computed from the timestamp. The `daypart` is a coarse English label the model maps to the locale-appropriate greeting (e.g. pt `bom dia` / `boa tarde` / `boa noite`) instead of re-deriving the bucket from the clock.

Use this when:
- The agent reasons about time deltas ("how long since the last message?")
- The agent needs to know business hours / day-of-week
- Followup logic depends on absolute time

Skip this for agents where temporal context is irrelevant — the extra tokens add up over long histories.

**`include_message_timestamps` vs `{{now()}}` — pick by granularity.** This setting is the **per-message** way to give temporal context (a `[timestamp, weekday, daypart]` on *every* user message). The other way is `{{now()}}` in `additional_context_template` — a **single per-turn "now"** (see [`instructions.md`](instructions.md#additional-context-cache-friendly)). Both are cache-safe (neither touches the cached system-prompt prefix) and both resolve into eval replay, so the choice is purely granularity: reach for `{{now()}}` when the agent only needs the current time, and this setting when it must reason about *when each* message arrived. They compose — you can set both — but don't enable per-message timestamps just to answer "what time is it now?"; that's `{{now()}}`'s job and it's leaner.

### The reply gate — `assistant_reply`

A monitor on `trigger: assistant_reply` reads the reply the answering agent has just drafted — **before any of it is sent** — and decides what happens to it.

```yaml
monitor_config:
  trigger: assistant_reply
  rules:
    - when: [{ variable: tone, operator: "=", value: inappropriate }]
      action: { kind: hold }
    - when: [{ variable: promises_refund, operator: "=", value: true }]
      action:
        kind: call_tool
        tool_name: notify_ops
        args: { note: { const: "AI promised a refund" } }
```

**A gate with rules needs structured output**, as every monitor with rules does — here, a schema carrying `tone` and `promises_refund`. See [`rules` and `fallback`](#rules-and-fallback).

**What it judges.** The same window a `user_message` monitor reads, plus the draft, labelled as the reply not yet sent. A callee it runs with `run_monitor` is shown the draft too.

With [`include_tool_results: true`](#history_messages-and-include_tool_results), a gate is also shown what the answering agent's tools returned while it wrote the draft — up to the 50 most recent results, whether or not a tool keeps its calls in history, and however small `history_messages` is — so a rule that asks whether a figure has a source can find it. A callee with the option on is shown them too. **What the agent took from its own instructions is not shown**: a price written in its prompt looks unsourced to the gate, so keep facts a gate must verify in files or tools the agent reads.

**Actions.**

| Action | What happens |
|---|---|
| `none` | The reply is sent as drafted. |
| `call_tool` | The tool runs, then the reply is sent as drafted. |
| `hold` | The reply is **not sent**. It is kept in the conversation for your support team to read — the end user never receives it or sees it, on any channel or in any app view. The conversation is flagged and moved to the team, unclaimed, where a person decides what to send: to the hub's unassigned queue, which every team sees, or on a hub whose `support_model` is `account`, to the end user's own team, or on a hub with a default team, to the team the conversation is on, else the default team (in each case the queue only when no enabled member of those teams has joined). If moving it fails, the reply is still held and the conversation still flagged. |
| `rewrite` | The answering agent is asked **once** to revise its reply, following a `note` you write. It revises the text only: it sees what its tools returned while it answered (up to the 50 most recent results) and the files it was shown — the end user's attachments on the message it answered, and any image or PDF it opened while answering — and none of its tools runs again. The gate then judges the revision: if it passes, the **revision** is sent and the original never is. If the gate objects again — a second `rewrite` or a `hold` — or anything on the way fails, the reply is **held** as above. |

```yaml
      action:
        kind: rewrite
        note: "Remove the discount — only a manager can offer one."   # your words; required
```

**A rewrite never sends text the gate has not passed.** There is one revision per reply, never a loop. If the revision cannot be made (the agent's model fails, is too slow, returns nothing, or tries to call a tool instead of replying — the call is not run), or the gate cannot judge the revision, the reply is held rather than sent. The note is yours: it is shown to the answering agent as guidance for that one revision, and not kept in the conversation.

**What a gate's rule can call.** Everything a `user_message` rule can, except two, because the reply already exists when the gate runs:

- `transfer_to_agent` — it would have another agent answer the same message a second time. Refused when you save it and again when it fires.
- `insert_note` — there is no agent left to brief. Refused when you save it; a `manual` monitor the gate runs has its note refused when it fires, and the reason is recorded.

`transfer_to_team` is allowed: the reply is sent, and the conversation then belongs to the team. Nothing a gate's rule calls makes the AI answer again on this message.

**It judges every reply the agent writes that would reach the end user** — including the reply of an agent a transfer just handed the conversation to, a retried reply, a scheduled follow-up, and replies in an evaluation run. It never judges a Copilot suggestion or any other reply written for your team, which the end user never sees anyway.

**What changes for a hub with a gate.**

- **No token streaming, no mid-reply updates.** On a streaming app, the reply appears whole once the gate has passed it, instead of word by word. Text the agent would otherwise send while it works ("Let me check that for you…") is not sent. Neither can be taken back once shown, and the gate has not judged them yet.
- **It adds its own latency to every reply**, as a `user_message` monitor does — keep it on a fast model. If its model fails, is misconfigured, returns nothing usable, answers without a variable its rules read, or is too slow, the gate is skipped and **the reply is sent**: a gate that could not judge never leaves the end user unanswered. (A revision the gate cannot judge is the exception: the gate already objected to the original, so it is held.)
- **A rewrite adds a second answering-agent call and a second gate judgement** to that reply, all inside the end user's wait. The files the answering agent was shown are sent to the revision again, so the model's tokens for them are spent a second time.
- **Cost.** The gate starts no turn of its own; the time it adds is part of the same turn, and a turn is billed for how long it runs.

**What a gate does not cover.** Anything the answering agent's own **tools** send while it works — `send_files` and the message it carries, a `react_to_message` reaction, or an external tool that messages the end user — goes out before any reply exists, so the gate never sees it. Assign such tools with that in mind. And when the model provider **refuses** to answer a message, the agent writes no reply, and the gate has nothing to judge and leaves no record: on a text conversation the end user gets WayAI's fixed notice in the hub's language ("An error occurred processing your message. Please try again."); on a voice call the caller hears the voice's own apology instead (see [`../calls.md` → Answers and progress cues](../calls.md#answers-and-progress-cues)).

**On a hosted agent** (a `Claude Agent (Managed)` connection), the gate judges the reply once the agent's session finishes its turn, before the reply is sent, with the same window and actions. With `include_tool_results`, it is shown what WayAI's tools returned to the agent during the turn; what the session runs on its own (its built-in tools, a server it calls directly) is not shown. What differs:

- **`rewrite` holds the reply instead.** A hosted agent writes only inside its own session, so it cannot be asked for a revision outside it; the reply is held as `hold` holds it.
- **A held reply stays in the agent's own session.** It is held from the end user as above, and no other agent, and no session rebuilt from the conversation, reads it as something the agent said; but the agent's own session remembers writing it until that session is recreated.
- **A held reply's turn-ending actions are not carried out.** A hosted agent's calls that close the conversation, transfer it or move it on the kanban take effect once its reply is sent; when the reply is held they never do, and the conversation goes to your team as it is.
- **The gate's time is not billed.** A hosted agent's turn is billed for the compute its session reports, which the gate does not add to.

**When a hosted agent's turn fails and the hub's fallback connection answers instead**, that reply is written by a model, and the gate judges it as it judges any model reply: none of the differences above apply. `rewrite` asks the fallback connection's model for the revision, and the turn is billed for how long it runs.

**One enabled gate per hub**, like the other firing triggers.

### Steering a live call — `call_utterance`

A monitor on `trigger: call_utterance` watches a live voice call ([`../calls.md`](../calls.md)) while its transcript grows — both speakers' words, before an utterance is even final — and its rules can correct the voice as the call goes on. While WayAI has voice calls turned off, creating an enabled one, moving an enabled monitor onto the trigger, or turning one on is refused (`Voice calls are not enabled for this platform, so a call_utterance monitor cannot be created or turned on`); what stays allowed is in [`../calls.md` → When Voice Calls Are Off](../calls.md#when-voice-calls-are-off).

**It is not a gate.** The voice's own words — its greeting, its fillers, how it phrases an answer — reach the caller before any check sees them, and no reply gate judges them. A steer cannot un-say anything; it changes what the voice says next.

```yaml
# agents/call-steering.yaml
name: Call Steering
role: monitor
connection: openrouter              # an LLM connection
monitor_config:
  trigger: call_utterance
  speaker: caller                   # caller | voice | both (default)
  rules:
    - when:
        - { variable: caller_upset, operator: "=", value: true }
        - { variable: caller_upset_confidence, operator: ">=", value: 0.9 }
      action:
        kind: steer
        note: "The caller is upset. Apologize briefly, slow down, and keep your answers short."
response_format:
  schema_name: call_check
  schema_json:
    type: object
    properties:
      caller_upset: { type: boolean, description: "The caller sounds upset or frustrated." }
      caller_upset_confidence: { type: number, description: "How sure you are, from 0 to 1." }
    required: [caller_upset, caller_upset_confidence]
    additionalProperties: false
evaluation_variables:
  - { name: caller_upset, type: boolean }
  - { name: caller_upset_confidence, type: number }
```

**When it checks.** After every sentence or two of new speech from the side `speaker` names (`caller`, `voice`, or `both`, the default), one check at a time per call. Whatever `speaker` says, a check reads both sides: the conversation's newest messages (`history_messages`, as on `user_message`) plus the newest part of the call's transcript, labelled by speaker. The voice's fillers ("one moment") are read too — they are the voice's own speech. As on `user_message`, the model is offered no tools; its rules call them.

**Every rule must be high-confidence.** A transcript can be misheard, so each `call_utterance` rule needs a condition on a `{field}_confidence` variable that the monitor declares in its `evaluation_variables` as a number, compared `>=` a value from `0.9` to `1` (or `>` a value from `0.9` up to, not including, `1`). A rule without one is refused on every surface. At run time, a rule whose confidence did not come back as a number steps aside for that check. Where a confidence comes from — a decisions model, or your own schema as in the example — is under [Conditions are the same conditions](#rules-and-fallback). Either way a confident monitor can be confidently wrong about a misheard call, so test it on real calls.

**Actions.**

| Action | What happens |
|---|---|
| `steer` | The rule's `note` — your words, at most 500 characters — is given to the voice as an instruction, exactly as written, and the voice changes course without saying the correction. Nothing the monitor produced, and so nothing the caller said, ever reaches the voice this way. |
| `call_tool` | Only a tool a call would run **without** the caller's spoken confirmation ([`../calls.md` → Spoken confirmation](../calls.md#spoken-confirmation-of-actions)), because nobody confirms what a rule does: `update_state`, `transfer_to_agent`, `transfer_to_team` (a transfer to the team ends the call — see [How Calls End](../calls.md#how-calls-end)), and this hub's own HTTP tools that only read (GET, HEAD or OPTIONS). Refused: MCP tools, `schedule_followup` and `run_monitor` (a call would hold them), and `insert_note` (a check has no reply to brief). |
| `none` | Nothing. |

**Refused on this trigger:** `fallback` (it would act on every check), `flag_conditions` (a check never flags the conversation), `hold` and `rewrite` (there is no drafted reply), and a blank `note`. Like every monitor with `rules`, it needs a `response_format` ([`rules` and `fallback`](#rules-and-fallback)).

**Caps, per call.** Each rule acts at most once in a call. A call takes at most **3 steers** — a steer stays in the voice's instructions for the rest of the call — and at most **300 checks** (about half an hour of continuous speech); past that the call goes on unsteered. Once no rule can act again, the call's checks stop. A call that started without a `call_utterance` monitor is never checked: one added during a call steers from the next call.

**Cost.** A check starts no turn and bills no operation of its own — its time is inside the call's minutes — but each check is a model call on the monitor's connection, billed by your provider. A hub with no `call_utterance` monitor is never checked.

### An automation's fire gate — `automation_fire`

A monitor on `trigger: automation_fire` is an automation's **gate** ([`../automations.md` → Gates](../automations.md#gates)): before each run of an automation whose `gate.monitor` names it, it answers its questions about the run, and its rules decide whether the run fires. It never runs on a conversation, and no conversation exists while it decides.

```yaml
# agents/holiday-check.yaml
role: monitor
settings:
  model: jev-latest                 # a decisions model — required
response_format:
  type: json_schema
  schema_name: gate
  schema_json:
    type: object
    properties:
      holiday: { type: boolean, description: "Is the run's local date a public holiday?" }
monitor_config:
  trigger: automation_fire
  rules:
    - when: [{ variable: holiday, operator: "=", value: true }]
      action: { kind: skip }
  fallback: { kind: run }
```

| Action | Does |
|---|---|
| `run` | The run fires as configured. |
| `run_with_agent` | The run fires with `agent` — another of the hub's agents, by name — in place of the automation's own (a `run_agent` automation only). |
| `skip` | The run does not fire. |

- **Only these three.** A gate has no tools and no conversation, so `none`, `call_tool`, `hold`, `rewrite` and `steer` are refused on it — and its three actions are refused on every other trigger. With no rule matching and no `fallback`, the run is **skipped**.
- **A decisions model only.** An automation can name the monitor as its gate only while its model is a decisions model — a save, a push and a publish refuse any other. Each run also needs the monitor enabled and on a connection that serves decisions models (OpenRouter or TypeSafe), which only the run checks: a gate moved off a decisions model later, disabled, or on another connection skips every run of the automations it gates with the reason shown, until it is fixed.
- **Its conditions read its answer directly**: each field of its schema and its `{field}_confidence`. A gate needs no `evaluation_variables`.
- **Refused on this trigger:** `flag_conditions` (there is no conversation to flag), `history_messages` and `include_tool_results` (there is no conversation to read). Like every monitor with `rules`, it needs a `response_format`.
- **Not limited per hub**: each automation names its own gate, and several automations may share one.
- **Cost.** One operation for every so many decisions, a number the platform sets, billed to the organization; each decision is also a model call on the monitor's connection, billed by your provider.

### An automation's item gate — `automation_item`

A monitor on `trigger: automation_item` is an automation's **item gate** ([`../automations.md` → Item Gates](../automations.md#item-gates)): for each contact of a run of an automation that targets a contact list and whose `gate.monitor` names it, before anything is started for that contact, it answers its questions about the contact, and its rules decide whether that contact's work starts. It reads the automation, the run and the contact — its name, labels and metadata, never its phone, email or Instagram id — and never a conversation.

```yaml
# agents/renewal-fit.yaml
role: monitor
settings:
  model: jev-latest                 # a decisions model — required
response_format:
  type: json_schema
  schema_name: item
  schema_json:
    type: object
    properties:
      fit: { type: string, enum: [send, senior, skip], description: "What should this customer get?" }
monitor_config:
  trigger: automation_item
  rules:
    - when: [{ variable: fit, operator: "=", value: skip }]
      action: { kind: skip }
    - when: [{ variable: fit, operator: "=", value: senior }]
      action: { kind: start_with_agent, agent: "Senior Agent" }
  fallback: { kind: start }
```

| Action | Does |
|---|---|
| `start` | The contact's work starts as configured. |
| `start_with_agent` | It starts with `agent` — another of the hub's agents, by name — in place of the automation's own (a `run_agent` automation only). |
| `skip` | Nothing is started for the contact. |

- **Only these three**, and only on a contact-list automation: an automation that targets no list takes a fire gate (`automation_fire`) instead. With no rule matching and no `fallback`, the contact is **skipped**.
- Everything else is as for a fire gate above: a decisions model only, conditions that read its answer directly, `flag_conditions`, `history_messages` and `include_tool_results` refused, not limited per hub, and the same cost — one operation for every so many decisions, counted per contact.

