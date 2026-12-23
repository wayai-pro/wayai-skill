# Approvals: holding a tool for a person's yes

An **approval rule** holds one tool of a hub until a person of a team you name says yes. The call waits, with the arguments the agent gave it; a team member approves or rejects it, and only an approved call runs. Use one for a step that is a [person's](designing-a-process.md#1-give-each-step-to-the-right-part) to decide: a refund past a limit, a payment, a message that makes a promise.

**Not available yet.** Approvals are being rolled out. Until they are on for your hub, a call a rule holds is **refused**, never run unheld, and `wayai push` and `wayai diff` say so for each rule. Write a rule only for a tool that may stop working until then.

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
    # end_turn: true            # whether the answer starts the agent's next turn; omit to let the agent's own setting decide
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

- a team with **no member**: every call the rule holds is refused until one is added;
- a tool an organization app's page may call (a base's tool, or one on an organization connection): a page's call is not held yet;
- a tool an agent may call from a list (`run_over_list`): a list that reaches it is refused for now;
- a limit no schema here can be checked against (a base's tool): a call whose value is not a number waits for approval.

## Publishing

A publish or sync copies the rules to production with the tools they hold, each naming production's own connection and team, before any tool; a sync removes a rule the preview no longer holds after the tools. A rule whose team production deleted stops the sync, naming it, so its tool never reaches production unheld.

## Without the CLI

The WayAI API reads and writes a hub's rules with the same refusals and warnings: `GET /api/setup/hubs/{hub_id}/approval-rules`, and on a preview hub `POST` (a new rule), `PUT …/approval-rules/{rule_id}` and `DELETE …/approval-rules/{rule_id}`. A rule's body names its team and connection by id (`hub_team_id`, `target_kind: connection`, `target_id`).
