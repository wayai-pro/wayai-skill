# Approvals: holding a tool for a person's yes

An **approval rule** holds one tool of a hub until a person of a team you name says yes. The call waits, with the arguments the agent gave it; a team member approves or rejects it, and only an approved call runs. Use one for a step that is a [person's](designing-a-process.md#1-give-each-step-to-the-right-part) to decide: a refund past a limit, a payment, a message that makes a promise.

## What happens to a held call

- **It waits, and nothing is sent.** The agent is told the call waits for a team's answer. The request has a deadline (`deadline_hours`).
- **A member of the rule's team decides it**, in Approvals: see [Who decides, and where](#who-decides-and-where). Never the customer whose conversation asked it.
- **Approved:** the call runs once, with the arguments it was frozen with. **Declined:** nothing runs. **Past its deadline:** it expires, and is never approved. **Closed:** a person's close of the conversation ends every request waiting in it (the close dialog counts them); the agent's own close is refused while one waits.
- **Who tells the customer how it ended.** By default, the agent that made the call, in one follow-up turn that holds the result (approved, declined or expired), billed as a turn. WayAI tells the customer in fixed, neutral words instead when the rule opts out (`end_turn: false`), when another agent holds the conversation by then, when the call's outcome is unknown and no [look-up](agents/custom-tools.md#a-look-up-of-a-lost-answer) settles it, or when the agent already had two such turns in a row. While a person holds the conversation, only the team is told. Where nothing can reach the customer (email; Instagram past its 24-hour window; WhatsApp past it, unless the agent has a `list_end_template_id`, which is sent), nobody tells them. The team gets a note in the conversation each time, and the conversation goes to the team when WayAI told it and the call was not done, when the agent already had two such turns in a row, or when nobody could tell the customer.

## What happens to a held list

A list an agent sends with [`run_list`](agents/native-tools.md#run_list), or a script hands over, whose tool a rule holds waits whole for **one approval**: nothing of it is sent until a member of the rule's team approves it, and the agent is told the list waits.

- **Which rows need it.** Under `always`, every row. Past a limit, the rows' amounts are added up in the list's order on top of the customer's sum; the row that takes it past the limit, and every row after it, need the approval, and the card shows them first. A list within the limit runs without an approval and adds all its rows to the sum as soon as it starts, so another call for the same customer while it sends is judged with them. A list refused or declined adds nothing, and an approved list adds each row it sends: never a row a person removed, or one an earlier call already did. A tool with `irreversible: true` may run over a list only this way: its list is held whole, whatever the limit.
- **Removing rows.** The person who approves it may take rows out first. A removed row is never sent, and the request records who removed it; a later list of the same row with the same values does not send it either, and its card marks that row as already settled, as it does a row an earlier call already sent. To send none, decline it.
- **Approved:** the list goes on by itself, sending each row left once, as a [list that goes on after its turn](agents/native-tools.md#run_list) does. **Declined, past its deadline or closed:** nothing is sent.
- **Its end** is told as a held call's (above): by default, the agent that sent it in one follow-up turn, with the rows done and removed counted.

## In `hub.yaml`

```yaml
approval_rules:
  - tool: refund                # the tool's name, as the agent calls it
    connection: Payments        # the connection it runs on, by name — or, for a base's tool:
    # base: 0f3c…               #   the base's id
    # toolset: finance          #   and its toolset
    team: Finance               # who approves: a team of this hub, by name
    mode: over_limit            # always | over_limit
    limit_field: amount         # over_limit only: a number in the call's arguments (a dotted path: order.total)
    limit_value: 300            # over_limit only: calls past it wait
    # deadline_hours: 24        # how long a request waits for an answer; default: the platform's (48), at most the platform's maximum (168)
    # end_turn: false           # opt out of the agent's follow-up turn: WayAI tells the customer in fixed words; omit for the turn
    # enabled: false            # keep the rule, hold nothing
    id: 2b7d…                   # set by `wayai pull`
```

- **Absent key, `[]`.** A file with no `approval_rules:` key leaves the hub's rules as they are (so an older CLI never lifts a hold). `approval_rules: []` deletes every rule. A list is the set the hub keeps.
- **One rule per tool.** An entry is matched to the stored rule holding the same tool, else to the one its `id` names (a rule moved to another tool). A refused entry never lifts a hold: every stored rule it may mean (by its `id`, or by its tool's name) stays where it is.
- **A team a rule names is kept.** `teams: []` does not delete a team a kept rule names: the push says so for that team. Point the rule at another team, or remove it, in the same push.
- **Order.** A push writes rules after the teams and connections they name and before any tool, and removes them after the tools it removes: a tool is never there unheld while its rule is on its way.

## What a push refuses

- a `team` that is not a team of this hub (or of this file's `teams:`);
- a `deadline_hours` past the platform's maximum;
- a `limit_field` the tool does not take, or one that is not a number in the tool's input;
- a tool **each person signs in to** themselves, or one on a **vendor-direct** MCP connection: WayAI never makes that call, so it cannot hold it;
- a connection whose host an agent's [code sandbox](agents/roles-and-settings.md#code-sandbox-all-llm-connectors) may reach (`sandbox_allowed_hosts`): remove the host first. The sandbox's gateway also never adds a held connection's credential to a request;
- a tool an [automation](automations.md) calls: an automation's call cannot wait for approval yet. The other way round too: a push, or a save in the app, of an automation that runs a tool of its own is refused while a rule, enabled or not, holds one of its tools.

A refused rule is not written, and the rule the hub already holds for that tool stays as it was.

## What a push warns of

- Approvals **not on for the hub** yet: every call a rule holds is refused, never run unheld, until they are;
- a team with **no member**: every call the rule holds is refused until one is added;
- a tool an organization app's page may call (a base's tool, or one on an organization connection): a page's call is not held yet;
- a limit no schema here can be checked against (a base's tool): a call whose value is not a number waits for approval.

## Who decides, and where

A member of the rule's team decides each request, in **Approvals** in the WayAI web app and in the mobile app (from its Support tab): the card shows the tool and its arguments exactly as they were held, and the deadline. A person who asked for the call does not decide it, nor does one who joined the team after it was asked. Approving a call takes a two-step verification code where the person or their organization has two-step verification on. A team member who has not opened a request is emailed about it, and pushed on a phone whose app opens the card; each is reminded once before its deadline.

## Publishing

A publish or sync copies the rules to production with the tools they hold, each naming production's own connection and team, before any tool; a sync removes a rule the preview no longer holds after the tools. A rule whose team production deleted stops the sync, naming it, so its tool never reaches production unheld.

## Without the CLI

The WayAI API reads and writes a hub's rules with the same refusals and warnings: `GET /api/setup/hubs/{hub_id}/approval-rules`, and on a preview hub `POST` (a new rule), `PUT …/approval-rules/{rule_id}` and `DELETE …/approval-rules/{rule_id}`. A rule's body names its team and connection by id (`hub_team_id`, `target_kind: connection`, `target_id`).

## Asking a team a question

A question asks a team of the hub something and brings its answer back. Its answer is **information, never an approval of a call**: anything that must not run without a person's yes is a held tool (above). The same team members answer it, where and as they decide a held call ([Who decides, and where](#who-decides-and-where)), with no two-step code.

- **The agent asks**, with the native tool [`ask_team`](agents/native-tools.md#ask_team): you name the team and may fix its answers and its deadline; the agent writes the question. Its answer, or its deadline passing, gives the agent that asked one turn while it still holds the conversation, unless the tool opts out (`end_turn: false`).
- **A support user asks** from a Support conversation (**Ask for approval**): they write the question, pick the team, and either fix the answers as Approve and Decline, give up to six of their own, or let the team write one. A member who asked answers it only as any member of the team may. A team no one could answer (its only members are the conversation's customer, are disabled, or joined after it was asked) is refused, and nothing is asked.
- **The answer comes back** as a team note in the conversation (never part of the agent's history); an agent that asked reads it with `ask_team`, and is never told of a team member's question. A waiting question keeps no close off: closing the conversation ends it. An evaluation's run asks nothing.
