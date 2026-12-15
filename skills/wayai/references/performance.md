# Performance: a hub's agent

Performance belongs to an organization: its areas, each area's plans (objectives, key results and
initiatives) and indicators. People work them in the web and mobile apps. A production task hub's
agent can work them too, with the native **`performance`** tool ([native
tools](agents/native-tools.md#performance)): read the plans and indicators the organization gave
its hub, check in on key results and enter indicator values. It is how a number another system
holds reaches a plan without a person typing it, and how a weekly reminder of overdue check-ins
gets written.

| Task | Where |
|------|-------|
| Let a hub's agent reach an area | The agent's `performance_areas` setting, in the preview hub, then publish ([Setup](#setup)) |
| Give the hub a plan or an indicator | The plan's or indicator's access settings in the web app, by an admin of it ([Setup](#setup)) |
| Record a number from another system, or remind owners of overdue check-ins, every week | A `schedule` or `webhook` automation in that task hub ([A weekly check-in nudge](#a-weekly-check-in-nudge)) |

## Setup

1. **The agent.** In the preview of a **task hub**, a `pilot` or `pilot_specialist` holds
   `performance` under `tools.native`, and lists the areas it reaches in its settings, by id (the
   id after the organization's in the area's web address, `/performance/<org_id>/<area_id>`), at
   most 5:

   ```yaml
   # agents/performance-agent.yaml
   settings:
     model: claude-sonnet-5-5
     performance_areas: ["<area_id>"]
   tools:
     native: [performance]
     delegation:
       - type: team
         tool: transfer_to_team
         target: Team Leads
   ```

   `wayai push`, then publish the hub (`wayai publish`): the tool reads the setting of the
   published hub's agent, never the preview's. A call naming an area the setting does not list is
   refused, and so is every call while it lists none.
2. **The plan or indicator.** An admin of it gives the **production** hub access in the web app,
   under **Hubs** on the plan's Access panel or the indicator's Access tab: on a plan, the key
   results the hub may check in on (none: it only reads); on an indicator, whether it may enter
   values (off: it only reads). Each hub is saved on its own. Only a production hub of the
   organization whose agents list the item's area can be given access; a preview hub, or a hub
   whose agents do not list the area, is refused. Taking the hub off is always allowed. Deleting
   the hub takes it off every plan and indicator.

## What the tool may do

- It runs only in a production task an automation of trigger `schedule` or `webhook` and target
  `none` opened, holding no team message and no consult thread, never in an eval run: **no
  person's message reaches the tool's turn**, so no customer can steer it. Text inside a webhook
  body or another tool's result still reaches the model: the tool records only what the plan's or
  indicator's grant allows.
- It reads a plan's objectives, key results (each with its owner's name, current value, status,
  next due check-in and whether it is overdue) and initiatives, and an indicator's recent values
  and open alert. It never reads a plan's discussion, access list or other hubs.
- A check-in carries a value or `done`, an optional date it was true on, and a note of at most 280
  characters; it never sets a status by hand. At most 20 per call, on the key results its grant
  names. Indicator values: at most 50 per call, each with an optional note of at most 280
  characters, on the indicators it may enter. A value that moves an indicator past its rule starts
  an alert, pushed to the indicator's owner and watchers as a person's entry is.
- Its check-ins and entries carry the hub, agent and task as their author in the plan's or
  indicator's history; only a person corrects or voids them. A call WayAI runs again after an
  interruption records nothing twice.

**Billing.** A tool call inside the automation's turn, billed as that turn is; the tool has no
meter of its own.

## A weekly check-in nudge

A `schedule` automation opens one task a week; its agent reads the plans its hub reaches and puts
the overdue check-ins in front of the people who owe them:

```yaml
# hub.yaml of the production task hub's preview
automations:
  - name: "Weekly check-in nudge"
    enabled: true
    trigger: { type: schedule, cron: "0 9 * * 1", timezone: "America/Sao_Paulo" }
    target: { type: none }
    action:
      type: run_agent
      agent: "Performance Agent"
      instructions: >-
        With the performance tool, list the plans this hub reaches and read each one. Write the
        key results whose check-in is overdue, grouped by owner, with each one's plan, title and
        next due date. Then hand the list to the team with transfer_to_team.
```

The list leaves the task the way the hub's other tools send it: `transfer_to_team` puts it in front
of the hub's team, and a [custom tool](agents/custom-tools.md) can post it to the team's chat or
send it by email. The tool itself sends no message. Once a person writes into the task, the tool
refuses there: the automation's next task starts clean.

**Entering a number.** The same pattern records a number: a `webhook` automation whose delivery
carries the week's figure, or a `schedule` automation whose agent reads it with another tool,
instructs the agent to read the indicator first, enter the value with a note naming its source
(`enter_values`), and never repeat an entry it already made in the task.
