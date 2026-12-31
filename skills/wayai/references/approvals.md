# Approvals: holding a tool for a person's yes

An **approval rule** holds one tool of a hub until a person of a team you name says yes (or, with [`steps:`](#steps-more-than-one-approval-or-more-than-one-team), as many people of each team as you name, step after step). The call waits, with the arguments the agent gave it; a team member approves or rejects it, and only an approved call runs. Use one for a step that is a [person's](designing-a-process.md#1-give-each-step-to-the-right-part) to decide: a refund past a limit, a payment, a message that makes a promise.

## What happens to a held call

- **In a [script](automations.md#script-steps) no call waits.** A rule on a tool in a script's `calls` pauses the automation until the rule is gone or the call is a Step of its own.
- **It waits, and nothing is sent.** The agent is told the call waits for a team's answer. The request has a deadline (`deadline_hours`).
- **A member of the rule's team decides it** (with [`steps:`](#steps-more-than-one-approval-or-more-than-one-team), each step's teams in turn, as many approvals as each counts), in Approvals: see [Who decides, and where](#who-decides-and-where). Never the end user whose conversation asked it.
- **Approved:** the call runs once, with the arguments it was frozen with. **Declined:** nothing runs. **Past its deadline:** it expires, and is never approved. **Closed:** a person's close of the conversation ends every request waiting in it (the close dialog counts them); the agent's own close is refused while one waits.
- **Who tells the end user how it ended.** By default, the agent that made the call, in one follow-up turn that holds the result (approved, declined or expired), billed as a turn. WayAI tells the end user in fixed, neutral words instead when the rule opts out (`end_turn: false`), when another agent holds the conversation by then, when the call's outcome is unknown and no [look-up](agents/custom-tools.md#a-look-up-of-a-lost-answer) settles it, or when the agent already had two such turns in a row. While a person holds the conversation, only the team is told. Where nothing can reach the end user (email; Instagram past its 24-hour window; WhatsApp past it, unless the agent has a `list_end_template_id`, which is sent), nobody tells them. The team gets a note in the conversation each time, and the conversation goes to the team when WayAI told it and the call was not done, when the agent already had two such turns in a row, or when nobody could tell the end user.

## What happens to a page's held call

A call a hub's own [page](pages.md) makes, of a tool a rule holds, waits for the same teams, in the same place. Where WayAI turns this off for the hub, it is refused, and nothing is sent.

- **It waits, and nothing is sent.** The page is answered an error that says so (`APPROVAL_HELD`), never a result, and hears later how the call ended: [When a Call Waits for Approval](pages.md#when-a-call-waits-for-approval). Its request names the person who used the page as who asked.
- **Approved:** WayAI sends it once, as that person, with the arguments it was held with, whether or not the page is still open. It is not sent if by then the person could no longer make it, or the page, its tool, the connection or the rule changed.
- **Who decides.** A **team page**'s viewer who is on the rule's team may approve their own call, with their two-step verification code where they have one: the request then says it was confirmed by the person who asked. A **user page**'s end user never decides theirs.
- **Where it waits.** A team page opened from a conversation waits in that conversation: closing it ends the request, as an agent's. Any other waits in the hub alone.
- **No note to the agent.** The tool's `notify` note is written only for a call answered at the press, so the conversation's agent is not told of one sent after an approval.
- **A limit** (`over_limit`) keeps no sum for a page's calls: each call of the tool waits.
- **Never waits:** a call with the person's own account ([Each Person's Own Account](pages.md#each-persons-own-account)), a file the page reads, a call from `wayai page check` and one from an API token are refused where a rule holds the tool. An [app](pages.md#apps)'s page is not held yet; on a Postgres base it is [refused](pages.md#a-page-over-a-postgres-base).

## What happens to an automation's held call

A rule that holds every call (`mode: always`) may hold a tool an [automation](automations.md#an-automation-that-runs-a-tool-of-its-own) runs **for each item**: its Step's tool, or a later Step's. The items' calls wait. Where WayAI turns this off for the hub, the automation is **paused**, never run unheld: a push writes the rule and warns that the automation does not run. Where it is on for previews only, the preview's calls wait and production's automation is paused.

- **It waits, and nothing is sent.** A run asks one approval for all the items it holds at one Step under one rule, as one list, and ends: the items show **Waiting for an approval** in the automation's record, and **Held for an approval** in that run. The run bills none of their wait. Later runs leave them out, and go on with other items.
- **Who decides:** the rule's teams, in Approvals, as for a held list, where they may take rows out first. The request names the automation. Whoever started the run by hand, whoever an agent's start was for, and whoever decided an earlier Step of an item never decide it: with one person on the rule's team, a run that person starts by hand has its calls refused.
- **Approved:** one new run sends each call left, once, with the arguments it was held with, and each item goes on through its next Steps. If the automation, its tools or the rule changed after the calls were held, or the approval is too old when that run can start, nothing is sent on it: the calls are asked for once more, as they are then. A new `deadline_hours` alone is no such change: a request already waiting stays, with the deadline it was asked with.
- **Declined, taken out, or past its deadline:** the item is **refused** at that Step, not sent, and goes to the team its `hand_off` names, as any refused item of its first Step does. In an automation with `routes` it goes to no team: it stays on the automation's page (see [Sending items to another hub](automations.md#sending-items-to-another-hub-routes)). Only **Run open items again** asks for it again.
- **An item left unknown** by an earlier run is not held: it stays unknown until its look-up or a person settles it, unless its tool is safe to repeat.
- **A team with no one who may decide** refuses each call, unsent, with an alert in the hub's **Status** tab.
- **On a personal hub** only its owner decides, and never on a run they started by hand: a scheduled or received run's calls can be approved, theirs are refused.

## What happens to a held list

A list an agent sends with [`run_list`](agents/native-tools.md#run_list), or a script hands over, whose tool a rule holds waits whole for **one approval** (with `steps:`, every step's): nothing of it is sent until the rule's team approves it, and the agent is told the list waits.

- **Which rows need it.** Under `always`, every row. Past a limit, the rows' amounts are added up in the list's order on top of the end user's sum; the row that takes it past the limit, and every row after it, need the approval, and the card shows them first. A list within the limit runs without an approval and adds all its rows to the sum as soon as it starts, so another call for the same end user while it sends is judged with them. A list refused or declined adds nothing, and an approved list adds each row it sends: never a row a person removed, or one an earlier call already did. A tool with `irreversible: true` may run over a list only this way: its list is held whole, whatever the limit.
- **Removing rows.** A person who approves it (with `steps:`, at any step) may take rows out first. A removed row is never sent, and the request records who removed it; a later list of the same row with the same values does not send it either, and its card marks that row as already settled, as it does a row an earlier call already sent. To send none, decline it.
- **Approved:** the list goes on by itself, sending each row left once, as a [list that goes on after its turn](agents/native-tools.md#run_list) does. **Declined, past its deadline or closed:** nothing is sent.
- **Its end** is told as a held call's (above): by default, the agent that sent it in one follow-up turn, with the rows done and removed counted.

## In `hub.yaml`

```yaml
approval_rules:
  - tool: refund                # the tool's name, as the agent calls it
    connection: Payments        # the connection it runs on, by name — or, for a base's tool:
    # base: sales--dev          #   the base's id
    # toolset: tools            #   and its toolset: a Postgres base's is always `tools`
    team: Finance               # who approves: a team of this hub, by name — or `steps:` (below), not both
    mode: over_limit            # always | over_limit
    limit_field: amount         # over_limit only: a number in the call's arguments (a dotted path: order.total)
    limit_value: 300            # over_limit only: calls past it wait
    # deadline_hours: 24        # how long a request waits for an answer; default: the platform's (48), at most the platform's maximum (168)
    # end_turn: false           # opt out of the agent's follow-up turn: WayAI tells the end user in fixed words; omit for the turn
    # enabled: false            # keep the rule, hold nothing
    id: 2b7d…                   # set by `wayai pull`
```

### Steps: more than one approval, or more than one team

Instead of `team:`, `steps:` names who decides, in order. Each step names one to four teams that decide at once, each with how many of its members must approve (`count`, 1 to 5; 1 when left out). A step ends when every team in it has its approvals; the call runs after the last step.

```yaml
    steps:                                  # instead of team:
      - teams: [{ team: Support }]          # step 1: one person of Support
      - teams: [{ team: Finance, count: 2 }]  # step 2: two people of Finance
    # four-eyes on one team:  steps: [{ teams: [{ team: Finance, count: 2 }] }]
```

- At most 4 steps, 4 teams a step, and 10 approvals in all. A team is named once a step and may come back in a later one.
- **A person counts once in a request**, across its steps too: someone on Support and Finance who approves at step 1 is not counted again at step 2. A person who asked for the call never decides it.
- A decline by any member of a team at the current step ends the request: nothing runs.
- One step of one team counting 1 is `team:`: a pull writes `team:` for it.
- **Where WayAI turns approvals in steps off** for the hub, a push (and a save in the API) that adds, changes or removes a rule's steps is refused, saying so, and nothing of that rule is written; a rule of one team, and a card, still go. A publish or sync that would add, change or remove a rule's steps where they are off is refused before anything is written (`approval_steps_not_open`).

### The card: what the person deciding reads

`card:` sets how a held call's card reads in Approvals. Every slot is optional; without a card, the card shows the tool and its arguments as before.

```yaml
    card:
      title: "Refund of order {order_id}"   # the request's title in lists and on the card
      fields:                               # labeled lines, in this order
        - { argument: order_id, label: Order }
        - { argument: amount, label: Amount, format: { currency: BRL } }
        - { argument: delivery.date, label: Delivery, format: date }
      context: [customer_name, channel, subject]   # the conversation's facts, as labeled lines
      note: "Check the address in the ERP before approving."
```

- **`title`** (up to 120 characters) names call arguments as `{argument}` (a dotted path for a nested one; `{{` writes a brace). It may name only numbers, booleans, and strings the tool's input bounds: an enum, a pattern (one valid as a Unicode regular expression), a `date`, `date-time`, `time`, `uuid` or `email` format, or, for a string with no other `format`, a `maxLength` of 60 or less. A free-text string is the agent's words: show it in a labeled field instead. A title rendered blank, or reading like WayAI's own ("A call of …"), falls back to WayAI's title.
- **`fields`** (up to 12, each label up to 60 characters) show arguments by label; `format` is `date`, `{ currency: <ISO 4217 code> }` or `{ unit: <unit> }`, and applies only to a value of that kind (a number for a currency or unit, an ISO date string for a date): anything else is shown as it is, never rounded. Every argument no field labels is still shown, under "Other arguments", and the exact values are a tap away.
- **`context`** shows the end user's name, the channel and the conversation's subject as they were when the call was held: the rule's approver teams see exactly these, and no other part of the conversation.
- **`note`** (up to 280 characters) is a fixed line for the person deciding.
- The card is taken where the rule is written; no switch gates it. An automation's held items show it too, its title once per item.

- **Absent key, `[]`.** A file with no `approval_rules:` key leaves the hub's rules as they are (so an older CLI never lifts a hold). `approval_rules: []` deletes every rule. A list is the set the hub keeps.
- **One rule per tool.** An entry is matched to the stored rule holding the same tool, else to the one its `id` names (a rule moved to another tool). A refused entry never lifts a hold: every stored rule it may mean (by its `id`, or by its tool's name) stays where it is.
- **A team a rule names is kept.** `teams: []` does not delete a team a kept rule names: the push says so for that team. Point the rule at another team, or remove it, in the same push.
- **A base a rule names is not left.** A connection is not moved to another base or toolset, unbound or removed while a rule names what it leaves and no other connection of the hub reaches it: the rule would hold nothing, and the call would run with nobody asked. A push, a save in the app, a publish and an organization connection's change are each refused, naming the rule. Change the connection and the rule's `base:` in the same push, or add a rule for the new base first.
- **Order.** A push writes rules after the teams and connections they name and before any tool, and removes them after the tools it removes: a tool is never there unheld while its rule is on its way.

## What a push refuses

- a `team`, or a team in `steps:`, that is not a team of this hub (or of this file's `teams:`); both `team:` and `steps:`, or neither;
- steps past their limits (above), or a team twice in one step; steps added, changed or removed while approvals in steps are off for the hub;
- a card's title that names an argument the tool does not take, a free-text string, an object or a list, or that starts like WayAI's own title ("A call of …", "A list of …"); a field naming an argument the tool does not take; for a base's tool, any argument (its input is the base's); a hidden or control character (a direction override, a zero-width space) in any of the card's texts;
- a `deadline_hours` past the platform's maximum;
- a rule that names a [function that calls tools](functions.md#a-function-that-calls-tools) or a [program](functions.md#a-program), which never waits: put the rule on the tool it calls. A publish refuses one too;
- a `limit_field` the tool does not take, or one that is not a number in the tool's input;
- a tool **each person signs in to** themselves, or one on a **vendor-direct** MCP connection: WayAI never makes that call, so it cannot hold it;
- a connection whose host an agent's [code sandbox](agents/roles-and-settings.md#code-sandbox-all-llm-connectors) may reach (`sandbox_allowed_hosts`): remove the host first. The sandbox's gateway also never adds a held connection's credential to a request;
- a rule on a tool an [automation](automations.md) reads its items from (its Source's) or looks a lost answer up with, enabled or not: those calls never wait. And a limit (`over_limit`) on a tool it runs for each item: only `always` holds an automation's call ([above](#what-happens-to-an-automations-held-call)). The other way round too: a push, or a save in the app, of an automation is refused while a rule of the hub holds one of its tools so.

A refused rule is not written, and the rule the hub already holds for that tool stays as it was.

## What a push warns of

- Approvals **not on for the hub** yet: every call a rule holds is refused, never run unheld, until they are;
- a team with **no member**: every call the rule holds is refused until one is added;
- an automation that runs the held tool for each item, where its calls cannot wait on this hub now: it does not run until they can, or the rule is gone;
- the same on a personal hub, whose owner alone decides, and never on a run they started by hand;
- a tool an organization app's page may call (a base's tool, or one on an organization connection): a page's call is not held yet. On a Postgres base there is no such warning: a page of an app that declares this hub is refused the tool ([A page over a Postgres base](pages.md#a-page-over-a-postgres-base));
- a limit no schema here can be checked against (a base's tool): a call whose value is not a number waits for approval;
- a tool its connection does not have here: the rule holds no call until the connection has it. A warning, not a refusal, so a push that adds an MCP connection does not wait for its tool list to sync;
- a team in `steps:` with no member, one that counts more approvals than it has members, or steps no set of the hub's people could fill, a person counting once: every call the rule holds is refused until they can;
- a card field's `format` the argument's type does not take: its value is shown as it is;
- a card argument the stored rule already names that the tool no longer takes: kept, so a pulled file always pushes, and shown as "—".

## Who decides, and where

A member of the rule's team decides each request (with `steps:`, the teams of the step it is at, until every step has its approvals), in **Approvals** in the WayAI web app and in the mobile app (from its Support tab): the card shows the tool and its arguments exactly as they were held (under the rule's `card:` where it has one), and the deadline. A person who asked for the call does not decide it (but for [a team page's own viewer](#what-happens-to-a-pages-held-call)), nor does one who joined the team after it was asked. Approving a call takes a two-step verification code where the person or their organization has two-step verification on. A team member who has not opened a request is emailed about it, and pushed on a phone whose app opens the card; each is reminded once before its deadline.

## Publishing

A publish or sync copies the rules to production with the tools they hold, each naming production's own connection and teams (its steps' too) and keeping its card, before any tool; a sync removes a rule the preview no longer holds after the tools. A rule whose team production deleted stops the sync, naming it, so its tool never reaches production unheld.

A rule on a base's tool names the preview's base, and holds the tool in production too. There, a tool the hub reaches through an organization connection is held by a rule on **any** base whose toolset and tool have the same names. So where two of your bases share both names, a rule on one also holds the other's in production, and no push warns of it: give the tools different names to keep them apart.

## Without the CLI

The WayAI API reads and writes a hub's rules with the same refusals and warnings: `GET /api/setup/hubs/{hub_id}/approval-rules`, and on a preview hub `POST` (a new rule), `PUT …/approval-rules/{rule_id}` and `DELETE …/approval-rules/{rule_id}`. A rule's body names its team and connection by id (`hub_team_id`, `target_kind: connection`, `target_id`); its `steps` name each team by id (`{ teams: [{ hub_team_id, count }] }`), with `hub_team_id` the smallest id among the first step's teams, and its `card` is as in `hub.yaml`.

## Asking a team a question

A question asks a team of the hub something and brings its answer back. Its answer is **information, never an approval of a call**: anything that must not run without a person's yes is a held tool (above). The same team members answer it, where and as they decide a held call ([Who decides, and where](#who-decides-and-where)), with no two-step code.

- **The agent asks**, with the native tool [`ask_team`](agents/native-tools.md#ask_team): you name the team and may fix its answers and its deadline; the agent writes the question. Its answer, or its deadline passing, gives the agent that asked one turn while it still holds the conversation, unless the tool opts out (`end_turn: false`).
- **A support user asks** from a Support conversation (**Ask for approval**): where the hub has [approval types](#approval-types-what-a-support-user-may-ask-for), they pick one and write the question, and its team and answers are the type's; on a hub with none, they write the question, pick the team, and either fix the answers as Approve and Decline, give up to six of their own, or let the team write one. A member who asked answers it only as any member of the team may. A team no one could answer (its only members are the conversation's end user, are disabled, or joined after it was asked) is refused, and nothing is asked.
- **The answer comes back** as a team note in the conversation (never part of the agent's history); an agent that asked reads it with `ask_team`, and is never told of a team member's question. A waiting question keeps no close off: closing the conversation ends it. An evaluation's run asks nothing.

### Approval types: what a support user may ask for

An **approval type** is one kind of approval a person of your team may ask for: its name, who decides, and its fixed answers. Once a hub has one, **Ask for approval** offers only the hub's types, unless `free_form_asks: true`. The person picks the type and writes the question; they cannot change who decides or the answers. The type's name shows on the request in Approvals.

```yaml
approval_types:
  - name: Refund over 300       # up to 60 characters, one type per name
    team: Finance               # who decides: a team of this hub, by name — or `steps:`, not both
  - name: Contract change
    steps:                      # as an approval rule's steps (above)
      - teams: [{ team: Legal }]
      - teams: [{ team: Directors, count: 2 }]
  - name: Shipping choice
    team: Logistics
    answers: [Express, Standard]  # two to six; left out: Approve and Decline, in the asker's language
free_form_asks: true            # also allow asking without a type; no effect on a hub with none
```

- **Absent key, `[]`.** A file with no `approval_types:` key leaves the hub's types as they are; `approval_types: []` deletes them all; a list is the set the hub keeps (up to 50). An absent `free_form_asks:` leaves the setting as it is.
- **Which type an entry is:** the stored one of the same name (upper and lower case alike), else the one its `id` (set by `wayai pull`) names, which renames it. Questions already asked keep their type's name, team and answers.
- **Steps go with Approve and Decline.** A type decided by more than one approval takes no `answers:`. Steps are refused while approvals in steps are off for the hub, as a rule's are.
- **A team a type names is not deleted**, by a push or in the console, until the type names another team or is deleted.
- **A publish or sync copies the types** and the setting to production, each type with production's own teams.
- **`ask_team` names no type:** an agent's question keeps the team and answers its tool states.
- The console has the same editor, in the hub's **Approvals** tab, and the API the same routes: `GET /api/setup/hubs/{hub_id}/approval-types`, and on a preview hub `POST`, `PUT …/approval-types/{type_id}` and `DELETE …/approval-types/{type_id}`, a body being `{ type_name, hub_team_id, answers, steps }`, with `answers: null` for Approve and Decline.
