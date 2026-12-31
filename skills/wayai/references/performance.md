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
| Have a base compute an indicator's values from its records | The indicator's **Values** tab in the web app, by an admin of it who may also write the whole organization ([An indicator computed by a base](#an-indicator-computed-by-a-base)) |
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
   values (off: it only reads), or, on one [a base computes](#an-indicator-computed-by-a-base),
   whether it may read its values. Each hub is saved on its own. Only a production hub of the
   organization whose agents list the item's area can be given access; a preview hub, or a hub
   whose agents do not list the area, is refused. Taking the hub off is always allowed. Deleting
   the hub takes it off every plan and indicator.

## What the tool may do

- It runs only in a production task an automation of trigger `schedule` or `webhook` and target
  `none` opened for no named person (`for`), holding no team message and no consult thread, never in an eval run: **no
  person's message reaches the tool's turn**, so no end user can steer it. Text inside a webhook
  body or another tool's result still reaches the model: the tool records only what the plan's or
  indicator's grant allows.
- It reads a plan's objectives, key results (each with its owner's name, current value, status,
  next due check-in and whether it is overdue) and initiatives, and an indicator's recent values
  and open alert. Of an indicator a base computes it reads the definition, status and open
  alert, but no value until **May read its values** is on for the hub; then the totals of its
  closed periods, never its slices. It never reads a plan's discussion, access list or other hubs.
- A check-in carries a value or `done`, an optional date it was true on, and a note of at most 280
  characters; it never sets a status by hand. At most 20 per call, on the key results its grant
  names. Indicator values: at most 50 per call, each with an optional note of at most 280
  characters, on the indicators it may enter, never one a base computes. A value that moves an indicator past its rule starts
  an alert, pushed to the indicator's owner and watchers as a person's entry is.
- Its check-ins and entries carry the hub, agent and task as their author in the plan's or
  indicator's history; only a person corrects or voids them. A call WayAI runs again after an
  interruption records nothing twice.

**Billing.** A tool call inside the automation's turn, billed as that turn is; the tool has no
meter of its own.

## An indicator computed by a base

A production base of the [earlier form](bases/README.md#a-base-of-the-earlier-form) can compute an indicator's values from its
records. A Postgres base can't yet: enter its values by hand. People connect it in the web app; no file, command or assistant does. What the base computes,
what it costs and what stops it: [bases/indicators.md](bases/indicators.md).

On the indicator's **Values** tab, **Connect to a base**. It takes an admin of the indicator who may
also write the whole organization (with their two-step code where asked), on an indicator holding no
entered value. Declare the dimensions to split by first, in its definition. Then choose the base and
record type, the measure, the date that places each record in a period, the conditions records must
meet, and a field for each dimension (none: the series is not split by it). **Preview** shows the last
6 periods' totals before connecting; it runs only when pressed, and each is one base operation.

While connected, nobody enters values, and the unit, cadence and time zone are locked. A dimension
the base splits by can be removed once the source sets it to **Not split**, or after **Disconnect**.

Each closed period's total is kept, and its alerts checked, only while the indicator is active and has
a target or an alert rule. Without them the chart still reads the base, but no new value reaches a hub,
and the app does not report a source that stopped working.

| What the app shows | What to do |
|--------------------|------------|
| The base cannot compute this source, with a list | Change each field listed: missing, or of a type the measure or the date does not take. A field serves one dimension only |
| Fields with an access rule | Confirm each one, so everyone who sees the indicator sees those figures, or stop slicing and filtering by it |
| The base refused this | Read its reason; a plan without bases, or used-up base operations, is fixed in the organization's billing |
| The base is waking up, or too many requests | Try again in about 30 seconds, or in a minute |
| **Source unavailable** | The Values tab says why. Past values stay and nothing new is counted until an admin presses **Connect again**, with a source that works, or **Disconnect**. Where the base refuses only for now, counting resumes on its own once the plan or usage is fixed, on an indicator whose totals are kept (above) |

**Change source** to a different one removes the values kept from the last; the same source connected
again keeps them. **Disconnect** removes them, and people enter the values from then on.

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
