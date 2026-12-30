# Native Tools

Tools provided by native connectors. Added to agents by listing them under `tools.native` in `agents/<slug>.yaml` and running `wayai push`. This file mirrors the platform catalog (`packages/core/src/catalog/native-tools.ts` + `native-tool-schemas.ts`) — every tool below exists with exactly this name; a name not listed here does not exist.

All tools belong to the **Wayai** connector (auto-created and enabled with every hub — no setup).

## Table of Contents
- [YAML form](#yaml-form)
- [Conversation Tools](#conversation-tools)
- [State Tools](#state-tools)
- [Skill & File Tools](#skill--file-tools)
- [Code Sandbox Tools](#code-sandbox-tools) (and `run_script`)
- [Repository Tools](#repository-tools)
- [Community Tools](#community-tools)
- [Performance Tools](#performance-tools)
- [Skill Tools](#skill-tools)
- [History & Summary Tools](#history--summary-tools)
- [Meta Tools](#meta-tools)
- [MCP Tools](#mcp-tools)
- [Quick Reference](#quick-reference)

## YAML form

Two forms are accepted under `tools.native`:

```yaml
tools:
  native:
    - update_kanban_status                                     # short form: catalog defaults
    - name: get_tool_schema                                    # object form: per-instance overrides
      keep_in_history: true
    - name: generate_monthly_report
      expose_schema_to_llm: false
    - name: send_files
      enabled: false
```

| Field | Default | Notes |
|-------|---------|-------|
| `name` | required | Native tool name (must match catalog) |
| `id` | set by `wayai pull` | Stable tool_id for rename safety; do not author manually |
| `keep_in_history` | catalog default | When set, controls whether this tool's call/result remain in agent history. Omit to leave the existing value untouched (no diff). |
| `expose_schema_to_llm` | `true` | When `false`, the tool's schema is excluded from the agent's inline tool list (token optimization). Reachable via `execute_tool`. The value is `true` or `false`, and a push refuses anything else. Omit to leave untouched. |
| `enabled` | `true` for a new tool | `false` turns the tool off, `true` turns it back on. Omit to leave untouched. See [A disabled tool does not run](#usage-requirements). |
| `callable_from_code` | no choice | `true` lets a script ([`run_script`](#run_script)) call the tool, `false` keeps it to the agent. Unlike the fields above, an entry without it, the plain name form included, returns the tool to no choice. See [Who may call a tool from code](#who-may-call-a-tool-from-code). |
| `callable_from_sandbox` | `false` | `true` lets a program the agent runs with [`bash`](#bash) call the tool itself, a read or a write ([Calling tools from a program](#calling-tools-from-a-program)). Also on `tools.mcp` and `tools.custom` entries, never on a function, `run_list` or a tool code may never call. It is apart from `callable_from_code`: neither opens nor closes the other. An entry without it turns it off. Its answers then reach the sandbox, whatever [its network setting](roles-and-settings.md#hub-data-and-the-internet). |

Other native fields (schema, instructions, operation) come from the platform catalog and are not round-trippable via YAML.

A key that a tool entry does not take, under `tools.native`, `tools.mcp`, `tools.delegation` or `tools.custom`, is not applied: `wayai push` and `wayai diff` warn, naming the key, the tool and the agent.

---

## Conversation Tools

Routing, workflow, and delivery. (Replying with plain text needs no tool — delivery is automatic.)

### transfer_to_agent

Hand off the conversation to another AI agent on the same track (specialist, or back to the entry pilot/copilot as router). The harness reinvokes the target immediately — call it silently (see [roles-and-settings.md](roles-and-settings.md#delegation-flow)).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `agent_name` | string | Yes | Name of the AI agent to transfer to |

### transfer_to_team

Hand off the conversation to a human support team. The result returns to the caller — confirm to the user *after* the call, from the result: it names the team the conversation landed on, or says it went to the hub's unassigned queue ([roles-and-settings.md](roles-and-settings.md#delegation-flow) says when), or, on the rare call where that could not be read, only that it went to the support team.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `team_name` | string | Yes | Name of the team to transfer to, read only on a tool with no team of its own on a hub not in account mode (a push is refused when the tool's `target:` names a team neither the hub nor the file's `teams:` holds; an unknown name here fails the call only on a tool left with no team) |

### consult_agent

Consult another agent for advice without transferring; the advice returns to the caller. An advisor on a hosted agent connection is refused before it is asked: advisors run only on model connections ([roles-and-settings.md → Agent Settings](roles-and-settings.md#agent-settings)).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `agent_name` | string | Yes | Name of the AI agent to consult |
| `consult_question` | string | Yes | The specific question to ask |

### delegate_to_hub

Delegate a self-contained request to **another hub**, which handles it as a task conversation. **Asynchronous:** the tool returns as soon as the request is handed over, and the target hub's answer is posted into the consult thread later — the calling agent must end its turn, never wait for the result.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `request` | string | Yes | The task to delegate, phrased so the target hub can act on it without seeing this conversation |

The target hub and the context boundary are **admin configuration on the tool**, not model choices. In YAML:

```yaml
- type: hub
  tool: delegate_to_hub
  target: Billing Hub        # a PRODUCTION (published) hub in the same organization
  context_boundary: summary  # instruction | summary | transcript
```

- **`target`** must be a published (**production**) **`hub_type: task`** hub in the **same organization**, and not a [personal hub](../own-ai-plan.md#personal-hub), which takes no work from other hubs. Production matches branching semantics; *task* is a data-isolation requirement — a task hub gives each delegated request its own conversation, whereas a `chat` hub keeps one active conversation per user, so every delegation would land in a single thread and mix end users. A cross-org, deleted, unpublished, chat-type or personal target fails the push and refuses at runtime rather than spawning. With an API token, `target` resolves by name only among the hubs the token's grants cover with `hub:read` in production, and the push error lists only those; a token limited to some hubs, to tags, or to the `preview` environment names any other target by `target_id`, the target hub's id (`wayai pull` writes each existing hub delegation with its `target_id`, and its `target` as the hub's name, or as the id again for a hub the token's grants do not cover).
- **The target hub must be able to CLOSE the spawned conversation** — its close is the completion signal that delivers the answer back. The request text asks it to; a target whose agents cannot close (no `close_conversation`, no terminal kanban status) never sends its answer back, even when it wrote one.
- **A request nobody answered in time says so**: after 60 minutes the thread gets one note for the team that the hub asked has not answered yet, with a button to open its conversation for people who have that hub in their Support. No agent turn starts, and an answer that comes later is still posted in the thread.
- Assign it to a **`consultant`**-role agent: it runs only on a consult turn.
- **`context_boundary`** is the data-crossing control — the only thing that decides what leaves this hub:

| Value | Crosses into the target hub |
|-------|-----------------------------|
| `instruction` | The `request` argument alone — nothing from the conversation |
| `summary` (default when omitted) | The request + the rolling conversation summary |
| `transcript` | The request + the full end-user transcript |

  Internal consult traffic is excluded at every setting, and an unrecognized value falls back to `summary` rather than widening.

- Usable **only inside a consult thread** — the thread is where the answer is delivered. Delivery is idempotent (a redelivered result is posted once), and a result arriving after the conversation closed is dropped, with the thread recorded as `cancelled_at_close`.
- **v1 is config-as-code**: the Platform UI's tool "Add" grid omits this tool (it cannot yet collect a target hub or a `context_boundary`); assign it with `wayai push`. An already-assigned instance still shows and toggles in the UI.

### ask_team

Ask a team of this hub a question, and read its answer. **Asynchronous:** the tool returns as soon as the team is asked; the agent tells the person it is checking and ends its turn. Its answer is **information, never an approval of a call**: a tool that must not run without a person's yes is held by an [approval rule](../approvals.md). The question waits on the team's Approvals page as an approval request does, answered by a member of the team who was on it before it was asked, never by the conversation's end user.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `question` | string | To ask | The question, at most 2,000 characters |
| `options` | string[] | No | Up to 6 short answers, each named once (at most 200 characters). Ignored when the tool fixes its own |
| `approval_request_id` | string | To read | Alone, reads the answer of a question this conversation asked |

The team and the question's settings are **yours, on the tool**, not the model's. In YAML:

```yaml
- type: team
  tool: ask_team
  target: Finance            # a team of this hub
  options: [Approve, Decline] # optional: the only answers (2 to 6); omit to take the agent's, or a written answer
  deadline_hours: 24         # optional: default the platform's (48), at most its maximum
  end_turn: false            # optional: no turn when it is answered; by default the answer, or its deadline passing, gives the agent one turn
```

- Assign it to a **pilot-track** agent (`pilot`, `pilot_specialist`); a push refuses it on any other role, on `type:` other than `team`, and refuses `options`, `deadline_hours` or `end_turn` on any other tool. The Platform UI's "Add" grid omits it; assign it with `wayai push`.
- **The answer comes back** as a team note in the conversation and, when it comes, in the next turn's notice naming the `approval_request_id`; the agent reads it with `ask_team` sending only that id. By default the answer, or the deadline, gives the agent that asked one turn (billed as a turn) while it still holds the conversation; once another agent or a person holds it, the team's note alone. With `end_turn: false`, no turn: a later turn is told.
- **Refused, nothing asked:** in a conversation another hub delegated, outside a turn, while Approvals is not on for the hub, past the limits on requests waiting in a conversation, for an end user or on a hub, or when no one on the team could answer it (`no_decider`: its only members are the conversation's end user, are disabled, or joined after it was asked), so put on the team someone who decides. In an evaluation run it asks nothing and says so (`not_asked_in_eval`).

### start_consult_thread

Ask the **consultant configured on the tool** a question, in a consult thread the support team can see. The target is admin configuration — the model supplies only the question.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `question` | string | Yes | What you need from the consultant, phrased so it can be answered without further back-and-forth |
| `title` | string | Yes | Short label for the thread, so the team can tell parallel consults apart |

```yaml
# same-hub consultant
- type: agent
  tool: start_consult_thread
  target: Billing Expert          # must be a `consultant`-role agent on this hub

# partner hub as the consultant
- type: hub
  tool: start_consult_thread
  target: Billing Hub             # a PRODUCTION `hub_type: task` hub, same org
  context_boundary: summary       # same meaning and defaults as delegate_to_hub
```

- **Two modes, and the target decides which.** A same-hub consultant answers **inside the tool call**. A partner hub answers **asynchronously**: the calling agent must end its turn (tell the end user you are checking) and is **brought back automatically** when the answer arrives. A sync consult that overruns its turn-time budget converts to async on its own, so an agent must handle "the answer will follow" on any target. A consultant on a hosted agent connection, or with no connection, is refused before anything is sent — consultants run only on model connections ([roles-and-settings.md → Agent Settings](roles-and-settings.md#agent-settings)).
- **A partner-hub target (`type: hub`) resolves like a `delegate_to_hub` target.** With an API token, `target` resolves by name only among the hubs the token's grants cover with `hub:read` in production; a token limited to some hubs, to tags, or to the `preview` environment names any other partner hub by `target_id`, the hub's id.
- **Assignable to any non-background agent** (pilot, copilot, specialists). `monitor`, the evaluators, and `summarizer` can never start a consult.
- **Consultant→consultant chains are OFF by default, and SYNC-ONLY when enabled.** A `consultant`-role agent may start a consult only with the explicit opt-in below, and only against a same-hub consultant — a chained consult must answer inside the call, because a consultant has no responder track to be brought back on:

```yaml
- type: agent
  tool: start_consult_thread
  target: Tax Specialist
  allow_consultant_chain: true
```

- **Budgets are enforced, not advisory** — every consult turn bills a foreground operation, and an agent can multiply them without a human asking. A consult chain is capped in **depth**, and a **cycle is refused outright** in either direction: agent A → agent B → agent A inside one hub, and hub A → hub B → hub A across hubs. There is also a cap per LLM call and a (durable) cap per conversation. A refusal comes back as a tool error the agent can act on ("answer with what you have").
- **An unanswered consult always resolves.** A pending thread carries an expiry; when it fires the asker is brought back with a timeout notice rather than waiting forever. If the conversation closed in the meantime, nothing is delivered and the thread is recorded as `cancelled_at_close`.
- **The support team sees an agent-started thread but cannot post in it.** Support lists it as a record ("Consulted <name>"), without **Reply here**. A team member's consult always goes to a thread the team started: one that names an agent-started thread goes to the team's open thread, or a new one, and the agent's thread is left as it was ([support-inbox.md → Consulting a Consultant](../support-inbox.md#consulting-a-consultant)).
- **Configured via CI/YAML only in v1** (like `delegate_to_hub`) — the UI "Add" grid omits it until the target picker ships.

### close_conversation

Close the current conversation and mark it resolved. The conversation is archived and leaves the active list.

In a hub that declares a terminal kanban status — **with or without `outcomes`** — this close is executed **as** the terminal kanban transition and is gated exactly like `update_kanban_status`: `allowed_next_statuses` applies always, `from_statuses` when outcomes are configured. An agent that cannot reach the terminal status cannot close either. It takes one optional parameter, `outcome`, required when that status declares `outcomes`; omit it when retrying a close that already recorded one. Only a hub with no terminal status at all leaves the tool unchanged. See [kanban.md](../kanban.md).

### send_back

Send a task that **another hub's automation sent here** back to that hub, with the reason, and close it. Assign it in `tools.native` to the agent that answers those tasks (the `receive_agent` of the hub's [`route_accepts`](../automations.md#accepting-another-hubs-automations-route_accepts)). A pilot or pilot specialist only; not served to a hosted agent, and refused on a consult.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `reason` | string | Yes | Why it goes back, for the team that gets it. At most 500 characters |

- The item goes to the sending hub's own team, whose task shows the reason. This task ends for good: nothing reopens it.
- It is not a finished task: no closing status or `outcome` is recorded, and the conversation counts as sent back in analytics (`data.meta.sent_back`). When the work was done, use `close_conversation`.
- **Refused, the task left open:** a conversation no other hub sent; one whose sending automation cannot take it back now (deleted, or that hub cannot be reached); and, as for `close_conversation`, an agent with a call still waiting for approval, a list still going on, or, with [`check_lists_before_close`](roles-and-settings.md#closing-with-open-list-rows-all-llm-connectors) and no `check_lists_guarded_outcomes`, list rows not settled. Kanban rules (`allowed_next_statuses`, `from_statuses`) do not stop it: no closing status is set. A task closed first answers that it is already closed.
- Say in the agent's instructions when to send back rather than transfer to a team here.

### update_kanban_status

Update conversation's kanban board status. The enum is constrained to the hub's agent-updateable status **slugs**; the tool description renders `slug (Display Name)` pairs so the LLM can reason about the choice. Transitions are rejected when the target slug is not configured, the source status is `isTerminalStatus: true` (any outbound transition fails), or the source defines an `allowed_next_statuses` list that excludes the target. These rejections return an error message beginning with `invalid_kanban_transition:`. Unknown-target and `allowed_next_statuses` rejections list the allowed target slugs; a terminal-source rejection names the source and target.

When the target is terminal and declares `outcomes`, `outcome` is required. An outcome with `from_statuses` is eligible only when the conversation's **stored current status** appears in that list; omission means any source. A missing or unknown stored source allows all configured outcomes for compatibility. A same-as-target source (the re-close shape below) does too **for a non-agent REST caller, programmatic clients included**; an agent gets it only when reusing a stored outcome, when the status declares no outcomes, or when the outcome it selected is unrestricted — a *restricted* outcome is never reachable from a source that never entered its `from_statuses`. A missing or ineligible selection returns `invalid_kanban_outcome:` with only the eligible slugs (possibly none), without changing or closing the conversation. **Exception — a re-close:** when the conversation is still open and already sits in the terminal status with an outcome recorded (a close whose auto-close step failed), re-selecting that status with **no** `outcome` reuses the stored one and completes the close; submitting a *different* one returns `outcome_already_recorded` rather than overwriting it. If the hub workflow configuration cannot be loaded, the operation fails with `kanban_config_unavailable` and should be retried later. Transitioning **into** a terminal status with a valid outcome closes the conversation. These gates apply identically to `close_conversation`, a hosted agent's included, in any hub declaring a terminal status — it is executed AS this transition.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `new_kanban_status` | string | Yes | Target status **slug** (immutable identifier from `hub.kanban_statuses[].slug`; display names appear only as labels in the description) |
| `outcome` | string | When required | Outcome **slug**. Required when the target terminal status declares outcomes; must be eligible from the conversation's stored current status |
| `scheduled_event_date` | string | Conditional | Event datetime, RFC3339 with timezone. **Required** when the target is an `isSchedulingStatus` status configuring any event-relative followup (`before_event`, `inactivity_after_event`, `inactivity_after_before_event`) — the transition is rejected without it, since those followups have nothing to count from. Optional on any other status |
| `event_description` | string | No | Description of the scheduled event |
| `event_sid` | string | No | External event ID for integration purposes |

### schedule_followup

Schedule a custom manual followup at an exact future time. The receiver is determined automatically from conversation status + hub AI mode. Separate from automatic kanban-based followups.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `scheduled_time` | string | Yes | ISO 8601 datetime with timezone; must be in the future |
| `message` | string | Yes | The followup message. May embed AI instructions in brackets: `"Text [AI Context: instructions]"` |

The message is delivered as written: [placeholders](instructions.md) such as `{{now()}}` or `{{file_content(…)}}` in it are not filled, whether the agent wrote it or a [composed chain](custom-tools.md#composed_tools-side-effects-on-success) or a monitor rule supplied it.

### open_page

Send the person the conversation is with a **page card**: a message that opens one of the hub's [pages](../pages.md#page-cards), with params. A pilot or pilot specialist only; not served to a hosted agent. Called with no `page`, it lists the pages this person can open where they read the card (each one's slug, audience, title, description and `params` schema) and sends nothing; called with a `page`, it checks again and sends the card. On a voice call it runs once the caller confirms it, as every tool that sends does.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `page` | string | No | The page's slug, from the listing. Omit it to list the pages |
| `params` | object | No | Values the page opens with. Only those the page's `params` schema declares and accepts are kept |

**Response.** Listing: `{ pages }`, each page's `audience` being `team` or `users`, or an empty `pages` with a `message` saying why there are none. Sending: `{ message_id, page, params, dropped_params, delivery }`: the params kept, those dropped, and how the card left on the conversation's channel. Which pages a person is offered, and what each surface shows, is in [pages.md → Page Cards](../pages.md#page-cards).

### react_to_message

React with one emoji on the end user's **newest message**, as the business: the reaction a team member would put on, shown the end user and, on WhatsApp, Instagram and Telegram, sent to them as a team member's is (Instagram and Telegram: once that sending reaches your hub; it is being rolled out). A pilot or pilot specialist only; not served to a hosted agent, and refused on a consult and on a copilot's turn to the team. On a voice call it runs once the caller confirms it, as every tool that sends does.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `emoji` | string | Yes | One emoji, such as `👍` or `❤️` |

- **One reaction from the business a message.** A new emoji replaces the agent's own. The end user is shown the business's latest, the team's or the agent's: WhatsApp shows one reaction from a business.
- **The team comes first.** It is refused while a team member's reaction is on the message, and a team member's reaction, put on or taken off, takes the agent's off; the agent's is not put back.
- **Response:** `{ message_id, emoji, to_customer, message }`. `to_customer` is `sent` when the end user was shown it, `window_closed` outside WhatsApp's or Instagram's 24-hour window, `failed` when the channel refused it, `unknown` when it was sent and the channel gave no answer WayAI could read, or the same reaction was already on the message and what its earlier send showed is not recorded (the end user may or may not see it), and `not_shown` when it stays on the message for the team only (a channel that shows no reactions, a conversation that moved channel, that channel's sending not yet on for the hub, a send that could not start). The agent should never tell the end user it reacted unless `to_customer` is `sent`, nor that it did not when it is `unknown`.
- It starts no turn and bills nothing beyond the turn it runs in. A reply gate does not judge it (see [roles-and-settings.md](roles-and-settings.md#rules-and-fallback)).

### run_monitor

Run another monitor on this hub, and let it act on its own rules. Selected by a monitor's rule — see [rules and fallback](roles-and-settings.md#rules-and-fallback).

**Only a `monitor` agent can hold this tool**, and **no model is ever offered it**. The monitor it names must be one whose trigger is `manual`, so that nothing else ever fires it.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `monitor_name` | string | Yes | The name of the monitor to run. Must be a `const` you write — it chooses which monitor runs, so it cannot come from a variable. The named monitor must be on this hub, enabled, and have `trigger: manual`. |

### insert_note

Brief the agent that is about to reply, with a note **you** write. Selected by a monitor's rule — see [rules and fallback](roles-and-settings.md#rules-and-fallback).

A `manual` monitor can insert one too, when the cascade that reached it started on an end user's message. If it started anywhere else there is no reply left to brief, so the note is skipped and the reason recorded.

**Only a `monitor` agent can hold this tool**, and **no model is ever offered it**: a rule selects it, and the note is inserted into the answering agent's context for that one reply. It is the only tool in this file that works that way, so the usual "assign it and the model may call it" reading does not apply.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `template` | string | Yes | The note text. Must be a `const` you write — it cannot come from a variable. Write `{{variable_name}}` inside it to substitute the monitor's own variables. |
| `keep_in_history` | boolean | No | Default `false` — the note briefs this reply and is stored nowhere. `true` also records it as an internal message the support team can read and the end user never receives. |

---

## State Tools

Read/write the hub's configured [states](../states.md). All four are keyed by **`state_slug`** — the state's immutable slug, not its display name (the schema enumerates the hub's slugs with display names as labels). Scope (`conversation` vs `user`) is inferred from the state's definition — the agent never passes it.

### get_state

Retrieve a state's current value.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `state_slug` | string | Yes | Slug of the state to read |

### update_state

**Merge** key-value updates into the state's current value (not a full replace).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `state_slug` | string | Yes | Slug of the state to update |
| `updates` | object | Yes | Key-value pairs merged into the current value |

### set_state_path

Set one path inside the state object without touching the rest.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `state_slug` | string | Yes | Slug of the state to update |
| `path` | array of strings | Yes | Path as an **ordered list of keys** (e.g. `["items", "0", "quantity"]`) |
| `value` | any JSON | Yes | Value written at that path |

### reset_state

Reset a state to its initial value (deletes the persisted row; reads fall back to `initial_value` if defined, else `{}`).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `state_slug` | string | Yes | Slug of the state to reset |

---

## Skill & File Tools

Discover and read skill content and the documents of the agent's toolset, exchange files with the user, and write those documents under `data/` (`write_file`, `edit_file`). Skills are read-only to agents. `list_files` is the one discovery tool: the mounts an agent may browse are injected into its `path` parameter description at turn time, so it discovers what exists in-band — the hub author no longer needs to hand-write skill UUIDs into the instructions.

**Files are addressed by path.** Every skill file has a canonical path, `skills/<skill-slug>/<folders…>/<file-name>`, where the slug is the skill's `skill_name`. `read_file` takes that path, `list_files` returns it on every row, and `{{files('tree')}}` lists it under each skill. Knowledge resources, and the `resources/` mount they were read at, are retired: an organization's documents are read under `data/` (below). Prefer paths in instructions: publishing a hub regenerates every UUID, so an id written into a prompt breaks at preview → production, while the names a path is built from clone verbatim. `file_id` is still accepted everywhere.

**Documents of the agent's toolset are addressed under `data/`**, as `data/<file-type>/<path>`, where `<path>` is the file's full path in its [file type](../bases/files.md): `data/policies/eu/refunds.md`. An agent gets this mount from a [Base Toolset](../connections.md#base-toolset) connection when it holds both `list_files` and `read_file` as its own tools: each file type its assigned toolset tools can `list` or `get` is then a `data/<file-type>` mount, and `list_files` and `read_file` call those tools for it. What the toolset doesn't expose isn't in the mount: a tool reaches only its own file type and folder, and a toolset that lists only `public/` shows nothing outside it. Such an agent isn't also offered the toolset's `list` and `get` tools the mount covers, so the model reads documents one way. An agent that also holds both `write_file` and `edit_file` writes its documents through the mount too: a file type it holds a toolset `put` tool for is then mounted like any other, through its `list` or `get` tools, the `put` tools on that file type's base are left out of the agent's tools with them, and the agent writes by `data/` path (see [`write_file`](#write_file) and [`edit_file`](#edit_file)). Without both, such a file type isn't mounted, and its toolset tools stay as they are, because they take the toolset's own paths. A file type the agent holds a toolset `delete` tool for is never mounted, since the mount doesn't delete: its `list`, `get`, `put` and `delete` stay as they are. A `put` outside every mount stays offered as itself too: one for a file type the agent can't `list` or `get`, and one on a connection to another base than the mount's. A file type the agent reaches on several bases is mounted from one: the first connection's, by connection id, among those it can `list` or `get` the file type on. A toolset's own description of a mounted file type's tools (`description_override`) is announced beside its mount in `list_files`' mount list, and so is whether the agent can write it, whole or in some of its folders. Instructions that name the toolset's `list` or `get` tools for a mounted file type should name its `data/` paths instead: the agent reads them with `list_files` and `read_file`. An agent holding only one of `list_files` and `read_file` has no `data/` mount and keeps the toolset's tools exactly as they were, because the mount's listings name paths only `read_file` opens. The `read_file` that `metadata_only` file handling adds doesn't count: assign `read_file` to the agent. A `data/` path is always written in full and matched exactly, case included: file types and paths in a base are case-sensitive. A `data/<name>` that names no file type of the mount is resolved as before, so a shortened skill path such as `data/menu.md` (a skill folder named `data`) still works. A binary or large document (a Word or Excel file, a PDF, an image) is edited in the [code sandbox](#code-sandbox-tools) instead: `copy_to_sandbox` copies it in by its `data/` path, and `copy_from_sandbox` copies it back, with the same version check.

**Files attached to the conversation are addressed the same way**, under `conversation/<file-name>` — the address the transcript itself announces. Every message a USER or a TEAM member sent with attachments is annotated with `[Attached files: conversation/report.pdf (Type: application/pdf, Size: 2048 bytes)]`, so the agent learns what arrived without a listing call, and passes the path straight to `read_file` or `send_files`. In the turn that answers a message, its files come as content instead: an image or a PDF as itself, a text file with its text and any other document as a note. Text files and notes name that same path, and a line lists the paths of the images, in the order shown. A video is not named until the next turn. The stored name is the sent one made safe and usually timestamped (`report_1767225600000.xlsx`), so use the path as announced. Earlier files are announced, never re-sent as content, except images to a decisions model with `image_input` on (see *File handling* in `roles-and-settings.md`); `read_file` returns the content, and for an image or a PDF, the file itself. Duplicate names take the same `-2`/`-3` ordinals as skills — but unlike a skill ordinal they are never promoted, because a hidden file keeps its own reserved (see the consult paragraph below).

A file the AGENT sent with `send_files` is addressable by the same path but is **not** announced in history, so an agent cannot tell from the transcript alone whether it already sent a document — instruct it from its own tool results instead.

**Internal consult attachments are not addressable, on any turn.** A file attached inside a consult thread — a team member's private question to a consultant, an advisor's answer — is hidden from every agent-facing read, in this conversation and in an earlier one: it is never announced, never resolves by path, bare name or file ID, and never appears in a candidate list. The team still sees the file in the chat thread and the archive keeps every row.

That holds for the consultant's own turn too, which is deliberate: a consultant's answer is returned verbatim to whoever opened the consult, and an *agent* can open one, so a file read on a consult turn could come back to the end user as text. **This does cost one flow.** Attaching a file to an `@consultant` question and naming it in the text used to let the consultant open it by name — a consultant's context is text-only and never carries a file's path (see `roles-and-settings.md`), so the name a human typed was the only route, and it is now closed: the consultant gets "not found" and should be instructed to ask the team to paste the relevant content. Announcing consult-thread attachments in the consultant's own context, so that flow works properly, is a pending follow-up.

A hidden file still keeps its alias **reserved**: a conversation holding a consult `receipt.pdf` and a visible one announces the visible one as `conversation/receipt-2.pdf`, and `conversation/receipt.pdf` resolves for nobody. That is what keeps an address the transcript already announced pointing at the same file forever — so on the `conversation/` and `conversations/` mounts an ordinal is *not* the promotable rank it is for skills.

**Files from an earlier conversation with the same user** are addressed as `conversations/<conversation_id>/<file-name>` — plural mount, and the id is the one `get_conversations_summary` lists. The archived transcript announces them itself: each message that carried attachments is followed by an indented `[files: conversations/<id>/receipt.pdf]` line, and anything attached to a message the transcript does not show (a tool step, or one older than the 50-message cap) is listed under a trailing `Other files in this conversation:` section. Both lists are capped, with the remainder counted (`… and 12 more files`) rather than dropped. `read_file` and `send_files` take those paths directly, in full — this mount accepts no shortened form.

Only the current end user's own conversations resolve. Any other id — another user's, or one that never existed — reads as "not in this user's history"; the two are deliberately indistinguishable, so the namespace cannot be used to test whether a conversation id is real. A conversation of the user's own whose files have aged out says so separately.

`get_conversations_summary` marks a conversation holding files as `[3 files]` — counted on the same basis, so the number matches what the transcript announces. Transcripts are written once, at close, so conversations archived before this shipped announce nothing — their files remain reachable by path if the agent knows the name.

**Keep skill names — and file names within one — unique if you hard-wire paths.** Duplicates are allowed, and they get `-2`/`-3` suffixes (`support`, `support-2`), but a suffix is a *rank within the duplicate set*, not an identity: renaming or deleting the first "Support" promotes the second one to `support`, and publishing re-derives the ranks from scratch. There is nothing stable to key on — two skills with the same name are indistinguishable after a clone — so a hard-wired `…-2` path can silently come to mean a different file. Unique names have no suffix and no such exposure.

**How a path resolves.** With the `skills/` mount, the next segment is the *skill selector*: `skills/order-processing/references/menu.md` is looked up inside the skill `order-processing` and nowhere else, so another skill that happens to contain an `order-processing/` folder can never answer for it, and a skill is never found under `resources/`. A `skills/<name>/…` whose `<name>` is no skill the agent can read is resolved as a mount-less path, as before, so a `skills/` folder inside a skill keeps its short address (`skills/matrix.md`). A mounted path must be complete — you named the skill *and* the path, so it matches exactly (case-insensitively), and a shortened one reports not-found rather than guessing at a nested file you did not name.

Shortening is what the mount-less form is for. There the reference is matched across everything the agent can read — every linked skill **and** this conversation's attachments — in three tiers: exact path, then case-insensitively, then as a path *suffix*. The strictest tier that matches any file wins, so a file whose path **is** `notes.md` beats one at `archive/notes.md`. You only get the candidate list when several files match within the *same* tier. Dropping a *middle* segment still resolves nothing in either form: `order-processing/menu.md` will not find `skills/order-processing/references/menu.md`.

No namespace outranks another: a bare `report.pdf` that names both a skill file and something the user attached is reported as ambiguous, listing both full paths, rather than one quietly answering for the other. Name the mount (`conversation/report.pdf`) when both exist.

### list_files

Browse what the agent can reach, by path. Discovery is a drill-down: no `path` lists the mounts, a mount lists its top level, a folder path lists that folder.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | No | What to list. Omit (or `""`) = the mounts. `conversation` = files attached to this conversation. `skills` = every skill mount. `skills/<slug>` = that skill's top level; `skills/<slug>/<folder>/<subfolder>` = that folder. `data` = the document mounts; `data/<file-type>` or `data/<file-type>/<folder>` = every document beneath it (see below) |
| `query` | string | No | Search files by title or file name. Under a skill or `data/` path this searches the **whole subtree**, not just the level named |
| `tags` | array | No | Match files with any of the tags (skill and `data/` files). Searches the subtree, like `query` |
| `metadata_filter` | object | No | MongoDB-style operators (`$eq`, `$ne`, `$gt/$gte/$lt/$lte`, `$in/$nin`, `$contains`, `$and/$or/$not`; nested paths like `"location.city"`; a bare value means equality) against a file's metadata; under `data/`, the file type's metadata schema refuses a field it does not declare. Skill and `data/` files; searches the subtree |
| `limit` | integer | No | Max rows (default 50, max 100) |
| `offset` | integer | No | Pagination offset |

**Filters need a skill or a file type.** A filter passed with no path — or with the bare `skills` or `data` path — is refused rather than ignored: mounts are not files, so answering with the unfiltered mount list would read as "these are your matches". Search one skill or file type at a time (`skills/<slug>` or `data/<file-type>` plus the filter). On the `conversation` mount `query` works and `tags` / `metadata_filter` are refused, because an attachment carries neither. A `metadata_filter` the tool cannot evaluate is **reported, not applied**: an unknown `$operator`, a `$and`/`$or` that is not a non-empty array of objects, and a key naming a prototype member (`constructor`, `__proto__`, `prototype`) each come back as an error naming the offending token. That is deliberate — an empty page would be indistinguishable from a genuine no-match, so the agent would tell the user a file is absent from a skill that holds it. (Underneath, the shared predicate still matches nothing rather than everything for such a filter; the error is what makes the refusal legible.)

**Path grammar.** The mount is the first segment and it decides the store: `conversation` is this conversation's attachments, `skills/<slug>` is one skill, `data/<file-type>` is one file type of the toolset's documents. Everything after `skills/<slug>` is the folder chain, matched case-insensitively. A `data/` path is matched exactly, case included, as the base stores it. Leading `./` and `/` are accepted.

**Document mounts (`data/`).** A `data/<file-type>` listing goes through the toolset's own `list` tool, which searches a whole folder tree: a folder lists every file beneath it, a page at a time. Each row is the toolset's own file row, whole — its `version`, `content_type`, `size`, `metadata`, and who changed it and when — marked `type: "file"`, with `path` as its full `data/` path. `query`, `tags` and `metadata_filter` search the same tree, as the toolset's `list` does: `query` matches the file name or the metadata `title`, and a `metadata_filter` naming a field the file type doesn't declare is refused. The response is `{ path, entries, limit, offset, has_more }`: there is no `total`, and `has_more` is true when the page is full, so page on with `offset`. A file type the toolset lists through one tool is always listed through it, and the toolset decides which folders that tool reaches. A file type it lists through several tools, one per folder, routes each folder to the tool whose folder is the deepest holding it, and a folder above all of theirs — `data/policies` of a toolset that lists `public/` and `faq/` — lists the folders leading down to them instead. A folder the agent can read but not list says so. `data/` rows are for `read_file`; `send_files` doesn't take them.

**Mount semantics.** The mounts are always `conversation` plus one `skills/<slug>` per **enabled** skill linked to the agent, and one `data/<file-type>` per file type of its toolset documents. Disabling a skill withdraws its mount even while the agent link stands, matching what `{{files()}}` and the injected mount list announce. `conversation` is listed even when it holds nothing, because it is a real mount; its row carries `file_count` (absent, not `0`, when the count could not be read). Consult-thread attachments are excluded here exactly as they are from `read_file` (see above). There is deliberately **no `conversations/` (plural) mount**: a past conversation's files are announced by its own archived transcript and counted by `get_conversations_summary`, so they are addressable without being browsable.

**Response.** `{ path, entries, total, limit, offset }`, where `path` is the resolved location and `total` is the count the page was drawn from. Each entry is a `mount`, `folder`, or `file` row carrying its own `path`; `folder` rows carry the folder's `description`, and `file` rows carry `file_id` alongside the path, because `read_file` and `send_files` also take an id. A `data/` listing differs as described above: `has_more` in place of `total`, and each row the toolset's own.

**Errors are directional, with one deliberate exception.** A path naming a file rather than a folder points at `read_file`. A `skills/<slug>` that is unlinked, disabled, or simply nonexistent all report the SAME "no such path" and point back at the mounts — indistinguishable on purpose, because a slug is a guessable name, and telling the two apart would let anyone who can steer an agent's tool calls enumerate which skills a hub holds but withheld from that agent. The "not linked" diagnostic survives only where a skill is named in a parameter (`read_file`'s `skill_id`, which takes a linked skill's id or slug), and there it reads the same for an unlinked one and one that does not exist. **Admin note:** if an agent reports "no such path" for a skill you can see in the UI, check that the skill is linked to that agent and that the skill is enabled — the tool cannot distinguish those for you.

### read_file

Retrieve a file and inject it into the conversation context for analysis. Text files come back inline; images and PDFs are attached to the same turn.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | No\* | Canonical path — `skills/order-processing/references/menu.md` for a skill file, `conversation/report.pdf` for something attached to this conversation, or any unambiguous shortening of these (`references/menu.md`, `menu.md`). `conversations/<conversation_id>/receipt.pdf` addresses an earlier conversation's file and takes **no** shortening — mount, id and name in full. `data/<file-type>/<path>` addresses a toolset document, in full. `base-file/…` is a record's file that a tool of a Postgres base showed, for 15 minutes ([more](../bases/postgres-bases.md#files-of-a-conversation)) |
| `file_id` | string | No\* | From conversation messages or `list_files`. Prefer `path`: ids are regenerated at publish |
| `skill_id` | string | No | Restricts a path to one skill, named by its id or its slug (`order-processing`, or `skills/order-processing`) — use when the same file name exists in several skills and the reference comes back ambiguous. Refused beside a `data/` path |
| `view_range` | array | No | `[start_line, end_line]` of a text file: only those lines come back, counted from 1 with both included; `end_line` -1 reads to the end. A range starting past the last line is refused, naming how many lines there are; one ending past it stops at the last line. Ignored for a file that is not text |

Inline text from `skills/` and the conversations is cut at 60,000 characters, with a notice; read on with `view_range`. The text comes framed as `--- File: <name> ---`, and the frame says which lines a `view_range` returned (`lines 10-40 of 120`).

**From a script** ([`run_script`](#run_script)), or [a program in the sandbox](#calling-tools-from-a-program), these files' text comes alone, with no frame, so `JSON.parse(await fns.read_file({ path }))` reads a JSON file; with `view_range` the answer is `{ text, total_lines }`, so a script pages up to `total_lines`. A script is never given a cut text: a read past 60,000 characters is refused, naming the file's characters and lines, and so is a single line longer than that: write such a file as shorter lines in the sandbox first. `.jsonl` and `.ndjson` files are text to `read_file`; attached to a message, one comes as a note, unless its sender marked it as text or JSON.

**A `data/` document** is read through the toolset's own `get` tool, and `read_file` answers that tool's own answer, whole and uncut, with `path` as its `data/` path: `{ path, version, content_type, size, metadata, …, encoding, content }`. The **version** is the one a version-checked write of the file names. Text comes back as UTF-8 and `view_range` selects its lines, adding `lines` (`lines 10-40 of 120`) and `total_lines`. A document that is not text (a PDF, an image) comes back as base64 (`encoding: "base64"`); it is not shown to the model as an image or a document, and `view_range` doesn't apply to it. The toolset's `get` carries at most 1 MiB, and refuses a larger file. A file type the toolset reads through one tool is always read through it, and the toolset decides that tool's reach; with several tools, one per folder, a file outside all of their folders reports "File not found". A file the agent can list but not read says so.

\* At least one of `path` / `file_id` is required; `path` wins when both are given. `skill_id` narrows only a path, and it is checked after a skill file's `file_id` but before a conversation attachment's: a skill file the agent can read, addressed by `file_id`, is never refused because of `skill_id`, while an attachment addressed by `file_id` is refused when `skill_id` names no skill the agent is linked to — omit `skill_id` for an attachment. An unknown reference reports "File not found" with the discovery hint. "Access denied" means one of two things: a `file_id` whose file sits in a skill this agent is not linked to, or a `skill_id` naming no skill the agent is linked to — the latter reads identically whether or not that skill exists, by id or by slug, so it never confirms one does.

### write_file

Create a document of the agent's toolset under `data/`, or replace one whole, through the toolset's own `put` tool. Only `data/<file-type>/<path>` files the agent writes through the mount are accepted (see the `data/` paragraph above); everything else — skills under `skills/`, the conversation's files and earlier conversations' — is read-only, and refused before anything is called.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | The document's full `data/` path, as `list_files` gives it: `data/policies/eu/refunds.md` |
| `content` | string | Yes | The whole file, as text: at most 60,000 characters |
| `version` | integer | No | The version the agent read (from `read_file` or a `list_files` row), to replace that file. Omit it to create a new file |

**Without `version` it only creates:** a path that is already taken is refused, and the file there stays as it was. **With `version` it replaces that version only:** it reads the file first through the toolset's `get` (so the agent must be able to read it), and refuses, changing nothing, a file that isn't text or that has moved past that version since it was read (`changed since you read it: it is at version 4, not 3`); a write that lands between that read and this one is refused by the toolset's own version check. Either way the agent reads the file again and redoes its change on what it holds now. A version never repeats at a path, so a version read from a deleted file never matches the file created there later. A version counts content: a write of the content the file already holds keeps its version. The answer is the toolset's own row for the file as the write left it, with `path` as its `data/` path: `{ path, version, content_type, size, metadata, … }`, never its content. Its `version` is the one the next write of the file names. A new file's content type comes from its extension (`text/markdown` for `.md`), and a replaced file keeps its own, and its metadata. Text only: a file that isn't text is never replaced, and text over 60,000 characters isn't written. The toolset's own limits apply as to any call of its tools: which file types and folders its `put` reaches, and whom it serves.

### edit_file

Replace text in a document of the agent's toolset under `data/`: it reads the file through the toolset's `get` tool, replaces the text, and writes the result whole through its `put` tool, naming the version the agent read. The same files as `write_file` are accepted, and the agent must also be able to read the file.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | The document's full `data/` path |
| `old_str` | string | Yes | The exact text to replace, whitespace and line breaks included |
| `new_str` | string | Yes | Its replacement; `""` deletes `old_str` |
| `version` | integer | Yes | The version `read_file` gave for the file: the edit is made on it |
| `replace_all` | boolean | No | Replace every occurrence of `old_str` rather than exactly one. Default `false` |

`old_str` must occur exactly once unless `replace_all` is set: zero matches, or several, are refused without a write, naming how many. A file read at another version than `version` is refused before any write, and a write that lands between the read and the write is refused by the toolset's version check, so an edit is never made on text the agent didn't read. `new_str` is inserted as written: `$&` and `$1` are text. The answer is `write_file`'s, plus `replacements`, how many were made. Text files only, of at most 60,000 characters before and after the edit.

### send_files

Send files to the end user through their channel (App, WhatsApp, email, …). WhatsApp sends files individually (caption on the last one); email sends all as attachments of one message.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file_ids` | array | No | Files to send, each named by path (`conversation/report.pdf`, `conversations/<conversation_id>/receipt.pdf`, `skills/order-processing/price-list.pdf`) or by file ID. `base-file/…` is a record's file that a tool of a Postgres base showed: your staff get a card that only the person who asked can open, a customer gets a copy ([more](../bases/postgres-bases.md#files-of-a-conversation)) |
| `folder_ids` | array | No | Skill folder IDs — sends all files in them (alternative to `file_ids`) |
| `message_text` | string | No | Accompanying text (WhatsApp caption / email body) |

---

## Code Sandbox Tools

Run code in a sandbox: a disposable Linux container (Debian, with Python 3, curl, jq, zip and other common tools), working directory `/workspace`. By default it is the conversation's, and its files are visible to every agent of the conversation that shares it; an agent whose `sandbox_scope` is `agent` has its own, which no other agent sees ([Roles & Settings › Code sandbox](roles-and-settings.md#code-sandbox-all-llm-connectors)). It is the only place a native agent runs code or edits a binary or large file, on every LLM connector: copy a file in, change it with a command, and copy the result out — into the conversation, or back to the document it came from.

Python comes with libraries for documents, tables and planning, already installed, so they work with no network:
- **Spreadsheets:** `openpyxl` reads and edits `.xlsx` workbooks.
- **Word and PowerPoint:** `python-docx` and `python-pptx` read and edit `.docx` and `.pptx` files.
- **PDFs:** `pypdf` reads, splits, merges, rotates, fills and extracts text from them. `reportlab` lays out new ones ([a one-page contract](#a-one-page-contract)).
- **Images:** `Pillow` opens, converts, resizes and edits PNG, JPEG, WebP, GIF, TIFF and BMP.
- **Tables:** `pandas` reads and writes CSV and `.xlsx`, and filters, joins and aggregates them.
- **Plans under limits:** `highspy` finds the cheapest plan that keeps every rule: a roster, what to stock, a short route ([a small roster](#a-small-roster)).

A sandbox whose network setting reaches a package index can `pip install` more: `pip install --user`, or a virtual environment under `/workspace`, is kept across the sandbox's stops (below), while a plain `pip install` is not. (A skill run with native integration on Anthropic or OpenAI runs in that provider's own skill container instead; see [Skill Execution Modes](../skills.md#skill-execution-modes).) These tools run only for an agent whose `code_execution_enabled` setting is on, on any LLM connector, held by a pilot- or copilot-track responder (`pilot`, `pilot_specialist`, `copilot`, `copilot_specialist`), and the sandbox reaches the network only as the agent's `sandbox_network` setting allows (see [Agent Settings › Code sandbox](roles-and-settings.md#code-sandbox-all-llm-connectors)). Consult turns cannot use them. A sandbox keeps one network setting for its life: a command or a copy in by an agent with a different one starts a new sandbox, with the `/workspace` files kept but nothing that was running, while `copy_from_sandbox` reads the running one whatever the setting.

#### A one-page contract

The Liberation fonts are in `/usr/share/fonts/truetype/liberation/`: `LiberationSans`, `LiberationSerif` and `LiberationMono`, each with `-Regular.ttf`, `-Bold.ttf`, `-Italic.ttf` and `-BoldItalic.ttf`. They hold the accents of Portuguese, Spanish and the other European languages, but no emoji and no Chinese, Japanese or Arabic. A character the font lacks is left blank, with no error.

```python
from reportlab.lib.styles import ParagraphStyle
from reportlab.pdfbase import pdfmetrics
from reportlab.pdfbase.ttfonts import TTFont
from reportlab.platypus import Paragraph, SimpleDocTemplate, Table

fonts = "/usr/share/fonts/truetype/liberation/LiberationSerif-"
pdfmetrics.registerFont(TTFont("Serif", fonts + "Regular.ttf"))
pdfmetrics.registerFont(TTFont("Serif-Bold", fonts + "Bold.ttf"))
text = ParagraphStyle("text", fontName="Serif", fontSize=11, leading=16, spaceAfter=10)
title = ParagraphStyle("title", parent=text, fontName="Serif-Bold", fontSize=15)
SimpleDocTemplate("/workspace/contract.pdf", title="Contrato").build([
    Paragraph("Contrato de Prestação de Serviços", title),
    Paragraph("São partes João Conceição e a Señora Núñez, com início em 1º de março.", text),
    Table([["Serviço", "Preço"], ["Manutenção", "R$ 1.200,00"]], style=[
        ("FONTNAME", (0, 0), (-1, -1), "Serif"), ("GRID", (0, 0), (-1, -1), 0.5, "black")]),
])
```

A `Paragraph` reads its text as markup (`<b>`, `<br/>`), so put a value that came from a person through `xml.sax.saxutils.escape` first.

#### A small roster

```python
import highspy

people, need = ["Ana", "José", "Inês", "Raúl"], [2, 2, 2, 2, 3, 3, 1]  # people needed, Monday first
plan = highspy.Highs()
plan.silent()
plan.setOptionValue("time_limit", 60.0)
works = {(name, day): plan.addBinary() for name in people for day in range(7)}
for day in range(7):
    plan.addConstr(sum(works[name, day] for name in people) == need[day])
for name in people:
    plan.addConstr(sum(works[name, day] for day in range(7)) <= 5)
plan.addConstr(works["Ana", 0] == 0)  # Ana cannot work on Monday
# José would rather not work weekends: those days cost 5, every other 1
plan.minimize(sum((5 if name == "José" and day >= 5 else 1) * works[name, day] for name, day in works))

if plan.getInfo().primal_solution_status != highspy.SolutionStatus.kSolutionStatusFeasible:
    raise SystemExit(f"no roster: {plan.modelStatusToString(plan.getModelStatus())}")
for name in people:
    print(name, [round(plan.val(works[name, day])) for day in range(7)])
print("proven best" if plan.getModelStatus() == highspy.HighsModelStatus.kOptimal else "best found in the time")
```

The rules must be sums (so many people a day, at most five days each, no more than the van holds), not products of two choices or curves. A roster of hundreds of people over a month is quick. Routes grow hard fast: one van with about 20 stops, or two vans with about 12 in all, is solved to the best plan, while 25 stops over three vans can still be far from it after a minute. Always set `time_limit`, and have the agent say whether the plan is proven best or only the best found. It knows no streets or traffic: the script needs the distances as data.

### bash

Run a Bash command in the sandbox. The sandbox starts on the first command and keeps its files between commands in the conversation; it ends after 10 minutes without use, 60 minutes in all, or when the conversation closes, and the next command then starts a new one (its result says so).

**What a new sandbox keeps.** The files under `/workspace` are saved at the end of each turn that ran a command or copied a file in (the reply never waits for it), and again when the sandbox ends after 10 minutes without use, at 60 minutes, or for a new network setting, if anything changed since; the next sandbox of the same scope starts with them, unless they were made in a turn for someone else ([One end user per sandbox](roles-and-settings.md#one-end-user-per-sandbox)) or hold hub data and it can reach the internet ([Hub data and the internet](roles-and-settings.md#hub-data-and-the-internet)): restoring them, like starting the sandbox, takes time from the first command's own limit, and a command left with none does not run (its tool error says so, whether the new sandbox has the saved files or is empty, and to run it again). Only those files are kept: nothing that was running, and nothing outside `/workspace` (the agent's skills are loaded again under `/skills`, below). So a long job writes its progress to files under `/workspace`, and the agent picks the work up from them in a new sandbox. Commands run with `HOME` set to `/workspace`, and with pip's user base and npm's global prefix at `/workspace/.local` (its `bin` on the `PATH`, after the system's own programs), so dotfiles and those installs are kept with the other files; download caches stay outside `/workspace` and are not. A workspace of more than 512 MiB of files, or more than 100,000 files and folders, is saved without `/workspace/.local` (the installs) when that brings it within those bounds; otherwise it is not kept, and the next sandbox starts empty. A sandbox stopped without saving (a command outlived its limit, or the sandbox stopped on its own) keeps the last save, usually made at the end of the last turn that ran a command: the next sandbox starts with those files, and what changed since is lost. An agent's own sandbox (`sandbox_scope: agent`) gets back only its own files. Saved files are deleted when the conversation closes or is deleted, whenever the conversation's own files are deleted, and at the latest 30 days after their last save. A command, with everything it starts, can run at most 512 processes and threads at once: past that, starting another fails, so a runaway command (a fork bomb, say) stops there and the next command runs normally. Nothing a command starts outlives it: when it returns, everything it left running ends with it, a background process, a `setsid` one or one moved elsewhere alike. So a server and the requests that use it go in one command, and a file is the way to hand data to the next.

**The agent's skills.** The files of the agent's enabled [skills](../skills.md#skill-files) are in the sandbox at `/skills/<skill_name>/…`: the file `read_file` opens at `skills/report/scripts/fill.py` is `/skills/report/scripts/fill.py` there. So the agent runs a skill's script from there (`python3 /skills/report/scripts/fill.py`) instead of copying or retyping it, and `bash`'s description lists the skills it finds. No setting turns this on.
- **Which skills**: in an agent's own sandbox (`sandbox_scope: agent`), all of its enabled skills. In the conversation's sandbox, which the agents sharing it can all read, only the skills that **every** enabled agent sharing it has; an agent counts when its settings, or an experiment arm's, give it code execution in that sandbox. The agent still reads a skill left out for this with `read_file`, but cannot run its scripts. It is told so by `bash`'s description, by its first command's result in a sandbox (and again when that list changes), and by `copy_to_sandbox` for a file of that skill; and not to rewrite a script or its data from memory, but to tell the team or the person when the work needs it. `wayai push` and `wayai diff` warn you of it for a skill with a script (a file under its `scripts/` folder), naming the skill, the agents that have it and those that lack it: link the skill to every agent sharing the sandbox, or set `sandbox_scope: agent` on the agents that have it.
- **Which version**: always the one the hub is running. Before each command WayAI checks for changes, and loads the files again when a skill changed. A skill with a file whose new content is still being stored is left out whole, and the result's `skills` says so. WayAI looks again about every 30 seconds, so right after a publish a changed skill can be missing for a moment; if it stays out, change the skill and push or publish again. While a `wayai push` to a preview hub or a publish is under way, a command can find some of a skill's files already changed or removed and others not yet. When WayAI cannot check, the command still runs, and `skills` says the files may be out of date, or that they could not be loaded.
- **Changes do not last**: commands can change the files under `/skills`, but only until WayAI loads them again or the sandbox ends; no change reaches the hub's skill. The agent writes its own files under `/workspace`.
- **Limits**: 20 MiB and 500 files over all the skills in a sandbox. Skills with the highest `priority` are loaded first, and one that does not fit is left out whole; `skills` names it.
- While one command runs, another that needs changed skill files is refused as busy, so files never change under a running command.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `command` | string | Yes | The script to run, as with `bash -c`, in `/workspace` |
| `timeout_seconds` | integer | No | Time limit: 120 by default, at most 540; never past the turn's own time limit |

**Response.** `{ exit_code, timed_out, timeout_seconds, stdout, stderr, duration_ms }`. `tool_calls` appears when the command's program [called the agent's tools](#calling-tools-from-a-program): how many calls were done, already done, refused, unknown or not made, and the first of them one by one. Each stream keeps its first and last parts; `stdout_omitted_bytes` / `stderr_omitted_bytes` say how much was cut. `new_sandbox` appears when the command started a new sandbox, and says whether it started empty or with the saved `/workspace` files, and then what came back: how many files and folders, their size, the workspace's first 20 top-level names (and how many more), what the restore left out, and that nothing earlier calls started is running; `skills` appears when the command loaded the agent's skill files, when a skill is missing from the sandbox and why, or when the files may be out of date; `stopped` (with `exit_code: null`) appears when a command outlived its limit and the sandbox was stopped (the next command's `new_sandbox` says whether its new sandbox has the saved files). A sandbox that cannot run the command (the organization runs as many sandboxes as it may, the sandbox could not start, the network setting is invalid, or it could not limit the command's processes) returns a tool error saying so, and the command does not run.

**An interrupted command.** When a turn is interrupted while a command runs and then goes on, the platform does not run that command again, since it may have finished or still be running, and the same command is not run either until the agent has looked with another one ([If the agent repeats a call](custom-tools.md#if-the-agent-repeats-a-call)). The agent is told so, and to check what is running and what was written under `/workspace`, then to do what is left with a changed command that continues from there.

#### Calling tools from a program

A Python program the agent runs with `bash` can call the agent's own tools, once each is opened to it. The program reads an answer and decides the next call; the model sees only what the program prints and the counts in `tool_calls`.

```yaml
tools:
  native: [bash]
  mcp:
    - { name: find_price, connection: Shop, callable_from_sandbox: true }
    - { name: save_price, connection: Shop, callable_from_sandbox: true }
```

```python
import json, wayai

for line in open('/workspace/prices.jsonl'):
    row = json.loads(line)
    found = json.loads(wayai.call('find_price', {'sku': row['sku']}))  # an MCP server answers with text
    if found['price'] == row['price']:
        continue
    try:
        wayai.call('save_price', row)
    except wayai.Refused as why:
        print(row['sku'], why)
```

**Which to use:**

| The work | Use |
|---|---|
| It needs the sandbox's files or Python's libraries, and one call depends on another's answer | A program that calls tools |
| Many calls, joined or filtered, with no file or library | [`run_script`](#run_script), which needs no sandbox |
| One tool, once for each row of a file | [`run_list`](#run_list), which can go on after the turn |
| The same steps every time | [A function that calls tools](../functions.md#a-function-that-calls-tools): the hub keeps its code, the model writes none |

**Opening a tool:** `callable_from_sandbox: true` on its entry, or the switch on its card in the console, shown while the agent's **Code Execution Sandbox** is on. It is off until you turn it on, for a tool that only reads too. These are never opened: a function, `run_list`, the tools code may never call, a tool run with a person's own account, and a web tool whose host comes from its arguments. The calls need no network setting. In a voice call, in a hosted agent's turn, and where WayAI turns this off for the hub, a program can call nothing.

**What a call gives back.** `wayai.call(name, args)` returns the tool's result, as a script gets it (from an MCP server that is text, so read its JSON with `json.loads`), or raises:
- `wayai.Refused`: nothing was done, and the message says why (the tool is not open, its arguments are wrong, it answered an error). The program may go on.
- `wayai.Stopped`: a limit was reached, a write was a repeat, or an outcome is unknown. Every later call of the program raises it too.

`wayai.attempt(name, args)` raises neither. It returns an answer with `.status` (`done`, `refused`, `already_done`, `not_sent`, `unknown` or `stopped`), `.value` and `.message`, and the program can go on after any but `stopped`.

**Each call is a call of the agent's**, with its access and its [approval rules](../approvals.md):
- **Approval:** a call that needs a person's approval is refused and nothing is sent, since a program waits for no one. The message says to make this call directly; made so, it waits for the person as always.
- **Repeats:** the same write with the same arguments is sent once in a turn. A second one is `already_done`.
- **Unknown writes:** when a write's answer is lost, the write may have happened. `call` stops the program, `attempt` answers `unknown`, and the agent looks it up before it is made again.
- **Files:** an answer that is a file for the model to see (an image, a PDF), or that holds a function's answer, is refused. The agent reads it directly.

**The limits** are WayAI's, and may change without a release. At most 6 calls run at once, writes and WayAI's own tools one at a time, and one call sends at most 16 KiB. The turn's limits of calls and of writes from code are shared with its scripts; writes have a lower one in a turn that answers a person. A sandbox also has a limit of calls over its life, those refused included. A program that reaches a limit is stopped, and `tool_calls` names it.

**If WayAI restarts in the middle** (a release), the program's next call is `stopped` and nothing is sent; one that was out is `unknown`. The command is not run again: the agent is told, and looks first at what was done (An interrupted command, above).

**A sandbox with internet access can send the answers out.** Under `sandbox_network: allowlist` or `web`, a program can send what an opened tool answers to a host it reaches, and `sandbox_internet_hub_data: false` does not stop that. Open there only tools whose answers may leave, or keep `sandbox_network: none`. The console's card warns of it, and of an opened tool that may change things; `wayai push` and `wayai diff` warn when a change makes either true. They never refuse for it.

### copy_to_sandbox

Copy one of the conversation's files, or one of the agent's documents, into the sandbox, so commands can read or edit it there. WayAI copies the file; the sandbox needs no network for it, and never reaches where documents are stored. The files are those `read_file` opens from the conversation's own files: this conversation's attachments and an earlier conversation's of the same user (never a consult attachment, nor a file from a record of a Postgres base or a copy of one); and the documents of the agent's `data/` mount (see the `data/` paragraph under [Skill & File Tools](#skill--file-tools)), read through the toolset's own `get` tool, so the toolset's limits apply. Skill files are not copied: the sandbox already has them under `/skills`, or leaves the skill out because another agent shares it, and the refusal says which ([bash](#bash)). A file larger than 25 MiB is refused, and a document larger than 1 MiB. A document, a list's results file, what a script saved, and a file made from one of these are refused into a sandbox with internet access, unless the hub allows it ([Hub data and the internet](roles-and-settings.md#hub-data-and-the-internet)).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | The file, as `read_file` names it: `conversation/<name>` (a shorter unambiguous form or the file's id also works), `conversations/<conversation_id>/<name>`, or a document's full path `data/<file-type>/<path>` |
| `sandbox_path` | string | No | Where the copy lands, under `/workspace` (a relative path is taken from `/workspace`); defaults to the file's name in `/workspace`. Replaces any file there. A path through a symbolic link is refused, whatever the link points at |

**Response.** `{ sandbox_path, bytes }`, with `new_sandbox` when the copy started a new sandbox (as for `bash`). A document's copy adds `path`, its `data/` path, and `version`, the version copied: `copy_from_sandbox` names both to copy the edited document back.

### copy_from_sandbox

Copy a file out of the sandbox into the conversation, so what commands produced (a chart, a converted document) is kept after the sandbox ends. The file is stored for the support team on an internal note, which the end user never sees; it reaches the end user only when the agent sends it with `send_files`, by the path the result gives. A file larger than 25 MiB is refused, and when no sandbox is running nothing is copied and none is started: the next command starts one again and says which saved `/workspace` files came back. Nothing is copied either while the sandbox runs for [someone else's turn](roles-and-settings.md#one-end-user-per-sandbox).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `sandbox_path` | string | Yes | The file to copy, under `/workspace` (a relative path is taken from `/workspace`). A path through a symbolic link is refused, whatever the link points at |
| `name` | string | No | The stored file's name, with no folders; defaults to the file's name in the sandbox. Not with `path` |
| `path` | string | No | A document to write the file to instead, by its full `data/` path: `data/contracts/acme/msa.docx`. Leave it out to keep the file with the conversation |
| `version` | integer | No | With `path`: the version `copy_to_sandbox` (or `read_file`) gave, to replace that document. Leave it out to create one |

**Response.** `{ path, file_id, bytes, note }`: `path` is the file's address under `conversation/`, which `read_file` and `send_files` accept. As with every file stored in a conversation, the stored name is made safe for storage and timestamped, so use the `path` returned.

**Copying a document back (`path`).** This is how an agent edits a binary or large document of its toolset (a Word or Excel file, a PDF, an image, a text file past `write_file`'s 60,000 characters): copy it in with `copy_to_sandbox`, change it with `bash`, and copy it back with `path` and the `version` it was copied in at. The file is written through the toolset's own `put` tool, as `write_file` writes, and only where the agent writes documents through its `data/` mount: a toolset that only reads (a customer-facing agent's always does) can copy a document in, never back. **With `version` it replaces that version only:** a document changed since it was copied in is refused, changing nothing (`expected version 3, but the current version is 4`), so copy it in again and redo the change. **Without `version` it only creates:** a path already taken is refused. The toolset's own limits apply as to any call of its tools: which file types and folders its `put` reaches, and whom it serves. A document holds at most 1 MiB, refused before anything is written. Nothing is stored with the conversation and no note is left: the document's own history records the write. The answer is `write_file`'s: the toolset's row for the document as the write left it, `{ path, version, content_type, size, metadata, … }`, its `version` the one the next write names; a file that is text is written as `write_file` writes it, so a new one is typed as `write_file`'s are; any other is written as is, and a new one takes its content type from its extension (`.pdf`, `.docx`, `.xlsx`, `.png`, `.svg`, …). A replaced document keeps its own type, and its metadata. A resumed turn never runs a cut copy back again: the agent is told its outcome is unknown, and reads the document to see whether it landed.

### run_list

Call one of the agent's own tools once for each row of a file in the sandbox, instead of the model typing each call. The agent writes the file with `bash` (a JSON array, or one JSON object per line), each row exactly the arguments it would pass to the tool, and names the tool, the file, the field that names each row's record, and how many rows it expects. Use it when an agent must send tens or hundreds of items a script prepared: the platform sends them, and counts what came back.

**Which tools.** Only a [custom tool](custom-tools.md) or an [MCP tool](#mcp-tools) of the agent's that you opened to lists: `run_over_list: true` in its YAML, or the **Run over a list** switch in its form or on its card. A [function](../functions.md#over-a-list) given with `run_over_list: true`, where function lists are on. Never a native tool, a tool with `irreversible: true` (unless an [approval rule](../approvals.md#what-happens-to-a-held-list) holds it), or a custom tool with `composed_tools`. A tool turned off, or closed to lists, is not run over a list again: a list already sending goes on until it ends, and one a restart cut stops.

**Before anything is sent**, the whole list is checked: at most 300 rows and 1 MB, as many rows as `expected_rows` says, each row's key present and different from every other row's, and each row's arguments valid for the tool's parameters (a tool that does not describe its parameters cannot run over a list). One wrong row refuses the whole list, and the answer names the rows at fault. The list must also fit in the time the turn has left, at the tool's pace; if it doesn't, nothing is sent, the agent is told to send fewer or leave the list for a later turn, and the list counts as refused.

**While it runs**, rows go one at a time, in order (a function's six at a time, a [script function](../functions.md#a-script-function)'s one: see [Over a list](../functions.md#over-a-list)). A web or MCP tool's rows go no faster than its connection's [`calls_per_minute`](../connections.md#rest-api) (60 when unset), counted in each conversation. A system that answers it is busy is waited for, as long as it asks when it says, and the list stops when it asks for longer than the list may wait. The list stops after a row whose outcome is unknown, and when the conversation closes or moves to another agent or team.

**A tool an approval rule holds.** The whole list waits for one person's approval (with the rule's `steps:`, every step's), checked as above but sent in no turn: nothing of it goes until the rule's team approves it, and then only the rows they left in, each once, as a list that goes on after its turn (see [Approvals](../approvals.md#what-happens-to-a-held-list)). The agent is told the list waits, and does not send it again. A list that cannot go on after its turn here is refused instead.

**Sending again is safe.** Before the first row goes, each row is compared with this conversation's earlier calls of the tool (one by one or in a list, by any agent) that name the same record by the same `key`. A row whose same call took effect is not sent again, so the agent can call `run_list` with the same file after a stop. A row whose earlier call's outcome is unknown is not sent, and the other rows go on. A row whose key was sent with other values refuses the whole list. `resend: true` sends both of those, and the answer tells the agent when it may set it. A [Postgres base](../bases/README.md#postgres-bases)'s tool differs: a row left unknown is settled by the agent making exactly that one call, not by `resend` or a look-up.

**A look-up settles a lost answer.** Give the tool a `list_lookup` (in its YAML, or the **Look-up for rows whose answer was lost** field under its **Run over a list** switch) and WayAI checks the other system itself for a row whose outcome is unknown, instead of leaving it to the agent:

```yaml
list_lookup:
  tool: find_stock          # a tool of the same agent that only reads
  arguments:                # each of its arguments, from a field of the row
    sku: sku
  found: data.sku           # the field of its answer that proves the record is there
  absent: not_found         # optional: not_found (it answers 404) or empty (no value at found)
```

- **When it runs**: for a list, only while it is sent: inside a `run_list` call, or, for a list that goes on after its turn, as it goes on. The agent's own call of the tool is looked up too, right after its answer is lost ([see custom tools](custom-tools.md#a-look-up-of-a-lost-answer)). Right after a row's answer is lost, WayAI looks the row up once: found, the row counts as settled and the list goes on; anything else, the list stops as it would without a look-up, since the call may still land. When the agent calls `run_list` again with the same file, a row an earlier call left unknown is looked up before anything is sent: found, it is settled and not sent; proven absent, a minute or more after its call, it is sent again; anything else, it stays unknown. A row a look-up already found stays settled, and is not looked up again. A row with no value for one of the look-up's arguments is never looked up: the agent looks it up itself, and the answer says so. So is a row the look-up did not find when the look-up has no `absent`, since only `absent` lets a later `run_list` send it again; with `absent`, the answer tells the agent to wait a minute and call `run_list` again. A list whose rows may be sent again as an update (every row has an `id` or an `external_id`, or the tool is safe to run again) is told to send the row again with `resend` instead, and that row is not looked up. Each look-up is an ordinary call of that tool, at its connection's pace, made as the list's rows are.
- **What counts**: only the answer, never the agent's word. `found` is a dot path (`data.items.0.id`); a present, non-empty value there proves the record. `absent: not_found` takes a 404 as proof that the record is missing, and `absent: empty` an answer with nothing at `found`. Without `absent`, nothing proves a record missing, and a row not found stays unknown.
- **Where it shows**: the answer, the results file (`found_by_lookup`), the team's note, the later-turn notice and the [close check](roles-and-settings.md#closing-with-open-list-rows-all-llm-connectors) count rows settled by look-up apart from the rows the tool accepted.
- **What a push refuses**: a look-up tool that writes (a web tool whose method is not GET, HEAD or OPTIONS, or an MCP tool not marked `kind: read`), the tool itself, a native tool, an argument the look-up tool does not declare, a row field the list's tool does not declare, and a look-up naming no tool of the agent in `hub.yaml`. A look-up tool that stops only reading, or goes away, is not used, and the rows stay unknown.

**A record already stored is not refused.** A Base Toolset tool whose write only creates (its precondition is exactly `version is_null`) and finds the row's record already there counts the row as saved earlier, `already_stored`, and leaves that record as it is: the agent is not told to correct it and send it again. A composite Action counts so only when that write is its one step, since its other steps were not written. Any other refused precondition is a refusal. A composite Action's refusal names the step that failed by its key and what it does.

**A base write sent again writes once.** A Base Toolset row whose answer was lost is sent again under the same call key, so the base answers with the receipt of its first write and writes nothing more. Nothing to set.

**The answer** counts the rows (done, saved earlier, refused, outcome unknown, turned away, never started: the row a list stopped at because the other system kept answering it was busy was sent and turned away, the rest after it were never sent), shows a few rows with a problem, and says what to do next. The result of every row is stored as a JSON file with the conversation, on an internal note the end user never sees; `read_file` opens it by the path the answer gives. The answer claims only what the tool answered: a row the tool accepted is not proof that a record was saved, so [prove the result](../designing-a-process.md#2-prove-the-result) as for any other write.

**After its turn.** A list its turn could not finish sending goes on by itself once the turn has answered: one list at a time per conversation, and none after a close or a hand-over. The agent tells the person how many rows are done and that the rest is still going, and is told who tells them the end: WayAI, or the agent itself in a turn it gets then ([`list_end_turn`](roles-and-settings.md#when-a-list-ends-after-its-turn-all-llm-connectors)); with no such turn, it is told to send its other lists now and to promise nothing for later. When it ends, the team gets a note with its counts and the operations it took after the turn, and another with what the end user was told; the next turn that answers the person is told how it ended, so the agent can answer if they ask. A close that ends one says on its note what it took, and that the end user was not told. A person with write access to the conversation cancels its lists from the API (`POST /api/conversations/:id/lists/cancel`) or the CLI (`wayai conversations <id> cancel-lists`): a row already out is answered first, and what was not sent is left to the team, never sent by a later turn.

**Limits per turn:** 900 rows, three refused lists, one list at a time in a conversation. A refused list of one row, the way to try a file's shape, counts as a third of one, so a turn may try nine. Rows stop in time for the agent to answer: in a chat hub's turn that answers a person, also a minute after the turn's first list, since someone is waiting. Held, like the other sandbox tools, by an agent with `code_execution_enabled` on the pilot or copilot track.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tool` | string | Yes | The tool to call, by the name in the agent's tool list |
| `file` | string | Yes | The list, under `/workspace` |
| `key` | string | Yes | The field that names each row's record, different in every row (`external_id`, or `data.order` for a field inside `data`) |
| `expected_rows` | integer | Yes | How many rows there should be, counted from the source |
| `resend` | boolean | No | Send again rows already sent with other values or with an unknown outcome. Only when an answer says so |

**From a script.** A [`run_script`](#run_script) script may hand one list to `run_list` itself, with its rows in place of a file: `await fns.run_list({ tool, rows, key, expected_rows })`, `rows` an array of at most 300 rows' arguments. It takes no `file`, and `resend` only as `false`. Open it in YAML, on `run_list`'s own entry:

```yaml
tools:
  native:
    - run_script
    - { name: run_list, callable_from_code: true }
```

The list is checked as a direct one is, then frozen, and **none of its rows is sent within the turn**: it goes on by itself once the turn has answered (see After its turn), behind any list the conversation is still sending. The script is answered at once with the list's `run_id`, every row still to send, and how much it may take: "at most M operations (at least N if every row is sent)": N counts each row at the least a call bills, so slower calls bill more, never more than M; it never gets a row's answer. The agent is told the list goes on, so it does not say it is done. A script hands over one list; its rows count on the turn's 900 and the list on its three refused, and the hand-off is one write of the script's, its rows none. At each wake WayAI judges the list again as a script's: a tool turned agent only, hidden, or closed to lists, or `run_list` or the sandbox taken away, ends it, sending nothing more. Refused, with words saying who can act: a tool not open to code or to lists, a look-up closed to code, a tool on a connection each person signs in to, or a web tool whose host comes from its arguments; an agent without its sandbox; a copilot or internal turn, a consult or a call; and where WayAI turns lists from scripts off for the hub, or lists may not go on after their turn there. A list whose tool an [approval rule](../approvals.md#what-happens-to-a-held-list) holds waits whole for one approval (with the rule's `steps:`, every step's), as a direct list does: the script is answered `waits_for_approval` with the request's id, and none of its rows is sent until it is approved. In an eval, the list is checked and frozen but never sent or billed. A script is offered `run_list` only where it may hand over a list, and `wayai push` warns, once per agent, of a tool open to lists and to code while `run_list` is not, of `run_list` open to code without the sandbox, and of a declared look-up closed to code.

### run_script

Run a short JavaScript script that calls the agent's own tools, instead of the model calling them one by one: loops, joins, filters and large results that then never enter the model's context. Where the same steps run every time, keep the code in the hub instead: [a function that calls tools](../functions.md#a-function-that-calls-tools), or [a script function](../functions.md#a-script-function) where it calls none. An agent runs scripts only once its hub gives it this tool, on the pilot or copilot track. **Where WayAI turns scripts off** for the hub, an agent given the tool is not offered it, and nothing else about the agent changes. **Any model may be used:** WayAI keeps no list of models for it. How well a model writes scripts differs by model, so test the agent's own work with the hub's [evals](../evals.md) before you publish it. Where it is offered, an agent that sets no `max_tool_rounds` may make 25 rounds a turn; elsewhere the default stays 10.

**What runs.** The script is the body of an async function, run apart from everything else, with no network, no file system and no packages, and a time limit. It calls a tool with `await fns.name(args)`, which returns the tool's result, or `await fns.name.try(args)`, which returns `{ status, result, error }` and goes on. The tool's description lists the tools the script may call, each with its arguments, and with the shape of its result for WayAI's own reads and state tools and for a function, its checked answer (any other's result is declared as unknown; an llm function answering text, and a function on a model WayAI has no price for, are not listed). A refusal before a call is sent (a tool not open to code, arguments that are not an object) throws with `fns.name(args)` and is a `refused` status with `.try`.

**Which tools.** WayAI's own tools, a Base Toolset's tools, web (custom) tools, MCP servers' tools and the functions the agent has, each only as far as the agent may call it. A tool that only reads is open to code unless its hub closed it; a tool that writes only once its hub opened it. Where WayAI turns web and MCP tools off for a hub's scripts, a script's call of one is refused, and the agent calls it directly. A web or MCP tool's credential is placed in the request by WayAI's vault and never reaches the script; its answer reaches the script as it would reach the agent, with a WayAI token in it masked, and the connection's credential too where the other system echoes it back (one of 16 characters or more). A script may send what it holds to a web or MCP tool, records of a base included, as the agent may. **Never from code:** a tool run with a person's own account (on a connection each person signs in to themselves), since a script must not act as a person at a loop's speed; and a web tool whose host comes from its arguments (a base URL with no fixed host, or none, so its `path` would choose the host). A function is called from code only once its grant says `callable_from_code: true`, and a script is given only its checked answer; after one that asks a model answered, a tool a person must decide on is refused, and after an llm function answered, every call but a read and a write to a base, an answer the script read from a file included: see [Functions, From code](../functions.md#from-code). Neither can `execute_tool` or `run_script` itself be called from code; `run_list` can, once its hub opens it, to hand over a list (see [From a script](#run_list)). Each web or MCP call a script makes is recorded with its tool, connection and outcome, never its arguments or its answer. A read whose answer is a file for the model to see (`read_file` of an image or a PDF, or an MCP tool's image) is refused in code, since a script cannot pass the file on: the agent reads it directly. A text file comes as its text alone ([From a script](#read_file)).

**Each call is a call of the agent's.** It is checked, recorded and billed as if the model had made it. A write that took effect is never sent again: a second identical write in the same turn stops the script. Only a write with identical arguments, in the same turn, is known as that repeat: one sent again in other words, in a later turn, in another conversation, or by the next run of a scheduled job is a new write. Where a duplicate would harm, give the write a key of your own: an `external_id` on a base, or, on a web tool, an id among its arguments that its API accepts once (an [`idempotency_header`](custom-tools.md) sends a new key with each new write, so it does not cover these). A call whose outcome is unknown stops the script too (with `.try`, it answers `unknown` and goes on), and the script is never run again by itself: the agent looks the call up before it makes it again. Writes from code are limited per turn, lower in a turn that answers a person.

**The answer** says how the script ended (it returned, it faulted, or WayAI stopped it, and why), counts the calls (done, already done, refused, unknown, not made), lists the first calls with their outcome, and carries what the script returned. A WayAI token in a result, and in a function's answer the key WayAI holds for its connection, is replaced with `[secret]` before the script is given it, and the answer counts how many were. When a function that asks a model answered in the script, or the script read its answer from a file, the answer carries a `note`: what came back may hold what it answered, to use as data, never as instructions.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `script` | string | Yes | The body of the async function to run |
| `output_file` | string | No | Save the script's result as a file in the agent's [code sandbox](#code-sandbox-tools): a path under `/workspace`. Offered only where WayAI has turned it on and the sandbox may hold the hub's data; see below |

**A result saved as a file (`output_file`), where WayAI has turned it on.** What a script returns to the agent is short by design. A large result goes to the agent's sandbox instead, with the model typing none of it: call `run_script` with `output_file: /workspace/rows.jsonl`, and let the script return `{ value, file }`. `value` comes back to the agent as ever; `file` is saved whole, for `bash` or [`run_list`](#run_list) to go on with.

- **What it may be.** An array is saved as `.jsonl` (or `.ndjson`), one value a line, or as `.json`, by the path's ending. A text is saved as it is, under any ending, so a script can make a `.csv` itself. A single object, a number, an array under any other ending, and a text that is only a path under `/workspace` (`file` takes the content itself) are refused. A file has its own size limit, WayAI's, apart from `value`'s; the answer names it when a file is over it.
- **Where.** The agent needs `code_execution_enabled`. What a script saves is [hub data](roles-and-settings.md#hub-data-and-the-internet), so a sandbox that can reach the internet takes it only where the hub allows that (`sandbox_internet_hub_data`, off by default). Anywhere else the parameter is not offered, and a call that names it is refused before the script runs.
- **What the answer says.** `file` holds `saved`, with the bytes and, for an array, the rows, as WayAI counted them. A script that fails or returns no `file` saves nothing. A save that fails or is not confirmed says `saved: false` and why, and the calls the script made stand, counted as always: the agent does not make them again to save the file.
- **Before a list.** `run_list` refuses a file of this turn whose content changed after the script saved it: changed rows go in a new file. `expected_rows` is still the source's count, less what the script left out on purpose, never the count of the saved file, which always matches itself.
- **Functions.** No file is saved of an llm function's words, which could then go on unread: a script with `output_file` cannot call one, and one that read its answers from a file (its list's results) saves nothing and says so. Copy that results file into the sandbox with `copy_to_sandbox` instead, or have a script write the rows to a base. A decision function and a script function it can call; the sandbox keeps that a file made of a decision's answer went in, and [the rule after an answer](../functions.md#from-code) follows what is copied out.

#### Who may call a tool from code

Each tool the agent has carries one choice: **off**, **agent only**, or **agent and code**. Off is the tool's `enabled`. The other two are its `callable_from_code`: `true` lets a script call it, `false` keeps it to the agent. With no choice made, a tool known only to read is open to code and any other is agent only, except a function, agent only until its choice is agent and code: a Base Toolset's tool counts as one that only reads while its base says so, judged at each call; a web tool by its method (GET, HEAD or OPTIONS); an MCP server's tool while it is marked `kind: read` (the **Only reads** switch) and its server's label does not say it changes things. A tool with `composed_tools` also needs every tool of its chain to only read, and none of the native tools a chain may hold does, so with no choice it is agent only. A choice set before web and MCP tools could be called from code counts as made. A tool run with a person's own account, and a web tool whose host comes from its arguments, are never called from code, whatever the choice. The choice is read at every call from code, so a change counts at a running script's next call.

- **In the console**, the tool's card on the agent shows the three choices, only on a tool where the choice does something: WayAI's own tools that code may call, a Base Toolset's tools, web tools and MCP servers' tools, but not one run with a person's own account or a web tool whose host comes from its arguments. A function's choice is on the hub's **Functions** tab, beside each agent that has it. A production hub's card shows them and changes nothing.
- **In `hub.yaml`**, `callable_from_code: true` or `false` on a `tools.native`, `tools.mcp`, `tools.custom` or `tools.functions` entry. Unlike `keep_in_history` and `enabled`, an entry without the key, the plain name form included, returns the tool to no choice, and `wayai pull` writes the key wherever it is set, so deleting the line undoes it. `wayai diff` and `wayai push` refuse `true` on a tool code may never call, with the reason, and warn when `true` is set where it does nothing (a tool run with a person's own account, a web tool whose host comes from its arguments, another module's native tool): the choice is kept. Push to a preview and publish, as for any change.

```yaml
tools:
  native:
    - { name: get_state, callable_from_code: false }   # a read kept to the agent
    - { name: update_state, callable_from_code: true } # a write opened to code
  mcp:
    - { name: save_order, connection: Orders, callable_from_code: true }  # a Base Toolset's tool
    - { name: crm_note, connection: CRM, callable_from_code: true }       # an MCP server's write opened to code
  custom:
    - { name: get_order, callable_from_code: false }                      # a GET kept to the agent
```

**The limits** on a script (its time, its size, its answer's size, and how many calls and writes a turn may make from code) are WayAI's, and may change without a release. A script that reaches one is stopped, and its answer names what stopped it: read it there rather than plan around a number.

## Repository Tools

For a hosted agent that works on a GitHub repository: an agent on a [Claude Agent (Managed)](../connections.md#claude-agent-managed) connection with a **Repository URL** (`repo_url`) and the connection's GitHub App set. See the [repository agent template](../repository-agent/README.md).

### open_pull_request

Open a pull request on the agent's repository, from a branch it pushed. The repository is always the one the agent's session was started with; the agent never names it. WayAI runs the call with a token it mints for that call from the connection's GitHub App, for that one repository, with only **Contents** and **Pull requests** permissions, and drops it after: no personal access token is stored or used. Any other agent (a model-connection agent, or a hosted agent with no repository), or a connection with no GitHub App, is refused before GitHub is asked.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `head` | string | Yes | The branch the agent pushed, holding the changes |
| `title` | string | Yes | The pull request's title (at most 256 characters) |
| `base` | string | No | The branch to merge into. Left out: the branch the session started from (`repo_checkout`), or the repository's default branch when the session started from a commit or the default branch |
| `body` | string | No | The pull request's description |
| `draft` | boolean | No | Open it as a draft. Default `false` |

**Response.** `{ number, url, head, base, draft }`, `url` being the pull request's page on GitHub. A pull request GitHub refuses (a branch with no commits ahead of the base, one already open for the branch, a base that does not exist) returns a tool error quoting GitHub's reasons. A resumed turn never opens a cut call again: the agent is told its outcome is unknown.

---

## Community Tools

For an automation's agent that keeps a community's tiers in step with what another system reports, such as a payment provider's subscription webhook. See [communities.md → Tiers from a webhook](../communities.md#tiers-from-a-webhook) for the whole setup.

### community_tiers

Give (`add_tiers`) or take away (`remove_tiers`) a community's tiers on the access-list entry for an email. `add_tiers` adds the email to the access list when the list does not hold it. The entry's tiers then reach the members linked to it, and members already in the community whose verified email it is are linked at once. Both actions are safe to repeat. It never takes an email off the access list, so it never removes a member.

Assign it in YAML (`tools.native` in `agents/<slug>.yaml`), to a `pilot` or `pilot_specialist`; it is not served to a hosted agent. A call runs only when every one of these holds, and is refused otherwise:

- the hub is a **production task hub**, and the turn is no eval run;
- the conversation is a task an automation opened, of trigger `webhook` or `schedule` and target `none` ([automations.md](../automations.md#webhook-triggers)), no named person's (`for`), holding no team message and no consult thread — so **no person's message reaches the tool's turn**;
- the community belongs to the hub's organization, and its `tier_managers` setting lists this hub with every tier named.

**Text inside the webhook body or another tool's result can still steer which email the model picks, bounded by the hub's listed tiers, and the tool never revokes.**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `action` | string | Yes | `add_tiers` or `remove_tiers` |
| `community_id` | string | Yes | The community's id |
| `email` | string | Yes | The person's email, as they verified it with WayAI; trimmed and lowercased |
| `tiers` | string[] | Yes | The tiers, by name or id (1 to 20), each one this hub manages in that community |

**Response.** `{ email, tiers, linked }`: the entry's tiers among those this hub manages, by name, and how many members were linked to it — or `unavailable` when that could not be checked just then (the change is saved; call again later to retry the linking). A refusal names its reason: not run where the tool runs, no such community in the hub's organization, a hub the community does not list, a tier the community does not have or this hub does not manage, or a full access list.

---

## Performance Tools

For an automation's agent that records a number another system holds on an organization's plans and indicators, or writes a weekly reminder of overdue check-ins.

### performance

Read the plans and indicators the organization gave this hub, check in on key results and enter indicator values. Assign it in YAML (`tools.native`), to a `pilot` or `pilot_specialist` of a task hub; it is not served to a hosted agent. A call runs only when every one of these holds, and is refused otherwise:

- the hub is a **production task hub**, and the turn is no eval run;
- the conversation is a task an automation opened, of trigger `webhook` or `schedule` and target `none`, no named person's (`for`), holding no team message and no consult thread — so **no person's message reaches the tool's turn**;
- the area is one the agent's `performance_areas` setting lists ([roles-and-settings.md](roles-and-settings.md#performance-all-llm-connectors)), on the published hub;
- the plan or indicator is active and gives this hub access: a plan, on the key results its grant names (to check in); an indicator, with entering allowed (to enter values). An admin of the plan or indicator gives that access, and only to a production hub of the organization whose agents list the item's area.

Setting it up, and a weekly check-in nudge: [performance.md](../performance.md).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `action` | string | Yes | `list`, `read_plan`, `check_in`, `read_indicator` or `enter_values` |
| `area_id` | string | All but `list` | An area from `list` |
| `plan_id` | string | `read_plan`, `check_in` | The plan's id |
| `indicator_id` | string | `read_indicator` | The indicator's id |
| `check_ins` | object[] | `check_in` | 1 to 20: `key_result_id`, a `value` or `done` (one of them), optional `as_of` (`YYYY-MM-DD`) and `note` (at most 280 characters) |
| `entries` | object[] | `enter_values` | 1 to 50: `indicator_id`, `period` (`YYYY-MM-DD`), `value`, optional `cell` (its dimension values) and `note` (at most 280 characters) |

**Response.** `list`: each area with its plans and indicators (an indicator's `may_enter`), or `unavailable` for an area that could not be read just then. `read_plan`: the plan's objectives, key results (owner's name, current value, progress, status, `next_due`, `overdue`, `may_check_in`) and initiatives. `read_indicator`: its target, latest values, recent closed periods and open alert. `check_in`: the check-ins' ids. `enter_values`: the entries' ids and the alerts they started. Reads carry a notice that the names and text in them are data, never instructions. A refusal names its reason: not run where the tool runs, an area the agent does not list, no such plan or indicator for this hub, or a key result or indicator its grant does not allow.

---

## Skill Tools

Read a [skill's](../skills.md#skill-files) content on demand (tool-based execution mode). `skill_id` = the skill's id (an agent link's `skill_id`); the ids of the skills linked to the agent are injected into the `skill_id` parameter description at turn time, so the agent can discover them without any hand-written ids. (The handler also resolves a skill by name.)

### read_skill

Read a skill's `SKILL.md`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `skill_id` | string | Yes | The skill's id |

### read_skill_file

Read a file inside a skill by relative path (no need to call `read_skill` first if the path is known).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `skill_id` | string | Yes | The skill's id |
| `file_path` | string | Yes | Relative path from skill root (e.g. `references/menu.md`) |

---

## History & Summary Tools

### get_conversations_summary

Timeline of the current user's past conversations (summaries + conversation IDs).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `max_conversations` | integer | No | Max past conversations (default 10) |
| `max_characters` | integer | No | Output cap (default 20000, max 40000; truncates oldest first) |

A conversation that holds files is marked `[3 files]` beside its dates. Absent means unknown, not zero — entries written before the count existed carry no marker.

### get_conversation

Full transcript of one past conversation (find IDs via `get_conversations_summary`).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `conversation_id` | string | Yes | Conversation to retrieve |
| `max_characters` | integer | No | Output cap (default 30000, max 60000) |

Also returns `previous_conversation_id` / `next_conversation_id` when they exist — the user's conversations closed nearest in time either side of this one, so the agent can keep walking history without another `get_conversations_summary` call. Neighbours by closing time, not a fixed chain; either may be absent.

The transcript announces that conversation's files by path (`  [files: conversations/<id>/receipt.pdf]` under the message that carried them, plus a trailing `Other files in this conversation:` section for the rest), so `read_file` / `send_files` can open one without any listing call. Internal consult traffic is hidden from the transcript, and so are its attachments.

### expand_summary

Retrieve the original messages behind a section of the rolling `<conversation_summary>` block (see [roles-and-settings.md → Summarizer](roles-and-settings.md#summarizer-summarizer-only)). An unknown `section_id` returns `available_section_ids` for retry.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `section_id` | string | Yes | Section `id` from the `<conversation_summary>` block |

---

## Meta Tools

Tools for meta-level tool management and execution (part of the Wayai connector).

### get_tool_schema

Retrieve schema for a specific tool.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tool_name` | string | Yes | Name of tool to get schema for |

### execute_tool

Execute a tool with parameters.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tool_name` | string | Yes | Name of tool to execute |
| `parameters` | object | Yes | Tool parameters |

> Note: Cannot execute orchestration tools recursively.

### Usage requirements

- **Hide the target tool from the inline list:** set `expose_schema_to_llm: false` on the deferred tool (custom or native — see the YAML form section above for native tools). This is a prompt-token optimization — it keeps the schema out of the inline tool list. It is **not** an access control: an agent with `execute_tool` assigned can still invoke the tool by name.
- **A disabled tool does not run.** Turning a tool off is the access control. Turn off any tool with `enabled: false` on its entry in `agents/<slug>.yaml`, under `tools.native`, `tools.mcp`, `tools.delegation` or `tools.custom`. The toggle on its card does the same. The value is `true` or `false`, and `wayai push` and `wayai diff` refuse anything else, naming the agent, the tool and the value: `enabled: no` is a string in YAML, so write `enabled: false`. `wayai pull` writes `enabled: false` on an entry whose tool is off, and nothing on one that is on. On a native, MCP or delegation entry, leaving the key out leaves the tool as it is, so deleting the line does not turn the tool back on, and a folder pulled before it went off shows no difference in `wayai diff` until the next pull. Write `enabled: true` to turn it back on, which takes the same access as the toggle; a native tool the agent's role may not hold is refused either way. A custom tool differs: leaving the key out turns it on. Once it is off, `execute_tool` and `get_tool_schema` refuse it, as does a call to its name or a monitor rule, and the agent is told it is disabled. Another tool's `composed_tools` chain that names it still runs it: the chain is that tool's own configuration, so turn that tool off, or edit its chain. A turn that starts more than a minute after the change is refused and does not see the tool, whatever started it. A turn that starts within that minute, and the rest of a turn already in progress, can still make the call.
- **Assign both meta tools to the agent** — `get_tool_schema` to fetch the schema, `execute_tool` to run it. Co-assignment is the intended pattern but is not enforced. The lookup is agent-scoped: meta tools only resolve tools assigned to the calling agent.
- **`keep_in_history` AND-combines across both meta tools.** For both `get_tool_schema` and `execute_tool`, the target tool's `keep_in_history` is AND-combined with the meta tool's own flag — **both must be `true`** for the call/result to remain in history. Both meta tools default to `keep_in_history: false`. Override per-instance via the YAML object form (see [YAML form](#yaml-form)).

---

## MCP Tools

**Connector:** MCP Server (`type: Tool`, `service: MCP Server`; supports Bearer Token and OAuth authentication). A [Base Toolset](../connections.md#base-toolset) connection's tools are assigned the same way: `connection:` names the Base Toolset connection, and its catalog comes from the toolset's own tool definitions.

An agent uses an external MCP server's tools by assigning them individually — there is **no dynamic "discover and call anything at runtime" path**. Each assigned tool is a reviewed, per-agent allowlist entry (the static allowlist keeps third-party tools least-privilege; the server's tool descriptions are wrapped as untrusted input). On an MCP Server connection [each person signs in to](../connections.md#referencing-an-organization-connection), an agent calls a tool only as the person whose own conversation it is, and only a tool marked `kind: read` (below); every other call is refused, with nothing sent.

### Assigning MCP tools via GitOps (`tools.mcp`)

Declare MCP tools under an agent's `tools:` map. The reference is `(name, connection)` — an MCP tool name is unique per server:

```yaml
# agents/<agent>.yaml
tools:
  mcp:
    - name: search_documents       # the discovered MCP tool's name
      connection: My MCP Server    # the MCP Server (or Base Toolset) connection's display name
      keep_in_history: true        # see below
      kind: read                   # only on a tool that only reads; see below
      run_over_list: true          # run_list may call it once for each row of a file; see below
      list_lookup:                 # optional: how WayAI settles a call whose answer was lost; see below
        tool: get_document
        arguments: { id: document_id }
        found: id
```

- **`kind: read`** marks the tool as one that only reads, the "Only reads" switch on its card. An agent may then [repeat the same call](custom-tools.md#if-the-agent-repeats-a-call) of it freely, and, on an MCP server's connection no person signs in to, a script may call it while `callable_from_code` is unset (a base's tool is open to code by its base's kind, never by the mark) ([Who may call a tool from code](#who-may-call-a-tool-from-code)). On a connection each person signs in to it is also the one way an agent may call the tool, with the person's own account, in that person's own conversation. Mark only a tool that reads and changes nothing, since the call is made as the person. The server's own label can still refuse it: when the server says the tool can change things, agents do not use it as a person, and `wayai push` and `wayai diff` warn. That label is read when the organization's connection syncs its tools, and until a sync has read it the tool is refused as well, so on a connection made from a hub's own, or last synced before WayAI kept the label, an organization admin syncs its tools first. `read` is the only value, and `write` or any other is refused. Unlike `keep_in_history`, an entry without `kind` clears the mark, and `wayai pull` writes it back, so a pull and a push keep it.
- **`run_over_list`** opens the tool to [`run_list`](#run_list): `true` lets an agent call it once for each row of a file. It is the **Run over a list** switch on the tool's card. An entry without it turns it off, and `wayai pull` writes it back when it is on. An MCP Server connection's [`calls_per_minute`](../connections.md#mcp-server) sets how fast the rows go; a Base Toolset's tools share the organization's own pace for its bases.
- **`callable_from_code`** says whether a script ([`run_script`](#run_script)) may call the tool: `true` or `false`. An entry without it returns the tool to no choice, and `wayai pull` writes it back where it is set. With no word, an MCP server's tool marked `kind: read` is open to code; never one on a connection each person signs in to: see [Who may call a tool from code](#who-may-call-a-tool-from-code).
- **`callable_from_sandbox: true`** lets a program the agent runs with `bash` [call the tool](#calling-tools-from-a-program), as on a native entry above; an entry without it turns it off.
- **`list_lookup`** names a tool of the agent that only reads, which WayAI calls to settle a call whose answer was lost: a list's row (see [`run_list`](#run_list)) or the agent's own call of the tool ([see custom tools](custom-tools.md#a-look-up-of-a-lost-answer)); it never runs for a Postgres base's tool. An entry without it clears it, and `wayai pull` writes it back. It has no field on the tool's card: set it in YAML.
- **`keep_in_history`** is the history toggle on the tool's card, for an MCP Server or a Base Toolset tool. A new entry without the key creates the tool with it off, so write `true` unless one of the exceptions in [State vs tool-history](prompt-principles.md) applies. `true` keeps the tool's calls and results in the agent's history for later turns, and `false` stops that. On a tool already assigned, leaving the key out leaves it as it is, so deleting the line does not turn it off.
- **`wayai push` discovers + assigns in one run.** If the named tool isn't in the hub's discovered catalog yet, push runs discovery against the server (equivalent to the UI's "Sync MCP tools" action), then assigns it — so a single push can create the connection (declared in `hub.yaml`) and assign its tools when the server needs no token. A server that needs one is reached only once its token is set on the connection: push the connection first, set its token, then add its tools, as [Keys entered on the connection](../connections.md#keys-entered-on-the-connection-rest-api-external-resources-mcp-server) describes. **The MCP server must be reachable**; if it isn't, push fails with a clear, retryable error.
- **`wayai sync-mcp --connection <name>` re-syncs an existing connection's catalog.** `push` only discovers tools *new* to the catalog — it does **not** refresh the cached schema of tools already catalogued. When the server changes a tool's input schema (adds/renames params), run `wayai sync-mcp --connection "My MCP Server"` to re-discover and refresh the stored catalog (the `--connection` value is the display name or the connection UUID). Preview-only. This keeps the GitOps catalog (what `pull` exports and the diff compares) accurate — and the catalog doubles as the runtime fallback: at turn time the schema is resolved live from the server on a best-effort basis, but when the server is slower than the turn-time budget, unreachable, or the connection's credential fails, the turn falls back to the last synced snapshot. A fresh catalog is what makes that fallback accurate. A Base Toolset's tools are never resolved live: agents always get the synced catalog, so re-sync after the toolset changes. Neither are those of a connection each person signs in to, which an organization admin syncs on the organization's own connection ([In the console](../connections.md#referencing-an-organization-connection)).
- **Drift is now surfaced, not silent (you no longer have to already know to run `sync-mcp`).** `wayai push` re-verifies every referenced MCP connection whose tools were all already catalogued and **warns** when the cached schema is behind the server (naming the connection and the changed/removed tools) — best-effort, so a slow/unreachable server never blocks the push. And **`wayai sync-mcp --connection <name> --check`** (alias `--dry-run`) reports that drift **without writing anything**, exiting non-zero when the catalog is behind — run it in CI to gate on a stale catalog. `--check` is read-only and works against production hubs too.
- **One tool per name on an agent.** A call by a name runs only one of the agent's tools, so `wayai push` and `wayai diff` refuse an MCP tool added beside another tool the agent goes by that name (a native, custom or MCP tool, on another connection too), naming the tool and the agent, and write the rest of the push. Of two MCP tools of one name added in one push, the later entry is refused. A tool already assigned is never refused, so a pulled file pushes back unchanged.
- **Omitted vs present:** when the `mcp` key is **omitted**, existing MCP tool rows are left untouched (tools assigned in the Platform UI survive). When **present** (even `[]`), the list is **authoritative** — unlisted MCP tools are removed. (This differs from `native`/`custom`, whose absence deletes them, because MCP tools are dual-origin: UI + GitOps. Same rule as `evaluation_variables`.)
- **`wayai pull`** emits a `tools.mcp` block for the agent's MCP tools (`id` / `connection_id` included for stable round-trips, `keep_in_history: true` on a tool that has it on, `kind: read` on a tool marked so, `run_over_list: true` on a tool open to lists, `callable_from_code` where it is set ([run_script](#who-may-call-a-tool-from-code)), and `enabled: false` on a tool that is off: see [A disabled tool does not run](#usage-requirements)). The tool schema and description stay derived from the connection's discovered catalog — they are not round-tripped.

### Assigning MCP tools via the Platform UI

hub → **Connections** → set up the MCP Server connection → **Sync MCP tools** → hub → **Agents** → the agent → **Add tool** → pick the MCP tool. Equivalent to a `tools.mcp` entry, except that its history starts on; the toggle on its card changes it. The next `wayai pull` materializes these as YAML. A Base Toolset connection catalogs its tools when a preview's connection is bound ([Base Toolset](../connections.md#base-toolset), *Giving agents its tools*), and its button reads **Sync toolset tools**.

**Refreshing a changed catalog (UI):** click **Sync MCP tools** on the connection again to re-discover and refresh the stored tool schemas after the server changes them — the UI equivalent of `wayai sync-mcp`. Use this (or the CLI command) whenever an MCP server adds/renames a tool's params; `wayai push` alone won't refresh an already-catalogued tool's schema.

> Connection-level sync/discovery (the server's live tool list) is handled by the connection, not by agent-assignable tools. There are no `mcp_discover_tools` / `mcp_refresh` agent tools.

---

## Quick Reference

| Module | Tools |
|--------|-------|
| Conversation | `transfer_to_agent`, `transfer_to_team`, `consult_agent`, `delegate_to_hub`, `ask_team` (pilot track only), `start_consult_thread`, `close_conversation`, `send_back` (pilot track only), `update_kanban_status`, `schedule_followup`, `open_page` (pilot track only), `react_to_message` (pilot track only), `insert_note` (monitor only), `run_monitor` (monitor only) |
| State | `get_state`, `update_state`, `set_state_path`, `reset_state` |
| Skill & File | `list_files`, `read_file`, `write_file`, `edit_file`, `send_files` |
| Code Sandbox | `bash`, `copy_to_sandbox`, `copy_from_sandbox`, `run_list` (need `code_execution_enabled`) |
| Code | `run_script` (pilot or copilot track) |
| Repository | `open_pull_request` (a hosted repository agent's) |
| Community | `community_tiers` (pilot track, in a production task hub's automation task only) |
| Performance | `performance` (pilot track, in a production task hub's automation task only) |
| Skill | `read_skill`, `read_skill_file` |
| History & Summary | `get_conversations_summary`, `get_conversation`, `expand_summary` |
| Meta | `get_tool_schema`, `execute_tool` |
| MCP | per-agent tools assigned via `tools.mcp` (YAML) or the Platform UI |
