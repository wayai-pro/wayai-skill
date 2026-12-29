# Kanban Statuses

Deep reference for kanban workflow configuration in `hub.yaml`. `SKILL.md` → Kanban & States says what kanban is and what to decide; this file holds the slug identity, flags, full field specs, constraint matrix, and mechanics.

## Table of Contents
- [Identity Model](#identity-model)
- [Behavioral Flags](#behavioral-flags)
- [Allowed Transitions](#allowed-transitions)
- [Followups](#followups)
- [Additional Context on Transition](#additional-context-on-transition)
- [Lanes](#lanes)
- [Constraints (server-enforced)](#constraints-server-enforced)
- [Non-blocking Warnings](#non-blocking-warnings)
- [Runtime Transition Gate](#runtime-transition-gate)
- [Full Example](#full-example)

---

## Identity Model

- `slug` — immutable lowercase identifier (`^[a-z][a-z0-9_]{0,49}$`). Stored in `conversation.kanban_status`, analytics (`data.meta.kanban_status`), native tool params (`update_kanban_status`), and transition references. **Cannot be renamed** after the status is saved.
- `name` — display label shown in the UI and tool descriptions. Freely editable.

Tool wire values are slug-only — the `update_kanban_status` enum accepts slugs, with display names appearing only as `slug (Display Name)` labels in the tool description. Instructions that reference statuses (e.g. "move to `in_progress`") must use the slug.

---

## Behavioral Flags

| Flag | Effect |
|------|--------|
| `isInitialStatus` | Conversations start here. Exactly one status must have it |
| `triggersAgentResponse` | Transitioning a conversation into this status fires an agent turn |
| `allowsAgentUpdate` | The agent may move conversations into this status via `update_kanban_status`. Governs **board moves only** — it does NOT gate closing, so an agent with `close_conversation` can write a terminal status that leaves this flag off |
| `isTerminalStatus` | No outbound transitions — and **entering this status closes the conversation** (ends + archives it, from any surface: agent or harness tool, team drag-drop, REST). Moving a card to "Resolved" is a close action, not just a column change. **At most one per hub** |
| `isSchedulingStatus` | Status represents a scheduled event; requires non-empty `eventName`. Enables the event-relative followups (`before_event`, `inactivity_after_event`, `inactivity_after_before_event`) and `event_due_delay_minutes` |

All flags default `false` (omitted in YAML when false).

### `event_due_delay_minutes` — post-event team signal

`event_due_delay_minutes: <int ≥ 0>` on a scheduling status arms a one-shot signal at
`scheduled_event_date + <minutes>`. When it fires, the conversation is flagged `event_due`:
it surfaces in the support team's queue (and its nav badge) so a human moves the card, and a
team-only note is posted to the conversation.

Declaring the field IS the opt-in — omit it and no signal is armed. Use `0` to fire at the
event's start instant; use the event's expected duration to fire when it should be over.

```yaml
- slug: visit
  name: Technical Visit
  isSchedulingStatus: true
  eventName: Technical visit
  event_due_delay_minutes: 120   # flag the team 2h after the visit starts
```

It does **not** change `conversation_status` — the AI keeps answering the end user while the
card waits on a human. Moving the card to any status clears the flag and cancels a pending
signal, so no acknowledgement step exists (or is needed). Closing the conversation clears it too.

---

## Allowed Transitions

`allowed_next_statuses` — optional list of sibling slugs this status can transition to.

- Omit (= `undefined`) for unrestricted (any next status — the legacy "any → any" behavior)
- Empty array `[]` is rejected; use `isTerminalStatus: true` for "no outbound"
- Every entry must reference a sibling slug in the same hub

---

## Outcomes

Closing dispositions offered when a conversation enters the terminal status (e.g. `resolved` / `canceled` / `abandoned`). Declared **only on the terminal status** as an `outcomes` array of `{ slug, name, color?, from_statuses? }`.

```yaml
- slug: resolved
  name: Resolved
  isTerminalStatus: true
  outcomes:
    - { slug: resolved, name: Resolved, color: "#22c55e", from_statuses: [qualified] }
    - { slug: canceled, name: Canceled, color: "#ef4444" }
```

- `from_statuses` is an optional, non-empty allowlist of sibling source status slugs. Omit it to make that outcome eligible from any source. Unknown or missing stored source statuses keep all outcomes eligible for compatibility.
- When `outcomes` is set, a genuine terminal Kanban transition **requires** choosing an eligible one — enforced server-side for agent/harness `update_kanban_status`, team drag-drop / dropdown, and REST. `allowed_next_statuses` remains an independent gate and is checked first. Omit `outcomes` entirely to make the terminal transition close with no recorded reason.
- The chosen `slug` is stored on the conversation and ingested to analytics as `data.meta.outcome` (empty when unset). It is the stable, queryable identifier — pick meaningful slugs.
- Agent-initiated closes are routed through the terminal transition whenever the hub declares a terminal status — outcomes or not: `close_conversation`, a hosted agent's included, takes an optional `outcome` and records it when the status declares any. They are gated exactly like `update_kanban_status` — `allowed_next_statuses` and `from_statuses` both apply — so an agent that cannot reach the terminal status cannot close either. One tool ends a task apart from them: [`send_back`](agents/native-tools.md#send_back), granted per agent, which gives a task back to the hub that sent it. A hub with no terminal status at all sees no change.
- The team Close button (web chat header and mobile support bar) is routed through the terminal transition too, but only when the terminal status **declares outcomes** and at least one is eligible from the conversation's current status — the surface then asks for one before closing. On a **re-close** (the conversation already sits in the terminal status while still open) it additionally offers "keep the outcome already recorded", which dispatches with no outcome so the server reuses the stored value; that option is what still closes a conversation whose stored outcome has since been deleted from the config, where every offered pick would be refused as `outcome_already_recorded`. Four configurations keep the bare close unchanged: no terminal status; a terminal status declaring no outcomes; a terminal status also carrying a required `additional_context_schema` (these surfaces collect no such payload — only the board's transition dialog does); and a conversation whose current status no outcome accepts. The last closes with no outcome recorded rather than stranding it, which is what `terminal_outcomes_all_restricted` warns about.
- Still outcome-free by design: inactivity auto-close, cleanup, `POST /:id/close` for programmatic callers, and a task sent back to the hub it came from (`send_back` or **Send back**) or closed because its item was sent on (**Send to…**).

---

## Followups

Per-status timed messages, listed under `followups:`.

| Type | Fires |
|------|-------|
| `inactivity` | After a period of silence in the conversation |
| `before_event` | Before a scheduled event |
| `inactivity_after_event` | The post-visit chase: the first step counts silence from the event instant, each later step from the previous nudge |
| `inactivity_after_before_event` | The linked-reminder chase: the first step counts silence from the moment a **specific** `before_event` in the same status was sent, named by `after_followup_id` |

While a person on your team holds the conversation and no copilot answers there, a followup the agent would write, or a `triggersAgentResponse` turn, sends nothing; the next step is still armed, and a `delivery_mode: direct` followup still goes to the contact. One exception, on a hub in `pilot` or `turned_off` mode with a pilot or copilot enabled: `triggersAgentResponse` instructions that carry [form data](#additional-context-on-transition) submitted with the move still reach your team.

All three of `before_event`, `inactivity_after_event` and `inactivity_after_before_event` are event-relative: each requires the parent status to have `isSchedulingStatus: true`, and none arms unless the conversation has a `scheduled_event_date`.

The three silence types differ in where their first step starts and in what a contact reply does to them; otherwise they behave the same: one pending step at a time, chained on fire.

| Type | A contact reply |
|------|-----------------|
| `inactivity` | cancels the pending step and re-arms the chain at step one, counting from the reply |
| `inactivity_after_event` | **ends the chase permanently** — see the qualification below |
| `inactivity_after_before_event` | cancels the pending step and restarts the chase at step one, counting from the reply. A chase that has already run to its last step stays finished — a reply does not start it over |

With a hosted agent ([Claude Agent (Managed)](connections.md#claude-agent-managed)), the two restarts above count from the end of the agent's turn, normally its reply, and not from the contact's message, so a slow answer is not followed at once by a nudge; when that turn moves the card, the new status's `inactivity` chain counts from there too.

On a task an automation or another hub's delegation opens, the initial status's `inactivity` chain starts counting when the task opens, before its first turn, so a first turn that fails does not stop it. A step that comes due while the agent is still working waits for it to finish, and is then sent within about five minutes.

`before_event` is the outlier — all of its entries arm at once, none chain, and they fire regardless of replies.

**Only the first step is measured from the event; every later one is measured from the nudge before it.** A `2h` then `4h` ladder on a 10:00 event sends at 12:00 and then 16:00 — 4h after the first nudge — not at 14:00. Thresholds are relative offsets down the chain, not an absolute ladder off the event, so a later step with a smaller threshold does not fire out of order.

`inactivity_after_event` arms when the card enters the status, even if the event has already passed. Only that first arming consults the event: the steps whose delay has already elapsed relative to the event are skipped, and the first one still in the future becomes step one of the chase.

A contact message cancels the chase — permanently, it is not rescheduled — only when it is newer than **both** the event and the moment the card entered the status. A message before the event does not, because the silence window has not opened yet; and on a card dragged on *after* the visit, neither does one sent before the drag, because that reply is not an answer to a chase that had not started. Anything later ends the chain.

### Linking a chase to one reminder (`inactivity_after_before_event`)

`after_followup_id` names the `id` of a `before_event` followup **in the same status**. That reminder's fire is what starts the chase, so nothing arms until it goes out.

- The target must declare an explicit `id`, and it must resolve to exactly one `before_event` in the status. All of dangling, wrong-type, and ambiguous references are rejected on save.
- `after_followup_id` is required on this type and rejected on every other one.
- At most 5 distinct reminders per status may be linked — each linked chase is rebuilt on every inbound message.
- A contact reply **restarts** this chase from its first step, anchored at the reply, or at the end of a hosted agent's turn (unlike `inactivity_after_event`, which ends). Only a chase with a step still pending restarts; one that already delivered its last step stays finished.
- Moving the card cancels it, and so does rescheduling the event: a reminder armed for the old date never starts a chase against the new one.
- **The chase only starts if the reminder actually reached the contact.** On a windowed channel (WhatsApp, Instagram) outside its 24-hour window, with no approved template to fall back on, the reminder is not delivered — under the default `outside_window_policy: route_to_team` it hands the conversation to your team instead, and the chase does not arm. Chasing there would nudge someone about a message they never received.
- One exception is `outside_window_policy: skip`, which also delivers nothing but hands over to nobody: the chase still arms, because it is then the only follow-up that will happen at all.
- Who owns the conversation makes no difference. A card a team member has taken over — or every conversation on a `copilot` hub — still starts the chase, even when the reminder sent nothing because a person held the conversation.

```yaml
followups:
  - id: day_before          # a link target must be authored explicitly
    type: before_event
    order: 1
    threshold: 1
    timeUnit: days
    instructions: Remind them the visit is tomorrow.
  - type: inactivity_after_before_event
    after_followup_id: day_before
    order: 2
    threshold: 4
    timeUnit: hours
    instructions: They have not replied to the reminder — ask them to confirm.
```

Fields per followup:
- `id` — optional identifier. Unlike every other per-entity `id`, this one is never assigned server-side: the web editor mints one for followups it creates, and `wayai pull` only echoes back an `id` that already exists. **Author it by hand on any `before_event` you intend to link a chase to** — `after_followup_id` has nothing else to name. Must be unique within the status
- `after_followup_id` — `inactivity_after_before_event` only; the `id` of the same-status `before_event` whose fire anchors this chase
- `order` — position within the status. Orders are a single space shared by every type in the status, so a status with a `before_event` at 1 and an `inactivity_after_event` at 2 has that post-event chain start at 2
- `threshold` + `timeUnit` — delay (`seconds`/`minutes`/`hours`/`days`)
- `instructions` — what to send (supports `{{...}}` placeholders — see [agents/instructions.md](agents/instructions.md))
- `delivery_mode: direct` + `direct_text` — send fixed text instead of triggering the agent (`direct_text` required and non-empty)
- `template_whatsapp_id` — approved Meta template used instead of `direct_text` when a direct WhatsApp followup is outside the 24-hour window
- `outside_window_policy` — when a direct followup is outside a channel window and no WhatsApp template can be sent: `route_to_team` (default) or `skip`
- Optional quiet hours: `excludedTimeStart` / `excludedTimeEnd`
- `excludeHolidays` — default `true`

---

## Additional Context on Transition

Only meaningful when the status has `triggersAgentResponse: true`. Lets a team member hand structured data to the agent turn fired by the transition.

- `additional_context_schema` — JSON Schema (Draft 2020-12) defining the form rendered when a team member transitions a conversation into this status. Submitted values are validated against the schema server-side; any violation fails the request with a path-anchored error. Capped at 16 KB JSON-serialized, and at what a transition evaluates of it ([Constraints](#constraints-server-enforced)). Top-level property name `additional_data` is reserved (collides with the dump placeholder below).
- `additional_instructions` — prose template injected into the agent turn on transition. Two placeholder forms:
  - `{{path.to.field}}` — dotted access, whitespace-tolerant. Strings/numbers/booleans render verbatim; arrays of primitives render comma-joined; nested objects/arrays of objects render as 2-space-indented JSON.
  - `{{additional_data}}` — full payload dumped as 2-space-indented JSON. Useful when the schema has lots of fields and you want them all in one block without per-field placeholders.
  - Submitted values are data, never template text: a `{{…}}` the team member types reaches the agent unresolved, its paired braces written as `&#123;` / `&#125;`. Other placeholders (`{{now()}}`, `{{state(…)}}`, …) resolve only where you wrote them in `additional_instructions`.
- The agent receives a single `<system_additional_instructions>` block containing the interpolated prose. The wrapper tag is **always emitted** on a `triggersAgentResponse` transition — empty body when there's no template or submitted data — so the agent turn needs neither to fire. [Followups](#followups) says what happens instead while a person on your team holds the conversation.

---

## Lanes

Optional, presentational grouping for the kanban board filter. A hub may declare a `lanes` array (`{ slug, name, color?, order? }`); each non-initial status may set `lane_slug` to one of them.

Lanes are organizational only — they do **not** change transitions (those stay in `allowed_next_statuses`) and are not visible to agents. The board filters by lane; the initial status shows in every lane.

Constraints (server-side, all write paths):
- Lane slugs unique + `^[a-z][a-z0-9_]{0,49}$`
- A status's `lane_slug` must reference a declared lane
- The initial status must **not** have a `lane_slug` (it's the shared entry point)

---

## Constraints (server-enforced)

Enforced on every write — REST, CLI `wayai push`:

- Exactly one status must have `isInitialStatus: true`
- **At most one** status may have `isTerminalStatus: true` (zero is allowed — a hub may close only via the team Close button / inactivity auto-close)
- Slugs must be unique within a hub and match `^[a-z][a-z0-9_]{0,49}$`
- `outcomes` are valid **only** on the terminal status; outcome slugs must be unique and match the slug regex
- `outcomes[].from_statuses`, when present, must be non-empty, reference sibling statuses, and cannot contain the terminal status itself
- Every entry in `allowed_next_statuses` must reference a sibling slug; `[]` is rejected
- Mutually exclusive flags (cannot both be `true` on the same status):
  - `isInitialStatus` ↔ `triggersAgentResponse` / `allowsAgentUpdate` / `isTerminalStatus` / `isSchedulingStatus`
  - `triggersAgentResponse` ↔ `allowsAgentUpdate` / `isTerminalStatus`
- `isSchedulingStatus: true` requires non-empty `eventName`
- Event-relative followups (`before_event`, `inactivity_after_event`, `inactivity_after_before_event`) require the parent status to have `isSchedulingStatus: true`
- `after_followup_id` is required on `inactivity_after_before_event` and rejected on every other followup type; it must name the explicit `id` of exactly one `before_event` in the same status, and at most 5 distinct reminders per status may be linked
- Followup `id`, when present, must be non-empty
- `event_due_delay_minutes` requires the status to have `isSchedulingStatus: true`; it must be a non-negative integer
- `scheduled_event_date` (supplied per transition, not config) must be an ISO-8601 date-time: either zoned (`2026-06-02T15:00:00Z`, `…-03:00`) or a zone-less wall clock (`2026-06-02T15:00`) resolved in the hub timezone. Anything else is rejected; the stored value is always canonical UTC
- Followups with `delivery_mode: direct` require non-empty `direct_text`
- `additional_context_schema` must be a well-formed JSON Schema; the schema's `properties` must not declare a top-level `additional_data` key (reserved placeholder name); JSON-serialized size ≤ 16 KB. It may not use `prefixItems`, `patternProperties`, `if`/`then`/`else`, `not`, `dependentSchemas`, `propertyNames`, `unevaluatedProperties`, `unevaluatedItems`, `contains`, `definitions` (use `$defs`) or a tuple `items`, anywhere a `$ref` reaches as well. Each object node that sets no `additionalProperties`, one a `$ref` names included, is saved with `additionalProperties: false`, so a submitted value with a key the schema does not declare is refused
- `additional_context_schema`, as saved, may evaluate at most 32 subschemas at any one place in a submitted value (the value itself, one property, one item). Each counts: a property's schema, the closing `additionalProperties: false`, every `anyOf`, `oneOf` and `allOf` branch, and each `$ref` as what it names, at every use. A long list counts no more: each item is a place of its own. To fit, use fewer branches, or fewer `$ref`s to definitions that branch themselves. A `$ref` that reaches its own definition again before descending into a `properties` or `items` entry is refused as recursive; one under `items`, like a tree's children, is fine. A schema too complex to measure is refused too. Each refusal names the status

---

## Non-blocking Warnings

Returned alongside successful saves:

- `unreachable` — a non-initial status that no other status lists in its `allowed_next_statuses`
- `placeholder_unresolved` — a `{{path.to.field}}` placeholder in `additional_instructions` does not resolve against `additional_context_schema`. At runtime that placeholder renders as empty string
- `unused_lane` — a declared lane no status is assigned to
- `duplicate_followup_id` — two followups in one status share an `id`. Harmless until one is used as a link target, at which point the save is rejected outright
- `no_eligible_outcome` — a source can transition directly to the terminal status, but no configured outcome accepts it
- `terminal_outcomes_all_restricted` — no terminal outcome accepts this status, **and** its own `allowed_next_statuses` bars it from reaching the terminal status. `no_eligible_outcome` skips exactly these (the transition gate already refuses the edge), but the team Close button is exempt from that gate, so closing from here records **no outcome**. Complementary to `no_eligible_outcome` — never both for one status

---

## Runtime Transition Gate

When a conversation transitions kanban status (drag-drop, native or harness tool, REST), the target must be a configured status and the source's `allowed_next_statuses` is enforced. Unknown targets and disallowed edges return `invalid_kanban_transition` with the allowed targets. `undefined` `allowed_next_statuses` keeps the legacy behavior of allowing a non-terminal source to move to any **configured** target.

Two exemptions from `allowed_next_statuses`, with different scopes:

- **A non-agent caller reaching the terminal status** is exempt, so a mid-board status cannot trap someone trying to close. Bounded by both conditions — an agent gets no exemption, and the same caller moving between two non-terminal statuses is still gated. "Non-agent" means the REST surface, which covers the board **and** any programmatic `conversation:write` caller — the exemption is keyed on the call site, not on a human being present.
- **A re-close** — re-selecting the terminal status a still-open conversation already sits in. It is a retry of a close, not a new edge, and arises when an admin promotes a populated status to terminal or when the auto-close fails after the status write. It reaches the same validation and close path a first transition does; the terminal-source rejection does not apply. A **non-agent REST caller** always qualifies — the same call-site scope as the exemption above, so a programmatic `conversation:write` client is included, not only a board user. An **agent** qualifies only when the value it would record cannot have been laundered: reusing an outcome already stored on the row, a terminal status declaring no outcomes, or selecting an outcome with no `from_statuses`. An agent selecting a *restricted* outcome from a promoted status is refused — that source never entered its `from_statuses`. Genuine transitions **out of** a terminal status are still rejected.

For a genuine transition into the terminal status, `outcomes[].from_statuses` is evaluated against the conversation's stored current status. Ineligible selections return `invalid_kanban_outcome` with only the eligible slugs. On a re-close the source equals the target, so every configured outcome stays eligible **to a non-agent REST caller**; an agent is held to the qualification above. If an outcome is already recorded it is reused when omitted, and a **differing** submission returns `outcome_already_recorded` rather than silently overwriting it. A hub-config lookup failure blocks the mutation with retryable `kanban_config_unavailable`; a successful lookup with no Kanban config remains distinct. Unknown/missing stored source slugs retain compatibility behavior. This is direct source eligibility, not a general condition engine.

---

## Full Example

```yaml
# hub.yaml
hub:
  kanban_statuses:
    - slug: new
      name: New
      order: 0
      color: "#22c55e"
      isInitialStatus: true
      allowed_next_statuses: [qualified, waiting_for_customer, resolved]
    - slug: qualified
      name: Qualified
      order: 1
      color: "#3b82f6"
      triggersAgentResponse: true
      allowed_next_statuses: [waiting_for_customer, resolved]
      additional_context_schema:           # JSON Schema (Draft 2020-12)
        type: object
        properties:
          contact:
            type: object
            properties:
              display_name: { type: string }
              relationship: { type: string }
            required: [display_name]
          students:
            type: array
            items:
              type: object
              properties:
                student_name: { type: string }
                modality: { type: string }
              required: [student_name]
        required: [contact, students]
      additional_instructions: |
        A qualified contact just transitioned in. Greet {{contact.display_name}}
        ({{contact.relationship}} of the student) and confirm interest.
        Students:
        {{additional_data}}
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
      isTerminalStatus: true
      outcomes:
        - { slug: resolved, name: Resolved, color: "#22c55e", from_statuses: [qualified, waiting_for_customer] }
        - { slug: canceled, name: Canceled, color: "#ef4444" }
        - { slug: abandoned, name: Abandoned, color: "#a0aec0" }
```
