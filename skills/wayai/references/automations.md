# Automations

An automation starts work in a hub on its own: on a schedule, for every contact of a list that the hub can see, it sends a message or runs an agent — or, on a task hub, it opens tasks for an agent: one per run, or one per contact of a list ([Task Hubs](#task-hubs)), on a schedule, each time something happens in the hub ([Event Triggers](#event-triggers)), or on each delivery an external system sends to the automation's own URL ([Webhook Triggers](#webhook-triggers)). On a chat hub, a delivery can send a WhatsApp message to the person whose conversation it names ([A Message to Who Paid](#a-message-to-who-paid-asaas)), or have that conversation's agent answer it ([An Agent That Answers an Event](#an-agent-that-answers-an-event)). The list is one of the hub's own ([Hub Lists](#hub-lists), in `hub.yaml` under `contact_lists:`) or one of the organization's. Automations live in `hub.yaml` under `automations:` and are managed via `wayai push` or the app; an enabled automation runs on its schedule ([Enabling, Pausing and Run Now](#enabling-pausing-and-run-now)). The contacts themselves, and the organization's lists, are organization data, kept in the organization's contact book — not in `hub.yaml` ([The Contact Book](#the-contact-book)).

## Table of Contents
- [Shape](#shape)
- [What a Hub Can Save](#what-a-hub-can-save)
- [Examples](#examples)
- [What Each Fire Does](#what-each-fire-does)
- [Task Hubs](#task-hubs)
- [Event Triggers](#event-triggers)
- [Webhook Triggers](#webhook-triggers)
- [An Automation With a Source](#an-automation-with-a-source)
- [An Automation That Runs a Tool of Its Own](#an-automation-that-runs-a-tool-of-its-own)
- [An Agent That Starts an Automation](#an-agent-that-starts-an-automation)
- [Gates](#gates)
- [References](#references)
- [Pushing `automations:`](#pushing-automations)
- [Enabling, Pausing and Run Now](#enabling-pausing-and-run-now)
- [Message Templates](#message-templates)
- [Limits](#limits)
- [Hub Lists](#hub-lists)
- [The Contact Book](#the-contact-book)

---

## Shape

One automation is a **trigger** (when it fires), a **target** (who each fire is for) and an **action** (what it does for each target).

```yaml
# hub.yaml
automations:
  - id: "automation-uuid"            # set by pull; never author it
    name: "Weekly Check-in"          # unique per hub
    description: "Monday check-in with VIP customers"   # optional
    purpose: marketing               # marketing | operational; default marketing — see "Suppressions"
    enabled: false                   # true = runs on its schedule; see "Enabling, Pausing and Run Now"
    trigger:
      type: schedule                 # schedule | event | webhook (event: task hubs only; webhook: those, and a chat hub's message or agent whose items come in the delivery)
      cron: "0 9 * * 1"              # 5-field cron: minute hour day-of-month month day-of-week
      timezone: "America/Sao_Paulo"  # IANA; default UTC
      # event: conversation.closed   # an event trigger's event, with no cron or timezone — see "Event Triggers"
      # source_hub: "hub-uuid"       # another production hub whose events it runs on — see "Another Hub's Events"
      # auth: hmac                   # webhook only: hmac | static_header — see "Webhook Triggers"
      # header: "X-Account-Key"      # webhook, static_header only: the header that carries the secret
    target:
      type: contact_list             # contact_list | none (task hubs only: one task per run)
      list: "vip-customers"          # one of this hub's lists (`contact_lists:`), by name — or:
      # org_list: "vip-customers"    # an org list of the organization's contact book, by name
    action:
      type: run_agent                # run_agent | send_message
      channel: whatsapp              # whatsapp | instagram | email | app; left out on a task hub
      agent: "Support Agent"         # run_agent only (or agent_id); a pilot or pilot_specialist
      instructions: "Check in on the customer's last order."  # run_agent only
      # for: "email"                 # webhook on a task hub: whose task it is — see "A Task for a Named Person"
      connection: "Sales WhatsApp"   # the channel's connection: every channel but app (or connection_id)
      template: "check_in"           # whatsapp: the template sent, or a run_agent's opener (or template_id)
      # text                         — send_message on email and app
    gate:                            # optional — decides each run, or each contact of a list, before it starts; see "Gates"
      monitor: "Holiday Check"       # a monitor on trigger automation_fire, by agent name
      # or, a fire gate only: function (a decision or script function's slug), map and choose — see "Function Gates"
```

Every key not shown above is refused, never ignored — at the entry level and inside `trigger`, `target`, `action` and `gate`.

---

## What a Hub Can Save

Every save — a push, the app, a hub-type change, a publish — is validated, and each refusal names the automation it is about.

| Hub type | Target | Action | Channel | Fields the action takes |
|----------|--------|--------|---------|-------------------------|
| `chat` | `contact_list` | `send_message` | `whatsapp` | `connection` + `template` (a WhatsApp template of that connection) |
| `chat` | `contact_list` | `send_message` | `email` | `connection` (an email connection) + `text` |
| `chat` | `contact_list` | `send_message` | `app` | `text` |
| `chat` | `contact_list` | `run_agent` | `whatsapp` | `agent` + `instructions` + `connection` + `template` (the opener, a WhatsApp template of that connection) |
| `chat` | `contact_list` | `run_agent` | `instagram`, `email` | `agent` + `instructions` + `connection` |
| `chat` | `contact_list` | `run_agent` | `app` | `agent` + `instructions` |
| `task` | `none` — one task per run | `run_agent` | none | `agent` + `instructions`, and `for` with a webhook trigger ([A Task for a Named Person](#a-task-for-a-named-person)) |
| `task` | `contact_list` — one task per contact | `run_agent` | none | `agent` + `instructions` |
| `task` | `none` | `run_tool` | none | `items` + `tools` beside the action, and `key` + `tool` + `map` in it ([An Automation That Runs a Tool of Its Own](#an-automation-that-runs-a-tool-of-its-own)) |

- **Trigger:** `schedule`, with a valid 5-field `cron` and an IANA `timezone` (default `UTC`) — or, on a task hub, `event`, naming one `event` (`conversation.flagged` or `conversation.closed`) and no `cron` or `timezone`, with the `none` target ([Event Triggers](#event-triggers)), and optionally a `source_hub`: the id of another production hub whose events it runs on ([Another Hub's Events](#another-hubs-events)) — or, on a task hub, `webhook`, with an `auth` of `hmac` or `static_header` (the latter naming its `header`) and no `cron` or `timezone` ([Webhook Triggers](#webhook-triggers)), and optionally the `inputs` each delivery must fit (its Inputs, under [An Automation That Runs a Tool of Its Own](#an-automation-that-runs-a-tool-of-its-own)). An `event` trigger is refused on a chat hub, and with a `contact_list` target; a `source_hub` on another trigger, or naming this hub, is refused. On a chat hub a webhook trigger is refused, except on a `send_message` that [takes its people from the delivery](#a-message-to-who-paid-asaas) and a `run_agent` that [takes its conversation from it](#an-agent-that-answers-an-event), and a hub-type change that would leave another one there is refused, naming it.
- **Target:** `contact_list`, naming exactly one list — `list` (one of the hub's own lists) or `org_list` (an org list), never both. Either is a list name: lowercase letters, digits and hyphens, at most 64 characters. A `list` must name one of the hub's lists at save — on a push, one of the lists the push leaves ([Hub Lists](#hub-lists)). An `org_list` is not looked up at save: a fire that finds no list of that name records `list_not_found` ([What Each Fire Does](#what-each-fire-does)). On a task hub the target may also be `none` (`target: { type: none }`, naming no list): each run opens one task. `none` is refused on a chat hub, except beside `items`: an automation with a source takes `none` on either kind of hub ([An Automation With a Source](#an-automation-with-a-source)).
- **A field the chosen action does not take is refused** — e.g. `text` on a WhatsApp send, `connection` on the app, or `template` on Instagram.
- **A `run_agent`'s `agent` must be a `pilot` or `pilot_specialist` agent**, on every hub: the named agent takes the turn — in a contact's conversation on a chat hub, in each task on a task hub — and no other role takes it. One that [answers an event](#an-agent-that-answers-an-event) names none: the conversation has its own.
- **Task hubs run agents only, with no channel:** `send_message`, a `channel` and a `connection` are refused there — each run opens tasks in the hub, which reach no one through a channel ([Task Hubs](#task-hubs)), save the person a task is for, in the app ([A Task for a Named Person](#a-task-for-a-named-person)). A hub-type change that would make a stored automation invalid is refused, naming it — so a hub whose automations name a channel cannot become a task hub, nor a task hub's become a chat hub, until they are rewritten.
- **Purpose:** `marketing` (the default when `purpose` is left out) or `operational` — any other value is refused. It decides which suppressions stop the automation's sends ([Suppressions](#suppressions)): use `operational` only for messages a person needs whatever they opted out of, such as an appointment reminder.
- **Gate:** `gate` takes `monitor`, or `function` with `map` and `choose` ([Function Gates](#function-gates)), never both. `gate.monitor` must name one of the hub's monitors whose model is a decisions model, on `trigger: automation_fire` (a fire gate), or — for a `contact_list` target — `trigger: automation_item` (an item gate) ([Gates](#gates)): on a push, one of the agents the push leaves; on a publish, one of the preview's. Any other agent is refused, naming the automation. Leave `gate` out (or set it to `null`) for every run to fire.
- **Not available yet, refused at save:** `event` triggers on a chat hub, `webhook` ones there other than [a message to whom the delivery names](#a-message-to-who-paid-asaas) and [an agent that answers in the conversation it names](#an-agent-that-answers-an-event), and `send_message` on `instagram`.

---

## Examples

**WhatsApp template send** (chat hub):

```yaml
automations:
  - name: "Appointment Reminder"
    purpose: operational                 # still sent to those who stopped only marketing
    trigger: { type: schedule, cron: "0 8 * * *", timezone: "America/Sao_Paulo" }
    target: { type: contact_list, org_list: "tomorrows-appointments" }
    action:
      type: send_message
      channel: whatsapp
      connection: "WhatsApp Main"        # the WhatsApp connection's display name
      template: "appointment_reminder"   # a template of that connection
```

**A hub list of this hub's own** (chat hub):

```yaml
contact_lists:
  - name: "lapsed-vips"
    filter:
      labels: ["vip"]
      scope_tags: ["sao-paulo"]          # organization tag names
automations:
  - name: "Win-back"
    trigger: { type: schedule, cron: "0 10 * * 1", timezone: "America/Sao_Paulo" }
    target: { type: contact_list, list: "lapsed-vips" }
    action:
      type: send_message
      channel: whatsapp
      connection: "WhatsApp Main"
      template: "we_miss_you"
```

**App text** (chat hub):

```yaml
automations:
  - name: "Monthly Announcement"
    trigger: { type: schedule, cron: "0 10 1 * *" }    # timezone defaults to UTC
    target: { type: contact_list, org_list: "members" }
    action:
      type: send_message
      channel: app
      text: "Our new opening hours start next week."
```

Each fire posts the text to the members linked to a WayAI account that holds access to the hub; the others are skipped — see [What Each Fire Does](#what-each-fire-does).

**A daily task for an agent** (task hub):

```yaml
automations:
  - name: "Daily Review"
    trigger: { type: schedule, cron: "0 7 * * 1-5", timezone: "America/Sao_Paulo" }
    target: { type: none }               # one task per run
    action:
      type: run_agent                    # no channel on a task hub
      agent: "Ops Agent"
      instructions: "Review yesterday's open orders and list the ones that need a person today."
```

**A task per contact** (task hub):

```yaml
automations:
  - name: "Renewal Prep"
    purpose: operational
    trigger: { type: schedule, cron: "0 8 1 * *" }
    target: { type: contact_list, org_list: "renewals-due" }   # one task per contact
    action:
      type: run_agent
      agent: "Account Agent"
      instructions: "Prepare a renewal summary for this customer from their record and our order history."
```

**A task when a conversation closes** (task hub):

```yaml
automations:
  - name: "Close Review"
    enabled: true
    trigger: { type: event, event: conversation.closed }   # no cron, no timezone
    target: { type: none }               # one task per closed conversation
    action:
      type: run_agent
      agent: "QA Agent"
      instructions: "Review the closed conversation in your data and note anything the team should follow up on."
```

**Run an agent on WhatsApp** (chat hub) — the template opens a conversation whose 24-hour window is closed, and the agent answers the contact's reply:

```yaml
automations:
  - name: "Renewal Offer"
    trigger: { type: schedule, cron: "0 10 * * 2" }
    target: { type: contact_list, list: "renewals-due" }
    action:
      type: run_agent
      channel: whatsapp
      connection: "Sales WhatsApp"
      template: "renewal_hello"          # approved; sent first when the window is closed
      agent: "Renewals Agent"
      instructions: "Offer the customer this month's renewal discount and answer their questions."
```

**Send an email** (chat hub) — a marketing email ends with an unsubscribe link:

```yaml
automations:
  - name: "Monthly Newsletter"
    trigger: { type: schedule, cron: "0 9 1 * *" }
    target: { type: contact_list, org_list: "newsletter" }
    action:
      type: send_message
      channel: email
      connection: "Support Email"        # the email connection it is sent from
      text: "**This month at Acme:** new plans, and a guide to the new dashboard."
```

**Run an agent by email** (chat hub):

```yaml
automations:
  - name: "Renewal Follow-up"
    trigger: { type: schedule, cron: "30 9 * * 1-5", timezone: "Europe/Lisbon" }
    target: { type: contact_list, org_list: "renewals-due" }
    action:
      type: run_agent
      channel: email
      connection: "Support Email"        # the email connection the conversation runs on
      agent: "Renewals Agent"
      instructions: "Remind the customer their plan renews this month and offer to answer questions."
```

---

## What Each Fire Does

The table is a chat hub's fire; a task hub's opens tasks instead ([Task Hubs](#task-hubs)). The notes under it hold for both.

A fire runs once per contact it reaches: each member of its list — a hub list or an org list — that the firing hub can see ([Visibility](#visibility)). The list is read **a page of 100 contacts at a time** while the run goes on, so a list of any size the contact book holds is reached, and each contact's target shows in the run history as soon as its page is done; the run reads `running` until its last page. A contact without the channel's identifier — `phone` for WhatsApp, `instagram_sid` for Instagram, `email` for email, a linked WayAI account for the app — is skipped. Each fire records a run with its totals (targets, succeeded, failed, skipped) in the automation's run history. Each contact is started at most once per run, even when the run is interrupted and picks up where it stopped: a contact whose start was cut off part-way is recorded failed (`interrupted`) rather than started again.

Every send lands in **the contact's own conversation on that channel** — the one open with them, or a new one — so their replies arrive in it. It goes out through an enabled channel of the action's connection (an email one needs a verified sending domain).

| Action | Channel | Per contact |
|--------|---------|-------------|
| `send_message` | `whatsapp` | Sends the template to the contact's `phone` |
| `send_message` | `email` | Emails the `text` (Markdown) from the connection's address. A `marketing` email ends with an unsubscribe link and carries one-click unsubscribe headers, which suppress the address with `all` ([Suppressions](#suppressions)); an `operational` one carries neither |
| `send_message` | `app` | Posts the `text` to the WayAI account the contact is linked to ([The Contact Book](#the-contact-book)), as an agent's reply reaches them: unread in their conversation list, with a push when the app is closed |
| `run_agent` | `whatsapp` | The window is that of the conversation the send lands in. When the contact wrote in it in the last 24 hours, the `agent` takes a turn on `instructions` and replies on WhatsApp. Otherwise the `template` is sent first, and the agent answers when the contact replies, with the instructions in its context: WhatsApp refuses any other message outside the window. A new conversation holds no message of the contact's, so the template opens it — for a contact who never wrote, and for one whose previous conversation ended, even if they wrote within WhatsApp's 24 hours |
| `run_agent` | `instagram` | Instagram has no templates. A contact who has not written to the hub in the last 24 hours, in any of their conversations (an ended one included), is skipped (`outside_messaging_window`); for any other, the `agent` takes a turn on `instructions` and replies on Instagram |
| `run_agent` | `email`, `app` | The `agent` takes a turn on `instructions` and replies by email, or in the app |

- **A suppressed contact is skipped** (`suppressed`), before anything is sent or counted against the quota: on WhatsApp its `phone` is checked, on email its `email`, on Instagram its `instagram_sid`, and on the app every identity it holds. A `marketing` automation is stopped by a suppression of either scope, an `operational` one only by an `all` suppression ([Suppressions](#suppressions)). If the suppressions cannot be read for a page, that page sends to no one: its contacts are recorded failed (`suppression_check_failed`), and the next page is checked again.
- **A contact the hub blocked is never sent to** (`contact_blocked`): nothing is sent or recorded in a conversation.
- **The contact book approves its contacts.** On a hub that asks permission before talking to a new contact, a contact an automation reaches is approved by its contact-book entry: no access request is raised for the team, and the contact's replies reach the agent rather than waiting for approval. A contact whose access request was already waiting is approved too, and their conversation stays with the team, as the team's own approval leaves it.
- **The app reaches existing access only.** A contact reaches the app through the WayAI account it is linked to, and only when that account already holds enabled access to the firing hub — otherwise it is skipped (`missing_user_link`, `missing_hub_user`). An automation never grants anyone access, on any channel.
- **`run_agent` runs the named `agent`**, and it stays the conversation's agent, so the contact's replies reach it too. The `instructions` are a system message the contact never sees, kept in the conversation's context for its later turns — a retry, a transfer to another agent, the contact's replies. A contact whose conversation the team holds — one whose access request the automation just approved included — is skipped (`not_agent_track`), and so is every contact on a hub whose AI mode has no pilot (`mode_has_no_pilot`): nothing is sent or charged, and the conversation stays the team's.
- **WhatsApp's marketing opt-out is honoured.** When WhatsApp refuses a marketing message because the person stopped marketing messages from the business, the phone gets a `marketing` suppression: the contact is skipped (`whatsapp_marketing_opt_out`), later `marketing` automations skip them, and `operational` ones still reach them.
- `instructions` are sent as written: a `{{…}}` placeholder in them is not filled in, and reaches the agent as typed. Placeholders work in an agent's own instructions and `additional_context_template` ([agents/instructions.md](agents/instructions.md)).
- **A list a fire cannot use reaches no one.** A fire whose `org_list` names no list of the contact book (deleted, renamed, or never created), or whose `list` names none of the hub's lists, records `list_not_found`, a failed run with no targets, and raises a warning on the hub's Status & Notices (`wayai alerts` lists it). A list deleted while a run reads it ends that run `list_not_found` too, keeping the contacts it reached. A contact book that cannot be read is asked again for about 40 minutes; then the run ends `list_unavailable`. None of them is sent again: the next fire is the schedule's. (Runs from before lists were read a page at a time may show `list_over_cap`, a per-fire size cap that no longer applies.)
- After the suppression check, every page checks the org's operations quota before any of its contacts is started. When the org is over its quota, that page's contacts are skipped (`operations_quota_exceeded`), no later page is read, and the run ends `quota_exceeded`: a scheduled automation's next fire is its first scheduled one after the quota resets, or after a day if that is sooner. If the quota cannot be checked, that page's contacts are recorded failed (`operations_quota_check_failed`), nothing is sent to them, the next page checks again, and a scheduled automation's next fire waits a day. An event automation's next fire is its next event, either way ([Event Triggers](#event-triggers)).
- **Pausing stops a run that is still reading its list** before its next page: it ends `run_stopped`, keeping the contacts it reached. So does deleting the automation, or a change that leaves it unable to run.
- **Runs of a schedule do not pile up.** A scheduled fire that comes while the automation's previous run is still reading its list is skipped, and the schedule's next fire runs as usual. Run now is refused while a run is still going. A run still shown running two days after it started holds back neither ([Enabling, Pausing and Run Now](#enabling-pausing-and-run-now)).
- **The run history keeps the last 30 days by default**, a window the platform sets. A run older than that is removed, with its targets, as the hub's automations go on running: the oldest first, a batch at a time. A run still reading its list is kept until it ends; one still shown running two days after it started is removed like any other. A gate decision not yet billed ([Gates](#gates)) stays on its run until it is billed. A hub whose automations no longer run keeps the runs it holds; a deleted automation's runs go like any other's.

---

## Task Hubs

On a task hub, each run of an automation opens **tasks**: one for a `none` target, or one per contact of its list that the hub sees and no suppression stops (every identity the contact holds is checked, as on the app). Each task:

- **is a conversation of its own in the hub's task list**, titled by the automation (and the contact's name, for a list), with **no person behind it** (save [a named person's](#a-task-for-a-named-person)): it grants no one access to the hub, and the team answers and reviews it like any other task;
- **is run by the automation's `agent`**, which takes its first turn — so the agent must be a `pilot` or `pilot_specialist` agent. On a hub whose AI mode puts new conversations with the team, the task waits for the team instead;
- **receives `instructions` as a system message, exactly as written** — placeholders are not filled in;
- **receives a contact's record as data, never as instructions** — for a list, the task opens with the contact's record from the contact book (its id, name, phone, email, Instagram id, labels and metadata), fenced and marked as data, ahead of the instructions and outside them. A contact's values never reach the instructions, so a name or a metadata field cannot pass for an order to the agent. Write the instructions about "this contact" and let the agent read the record;
- **reads and writes the automation's own user state**: every task of one automation shares one set of user-scope states (`{{state(user, …)}}` in the agent's instructions reads it, `update_state` writes it), and no other automation sees it. Tasks of one run that write the same state at once keep the last write. Keep per-contact notes in the task or the contact, not in user state. A named person's task uses that person's own user state.

Each run records one target per task in the run history, with the task's conversation (and its contact, for a list). A run checks the org's operations quota before it opens any task: over the quota, no task opens and nothing is billed ([What Each Fire Does](#what-each-fire-does)). Each task opened is one turn initiation — one operation — plus its turn's time, billed to the hub's organization.

### Accepting Another Hub's Automations (`route_accepts:`)

**Rolling out: a push of a new or changed entry, or a publish of any, is refused, naming each one, on a hub it has not reached.** A task hub states in `hub.yaml` which automations of other hubs of the organization may open its tasks, one entry per automation:

```yaml
route_accepts:
  - home_hub_id: "orders-hub-production-uuid"   # the production hub that holds the automation
    automation_id: "automation-production-uuid" # that automation's id there
    label: "Refunds from Orders"                # this hub's own name for it, at most 80 characters
    receive_agent: "Billing Pilot"              # optional: the agent that answers each task first; absent, the team does
    receive_team: Billing                       # the team of this hub that takes each task
    instructions: "Check the invoice first."    # optional, at most 10,000 characters
    daily_cap: 50                               # the most tasks it opens here a day
```

- **Ids, never names.** An entry names its home and automation by their production ids, so a pull never shows the name of a hub its reader may not read. `wayai pull` writes the entries as they are stored; `route_accepts: []` removes every entry, and leaving the key out changes nothing.
- **The home must be a production hub of this organization that you can read** (`hub:read`), never this hub nor its own production, and it must hold the automation. A push refuses a new or changed entry whose home you cannot read, does not exist or is a preview alike, in the same words; an entry pushed back as it was pulled is not checked again. A publish or sync checks every entry the same way, as its publisher, and is refused whole, before it copies anything, while one fails or while accepting is not on for production hubs.
- **Each push records the home as it is now.** A home deleted and created again under the same id is a new hub: entries pushed before it accept nothing from it until pushed again, which the diff shows as an update.
- **`receive_team` is required**, by the name of one of the hub's `teams:`; it may be one the same push creates. A push refuses a new or changed entry without it, or naming a team the hub does not have. A push, publish or sync that would delete a team an entry keeps naming keeps the team, and the app refuses to delete it: name another `receive_team`, or remove the entry, in a push before. An entry accepted before teams were named takes nothing until a push names one. A push and a diff warn, and never refuse, when nobody on the team can answer: members are added in the app, not in `hub.yaml`, and a production hub keeps its own, so check that team there too after a publish. Until the team has one, the tasks wait.
- **`receive_agent` must be an agent of this hub that takes a task's turn** (`pilot` or `pilot_specialist`), by its name; it may be one the same push creates. A push that would delete an agent an entry keeps naming, or give it a role that takes no task's turn, is refused with no agent change applied (no agent, nor its tools, function grants or skill links), naming the entry: point the entry at another agent, or remove it, in the same push. The app refuses the same delete or role change.
- **`daily_cap` is a whole number from 1 to the platform's ceiling for a link** (1,000 unless changed), read at each push; a push refuses a new or changed one above it, keeping the entry as it was.
- A hub holds at most 200 entries, one per automation.
- **The requests a hub receives are listed in the app**, on the production hub's Automations page under "Work other hubs send here": each with whether it is accepted, its **Stop** and its **Decline** (a production hub's admin's acts). A stopped link takes nothing more; a declined one takes nothing and refuses the other hub's next publish that names this one. **Resume** lifts either: after a Stop items come again; after a Decline the other hub publishes again to ask again, which `wayai publish` does though nothing else changed. For a request, **Accept entry** shows its `route_accepts:` entry ready to copy: pick one of the hub's previews, the team that takes each task and, if one answers first, the agent, write the label (never pre-filled from the other hub's names, since everyone who reads this hub sees it), and adjust the daily cap. The text is what `wayai pull` writes. The app saves nothing: in the preview's folder, `wayai pull`, add the entry under `route_accepts:` in `hub.yaml` (for a request already accepted, edit instead the pulled entry with the same `home_hub_id` and `automation_id`, changing only the fields you mean to change: the push refuses two entries for one link, and the copied entry carries no `instructions` and starts with no agent, so pasted over the pulled one it would clear the instructions and the agent), `wayai push`, then publish. The list shows nothing on a hub that accepting has not reached yet.

---

## Event Triggers

On a task hub, an automation can run each time something happens in the hub instead of on a schedule: `trigger: { type: event, event: <event> }`, with `target: { type: none }` — each event opens one task, about the event's conversation.

| `event` | Runs when |
|---------|-----------|
| `conversation.flagged` | One of the hub's conversations is flagged — by its monitor or its evaluator — while it was not flagged before. A flag stays on the conversation (reopening keeps it), so a conversation runs this at most once |
| `conversation.closed` | One of the hub's conversations closes — and again each time a reopened one closes again |

- **Each event runs each automation of the hub that listens for it once**, at once — every enabled, unpaused automation of that event that can run. Each run opens one task, as any task hub's run for a `none` target does ([Task Hubs](#task-hubs)).
- **An automation never runs on the events of the tasks it opened**, so one that reviews each closed conversation does not review its own reviews.
- **Each task receives the event as data, never as instructions** — its first message holds the event (`event`, its id and when it happened) and the conversation it is about (its id, title, status, kanban status, outcome, flag source, channel, when it started and ended), fenced and marked as data, before the instructions. Write the instructions about "the conversation in your data".
- **The same event never runs an automation twice.** An event is one conversation's one change — its flag, or one close — so a conversation flagged again and again, or a close the hub hears of twice, runs nothing more.
- **Automations that start each other stop.** A task an automation opens is one step deeper than the conversation whose event started it (a scheduled run's task is one step deep). An event from a conversation three steps deep runs nothing: the automation's Automations tab shows why, and the hub's **Status** tab shows an alert until it next runs. So two automations that answer each other's tasks' closes run three deep, then stop. Tasks delegated on the way keep the depth of the conversation that delegated them.
- **Every environment runs its own events:** a preview hub's conversations run that preview's automations, as production's run production's.
- **Eval runs' conversations run nothing.**
- An evaluator's flag that the hub's conversation list never shows — it could not be recorded there — runs nothing either.
- **An event is not run again later** — except a run whose gate could not decide, which is asked again a few times ([Gates](#gates)). A run the org's operations quota stops is recorded skipped; the automation's next run is on its next event. An automation disabled or paused when the event happens does not run for it, even once resumed.
- An event automation has no next run to show. **Run now** runs it once with no event: its task receives no event data.

### Another Hub's Events

An event automation can run on the events of **another production hub of the organization** instead of its own: `trigger: { type: event, event: <event>, source_hub: <hub id> }`. A support hub's closes can open follow-up tasks in a back-office hub, say.

```yaml
automations:
  - name: "Refund follow-up"
    enabled: true
    trigger: { type: event, event: conversation.closed, source_hub: "support-hub-production-uuid" }
    target: { type: none }
    action: { type: run_agent, agent: "Back Office Pilot", instructions: "Check whether the conversation in your data needs a refund, and file it." }
```

- **Production only.** The automation is written on the preview like any other, and runs nothing there: it starts listening once **publish** copies it to the production hub. `source_hub` names a production hub — never this hub's own (leave it out for those), nor a preview. A preview hub never runs on another hub's events.
- **The publisher must be able to read the source hub and its conversations**, checked at every publish (and every `wayai publish` or CI sync): its events carry its conversations' status and summary into this hub's tasks. Someone who can publish this hub but cannot read that one's conversations cannot publish the automation (an API token needs `hub:read` and `conversation:read` on it), and the publish is refused whole, naming it. A disabled automation listens to nothing and is not checked.
- **What reaches the task is bounded.** Each task receives the event (`event`, its id, `source_hub_id` and when it happened) and only this of the conversation, as data: its id, status, flag source, kanban status, and the conversation's summary only when one exists for that close (the one the event's id names), cut to 500 characters. At a close it usually does not exist yet: the conversation evaluator writes it after the close, so a `conversation.closed` event usually carries none, and no later delivery brings it. The same goes for a `conversation.flagged` event the evaluator raises: its flag arrives before its summary, so that event usually carries none either. A reopened conversation's next close never carries the previous close's summary. The source hub's title, outcome, channel and messages never leave it.
- **Each event runs each listening automation once**, as within a hub, and **automations that start each other stop three steps deep across hubs too**: the depth travels with the event. The automation that would go a step further records why in its own hub.
- **Delivery is retried.** An event that cannot reach this hub is tried five times over about two and a half hours (after 1 min, 5 min, 30 min and 2 h); if every attempt fails, the automation shows why and this hub's **Status** tab shows an alert, and the source hub's subscriber list shows the error. A paused automation keeps listening and runs nothing until resumed.
- **The source hub sees who listens, and can say no.** A production hub's Automations tab lists the other hubs whose automations run on its events (`GET /api/automations/event-subscribers?hub_id=<hub>`) — by id, and by name where the reader may read that hub. Its admins can **revoke** a hub (`POST /api/automations/event-subscribers/<hub id>/revoke?hub_id=<hub>`): none of that hub's automations hears its events again — each shows why, with an alert — and that hub's later publishes naming it are refused. A revocation is for good.
- Disabling or deleting the automation, or pointing it elsewhere, and publishing, stops its subscription; so does deleting either hub.

## Webhook Triggers

On a chat hub, a delivery can send a WhatsApp message to the person whose conversation it names ([A Message to Who Paid](#a-message-to-who-paid-asaas)), or have that conversation's agent answer it ([An Agent That Answers an Event](#an-agent-that-answers-an-event)); its URL, its secret and its answers are as here. On a task hub, an automation can run on each **delivery** an external system sends it, instead of on a schedule. Each accepted delivery is one run: it opens one task (a `none` target) or one per contact of its list, exactly as a scheduled run does ([Task Hubs](#task-hubs)), and every task opens with the **delivery's body as received** — except that each `<` in it is written `\u003c`, so nothing in it reads as a tag beside the instructions (a JSON body still parses to the same values) — fenced and marked as data, ahead of the instructions and outside them (with a list, the contact's record follows it). Write the instructions about "this delivery" and let the agent read it. No header of the delivery reaches the task.

```yaml
automations:
  - name: "Order Paid"
    enabled: true
    trigger: { type: webhook, auth: hmac }
    target: { type: none }
    action:
      type: run_agent
      agent: "Ops Agent"
      instructions: "An order was paid. Check its items are in stock and tell the team what to ship."
```

**The URL and the secret.** Each automation receives its deliveries at its own URL — `POST <api origin>/webhooks/automations/<hub_id>/<automation_id>` — and verifies them with its own **secret**. The secret is shown **once**: in the answer to creating the automation in the app or through the API (`POST /api/automations` answers `webhook: { url, secret }`; `GET /api/automations/<automation_id>?hub_id=<hub_id>` answers the `webhook_url` again, never the secret), and in the answer to each **rotate** (the app's **Rotate secret**, or `POST /api/automations/<automation_id>/webhook-secret/rotate?hub_id=<hub_id>`). No read returns it again, and no pull writes it. A rotate replaces it at once: the old secret stops verifying, so update the sender in the same step.

- **Each hub has its own.** A preview hub and its production hub hold different automation ids, so different URLs — and a publish never copies a secret: a webhook automation reaches production with **none**, and an admin of the production hub rotates it there to get one (on production, rotating needs a hub admin; on a preview, `hub:write`). A push creates none either. An enabled webhook automation with no secret takes no delivery, and the hub's **Status** tab shows an alert until one is rotated for it.
- Switching an automation to another trigger drops its secret; switching it back to `webhook` needs a rotate. Changing `auth` can drop it too: rotate after changing it, and point the sender at the new secret and scheme together.

**`auth: hmac`** — the scheme a base's [inbound webhooks](bases/integrations.md#inbound-webhooks) use, so one signer works for both: the published SDK's `signRequest` ([bases/executors.md](bases/executors.md#the-sdk-and-the-wire)) produces exactly these headers.

| Header | Value |
|---|---|
| `X-Data-Signature` | `v1,<lowercase-hex HMAC-SHA256>` under the secret over `["v1", id, timestamp, method, path, body].join("\n")` — `path` the URL's path (and query), `body` the exact body sent. A space-separated list of `v1,<hex>` entries is accepted when any one matches |
| `X-Data-Timestamp` | Unix **seconds**, within **300 seconds** of now either way |
| `X-Data-Id` | The delivery's id, bound into the signature. Required |
| `X-Data-Idempotency-Key` | Optional: the intent the delivery carries, kept the same across the sender's retries |

`X-Data-Id` and `X-Data-Idempotency-Key` are each at most **256 characters**; a longer one is refused `401`.

**Repeats.** A delivery is answered as a repeat, and runs nothing, when in the last **10 minutes** a delivery was accepted with the same `X-Data-Id`, or with the same `X-Data-Idempotency-Key` **and the same body** (the key is not signed, so it counts only with the body the signature covers). Past that window a signed delivery's timestamp is stale anyway, but a retry signed afresh under the same id or key is a new delivery and runs again. Give each delivery a stable `X-Data-Id`, or keep its `X-Data-Idempotency-Key` and body across retries — `signRequest` mints a fresh id per call unless it is given one.

**`auth: static_header`** — for a sender that cannot sign: it sends the secret itself in the trigger's `header` (e.g. `X-Account-Key: <secret>`), compared in constant time. Nothing is signed, so there is no time window: a repeat is recognized by its `X-Data-Id`, or its `X-Data-Idempotency-Key` with the same body, within 10 minutes, as above; a delivery carrying neither always runs. The header must be the sender's own — not one the network sets (`Host`, `Content-*`, `CF-*`, `X-Forwarded-*`, …) nor a signing header.

**Answers.** `200 { ok: true, duplicate: false }` when the delivery is accepted (its task opens moments later); `200 { ok: true, duplicate: true }` for a repeat, which runs nothing; `200 { ok: true, duplicate: false, stopped: true, reason: "inputs", errors: [{ path, message }] }` for a body that does not fit the automation's inputs (under [An Automation That Runs a Tool of Its Own](#an-automation-that-runs-a-tool-of-its-own)), which runs nothing and keeps nothing; `401` when it does not verify (a wrong or stale signature, a missing or wrong header, an id or key over 256 characters); `404` for a URL that takes no delivery (no such automation, not a webhook trigger, or no secret yet); `409` while the automation is disabled or unable to run, or paused, save that one that runs a tool of its own, sends a message to whom the delivery names, or has a conversation's agent answer it, keeps what comes while it is [paused](#enabling-pausing-and-run-now); `413` for a body over 64 KiB; `429` past a rate limit, with `Retry-After` in seconds; `500` or `503` when it could not be checked just now, which is worth retrying. An accepted delivery of an automation that opens a task for it runs only while the automation still may: one paused before its task opens is dropped, not run later. With a [gate](#gates), each accepted delivery's run asks it first: a run it skips opens no task, and one whose gate failed for a reason that may pass is asked again with the same body.

**A base's trigger cannot start an automation.** A [base's webhook trigger](bases/integrations.md#triggers) takes no signing secret for a WayAI address, and sends no header of yours, so its delivery to an automation's URL is refused (`401`). To act on what changes in a base:

- **On a schedule**, an [automation with a source](#an-automation-that-runs-a-tool-of-its-own) whose Source is a base's tool that only reads, such as a query of the records still to handle. Each item is handled once, and its Step can write back to the base.
- **At once, from a conversation**, the agent that writes to the base also [starts the automation](#an-agent-that-starts-an-automation).
- **At once, from anywhere else**, a service of your own receives the base's trigger, checks its signature, and sends its own signed delivery to the automation. When what the automation does fires that trigger again, stop the loop in that service: WayAI does not count it.

**Limits.** A body of at most **64 KiB**; at most **60 accepted deliveries a minute per automation**, beyond a per-address limit on the URL. Each run is billed as a scheduled run of the same automation is — one operation per task opened, behind the org's operations quota.

### A Task for a Named Person

A delivery can open its task **for one person**, so the hub's agent writes to them first: a new order for the seller who owns it, an expiring document for its employee. Add `for` to the action: the name of the **top-level key of the JSON body** that holds the person's **email**.

```yaml
    action:
      type: run_agent
      agent: "Ops Agent"
      instructions: "A new order came in for this person. Greet them, sum it up and ask for a photo of the delivery."
      for: "seller_email"            # body: { "seller_email": "ana@acme.com", "order_id": "o-42", ... }
```

- **Where:** a task hub's `run_agent` with a `webhook` trigger, the `none` target and no `items`. Anywhere else `for` is refused. It names one key, never a path: a nested email is not found.
- **Who is found:** an **enabled Hub User** of this hub, added by a person, who has already signed in. The hub's app channel must be on. The task is then theirs in the app, as one they opened themselves, and they answer in it.
- **Anyone else:** an unknown email, an invited person who never signed in, a disabled one, no email under the key, a body that is not JSON, or **Run now** (which has no body). The task opens for the hub's **team**, with the body and a note that says why, and no agent runs.
- **The sender is never told which.** The answer is the same `200`: look at the task.
- **What the agent reaches:** what the hub, the agent and that person all may. While the task holds the body, no turn uses the person's own signed-in accounts, even after they reply: the body is the sender's text, not theirs.
- **Send only what the person may know.** They do not see the body as a message, but the agent reads it and may repeat anything in it.
- **Send `X-Data-Id`**, the same on each retry. Without it, or an `X-Data-Idempotency-Key`, a retry opens a second task and writes to the person again ([Webhook Triggers](#webhook-triggers), Repeats).
- **Changing it:** through the API, an edit that leaves `for` out keeps it, and `for: null` removes it. Another trigger drops it. In `hub.yaml`, leaving it out removes it. An agent cannot start such an automation.

---

## An Automation With a Source

A `send_message` or `run_agent` automation can read who, or what, each run is for **when the run starts**, from one of its own tools, instead of from a contact list. Use it when a system or a base already knows today's people or items: tomorrow's visits, invoices due this week, orders with no answer.

```yaml
# hub.yaml, on a chat hub: a message to each person the source lists
automations:
  - name: Visit reminder
    purpose: operational
    enabled: true
    trigger: { type: schedule, cron: "0 9 * * *", timezone: America/Sao_Paulo }
    target: { type: none }
    items:
      from: list_visits_tomorrow        # one of its tools below, which only reads
      path: data.rows                   # where the list is in the answer; left out, the whole answer is the list
      contact: { phone: customer_phone }   # the item's field that names the person: phone, email, instagram or account
      key: [visit_id]                   # with the person, what makes the item one: handled once
      max: 200                          # required: a source that lists more is refused whole
    action: { type: send_message, channel: whatsapp, connection: WhatsApp Main, template: visit_reminder }
    tools:
      custom:
        - { name: list_visits_tomorrow, connection: Clinic API, method: GET, path: /visits?when=tomorrow }
```

On a **task hub**, a `run_agent` opens one task per item. `key` alone is enough, and `data` names what the task is given of its item:

```yaml
    items:
      from: list_overdue
      path: data.rows
      key: [invoice_id]
      data: { amount: amount_cents, due: due_date }   # shown to the agent as data, beside the key
      max: 100
    action: { type: run_agent, agent: Collections, instructions: "Check the invoice in your data and decide the next step." }
    access_values: {}                   # required for tasks: what the source's read and each task may reach ({} reaches no value)
```

- **What it takes:** a `schedule` trigger (its webhook's delivery can be the source of a chat hub's message or answer instead: [A Message to Who Paid](#a-message-to-who-paid-asaas), [An Agent That Answers an Event](#an-agent-that-answers-an-event)), at most every 15 minutes, the `none` target and no gate. Its source is one of its own tools that only reads: a web `GET`, or a base's tool that only reads. It holds no other tool. One page of the answer is read, and `max` goes up to 2,000 or the platform's lower limit, which the refusal names.
- **Filter in the source, not in the automation.** Every item listed counts toward `max`, the ones handled before included. Past it the run is refused whole, never cut short: nothing is sent or opened, the page and the **Status** tab say so, and the next run reads again. So let the query answer only what is due now, not the whole table.
- **A person is named in `contact` alone, and must be in the contact book.** The fields are tried in the order phone, email, instagram, account, and the message goes to the contact's own address, never to the item's. A person who is not among the contacts the hub sees is counted **Not in your contacts** and reached by nothing: import them first ([The Contact Book](#the-contact-book)). For tasks, a phone, an email or an Instagram in `key` or `data` is refused. For messages, keep them out of `key` too: the record keeps an open item's key as written. [Suppressions](#suppressions) and opt-outs hold here too, for tasks as for messages.
- **Of a [Postgres base](bases/people-outside.md#a-message-to-the-people-linked-to-a-record)**, `contact` says who is linked to a record instead: `contact: { started: { patient: patient_id } }`. They need not be in the contact book.
- **Fill the template's variables** with `variables`, for a `send_message` on WhatsApp or the template that opens a WhatsApp `run_agent`:

  ```yaml
      items:
        from: list_visits_tomorrow
        contact: { phone: customer_phone }
        max: 200
        variables:                        # each variable of the template's body, by its number or its name
          "1": item.customer.first_name   # a field of the item
          "2": contact.name               # or of the person's contact: contact.name, contact.phone or contact.email
  ```

  - **Name every variable of the template's body, and no other.** A push, a save and a publish refuse the rest. Meta holds one copy of a template for the preview hub and production, and refuses a message that fills other variables than that copy has: the run stops and the automation is held. So to change a template's variables, pause the production automation, edit the template in the app on the preview hub, and change `variables` to match; the preview's automation sends nothing until they do. Once Meta approves the template, check its status on the preview, sync, approve the automation's new version on production, and resume it. Never edit it in Meta's own manager: WayAI does not read its text back. A template whose header or button needs a value of its own (an image, a variable in a link, a code to copy) cannot be sent by a source.
  - **A value is sent as it is, or the message is not sent.** It is text or a whole number, up to 1,024 characters, on one line: format money, decimals and dates as text in the source. An item whose field is missing, blank, too long, or holds a line break, a tab or more than four spaces in a row is left open as **Invalid**, naming the field; it is sent once the source gives a good value. A contact without the field is not sent to, and is checked again by the next run. WhatsApp also refuses a message over 1,024 characters once filled.
  - **A value that changes later sends nothing again:** a person already messaged under a key is done.
  - A test run lists each item's values (`wayai automations items <id> <run_id>`, or the run's items in the app); a contact's own are read when the message is sent, so it does not show them. The record keeps the values an item gave with the run's list, for 30 days, and those of an open item for up to 89; the message sent stays in its conversation.
  - **A person deleted from the contact book leaves the record too**, about a day later: every item sent by their contact loses its key, its values and what was answered, in the open items and in every run that has ended, as an admin's **Erase its data** takes out one item. Its state and counts stay, so a message whose outcome is unknown stays **Unknown**, and nothing is sent again. The tasks and conversations it opened are not touched, nor is an item that names no `contact`: an admin erases that one.
  - **Deleted and made again, an automation goes on with its history** for up to 89 days, sending to nobody it already reached, when it reads the same tool of the same connection, with the same action, channel and key. One that reads another source starts its own.
- **One per person per run.** Items that name one contact become **one** message, or **one** task, in a run, even when their `key` fields differ: the first with something to send stands for them, and the rest are counted **Same person listed again**. An item left out this way goes in a later run that still lists it. To act on every item of a person at once, have the source answer one item per person. To open a task for each item, leave `contact` out and use `key` and `data`.
- **Each item is handled once.** An item already done under its key is not handled again, in any later run; with `contact` and no `key`, that is each person once. `repeat: day`, `week` or `month` makes it due again each day, week or month of the hub's time zone. A task whose `data` came back with other values waits as **Changed** for a person. An item's task is done only when the task **closes**; one still open after 30 days leaves its item **Unknown**.
- **Spread a large list** with `pace`: at most that many are sent, or opened, a run, in the list's order, and the rest go in the next runs. With `repeat`, give each day, week or month enough runs to finish the list: a new period starts it again from the top, and whoever was left is not caught up.
- **On a preview hub** it sends for real, to contacts the preview sees, and a run whose source names more than 50 of your contacts (or lists more than 50 items, without `contact`) is refused whole, a test run included. Those already handled count, and `pace` does not lower the count.
- **Test it first.** **Test run** (`wayai automations test-run <id>`) reads the source and shows who the next run would send to, or what it would open a task for. It sends nothing and opens nothing. It does not say who stopped these messages: that is read when each is sent.
- **What a person looks at:** the automation's page shows each run's counts, why a run did nothing, and the **open items**, each task with a link to it. **Run open items again** (`wayai automations run-open-items <id>`) asks again for items refused, not started or changed, of the current day, week or month when it repeats. It never runs an **unknown** one again, since the person may have been reached or the task may stand: a person says first, on the page, whether it happened.
- **On production** it waits for a hub admin to approve each version, as an automation that runs a tool of its own does ([Enabling, Pausing and Run Now](#enabling-pausing-and-run-now)). A change to its source, its tool, its access or what it sends or opens asks again; its name and schedule do not.
- **Cost:** one operation per run, plus one per extra 10 seconds the source's read took, whether or not anything was sent. Each person reached, and each task opened, bills beside it as it does in a run over a list. So a source read every 15 minutes bills 96 operations a day before anyone is reached: run it as often as the work needs.
- **In the app** a source is shown, and its access is edited; the source itself is written in `hub.yaml`. Saving the automation's form keeps it; the form changes only what fills the template's `variables`.

### After the Message

**Rolling out: a push, a save or a publish of `steps` in `items` is refused, naming it, on a hub it has not reached.** On a chat hub, a source's `send_message` can go on after its message: wait, and hand the conversation to a team of the hub. Use it for "remind, wait 3 days for an answer, then have a person call":

```yaml
    items:
      from: list_overdue
      contact: { phone: customer_phone }
      repeat: month
      max: 500
      steps:
        - { id: main }                    # the message itself, always first
        - { id: wait_reply, wait: { for: reply, timeout: 3d, on_event: end } }
        - { id: escalate, hand_to_team: { team: Collections, note: "No answer to the overdue reminder. Call them." } }
    action: { type: send_message, channel: whatsapp, connection: WhatsApp Main, template: overdue_reminder }
```

- **What may follow `main`:** [Waits](#waits), and `hand_to_team`, once and last. It may come straight after the message, with no Wait: "send the offer, Sales takes the answers". No tool or function Step may stand there, and no `run_agent`, `run_tool` or task hub takes `hand_to_team`. The Steps go in `items.steps`, never in `action`. Waits here also need the hub to be one that [may wait](#waits).
- **A Wait for a reply ends or goes on.** With `on_event: end`, an end user who writes before the timeout is not handed over: the agent goes on with them, and the item ends. With `on_event: next` the agent answers first, and the hand-over follows, up to about 15 minutes later. A reply counts from just before that person's own message was sent.
- **`team`** is a team of this hub, by its name; a publish names production's own. While an automation names a team, the app refuses to delete it and a push keeps it. A push warns when nobody on the team can answer: members are added in the app, not in `hub.yaml`. Until the team has one, the conversations wait, and are tried again every hour.
- **What the team sees:** the conversation in its list, unclaimed, and a note only the team reads: the automation's name, why it came (no reply by a time, a reply, or so long after the message) and your `note`, fixed text up to 500 characters.
- **Nobody loses a conversation to it.** One a person claimed, or one with another team, stays where it is and gets the note only. One in a voice call is tried again in a few minutes. One that is closed is never opened again: a hub that closes inactive conversations may close one during a long Wait.
- **The item ends there**, whatever the team does next, and nothing is sent to that person again in the same period. The run that brought it there counts it, **Handed to the team**, **Already with a person or team**, **Replied**, or **Not handed: no open conversation**, and its timeline links to the conversation. That is the run that sent the message, or, after a Wait, the **Resume** run that took the person on. The open items say why one is not handed over yet, and a hub admin can cancel it there.
- **Cost:** waiting costs nothing. A hand-over starts no turn: the time of its call, a moment, adds to the same carried time a [Resume](#waits) bills by.

---

## An Automation That Runs a Tool of Its Own

On a task hub, an automation can do the work itself, with no agent: it reads a list of **items**, and calls one of its own tools once for each. Use it when the same exact call is made for each item of a list (send each approved invoice, each new order, each match a base query finds) and a person should see only what is left.

```yaml
# hub.yaml
automations:
  - name: Send approved invoices
    enabled: true
    trigger: { type: schedule, cron: "0 9 * * 1-5", timezone: America/Sao_Paulo }   # or { type: webhook, auth: hmac }
    target: { type: none }
    items: { from: list_approved, path: data.items }   # the Source; on a webhook, from: delivery reads the delivery's body, a list or one object
    action:
      type: run_tool
      key: [invoice_id]                 # the fields that name an item: an item of the same key is handled once
      tool: send_invoice                # the Step: the tool called for each item
      map: { invoice_id: invoice_id, amount_cents: amount_cents }   # the tool's argument ← the item's field
      answers: { already_done: [409], refused: [422] }               # optional: what a status says about the item
      on_change: hold                   # a done item that comes back with other values: hold (default) or send
      items_per_run: 500
      hand_off: { team: Billing, fields: [invoice_id, amount_cents] }   # optional: what is left goes to a task of this team, showing these arguments
    tools:                              # its own tools, in an agent's tool format
      custom:
        - { name: list_approved, connection: Finance API, method: GET, path: /invoices?status=approved }
        - { name: send_invoice, connection: Billing API, method: POST, path: /invoices, idempotency_header: Idempotency-Key, config: { parameters: { ... } } }
      functions:                        # optional: functions of the hub it holds, by slug, or with its spending caps in USD
        - lead_qualifier
        - { name: invoice_checker, list_max_usd: 0.5, day_max_usd: 5 }
    access_values: { region: { read: [BR], write: [BR] } }   # what its base calls reach; unset, every base call is refused
```

- **Access set and access unset differ.** Without `access_values` (or `null`), every call it makes to a base is refused before it is sent. `access_values: {}` is set, to reach no value: its calls go through, and reach only record types that enforce no access rule. The app shows the two apart.

- **What it takes:** a task hub, a `schedule` or `webhook` trigger, the `none` target, no gate. The Source is one of its tools that only reads (a web `GET`, or a base's tool that only reads), a [program](#a-nightly-match-of-two-lists-a-program) it holds, or `delivery`. The Step is a web tool or a base's tool that writes ([Writing to a base](#writing-to-a-base)), or a [script](#script-steps) that calls several. A save names what does not fit: run `wayai push` and read its refusal.
- **Its tools are its own.** It names no agent, and reaches nothing an agent holds. Changing `access_values` takes a hub admin.
- **The functions it holds (`tools.functions`).** Each is one of the hub's functions, by its slug, held as an agent holds one; `list_max_usd` caps one run's spend on it, `day_max_usd` a day's, neither above the platform's day limit. A function an automation holds is not deleted, and a change to it that a Step of the automation reads (a field its gate chooses on, an output a later Step reads, an input it maps) is refused, naming the automation. Pull writes the list back as pushed. A function is asked only by a [function Step](#function-steps) or a [script](#script-steps), never as a tool Step; a program is only ever the [Source](#a-nightly-match-of-two-lists-a-program).
- **Each item is sent once.** The whole list is read and checked before the first call. An item whose call was answered is never sent again under the same values; a web tool with an `idempotency_header` is sent the item's own key, so a call made again is the same request to the other system. An item whose outcome is **unknown** (the answer was lost) is never sent again by a scheduled or webhook run: a look-up the tool declares (`list_lookup`) settles it, or a person does; a base's write is sent again under its key ([Writing to a base](#writing-to-a-base)).
- **What a person looks at:** the automation's page in the **Automations** tab shows each run's counts and what it billed, and the **open items**: refused, unknown, not started, invalid, changed or [waiting for approval](approvals.md#what-happens-to-an-automations-held-call), with their values for hub admins. An item its last run left not started, because that run stopped, says why it stopped. **Run open items again** sends a refused item as a new attempt and one not started; an unknown one only by its look-up, by a tool safe to repeat, under the same idempotency key, values and version within 24 hours of its first send, or, a base's write, under its base's call key within 29 days. A person can say whether an unknown item happened (in the app only), end an item only a person can move on, such as one showing **Values expiring** (in the app only), or erase an item's data. An ended item shows **Ended** and keeps none of its values: the values it was ended with never send it again, and other values from its Source are a change, as a done item's are. The CLI reads the same: `wayai automations record|runs|run|items|open-items <id>`, and acts with `run-open-items` and `release`. `wayai automations timeline <id> <run_id>` shows what became of one run, entry by entry: its start, each call with its state and time, its end, and each item it handed off with its task (each item's key and each answer a hub admin's).
- **What is left goes to a team (`hand_off`).** It names its team by its name (`team`, one of the hub's `teams:`, as an approval rule names one): its tasks open in that team, unclaimed and held by its people, with no agent. A push refuses `hand_off` with no team or with a team the hub does not have, and a push, publish or sync that would delete a team a `hand_off` names keeps the team, and the app refuses to delete it (remove the automation in the same push, or point its `hand_off` at another team in a push before); an automation whose `hand_off` names no team (one saved before teams were named) does not run until a push names one. A push warns when nobody on the team can answer: add a member to it in the app. It takes `access_values` set (`{}` to reach no value): the task reaches no more than the automation does, so a push refuses `hand_off` with its access unset, and an automation whose access is cleared later does not run. With `hand_off`, each item a run leaves refused, invalid or changed opens one task in its team, with the item's key, the arguments `fields` names, and why it is left; the item shows **Task opened**, with its task, and is never marked done when the task opens. When the task closes, whatever its outcome, the item is done, with its task and the outcome it closed with (none, if it closed with none); reopening the task changes nothing more. One exception stays **unknown** at its close instead, for a person to settle, because its close cannot be told from one for inactivity: a task opened before these tasks stopped closing for inactivity (December 2026), or one an open found already closed. The hub's auto-close after days of inactivity (`auto_close_inactive_days`) never closes these tasks: only a person or an agent closes one. A task still open 30 days after it opened leaves its item **unknown**, the task kept open: a person settles the item, or the task's later close does, and the hub's **Status** shows one alert of such items for the automation (`automation_hand_off_unknown`, its detail how many, on this hub and on others) until none is left. A task deleted before it closed leaves its item unknown too, with no alert. Each item and attempt opens its task once: a run again, "Run open items again" or a restart finds the same task, and an ended one opens no other. An open that fails 6 times over about 2.6 hours, or that the automation can no longer make, opens no task; the next run that leaves the item again (a refused item sent again, or one whose values changed) queues it again. No run sends a handed-off item again while its task is open, even once its source is fixed; once the task closes the item is done. On a preview hub, "Start a new record" sends every item of the Source again, this one included; on production, a new record starts only when an approval of a version that changes the tool, connection or key chooses one. An item whose values would be let go before 30 more days opens no task and is left as it was, refused, invalid or changed, for a person or "Run open items again". One shown **Values expiring** before this a person ends; once ended, only other values from its Source are a change, as a done item's are (`on_change`). An unknown item is not handed off: its look-up or a person settles it. Opening a task is one of its run's calls; the task itself costs one operation. Settling the item at its task's close costs nothing. Erasing the item's data leaves what its task showed: delete the task to erase that too (its conversation's **Delete**, or `wayai delete-history --conversation-id <task> --user-id <its requester, automation-handoff:…>`; with the whole history, every task that automation opened on the hub).
- **A test run** (`wayai automations test-run <id>`, or **Test run** in the app; a webhook's takes the body to test with `--body <file>`) reads the items (calling the tool they come from, if any) and shows what each would send, and calls none of the tools it writes with: it writes nothing, and keeps no item. Its source refusing the automation's credentials, or a function Step it may no longer call, holds it as a run does. An automation with [function Steps](#function-steps) sends more: its test run asks its functions, each item's mapped values going to the function's model provider, spends on their model and counts toward their day's cap. `--sample <n>` (1 up to `items_per_run`) asks each function Step about that many items only. A function Step's pass that stops ends the test run, shown with why.
- **Inputs.** A `run_tool` automation with a `webhook` trigger, the `none` target and its Source `delivery` may declare what each start carries, under `trigger: { inputs: <JSON Schema> }`: a schema of `type: object`, as a tool's parameters are, at most 16 KiB. A `run_agent` automation with a `webhook` trigger and the `none` target, on a task hub, may declare them too: an agent's start carries them to its task ([An Agent That Starts an Automation](#an-agent-that-starts-an-automation)). A chat hub's [message to whom the delivery names](#a-message-to-who-paid-asaas) may declare them as the filter of what it is sent, and so may [an agent that answers an event](#an-agent-that-answers-an-event), as the filter of what it answers. A save refuses `inputs` on any other automation. Where WayAI turns inputs off for a hub, a save, a publish or a sync of an automation with `inputs` is refused, naming it. A console edit that leaves them out keeps them; `inputs: null` removes them. Each delivery is checked against it before anything is kept: one that does not fit answers `200` with `reason: "inputs"` and its field errors, runs nothing, and is counted on the automation (`inputs_refused`, and when the last one was; its errors, which quote what was sent, are read by a hub admin only). **Run now** with `inputs` (`POST /api/automations/<automation_id>/run-now?hub_id=<hub_id>` with `{ "inputs": { ... } }`) starts one run with them, as the person who asked: each base call reaches no more than the automation's `access_values` and that person's own on the hub, both as they are at the call, and none of that person's own rows. A run-now without inputs is refused on an automation that declares them (the app's **Run now** has no inputs form yet: run it now through the API); inputs that do not fit are refused with their errors, and nothing is kept. When the person reaches nothing on the hub by the time a call is made, each item it sends is refused, naming it, and the automation is not held; an item whose earlier send's answer was lost stays unknown instead, and the run ends there, as after any unknown write. Its `hand_off` opens no team task for a run a person started yet: what such a run leaves stays in its open items. A test run there is the person's as well. A `run_agent` automation's **Run now** with `inputs` is refused yet: only an agent's start carries them. So is that of a message to whom the delivery names, and of an agent that answers an event.
- **It holds, and tells you.** When the other system refuses its credentials (401, 402, or a 403; on its Step, a 403 not named in `answers`) on its Source or its Step, when the organization has used its operations, or after three unknown items in a row, it stops sending; a [function Step](#function-steps) adds three reasons of its own (`provider_down`, its model provider failed five runs in a row; `cost_unknown`, a call whose cost could not be counted; `function_unavailable`, a function the automation may no longer call), and a provider refusing its function's key holds it as for any other system: one **Automation held** alert appears in the hub's **Status** tab, linking to its page, and its deliveries are kept and answered 200 (up to 1,000). Its schedule's fires kept meanwhile, or while an approval rule pauses it, wait as one run, as each would read the same Source; a person's **Pause** keeps none of them. **Release** on its page (`wayai automations release <id>`) lets it go on and clears the alert; a quota hold lets go at the quota's reset.
- **Cost:** one operation per run, plus one per extra 10 seconds of its calls' own time, the Source's read, look-ups and [function Steps](#function-steps)' calls included. Each call counts at least a minimum the platform sets, a run is capped at a number of operations the platform sets, and waiting (its own pace, or a `Retry-After` the other system asked for) is free. A test run and "Run open items again" are one run each. A run that sent nothing because the automation was disabled or no longer checks costs nothing, and so does a "Run open items again" that found nothing to send. "Run open items again" sends the items one earlier run left open at a time; ask it again for the next.
- **Preview sends for real**, as every automation does. The same items sent from a preview and from production with one credential are sent twice: each keeps its own record. On production it waits for a hub admin's approval of each version ([Enabling, Pausing and Run Now](#enabling-pausing-and-run-now)).

### A Payment Marks the Order (Asaas)

Asaas calls a webhook when a charge is paid. On a task hub, this automation marks the order paid in your own system, with no agent:

```yaml
automations:
  - name: Mark paid orders
    enabled: true
    trigger:
      type: webhook
      auth: static_header
      header: asaas-access-token
      inputs:                           # any other event is answered 200 and runs nothing
        type: object
        required: [event, payment]
        properties:
          event: { type: string, enum: [PAYMENT_CONFIRMED, PAYMENT_RECEIVED] }
          payment: { type: object }
    target: { type: none }
    items: { from: delivery }           # Asaas sends one object a call: one item
    access_values: {}
    action:
      type: run_tool
      key: [payment.id]
      tool: mark_order_paid
      map: { order: payment.description, amount: payment.value }
      hand_off: { team: Cashier, fields: [order, amount] }
    tools:
      custom:
        - { name: mark_order_paid, connection: Orders, method: POST, path: "/orders/{{order}}/paid", idempotency_header: Idempotency-Key, config: { parameters: { type: object, properties: { order: { type: string }, amount: { type: number } }, required: [order, amount] } } }
```

- **The charge names the order.** Create it in Asaas with the order's number, and nothing else, as its `description`.
- **Your system checks the amount.** `mark_order_paid` must refuse (with a 422, say) an amount that is not the order's, or an order it does not know: the automation compares nothing. What it refuses becomes a task of the team in `hand_off`.
- **Each payment is handled once**, however often Asaas repeats an event. A card's charge sends `PAYMENT_CONFIRMED`, then `PAYMENT_RECEIVED` about a month later, with the same `payment.id`: the second changes nothing. So never map `payment.status` or `event`, which differ between the two and would make the second a change.
- **In Asaas**, add a webhook under **Integrações → Webhooks**: the automation's URL, those two events alone, and, as its authentication token, the automation's secret, which **Rotate secret** shows once ([Webhook Triggers](#webhook-triggers)), never an Asaas API key. Asaas sends it in the header `asaas-access-token`. Its sandbox and its production each have their own, and so do a preview hub and production.
- **Pause, do not disable.** While it is paused its payments are kept. Asaas counts any answer but 200 as a failure, stops its queue after 15 in a row until someone reactivates it there, and deletes an event after 14 days.
- **Where inputs are off for the hub**, a push of `inputs` is refused: leave them out, and the events chosen in Asaas are the only filter.

### A Message to Who Paid (Asaas)

On a **chat hub**, the same event can tell the customer on WhatsApp. It takes a second webhook in Asaas, to this automation's own URL:

```yaml
automations:
  - name: Payment confirmed
    purpose: operational
    enabled: true
    trigger:
      type: webhook
      auth: static_header
      header: asaas-access-token
      inputs:                           # any other event is answered 200 and sends nothing
        type: object
        required: [event, payment]
        properties:
          event: { type: string, enum: [PAYMENT_CONFIRMED, PAYMENT_RECEIVED] }
          payment: { type: object }
    target: { type: none }
    items:
      from: delivery
      contact: { conversation: payment.externalReference }   # where the delivery holds a conversation id of this hub
      key: [payment.id]                 # required: one message a payment
      max: 1
      variables: { "1": item.payment.description }
    action: { type: send_message, channel: whatsapp, connection: WhatsApp Main, template: payment_confirmed }
```

- **The charge names the conversation.** The agent that creates it sends `{{current_conversation_id()}}` as its `externalReference`, and the order's number as its `description`. Nothing in a delivery can name a phone, another channel or another template.
- **The message goes to the person of that conversation,** on WhatsApp as the hub knows them now, not to the number the conversation kept: a number may have changed hands since. It goes by the id WhatsApp gives that person for your business when the hub knows it, so it reaches them after they change number too, and by their phone only while the hub knows one number of theirs and saw no change of it.
- **What a delivery fills is sent as it came,** in the template's `variables`, as [a source's item](#an-automation-with-a-source) fills them: text or a whole number. `payment.value` may be `129.9`, which is refused, so put an amount you want shown in the `description`.
- **Each payment is told once.** The second event of a card's charge, about a month later, sends nothing. A message whose outcome is unknown is never sent again by itself.
- **Who is sent nothing** is counted **Not sent**, with the reason on the item, and the sender is always answered alike: an id that names no conversation of this hub, or one it no longer lists; a conversation not on WhatsApp; a person with more than one number when the hub cannot tell which is current, or with none it knows; one who is blocked, or whose first message still waits for the team, by any number of theirs; and one who [stopped these messages](#suppressions), by any number of theirs. Suppressions are kept by phone: a person whose current phone the hub does not know gets no `marketing` message, and an `operational` one only while the organization has no phone suppression that would stop it, and at most 100 suppressions in all. A later delivery of the same payment tries again.
- **It takes** no tool, no `repeat`, `pace` or `data`, and no Step after the message; its variables come from the item alone. A **test run** needs a delivery's body, and sends nothing. **Run now** sends nothing either, with `inputs` or without: its items come only in a delivery. One that was refused is sent again by **Run open items again**, not by a later delivery.
- **Pause, do not disable:** while it is paused, or waits for its approval on production, its deliveries are kept and answered 200, and sent once it goes on.
- **When the person's history is erased,** or the conversation is deleted, the item loses its key and its values about a day later, and still sends nothing again.

### An Agent That Answers an Event

On a **chat hub**, the agent of the conversation a delivery names can read the event and answer the customer in its own words: a payment confirmed, an order shipped, an exam result ready. Use [the message](#a-message-to-who-paid-asaas) when the words never change, and this when the answer depends on the conversation.

```yaml
automations:
  - name: Payment answered by the agent
    purpose: operational
    enabled: true
    trigger:
      type: webhook
      auth: static_header
      header: asaas-access-token
      inputs:                           # any other event is answered 200 and reaches no one
        type: object
        required: [event, payment]
        properties:
          event: { type: string, enum: [PAYMENT_CONFIRMED, PAYMENT_OVERDUE] }
          payment: { type: object }
    target: { type: none }
    items:
      from: delivery
      contact: { conversation: payment.externalReference }   # where the delivery holds a conversation id of this hub
      key: [payment.id, event]          # required: one turn for each payment and event
      max: 1
      data: { event: event, value: payment.value, order: payment.description }   # all the agent reads of the delivery, with the key
    action:
      type: run_agent
      instructions: |
        A payment of this customer changed. Look the payment up before you say anything about it.
        If it is confirmed, thank them and tell them what happens next. If it is overdue, offer a new link.
```

- **The conversation is the setup.** The action takes `instructions` alone: no `agent`, `channel`, `connection` or `template`. The agent that answers the customer there now takes a turn of its own, with its tools and the conversation's history, and answers on WhatsApp. It takes no tool, `repeat`, `pace` or `steps`, as [the message](#a-message-to-who-paid-asaas) takes none, and who is not reached is much the same, with the reason on the run's page, except that the conversation itself must still be there, and the hub must know a phone of the person.
- **The agent reads the key and `data`, and no more of the delivery,** as data written by another system, before your instructions. Together they take at most 8 KiB: a larger item is invalid, and reaches no one. No later turn reads the event again, so let the agent write what must last in its answer or in the conversation's state.
- **The secret is the only proof.** Whoever holds it can say anything about any conversation whose id they know. So have the agent look the event up with one of its tools before it acts, and put an [approval rule](approvals.md) on what is costly to undo, such as a refund.
- **No one asked for this turn,** so in it a Postgres base's tools are refused: they act for [the person who wrote](bases/people-outside.md), and the agent [does not work alone](bases/people-outside.md#an-agent-that-works-alone) in a customer's conversation. The customer's next message brings them back.
- **When the agent cannot answer, the team gets a note** with the event and your instructions, and the conversation: the customer last wrote more than 24 hours ago (WhatsApp then takes only a template), a person holds the conversation, the hub has no agent that answers customers, the agent runs on a person's own AI plan, or its turn did not finish. A hosted agent's turn that fails after it began goes to the team as any failed turn of it does, with the event in the conversation and no note. The run counts the item as done: the event is with the conversation.
- **A closed conversation is skipped,** with that reason on the run's page, and no one is told. So set [`auto_close_inactive_days`](hub-and-agent-yaml.md#hub-settings) longer than the event takes to come, and have the agent leave open a conversation that waits for one.
- **It waits its turn.** While the agent is answering, the event waits for it to end, then gets its own turn within minutes, most often at once. A message the customer sends during the event's turn is answered right after it.
- **Each event is answered once,** however often the sender repeats it: one turn for each `key`. Leave `event` out of the key when a second event about the same thing should say nothing.
- **Mind loops.** When what the agent does in this turn makes the other system send a new event about the same conversation, that event starts another turn, and nothing stops the two. Choose the events in the other system and in `inputs`, so none of them is one the agent causes.
- **Pause, do not disable,** as for [the message](#a-message-to-who-paid-asaas): what comes meanwhile is kept. Each delivery's run is one operation, and each turn is billed as any turn of the agent; a note to the team costs nothing.

### A Nightly Match of Two Lists (a Program)

The Source can be a [program](functions.md#a-program): WayAI reads whole lists for it, its Python works over them together, and each row it gives is an item. On a task hub, this automation matches the day's open payments to the open invoices each night, and settles each pair:

```yaml
automations:
  - name: Match payments to invoices
    enabled: true
    trigger: { type: schedule, cron: "0 2 * * *", timezone: America/Sao_Paulo }
    target: { type: none }
    items: { from: match_payments }     # the program, held under tools.functions; no path: its rows are the items
    access_values: {}
    action:
      type: run_tool
      key: [payment_id]
      tool: settle_invoice
      map: { payment_id: payment_id, invoice_id: invoice_id }
    tools:
      custom:
        - { name: list_payments, connection: Finance, method: GET, path: "/payments?status=open&cursor={{cursor}}", config: { parameters: { type: object, properties: { cursor: { type: string } } } } }
        - { name: list_invoices, connection: Finance, method: GET, path: "/invoices?status=open&cursor={{cursor}}", config: { parameters: { type: object, properties: { cursor: { type: string } } } } }
        - { name: settle_invoice, connection: Finance, method: POST, path: "/invoices/{{invoice_id}}/settle", idempotency_header: Idempotency-Key, config: { parameters: { type: object, properties: { payment_id: { type: string }, invoice_id: { type: string } }, required: [payment_id, invoice_id] } } }
      functions: [match_payments]
```

```yaml
# functions/match_payments.yaml
kind: program
description: Matches each open payment to the one invoice of its order and amount.
input_schema: { type: object, properties: {} }
reads:                                  # each names a tool of the automation
  payments: { tool: list_payments }
  invoices: { tool: list_invoices }
outputs:
  matches:
    type: rows
    schema:
      type: object
      properties: { payment_id: { type: string }, invoice_id: { type: string } }
      required: [payment_id, invoice_id]
```

```python
# functions/match_payments/main.py
from collections import defaultdict

import wayai


def by_order(rows):
    groups = defaultdict(list)
    for row in rows:
        groups[(row['order'], row['amount_cents'])].append(row['id'])
    return groups


payments = by_order(wayai.data('payments')['data'])
invoices = by_order(wayai.data('invoices')['data'])
# Only a pair with no other candidate: two payments for one invoice are left for a person.
wayai.rows('matches', (
    {'payment_id': ids[0], 'invoice_id': invoices[key][0]}
    for key, ids in payments.items()
    if len(ids) == 1 and len(invoices.get(key, [])) == 1
))
```

- **What the program must be:** one output, of type `rows`, no `response_format`, no `files`, and no required input: an automation gives it none. Its `reads` name the automation's own tools, each one that only reads (a web `GET`, or a base's tool that only reads) and that no Step or script of the automation calls too. A push refuses anything else, and a change to the program that no longer fits. It runs only as the Source, never as a Step or a gate. Both of WayAI's switches, for functions and for programs, must be on for the hub.
- **It reads as the automation:** with its tools and its `access_values`, never a person's. Each list is read [whole or not at all](functions.md#files-and-lists-for-a-program): 100 pages each, 5 MB and 8 minutes for all of them. On a base that enforces access rules a record the automation may not read is not in the list, and nothing says so: a match can then say "no invoice" of one that is there. Give it access to all it compares.
- **Its rows are items like any other:** at most 2,000, each with its own `key`; one already done is not sent again, and one whose values changed follows `on_change`. So give the same row for the same facts: leave out today's date and anything else that differs each night.
- **Nothing is sent unless it gives its rows whole.** A list that could not be read, a program that failed, stopped itself (`wayai.stop`), took more than 60 seconds or gave rows that do not fit, or no place free (an organization runs 5 programs at once): the run ends and says why, and the next scheduled run tries again. **Run now** tries sooner. A start that was cut, or that could not check its access just then, is made again by itself 5 minutes later. A read refused its credentials holds the automation, as any Source's does.
- **Anyone who can write what it reads can steer its rows.** A push warns where they reach a gate or a model, as with a web tool's list: have the system you write to check what it is told.
- **On production,** a change to the program waits for a hub admin's approval, as a change of a tool does. A **test run** runs the program and shows what each row would send.
- **Cost:** its reads and its own time are calls of the run, in its one bill; the start of its container is not counted.
- **To write many records for one item,** the Step can be a base's `batch` tool, with a row that holds the list: `map: { operations: operations }`. The item is then done or refused as a whole.

### Writing to a base

The Step may be one of a base toolset's tools that writes (create, update, delete, a composite Action): each item is written to the base as the automation, with its `access_values` and no person. Name it under `tools: { mcp: [...] }` with its toolset connection, as the Source is; `map` gives the tool's arguments (`data`, and `id` to update one record).

```yaml
    items: { from: delivery }                      # a webhook's body: [{ "order_id": "A-1", "fields": { ... } }, ...]
    action: { type: run_tool, key: [order_id], tool: create_order, map: { data: fields } }
    tools: { mcp: [{ name: create_order, connection: Orders }] }
    access_values: { region: { read: [BR], write: [BR] } }
```

- **Each item is written once, even when an answer is lost.** Each write goes under the item's own key, which the base keeps for 30 days. A write whose answer was lost is sent again under that key, at most twice in the run, a minute apart: the base answers with the first write's receipt, or writes it once. Still unknown, it stops the run, and **Run open items again** sends it again under the same key within 29 days of its first send. A write the base takes no key for (a file tool, or a record type an outside source backs) is held after a lost answer, for a person. A base's tool takes no `list_lookup` and no `answers`.
- **A refusal is the item's.** The base refusing the item (a field that does not validate, a record its access does not reach) leaves it refused; a busy base is waited for; a base refusing the automation itself holds it.
- Another write tool of the same base is another record: changing the Step to it sends every item to it.

### More than one Step

An item can go through several calls in order: send the invoice, then tell the customer, then close the order. List them under `steps`, Step `main` first: it is the automation's own `tool` and `map`, and each later Step names its tool and where each argument comes from.

```yaml
    action:
      type: run_tool
      key: [order_id]
      tool: send_order                  # Step main
      map: { order_id: order_id }
      steps:
        - { id: main }
        - { id: notify, tool: { name: notify_customer, map: { order_id: order_id } } }
        - { id: close, tool: { name: close_order, map: { order_id: order_id, note: note } } }
```

- **An item is done only when its last Step is proven.** A run sends Step `main` for every item it reads, then each later Step for the items that came through the one before, each Step under its own idempotency key (the item's, its Step's and its attempt). An item a Step leaves refused or unknown waits there, shown **At a later Step** with the Step and its outcome; the items before it in the run go on.
- **No Step is sent again once it is proven**, and a Step that failed is sent again at that Step only, never from `main`: a refused Step by "Run open items again", as a new attempt; an unknown one only with the arguments it was first sent with, by its tool's look-up (`list_lookup`, in any run), or by "Run open items again" when its tool is a web tool safe to repeat. An unknown base's write past `main`, or one sent with an idempotency key, waits for a person to settle it. An item whose Source values changed while it waits at a Step is held for a person.
- **Each Step's arguments are kept with the item's values**, and go when they go: erasing the item, or its values' expiry, lets them go too. An item part-way through its Steps whose values expired cannot go on: it waits for a person to end it.
- **One run, one bill.** All of a run's Steps are one run: one operation, plus one per extra 10 seconds of every Step's calls together, under the same cap. The run's page shows each later Step's counts under its own.
- **Not yet:** `hand_off` beside `steps` is refused at push in its own words, save in an automation [with Routes](#sending-items-to-another-hub-routes); a [timed Wait](#waits) is taken, and a [Wait for a reply](#waits) only after a Step that sends to a conversation, which no Step does yet. A test run shows Step `main`'s calls, and each [function Step](#function-steps)'s answers, never a later tool Step's call, nor what a [script](#script-steps) would do. An item left open at Step `main` before its automation had later Steps goes on past `main` only when its Source next lists it.

### Waits

A Wait holds each item between two Steps for a time: send the invoice, wait two days, then send the reminder. It is a Step of its own, with an id and a timeout from `15m` to `365d`:

```yaml
      steps:
        - { id: main }
        - { id: cool_off, wait: { for: time, timeout: 2d } }
        - { id: remind, tool: { name: send_reminder, map: { order_id: order_id } } }
```

- **Where WayAI turns Waits off** for the hub, a push or a save of an automation that holds a Wait is refused ("Automations may not run Waits on this hub now."), and so is a publish or sync to a hub where they are off; a version without its Wait still saves, and so do a pushed rename and a pause. A timeout longer than the most a Wait may be now is refused in its own words.
- **Where it may stand:** never last, never beside another Wait (make them one), and every tool Step after it is sent by a later run, so its tool needs an `idempotency_header`, a look-up (`list_lookup`), or to be safe to repeat; a base's write and a [function Step](#function-steps) need neither.
- **Its time starts when the run that let the item in ends**, so a run's items wait together and go on together, in one **Resume** run, at the Step after the Wait. Nothing wakes before then, and no Step before the Wait is sent again. The open items show each one **Waiting** at its Step until about when; the record shows how many wait and the next time one goes on.
- **When it cannot wait yet**, the item stays at the Wait, not entered, and is tried again: while Waits are switched off for the hub, every hour. It is refused there when the record already holds as many waiting items as it may, or when its timeout is now longer than the most a Wait may be; and it waits for a person (**Values expiring**) when its values would expire before the Wait ends.
- **A person cancels a waiting item in the app** (**Cancel**, on the automation's page): it ends canceled, keeps none of its values, and is sent again only if its Source gives other values. The CLI shows each item's Wait and until when (`wayai automations open-items <id>`) and cancels none.
- **A Wait for a reply** (`{ id: wait_reply, wait: { for: reply, timeout: 3d, on_event: end } }`) holds the item until its end user replies on the conversation a Step before it sent to, or its timeout passes: on a reply, `on_event: end` ends the item there (**Ended**) and `on_event: next` goes on at the Step after it; at its timeout it goes on. It is under the same switch and rules as a timed Wait, and a Step before it must send to a conversation: the message of an [automation with a source](#after-the-message) does; no Step of a `run_tool` automation does yet, so there a push or save of one is refused, in its own words ("…no Step before it sends to one…"): wait for a time instead. Only an end user's own message counts, never the team's, an agent's or a note. A reply heard goes on with its run's items, in a **Resume** within about 15 minutes; a reply after its timeout passed, or to an item canceled, changes nothing. The open items show it "Waiting at … for a reply until about …", the reply once heard, or why it hears none (its conversation deleted, or of another hub), in which case it waits only for its time.
- **Billing:** waiting costs nothing. A Resume run bills by the record's carried resume time: each whole 10 seconds of its calls is one operation, and the rest carries to the next Resume.

### Function Steps

A Step can ask one of the [functions](functions.md) the automation holds (`tools.functions`) about the item, and a later tool Step uses its answer. Step `main` comes first, so a gate before a write needs a `main` that writes nothing, such as a read of each item, with the write a later Step:

```yaml
    action:
      type: run_tool
      key: [id]
      tool: get_lead                    # Step main: a read per item (GET), writing nothing
      map: { id: id }
      steps:
        - { id: main }
        - id: qualify
          function:
            name: lead_qualifier        # a decision or script function the automation holds
            map: { company: company, notes: notes }
            choose: { on: tier, run: [qualified], skip: [nurture], ask_person: [unsure], min_confidence: 0.8 }
        - { id: tag, tool: { name: crm_tag_lead, map: { id: id, tier: $steps.qualify.answer.tier } } }
    tools:
      custom: [ ... ]                   # get_lead, crm_tag_lead and the Source
      functions: [ { name: lead_qualifier, list_max_usd: 0.5 } ]
```

- **Where WayAI turns function Steps off** for the hub, a save, push, approval, test run, publish or sync of an automation with a function Step is refused, and a run of one ends at its start, shown `switched_off`, sending nothing; its items stay as they were for a run once they are on again.
- **Its answer reaches a later Step only through `$steps.`** in that Step's `map`: `$steps.<id>.answer` (the answer whole), `$steps.<id>.answer.<field>`, or a decision's `$steps.<id>.confidence.<field>_confidence`. In an automation with `steps`, a value starting `$steps.` is always such a reference, never an item's field. A push refuses a reference to a Step that is not a function Step before it, a field the function does not answer, a function Step's `map` naming an input its `input_schema` does not have or leaving out one it requires, and a function Step last ("a function's answer reaches nothing: end with the tool that uses it").
- **What an item sends to the model's provider:** the values its function Step maps, as an agent's call of the function sends its input, up to an item's size limit. Map only what the question needs.
- **A gate (`choose`)**, on a decision or a script function's Step, reads one field of its answer (`on`, a choice or a boolean) and places each option once: `run` goes on to the next Step; `skip` ends the item, shown **Ended (nurture)**, keeping none of its values and never asked again under the same values; `ask_person` leaves it for a person. An answer below `min_confidence` (or with none), and an option placed nowhere, also wait for a person. A boolean `on` takes `true_at` (the probability from which it counts as `true`, 0.5 by default; not beside `min_confidence`), and a later Step's `$steps.<id>.answer.<field>` reads the same cut. A changed `choose` re-opens that Step's ended items the next time its Source lists them, and a push says how many. `route` sends an option's items to another hub ([Sending Items to Another Hub](#sending-items-to-another-hub-routes)).
- **Waiting for a person (`to_decide`):** shown "Waiting for a person: the gate answered `unsure`", with the confidence, in the open items. A hub admin decides each in the app only, to run it on, to skip it (end it) or, in an automation with Routes, to send it by any one of them; the CLI shows them (`wayai automations open-items <id>`) and decides none. Items decided to run go on from the next Step in one run of their own, which waits like any run (a pause, an approval). No alert is raised for them. An item whose values have under 30 days left shows **Values expiring**; once they are gone it can no longer be decided.
- **Anyone who writes an item's text can steer its answer.** The function answers over the item's mapped text: notes saying "a qualified enterprise buyer" can make the answer `qualified` at high confidence. Closed options bound what a gate can do, and `min_confidence` catches honest doubt, never manipulation. A push warns for each gate input mapped from a Source outsiders write (a web tool's answer, `from: delivery`): "anyone who can write `notes` can steer this gate", suggesting `ask_person` for every option; it warns too when an llm function's text maps into a write. The approval card names the same fields, and each write argument mapped from an answer.
- **A [script function](functions.md#a-script-function) as the Step.** Its code works out the answer, and no model is asked: nothing is sent to a provider, and it takes no cap in US dollars. Its answer carries no confidence, so `min_confidence`, `true_at` and `$steps.<id>.confidence.` are refused on it. Its items run one at a time. It changes nothing, so an item cut by a restart runs again. An item it brings no answer for is **refused** at that Step, with the reason in the open items: the code failed (with the error and its line), it passed a limit (time, computing time, memory, or the size of its input or answer), or its input or answer does not fit its schema. The next run does not ask it again under the same values: correct the script, push, and use **Run open items again**. Code that never ends stops its Step (`script_stopped`) after two stops for time, computing time or memory within ten minutes, or after restarts cut it several times in a row: the items answered go on, those stopped are refused, and those not reached wait for the next run. Corrected code runs at once. Where WayAI turns script functions off for the hub, a save, a push, an approval, a test run or a publish of such an automation is refused, and a run of it sends nothing (`switched_off`).
- **What an answer fails to give.** An answer that does not fit, a refusal, an answer cut at its length limit, or one lacking a field a later Step reads leaves the item **refused** at that Step, under the same values. A provider failure or time-out is asked once more in the run; still failing, or failing inside WayAI, the item stays not started and is asked next run, and is refused at its third run in a row. An item answered before a run stopped keeps its answer, and goes on from the next Step.
- **Spending caps.** Each pass of a function Step stops at the function's `list_max_usd` (else the platform's, US$1: `spend_cap`), and one record's passes of one function over 24 hours at its `day_max_usd` or the platform's daily limit (US$10), whichever is lower (`day_cap`). A push refuses a `list_max_usd` above the day's cap, a `day_max_usd` above the platform's, and a model WayAI has no price for. Items a stopped pass did not ask wait for the next run; the answered ones go on. The run's page, `wayai automations runs <id>` and `wayai automations run <id> <run_id>` show each pass's stop and spend ("qualify stopped: spend cap reached ($0.50 spent), 200 items wait for the next run").
- **Fit.** Every function Step and the write share the run's call time. A push refuses an `items_per_run` whose calls would not fit, at about how long one call of each function's kind takes, naming the most that does ("items_per_run 2,000 × 2 s for summarize_lead, and 0.2 s for its write, needs 4,400 s; a run has 3,000 s: at most 1,363"). A run that still runs out of time leaves its answered items open at the next Step: they are sent when the Source lists them again, or by "Run open items again".
- **Waits.** After a `day_cap`, no run starts until today's spend on the function falls back, shown "Waiting until 14:00: today's spend on lead_qualifier reached its limit". When a function Step's provider keeps failing (`provider_down`, three rows in a row in a pass), the automation waits 1 hour after the third such run in a row, 4 hours after the fourth, and holds at the fifth.
- **Holds.** A call whose cost could not be counted (`cost_unknown`), a provider refusing the function's key (`caller_refused`), or a function the automation may no longer call (`function_unavailable`) holds it, as above.
- **Test run:** asks each function Step up to `--sample` items (else `items_per_run`), spending on the model under the same caps and counting toward the day's (a script function spends nothing), and calls none of the tools it writes with ([An Automation That Runs a Tool of Its Own](#an-automation-that-runs-a-tool-of-its-own)). `wayai automations items <id> <run_id> --step qualify` shows what each item came to at that Step.
- **Cost:** each function call is one of the run's calls (at least the platform's minimum), in the run's one bill; the model's spend is the function's connection's, under the caps above. A script function has no spend: its calls' time is all it costs.

### Script Steps

A Step can run code of your own for each item, which calls the automation's tools and decides between them: reserve the stock only when there is enough, ship, and give the stock back when the carrier refuses. It is `script` in place of `tool`, as the action itself or as a later Step:

```yaml
automations:
  - name: Ship paid orders
    enabled: true
    trigger: { type: schedule, cron: "0 * * * *", timezone: America/Sao_Paulo }
    target: { type: none }
    items: { from: list_paid_orders, path: data }
    action:
      type: run_tool
      key: [order_id]
      record: shipments                 # a name for what is sent once per key
      map: { order_id: order_id, sku: sku, quantity: quantity }   # the script's input
      script:
        calls: [get_stock, reserve_stock, release_stock, { name: ship_order, answers: { already_done: [409] } }]
        limits: { calls: 4, writes: 3 } # for one item
        response_format:
          type: json_schema
          schema_json:
            type: object
            properties: { shipped: { type: boolean }, note: { type: string } }
            required: [shipped, note]
        code: |
          const { order_id, sku, quantity } = input;
          const stock = await fns.get_stock({ sku });
          // Nothing is written yet: the item is refused, and waits for a person.
          if (stock.left < quantity) throw new Error(`only ${stock.left} left`);
          await fns.reserve_stock({ order_id, sku, quantity });
          const sent = await fns.ship_order.try({ order_id });
          if (sent.status === 'refused') {
            await fns.release_stock({ order_id });
            return { shipped: false, note: sent.error };
          }
          return { shipped: true, note: 'on its way' };
      items_per_run: 50
      steps:
        - { id: main }                  # the script
        - { id: notify, tool: { name: notify_customer, map: { order_id: order_id, note: $steps.main.answer.note } } }
    tools:
      custom:
        - { name: list_paid_orders, connection: Orders, method: GET, path: /orders?status=paid }
        - { name: get_stock, connection: Orders, method: GET, path: "/stock/{{sku}}", config: { parameters: { type: object, properties: { sku: { type: string } }, required: [sku] } } }
        - { name: reserve_stock, connection: Orders, method: POST, path: /reservations, idempotency_header: Idempotency-Key, config: { parameters: { type: object, properties: { order_id: { type: string }, sku: { type: string }, quantity: { type: number } }, required: [order_id, sku, quantity] } } }
        - { name: release_stock, connection: Orders, method: POST, path: /releases, idempotency_header: Idempotency-Key, config: { parameters: { type: object, properties: { order_id: { type: string } }, required: [order_id] } } }
        - { name: ship_order, connection: Orders, method: POST, path: /shipments, idempotency_header: Idempotency-Key, config: { parameters: { type: object, properties: { order_id: { type: string } }, required: [order_id] } } }
        - { name: notify_customer, connection: Orders, method: POST, path: /notices, idempotency_header: Idempotency-Key, config: { parameters: { type: object, properties: { order_id: { type: string }, note: { type: string } }, required: [order_id, note] } } }
```

As a later Step it is `{ id: sync, script: { code, calls, limits, response_format, map } }`, with a `map` of its own and no `record`.

- **Where WayAI turns scripts off** for the hub, a save, push, approval, test run, publish or sync of an automation with one is refused ("Automations may not run scripts that call tools on this hub now."), and a run of it ends at its start, shown `switched_off`, sending nothing; its items stay as they were.
- **When to use one:** a call depends on what another answered, or one item needs a varying number of calls. When the calls are always the same, list them as [Steps](#more-than-one-step): each Step is proven on its own, and a failed one is sent again from there, which a script never is. A rule that calls nothing is a [script function](functions.md#a-script-function), asked by a function Step. A judgement over text is a decision function's.
- **What it receives:** `input`, the values of its `map`, and `fns`, its `calls`. A name in `calls` is a tool or a function the automation holds, turned on; never a script function, whose code goes in this one. A web tool may state its `answers` there, as the action's own tool does.
- **How it calls:** `await fns.name(args)` gives the answer, or throws when the call is refused. `await fns.name.try(args)` gives `{ status, result, error }` and goes on after a refusal: `status` is `done`, `refused`, or `already_done` for a status the call's `answers` names so (without `.try`, that one gives `null`). **Wait for every call with `await`**: one not sent when the script ends is not sent, and the item is refused. Calls go out one at a time.
- **What it returns:** an object that fits `response_format`. A later Step reads it as `$steps.<id>.answer.<field>`, the action's as `$steps.main.answer.<field>`.
- **What the code lacks:** `import`, network, secrets, timers, `crypto`, `URL` and `console`. It keeps nothing from one item to the next.
- **Its limits.** For one item: `limits.calls` (10 unless said, at most 50) and `limits.writes` (2, at most 10), 2 minutes in all, a minute at most for each call, 15 s of waiting on anything but a call, 2 s of computing time, 64 KiB of input, 16 KiB of arguments for each call and 7 KiB of answer. The code is at most 16 KiB. For one run: 1,000 calls and 200 writes over all its items, so a push refuses an `items_per_run` (100 unless said, at most 500 when the script is the action) times its `limits` above them, naming how many fit. The script stops (`script_limit`) before an item that could pass them: the items it finished go on to the later Steps, and the others wait for the next run. WayAI may change these.
- **How an item ends badly.** WayAI decides it from the writes it recorded, never from what the script says, and shows why:
  - **Refused:** nothing took effect, and the code threw, passed a limit, or answered what does not fit. A hub admin reads what it threw, a tool's refusal included, with its line. Correct it, push, and use **Run open items again**, which runs the script from its beginning.
  - **Part done** (`partial`): at least one write took effect, and then the script did not finish. No run sends the item again: a person looks at what was done, and marks it done or ends it. It cannot be marked done when a later Step reads the script's answer. Three in a row hold the automation.
  - **Unknown:** the answer of a write was lost, even with `.try`. The script stops there and so does the run. The tool's look-up (`list_lookup`), if it declares one, is asked at once; past it, a person settles it.
- **The same write twice is refused:** the same tool with the same arguments, for one item. After a restart of WayAI the script runs again from its beginning only when none of its writes took effect.
- **Code that never ends** stops its Step (`script_stopped`), as a script function's does: after two stops for computing time, memory or waiting on nothing within ten minutes, or after restarts cut it several times in a row. Each item stopped is refused or part done, the items the script finished go on to the later Steps, and those not reached wait for the next run.
- **[Approvals](approvals.md#what-happens-to-an-automations-held-call):** a script never waits for a person. While an approval rule holds every call of a tool in `calls`, the automation is paused. Put that call in a tool Step of its own, which can wait. A rule with a limit (`over_limit`) on a tool in `calls` is refused, as on any tool an automation runs for each item.
- **Refused in a script:** a web tool whose host comes from its arguments (an argument in its path or query is taken), and a call to a Postgres base.
- **Anyone who writes an item's text writes the script's input.** Check it in the code before a write. A push warns when the script gets a web tool's or a webhook's fields and asks a function, whose answer they can steer; the approval card names those fields, and shows the code and what it may call.
- **A test run stops before the script:** it shows what each item would give it, and runs neither the script nor a Step after it.
- **Cost:** each call is one of the run's calls, and the script counts as one more, each at least the platform's minimum. A function's spend is under its own caps.
- **Editing it:** in `hub.yaml` only. The automation's page shows the code, and a save there keeps it.

### Sending Items to Another Hub (`routes`)

**Rolling out: a save, push, publish or sync of an automation with Routes is refused on a hub it has not reached.** An automation that runs a tool of its own can end an item's path in another task hub of the organization, as a task of one of its teams. That hub decides whether it takes them ([Accepting Another Hub's Automations](#accepting-another-hubs-automations-route_accepts)).

```yaml
    action:
      type: run_tool
      key: [id]
      tool: get_lead
      map: { id: id, company: company, need: need }
      routes:
        Sales: { hub: Sales desk, fields: [company, need] }   # a label of yours: the other hub's name, and what goes along
      steps:
        - { id: main }
        - id: triage
          function:
            name: lead_qualifier
            map: { company: company, need: need }
            choose: { on: tier, skip: [nurture], ask_person: [unsure], route: { qualified: Sales } }
      hand_off: { team: Intake, fields: [company, need] }     # the team here that gets what comes back
    access_values: {}
```

- **Two ways to send.** An option of a gate, `choose.route: { <option>: <label> }`, or a last Step, `{ id: send, route: <label> }`, that sends every item reaching it. A gate may be the last Step when no option of it is in `run`. A push refuses a label `routes` does not hold, one nothing sends by, and a Step after a Route Step.
- **`hub` is a published task hub of this organization that you can read**, by its name; `wayai pull` adds its `hub_id`. Give `hub_id` when two hubs share the name. It is never this hub. A push refuses a hub that does not exist and one you cannot read in the same words. A publish or sync checks each one again, as its publisher, before it writes anything.
- **What crosses is the item's key and the arguments of `map` that `fields` names**, nothing else. The task there reaches no more than this automation's own `access_values`, which must be set (`{}` to reach no value).
- **`hand_off` is required, and names the team here.** An item that hub refuses or sends back opens a task of this team with why: not accepted yet, stopped, declined, the hub deleted, or what its team wrote. Beside `routes`, `hand_off` takes nothing else: an item refused or invalid at a Step stays on the automation's page.
- **Order of a first setup:** publish the automation (which asks the other hub), have an admin there accept it in that hub's `hub.yaml` and publish. Until then its items come back to the team here. An automation copied with its hub to a new one is another automation: it asks, and is accepted, on its own.
- **An item shows** "Waits to be sent to Sales", then "Sent to Sales" with its task, for those who may read that hub; done when that task closes. While it is tried again, it shows when the next try is; over that hub's `daily_cap` that is that hub's next day. If what became of it cannot be learned, for example because the Route was moved or removed after the item was sent, or its task was deleted, it is **unknown**, for a person to settle.
- **The other hub can send a task back** instead of closing it: the person there who holds the task (claimed it), with **Send back** beside **Close**, or its agent with the [`send_back`](agents/native-tools.md#send_back) tool, each with a reason of up to 500 characters. The task closes for good (it cannot be reopened, claimed or transferred) and the item comes home once, to the team `hand_off` names, with the reason. If the automation can no longer take it, for example because it was deleted, sending back is refused and the task stays open.
- **The team here can send it on**, from the task that came back: once someone claims it, **Send to…** beside **Close** offers each Route of the published version, and marks those whose hub already sent the item back. Only a person does this, with permission to write in this hub's conversations, as often as needed. The task here then closes by itself. An item too old to outlast another 30 days, or whose automation is off, paused or waiting for approval, is not sent on.
- **To count returns apart from finished work**, in the hub that sent them back: `data.meta.sent_back` is `'true'` on those conversations ([analytics](analytics.md#raw-sql--cost-analysis)).
- **On a preview, no item leaves.** The run shows where each would go.
- **Only its own trigger starts it.** A start with inputs, by a person or an agent, is refused.
- **Erasing an item here does not erase the task in the other hub.** The app names the hubs that keep a copy; someone there deletes the task.
- **Cost:** opening the task is one of the run's calls, and the task is one operation. An item that comes back opens one more task, here, and sending it on opens another there. Sending back costs nothing of its own.
- **In the app** the automation's form edits one Route of a last Step, for an automation whose data access is set. More Routes, or `choose.route`, are edited in `hub.yaml`, and the form keeps them.

---

## An Agent That Starts an Automation

**Where WayAI turns agents' starts off** for the hub, a push that gives a start is refused, naming it, and an agent's call answers that nothing was started. Taking a start away, or turning one off, is never refused.

An agent may start one of its hub's automations as a tool it calls, under `tools.automations` in its file. Each entry names the automation and the **team** a start waits for when the automation's tools write (below):

```yaml
# agents/desk.yaml
tools:
  automations:
    - automation: Follow up           # the automation's name (or automation_id)
      team: Ops                       # the hub team a held start waits for (or team_id) — required
      name: start_follow_up           # the tool's name; default start_<automation name>
      description: Use once the customer confirms the order.   # what the model is told; default the automation's description
      enabled: true                   # default true
```

- **What it may start:** a `run_tool` automation whose Source is `delivery` ([An Automation That Runs a Tool of Its Own](#an-automation-that-runs-a-tool-of-its-own)) and that has no [`routes`](#sending-items-to-another-hub-routes), or, on a task hub, a `run_agent` automation with the `none` target, no `items` source and no `for`. On a chat hub an agent can start none: a `run_tool` automation is a task hub's, and a [message to whom the delivery names](#a-message-to-who-paid-asaas) is sent only for its webhook's deliveries. Any other automation, or one the hub does not hold, is refused at the push, naming it. The team must be one of the hub's teams.
- **What the model is offered:** the tool's name and description, with the automation's `inputs` as its parameters (none when it declares none). A start's inputs are checked against them before anything runs: one that does not fit is answered its errors and starts nothing.
- **A `run_tool` automation** starts one run with the inputs, and answers `started`. Unless every one of its tools only reads — a function, or an HTTP tool that only reads; an MCP or base tool counts as one that may write — the start waits instead, with no approval rule needed, for a person of the grant's team to approve it in the conversation's approvals, and answers `waiting_for_approval`; declined, it starts nothing. An [approval rule](approvals.md) on the start's tool itself holds it too, for that rule's team. On production, a start of an automation whose version waits for a hub admin's approval is kept until it is approved.
- **A `run_agent` automation** opens its one task on its hub, with the start's inputs as data in the task's first turn, then its instructions.
- **Who starts it:** the starting turn's access. A base call of the run, and the task's turns, reach no more than the conversation that started it could, ∩ the automation's own access. A conversation whose access cannot be told starts nothing.
- **Repeats:** a second call for the same request answers `duplicate`, starting nothing. WayAI tells the starting conversation when the run ends (`run_ended`) and when the task closes (`task_closed`).
- **Refused, in the agent's own words:** a conversation itself started by a chain of automations as long as one may be, more starts of one automation from one conversation in 24 hours than the platform allows (3 by default), a start the organization's operations would run out on, the automation changed since the turn read it, or a list or code call of the tool (it is called alone). In an eval, a start starts nothing and answers `not_started_in_eval` with the inputs it would have carried.
- **Billing:** the call is one of its turn's tool calls and bills nothing of its own; the run bills as any run of the automation, and a task its one turn initiation. A duplicate, refused or eval start bills nothing.
- **Publishing** copies each start with the agent, naming production's copy of the automation and team. The automation's page shows the agents that may start it, read-only.

---

## Gates

A gate is a decisions monitor that answers its own questions and lets its rules decide. An automation names one gate, of one of two kinds, set by its monitor's trigger:

- a **fire gate** (`trigger: automation_fire`) decides each run **before it starts**: **run** it, **run it with another agent**, or **skip** it. A skipped run reads no list and sends nothing.
- an **item gate** (`trigger: automation_item`, a contact-list target only) decides **each contact** of a run before anything is started for that contact: **start** it, **start it with another agent**, or **skip** it ([Item Gates](#item-gates)).

A fire gate can instead be one of the hub's decision or script [functions](functions.md) ([Function Gates](#function-gates)). An automation that runs a tool of its own gates each item with a decision or script function's Step instead (`choose`, [Function Steps](#function-steps)), never with `gate:`.

```yaml
# agents/holiday-check.yaml — the gate's monitor
name: Holiday Check
role: monitor
connection: OpenRouter              # a connection that serves decisions models (OpenRouter or TypeSafe)
settings:
  model: jev-latest                 # a decisions model
instructions: |
  The company is closed on public holidays in Brazil. Judge the run's date.
response_format:
  type: json_schema
  schema_name: gate
  schema_json:
    type: object
    properties:
      holiday: { type: boolean, description: "Is the run's local date a public holiday in Brazil?" }
      urgency: { type: string, enum: [low, high], description: "How urgent is this automation's work?" }
monitor_config:
  trigger: automation_fire
  rules:
    - when: [{ variable: holiday, operator: "=", value: true }, { variable: holiday_confidence, operator: ">=", value: 0.8 }]
      action: { kind: skip }
    - when: [{ variable: urgency, operator: "=", value: high }]
      action: { kind: run_with_agent, agent: "Senior Agent" }
  fallback: { kind: run }
```

```yaml
# hub.yaml
automations:
  - name: "Daily Review"
    trigger: { type: schedule, cron: "0 7 * * *", timezone: "America/Sao_Paulo" }
    target: { type: none }
    action: { type: run_agent, agent: "Ops Agent", instructions: "Review yesterday's open orders." }
    gate: { monitor: "Holiday Check" }
```

- **The gate's monitor** is a `monitor` on `trigger: automation_fire` ([agents/roles-and-settings.md](agents/roles-and-settings.md#an-automations-fire-gate--automation_fire)) — or `automation_item` for an item gate — bound to a **decisions model** — what a save checks — on a connection that serves one (OpenRouter or TypeSafe), which each run checks. A hub may hold one per automation; any number of automations may share one.
- **What it sees:** its own instructions, and the run as data: the automation (name, description, purpose, trigger, target, the action's type, channel and agent), the run's time in UTC and in the automation's timezone (local date, time and weekday), and what fired it (`schedule`, `event`, `webhook`, `run_now` or `retry`). An event's run — and its retries — also sees the event and its conversation, as its tasks receive them ([Event Triggers](#event-triggers)), and a webhook delivery's run the delivery's body, exactly as received, and when it was received ([Webhook Triggers](#webhook-triggers)), as `trigger_data`: data, never inside the instructions.
- **What it decides:** the first rule whose conditions all hold, else `fallback`; with no `fallback`, the run is **skipped**. Its conditions read its answer's fields and their `{field}_confidence` directly — a gate needs no `evaluation_variables`.
  - `run` — the run fires as configured.
  - `run_with_agent` — the run fires with the named agent (by agent name) in place of the automation's own. Only a `run_agent` automation can; the agent must exist, be enabled, and be a `pilot` or `pilot_specialist`, as the automation's own must. Otherwise the run does not fire, records `gate_agent_invalid`, and the automation's alert names why.
  - `skip` — the run does not fire.
- **Each run records the decision** in the run history, with its agent and how sure the gate was: the lowest confidence among the answers the deciding rule read (every answer, when no rule matched).
- **A gate that cannot decide does not run.** A provider failure or a gate slower than 5 seconds records the run `gate_failed` and nothing is sent. A provider's `4xx` (a revoked key, a model the provider refuses) also raises the connection's alert on the hub's Status & Notices. A scheduled run that failed is not retried: the next run is the schedule's.
- **An event's or a webhook delivery's run whose gate failed for a reason that may pass** — a timeout, an unreachable provider, a `429` or a `5xx` — is asked again with the same event or the same delivery's body: a minute after it failed, then 5 minutes after the second failure, then 15 after the third. A fourth failure drops the event or the delivery: the automation's Automations tab shows why, and the hub's **Status** tab shows an alert until it next runs. Any other `4xx` is not asked again. **Run now** is never asked again.
- **A gate that can no longer run** — its monitor deleted, disabled, renamed, moved off `automation_fire` or off a decisions model, or on a connection with no decisions endpoint — skips each run with the reason shown in the Automations tab and an alert on the Status tab, as an automation whose agent is gone does ([Enabling, Pausing and Run Now](#enabling-pausing-and-run-now)). Fix the monitor and the next run fires.
- **Run now** asks the gate too.
- **Cost.** Gate decisions bill the organization one operation for every so many decisions, a number the platform sets; a gate that failed bills nothing. A run the gate lets through also bills its own work as any run does. Each decision is a model call on the monitor's connection, billed by your provider.

### Function Gates

A fire gate can name one of the hub's decision or script functions instead of a monitor: it is asked before each run, as a monitor gate is, and `choose` reads one field of its answer.

```yaml
# hub.yaml
automations:
  - name: "Daily Review"
    trigger: { type: schedule, cron: "0 7 * * *", timezone: "America/Sao_Paulo" }
    target: { type: none }
    action: { type: run_agent, agent: "Ops Agent", instructions: "Review yesterday's open orders." }
    gate:
      function: holiday_check           # a decision or script function of the hub (functions.md)
      map: { date: fire.local_date, weekday: fire.local_weekday }
      choose: { on: open, run: [true], skip: [false], min_confidence: 0.8 }
```

- **Where WayAI turns function Steps off** for the hub, a save, push, publish or sync of an automation with a function gate is refused, and each of its runs records `gate_failed`, asking nothing.
- **Its input** is the function's `input_schema`'s, mapped from the run's facts by path: `fire.at`, `fire.by`, `fire.timezone`, `fire.local_date`, `fire.local_time`, `fire.local_weekday`, `automation.name`, `automation.description`, `automation.purpose`, and on an event or webhook trigger `trigger_data` or `trigger_data.<path>` (an event's data; a delivery's `body.<path>` and `received_at`). A push refuses an input the function does not take, one it requires left out, and `trigger_data` on a schedule. A path that reads nothing at a run leaves its input out; a required one left out records the run `gate_failed`. Only the mapped values reach the model, as the function's input; anyone who writes an event's or a delivery's mapped field can steer the gate.
- **What it decides:** `on` is a choice or boolean field of the function's answer, and `run` and `skip` place every one of its options: `run` fires the run as configured, `skip` does not. An answer below `min_confidence` (or with none) skips. A boolean `on` takes `true_at` (0.5 by default; not beside `min_confidence`). `ask_person` and `route` are refused: a run has no item to leave for a person. Running with another agent stays a monitor gate's.
- **The rest is a monitor gate's:** a fire gate only, on any action but `run_tool`; the run records `run` or `skip` with the `on` field's confidence; a gate that cannot decide does not run (`gate_failed`, retried as above for an event or a delivery, and a `4xx` raises the alert of the function's connection); the same operations per decisions; the model's spend is the function's connection's.
- **A [script function](functions.md#a-script-function)** answers by its own code: no model is asked, nothing is spent, and its answer has no confidence, so `min_confidence` and `true_at` are refused on it. It has at most 2.5 seconds to answer. One that fails, passes a limit or answers outside its schema records the run `gate_failed`; for an event or a delivery, only one that WayAI could not run just then is asked again (one that waited too long behind another run's gate included), never one whose own code took too long. After two stops for time, computing time or memory within ten minutes it is not run for a while, and each run records `gate_failed`. Its decisions count toward the same operations per decisions. Where WayAI turns script functions off for the hub, a save of such a gate is refused, and each run records `gate_failed`.
- **The function is held from a delete:** it is not deleted while a gate names it (`in_use` names the automation); to remove both, one push that drops the gate and the function does. A change of the function is taken, and one after which the gate no longer fits (an input it maps gone or a new required one, the field it chooses on or one of its options) holds the automation at its next run, with the reason on the Automations tab and an alert on the Status tab, until the gate fits again; change the function and its gate in one push. A function gone or moved off a decisions connection skips each run the same way.
- **An item gate** stays a monitor's.

### Item Gates

An item gate is asked once for **each contact** of a run, before anything is started for that contact — a send, a turn, a task — so a contact it skips costs no send and opens no conversation.

```yaml
# agents/renewal-fit.yaml — the item gate's monitor
name: Renewal Fit
role: monitor
connection: OpenRouter
settings:
  model: jev-latest
instructions: |
  Decide whether this customer should get this month's renewal offer, from their labels and metadata.
response_format:
  type: json_schema
  schema_name: item
  schema_json:
    type: object
    properties:
      offer: { type: string, enum: [send, senior, skip], description: "What should this customer get?" }
monitor_config:
  trigger: automation_item
  rules:
    - when: [{ variable: offer, operator: "=", value: skip }]
      action: { kind: skip }
    - when: [{ variable: offer, operator: "=", value: senior }]
      action: { kind: start_with_agent, agent: "Senior Agent" }
  fallback: { kind: start }
```

```yaml
# hub.yaml
automations:
  - name: "Renewal Offer"
    trigger: { type: schedule, cron: "0 10 * * 2" }
    target: { type: contact_list, org_list: "renewals-due" }
    action: { type: run_agent, channel: app, agent: "Renewals Agent", instructions: "Offer this month's renewal discount." }
    gate: { monitor: "Renewal Fit" }
```

- **Only on a contact list.** An automation whose target is `none` takes a fire gate only; naming an item gate's monitor there is refused, naming the automation.
- **What it sees:** what a fire gate sees ([above](#gates)), and the contact as data: its id, name, labels and metadata, and the list it was read from. Never its phone, email or Instagram id.
- **What it decides**, for that contact: `start` — its work starts as configured; `start_with_agent` — it starts with the named agent in place of the automation's own (a `run_agent` automation only, the agent held to the same rules as `run_with_agent`; otherwise that contact is recorded failed, `gate_agent_invalid`, and the automation's alert names why); `skip` — nothing is started for it (`gate_skipped`). With no rule matching and no `fallback`, the contact is skipped.
- **Each contact's target records the decision**, its agent and how sure the gate was. The run itself records no gate decision.
- **A gate that cannot decide starts nothing for that contact** (`gate_failed`); a provider's `4xx` also raises the connection's alert. A contact whose gate failed is not asked again in that run: the schedule's next run asks again.
- **Cost.** Each contact's decision counts toward the same billing as a fire gate's — one operation for every so many decisions, a gate that failed billing nothing — and a contact it starts bills its own work.

---

## References

`connection`, `template` and `agent` take a **name**; each has an id twin (`connection_id`, `template_id`, `agent_id`). Give either or both — **the id wins** when both are present and the hub holds it; an id the hub does not hold gives way to the name beside it, so an automation copied from another hub's folder reaches this hub's connection, template and agent of those names. `wayai pull` writes both.

- `connection` is the connection's display name; `template` is matched among the templates of the action's connection. A template name that matches more than one template is refused — name it by `template_id`.
- A reference to an agent the same push creates or renames resolves on that push, by the name the push gives it. A push whose agents are refused writes none of them, so an automation naming one of them is refused too.
- A reference to anything the hub does not hold is refused, naming the automation.
- `gate.monitor` is an agent name only, with no id twin: publishing copies it unchanged, so it names the production copy of the monitor. A push checks it against the agents the push leaves, so a gate and its monitor can be created in the same push.
- `org_list` is a name only, with no id twin: an org list belongs to the organization, so a push stores the name as written and never checks it against the contact book, and publishing copies it unchanged.
- `list` is a name only too, checked against the hub's lists: a push checks it against the lists the push leaves (the stored ones when `contact_lists:` is absent), so a list and the automation naming it can be created in the same push. Renaming a hub list renames it in every automation that names it, unless another list takes the old name in the same change; a hub list an automation names cannot be deleted ([Hub Lists](#hub-lists)).

Automations are matched to the hub's stored ones by `id`, else by `name` (a stored automation another entry names by `id` is that entry's): renaming an entry that carries its `id` renames the automation, while renaming one without it creates a new automation and deletes the old.

---

## Pushing `automations:`

| `hub.yaml` | Push result |
|------------|-------------|
| No `automations:` key (or a key with no value) | **Nothing changes** — the hub keeps its automations |
| `automations: []` | **Deletes every automation** |
| A list of entries | The hub's automations become exactly that list: missing entries are deleted, new ones created, changed ones updated |

While the key is absent, the stored automations still protect what they use — a connection an automation sends through is never deleted as unreferenced. A refused entry is reported, naming the automation, and is not written — its stored automation, if any, stays as it was, and an entry that would take its name is refused too; the rest of the push still applies.

`contact_lists:` follows the same rule: no key (or a key with no value) leaves the hub's lists as they are, `contact_lists: []` deletes every list, and a list of entries is the set the hub keeps. While `automations:` is absent, the stored automations still protect the lists they name: a push that would delete one is refused for that list, naming the automations.

The old `outbound_schedules:` key is no longer read — the CLI warns and pushes none of its entries. Rewrite each schedule as an automation. The same holds for the hub contact and list blocks the contact book replaced: recreate those contacts in the contact book ([The Contact Book](#the-contact-book)), and each list as a hub list under `contact_lists:` ([Hub Lists](#hub-lists)) or an organization list.

---

## Enabling, Pausing and Run Now

An automation runs on its schedule — or, with an event trigger, on each of its events ([Event Triggers](#event-triggers)) — while it is **enabled, not paused, and able to run** — in every hub, preview or production (one that runs on another hub's events runs in production only: [Another Hub's Events](#another-hubs-events)). Whatever changes one of those — a push, a save in the app, the enable toggle, a publish, pause or resume — reschedules it at once, so `enabled:` in `hub.yaml` means what it says.

- **Enabled** is config: `enabled:` in `hub.yaml` or the toggle in the hub's **Automations** tab. An automation created in the app starts disabled. Disabling it cancels its next run.
- **Paused** is not config: **Pause** in the Automations tab (or `wayai automations pause <id>`) stops an automation at once, and **Resume** (`wayai automations resume <id>`) lets it run again. Publishing never changes it, so a production automation stays paused through later publishes.
- A **webhook** automation has no schedule: while it is enabled, not paused and able to run, it takes deliveries ([Webhook Triggers](#webhook-triggers)). Disabling it refuses them at once, and so does pausing one that opens tasks. One that [runs a tool of its own](#an-automation-that-runs-a-tool-of-its-own), [sends a message to whom the delivery names](#a-message-to-who-paid-asaas) or [has a conversation's agent answer it](#an-agent-that-answers-an-event), keeps what comes while it is paused, answered 200, and runs all of it, in order, once resumed: up to 1,000 waiting, past which a delivery is answered 429 for the sender to retry. What waits there also stays while the automation is unable to run, and runs once a change makes it able again. Disabling the automation drops what waits, unless it is held: then release it while it is still disabled. Deleting it runs none of it, unless a new automation goes on with its record (below).
- **Able to run** means it still passes the rules it was saved under — its agent, connection and template exist, a `run_agent` automation's agent is enabled and still a `pilot` or `pilot_specialist`, and its gate's monitor can still decide ([Gates](#gates)). One that is enabled and not paused but cannot run is skipped at each scheduled run (a webhook automation refuses each delivery instead): the Automations tab shows why, and the hub's **Status** tab shows an alert until it runs again, or is paused, disabled or fixed. Its list — a hub list or an org list — is read at each run instead: a run that finds none of that name records `list_not_found` and raises its own hub alert.
- **Run now** (on a preview hub also `wayai automations run-now <id>`, with `--inputs <file.json>` for one that takes inputs) runs the automation once, immediately, whether or not it is enabled. It is refused while the automation is paused, while a run of it is still in progress, and when it cannot run (the reason is in the refusal).
- **Production** hubs change only by publishing: there an automation is read-only in the app, except **Pause**, **Resume**, **Run now** and a webhook automation's **Rotate secret**, which need a hub admin. Publishing copies automations as written, `list` and `org_list` included, with the hub's lists beside them — an enabled one starts running on production on its own schedule, reaching the members of that list production sees — and never copies a preview's pause, next run or run history. A publish naming a hub list the preview does not hold is refused, naming the automation.
- **An automation that runs a tool of its own** ([An Automation That Runs a Tool of Its Own](#an-automation-that-runs-a-tool-of-its-own); one [with a source](#an-automation-with-a-source) waits for its approval alike) may run, for each item, a tool an [approval rule](approvals.md) holds with `mode: always`: each item's call then [waits for the rule's team](approvals.md#what-happens-to-an-automations-held-call). Any other rule on one of its tools (a limit; or one on its Source's or a look-up's tool) refuses it, on a push or a save. Apart from that, it waits on production for a hub admin to approve its version, and again after any change to its tools, their connection's address or key, its data access, its settings, its trigger type, its inputs, or the kind, answer schema or model connection of a [function](functions.md#in-an-automation) it holds (not its instructions or model; of a script or a program, its code too); a change to its name, schedule or `enabled` keeps the approval. While it waits it sends nothing: its scheduled runs are skipped, with one alert in the **Status** tab, and the approval shows how many it missed; and a webhook's deliveries are kept and answered 200, to run once it is approved — up to 1,000 waiting, past which a delivery is answered 429 for the sender to retry. **Pause** still stops it. A preview never waits. Each such automation keeps a record of what it has sent, so nothing is sent twice. The record belongs to the tool's connection and address and to the key: a rename keeps it; a change to the key, the connection or the address starts a new one (on production, when only the connection or address changed, the approval starts at going on with the record in use, so what it holds as done is not sent again; choose **Start a new record** there only when the new address is really another system, which has none of those items yet. A version that goes back to an earlier connection and address starts at that one's record instead, and what was done since, in the record in use, counts as new there); after a delete, a new automation with the same connection, address and key goes on with it for 89 days. On a preview you can start a new record to test again.
- A preview hub's automation delivers for real — to the contacts of its list that the preview hub sees: only those whose environment is `preview` or `all` ([Visibility](#visibility)).
- A preview automation whose connections — its own, or its agent's tools' — hold the same credential as production shows a warning in the Automations tab: a run from that preview reaches the same systems production does.
- Deleting an automation cancels its next run.

---

## Message Templates

WhatsApp message templates belong to a WhatsApp connection and are managed from that connection's page in the app (create, submit to Meta for approval, check status, send a test). The same templates are sent by `send_message` on WhatsApp, by a WhatsApp `run_agent` to open a conversation whose 24-hour window is closed, and by kanban follow-ups outside the 24-hour window ([kanban.md](kanban.md)).

A template is sent only once Meta has approved it, and an automation over a contact list sends it as-is: no template variables are filled in, so choose a template whose body needs none. An automation [with a source](#an-automation-with-a-source) fills them from each item or contact.

Templates are managed on the **preview** hub you publish from. Publishing and syncing copy them to production under the **same id**, so an automation's `template_id` and a follow-up's `template_whatsapp_id` name the same template on both. On production they are read-only: listed and sent, a test send included, never created, edited, submitted or deleted. A sibling or CI branch preview gets no copy: its WhatsApp connection names the same account, so a delete or an edit there would act on the template production sends. Meta approves a template once for the WhatsApp account, which the production connection shares with the preview's — so after Meta approves (or pauses) a template, check its status on the preview and **sync**, so production's copy says so. Deleting a template on the preview deletes it at Meta at once, so production's sends of it fail from then on, and the next sync removes production's copy.

**Editing a template Meta has approved sends it to Meta for review again.** Until Meta approves the edit and you check its status on the preview, WayAI sends nothing with that template from the preview:

- An automation over a contact list records each contact it would have sent it to as failed, and does not send to them once the edit is approved.
- An automation [with a source](#an-automation-with-a-source) stops at the first such send and is held. Once the template is approved, **Release** the automation on its page.
- A WhatsApp `run_agent` is stopped only for a contact whose 24-hour window is closed, since only there the template opens the conversation.

Production's copy keeps the status it had until you publish or sync, so do either only once the preview shows the edit approved: one before that stops production's sends of the template too.

---

## Limits

| Limit | Value |
|-------|-------|
| Automations per hub | 200 |
| `name` | 100 characters, unique per hub |
| `description` | 1,000 characters |
| `instructions` | 10,000 characters |
| `text` | 4,096 characters |
| `cron` | 512 characters |
| Webhook delivery body | 64 KiB |
| Webhook deliveries | 60 accepted per minute per automation |
| Webhook `header` | 64 characters |
| Hub lists per hub | 100 |
| Other hubs' automations listening to one hub's events | 100 |
| Run history | 30 days by default |

---

## Hub Lists

A hub list is one of the hub's own segments of the organization's contact book: a **filter** over the contacts' labels and scope tags, which an automation targets by `list`. It is hub config — in `hub.yaml` under `contact_lists:`, or the **Lists** sub-tab of the hub's **Automations** tab — and is copied by publish and sync like the rest of it. It holds no contacts of its own and has no pins: its members are read from the contact book at each fire.

```yaml
# hub.yaml
contact_lists:
  - id: "list-uuid"                # set by pull; never author it
    name: "lapsed-vips"            # unique per hub; lowercase letters, digits and hyphens
    description: "VIPs with no order this quarter"   # optional
    filter:
      labels: ["vip", "lapsed"]    # contact labels (lowercased); a contact needs one of them
      scope_tags: ["sao-paulo"]    # organization tag names; a contact needs one of them
```

- **Members:** a contact carrying one of the filter's labels (when it names labels) and one of its scope tags (when it names scope tags) — the org-list rule without pins. A filter must name at least one label or scope tag.
- **Never past the hub's visibility:** each fire reaches only the members the firing hub sees, by its tags and environment as they are when it fires ([Visibility](#visibility)) — an organization tag removed from the hub stops reaching the contacts scoped to it, and a preview hub never reaches a `production` contact.
- **Renaming** a list renames it in every automation that targets it, unless another list takes the old name in the same change (a swap of two names, or a new list under the old one): an automation keeps the name it states. **Deleting** a list an automation targets is refused, naming the automations; point them at another list first. In one push, a list an automation still targets is deleted after the automations are written, so its name and its place are free only on the next push.
- **Scope tags** are named by their organization tag names; an unknown name is refused. An organization tag cannot be deleted while a hub list's filter names it. If a list still names a tag the organization no longer has, pull writes the tag's id in its place. A push refuses that id and keeps the stored list, because leaving the tag out would reach more contacts; remove the id from `scope_tags` deliberately to push the list again. The app's Lists sub-tab offers the hub's own tags and those its lists already name; `hub.yaml` takes any of the organization's tags.
- Managed with `hub:write` on a preview hub; a production hub's lists change only by publishing.
- Every key not shown above is refused, at the entry level and inside `filter`. Limits: 100 lists per hub, 20 labels and 20 scope tags per filter, a 1,000-character description.

---

## The Contact Book

Contacts and the organization's lists belong to the **organization**, not to a hub. They are kept in the organization's contact book, managed in the organization's settings (**Contacts** tab) or through its API (`/api/contact-book`). They are not part of `hub.yaml`, and publishing or syncing a hub never copies them. A hub's own lists ([Hub Lists](#hub-lists)) are the exception: they are hub config, in `hub.yaml` under `contact_lists:` and copied by publish and sync — and they hold only a filter over the book, never a contact.

**Who manages it.** Organization admins, or a token holding the `contacts:write` permission over the whole organization (every hub, both environments), read and write every contact and org list. A hub admin can view the contacts their hub sees, but not which lists they are on. One exception: an agent recognizes an end user by the contact holding their WhatsApp phone, Instagram id or app account, so on an existing contact a new `phone` or `instagram_sid`, or linking an account (`PUT /api/contact-book/contacts/<contact_id>/link`), takes a person signed in to WayAI who may write the organization's data — an organization admin, never an API token (`403`). A token still creates and imports contacts with any identifier, clears one (`null`, or `DELETE …/link`), and edits every other field; to give a contact a new identifier it deletes the contact and creates it again. A person given [**Create contacts**](bases/access.md#creating-contacts-contact_create) adds one contact at a time from a team page's person picker, and nothing more: they neither read the book nor change a contact in it.

**Contacts.** A contact has a name and at least one channel identifier — `phone` (an international number, stored as E.164, e.g. `+5511999999999`), `email` or `instagram_sid` — plus optional metadata and labels. Labels are free-form and stored lowercased: at most 20 per contact, each up to 64 characters, and **never holding a comma** — the API answers `400` to a contact, an import batch or a list filter carrying one.

**Linking an account.** An admin can link a contact to a WayAI account, chosen among the accounts that already hold a hub user in one of the organization's hubs and whose hub user carries the email asked for — so a link reveals nothing about any other address. Deleting the account removes its links; the contacts stay.

### Visibility

Which hubs see a contact is chosen explicitly when it is created or imported; there is no default:

- **All hubs**, stated outright, or
- **Scope tags** — organization tags ([connections.md](connections.md#organization-tags)): a hub sees the contact if it carries one of them.

A contact also has an **environment**: `production` (the default), `preview` or `all`. A hub sees only contacts of its own environment or of `all`, so a preview hub sees only `preview` and `all` contacts.

### Org lists

An org list has a name — lowercase letters, digits and hyphens, e.g. `vip-customers` — which is what an automation's `org_list` names. Its members are:

- the contacts **pinned** to it, and
- when its filter is not empty, every contact the filter matches: one carrying one of its labels (when it names labels) and one of its scope tags (when it names scope tags).

A list with an empty filter holds only its pins. Each fire reaches the members the firing hub sees.

**Deleting or renaming a list an automation names is allowed.** The automation's next fire records `list_not_found` and raises a warning on the hub ([What Each Fire Does](#what-each-fire-does)); point the automation at another list, or delete it.

### Suppressions

A suppression stops automations from sending to one **phone**, **email address** or **Instagram id**. It belongs to the identity, not to a contact: deleting the contact leaves it in force, and it applies to any contact that holds that identity later. The book keeps no phone, address or id for it — only a keyed fingerprint, unique to the organization — so the list of suppressions shows each one's type and scope, never whose it is; a contact's page shows the suppressions held against its own identities. An email address is matched as its mailbox: letter case, a `+tag` and, for Gmail, dots do not make another address.

Each suppression has a **scope**:

| Scope | Stops |
|-------|-------|
| `marketing` | automations whose `purpose` is `marketing` |
| `all` | every automation, `operational` ones included |

Suppressions are only ever widened: suppressing an identity already held at `marketing` with `all` makes it `all`, and suppressing one held at `all` with `marketing` leaves it `all`. To narrow one, remove it and add it again.

**Who writes them.** The organization's contact-book managers, with either scope, in the Contacts tab (Suppressions, or a contact's page) or the API: `POST /api/contact-book/suppressions` with `{ organization_id, identity: { kind: phone | email | instagram, value }, scope }`; `GET /api/contact-book/suppressions?organization_id=<org_id>` to list (paged by `cursor` and `limit`, newest first); `DELETE /api/contact-book/suppressions/<suppression_id>?organization_id=<org_id>` to remove; `GET /api/contact-book/contacts/<contact_id>/suppressions?organization_id=<org_id>` for one contact's. And the person themselves: through the unsubscribe link every marketing automation email carries, which suppresses their address with `all` — no sign-in, and their mail app's unsubscribe button does the same; and through WhatsApp, which refuses a marketing message to someone who stopped the business's marketing messages — their phone is then suppressed with `marketing`, shown as a WhatsApp opt-out.

Suppressions are checked only on an automation's sends; an agent's replies in a conversation the person is having are never stopped.

### CSV import

Contacts import from a CSV file in batches of at most **500 rows**. Each batch states its visibility (required: all hubs, or scope tags), its environment, and optionally labels added to every row. In the file, a labels column separates labels with `;` or `|`, or with commas inside a quoted cell. A row whose phone, email or Instagram id another contact (or an earlier row of the same batch) already holds is not imported and is reported as a duplicate.
