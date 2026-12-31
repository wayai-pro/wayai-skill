# Designing a process

Read this before creating or reshaping a hub that runs a **process**: work with rules, steps and an end, such as filing expenses, checking orders or registering suppliers. One long prompt that asks a model to do everything will look right in a demo and lose work in use. Split the process first, then write files.

**When not to use this:** a simple conversation (questions, support, booking one slot), or work that is mostly negotiation. Good [instructions](agents/prompt-principles.md) and a few [well-shaped tools](agents/tool-principles.md) are enough there.

**The principle: automation, then agent, then person.** Give each step to the lowest level that can do it **and prove the result**.

1. **Automation:** whatever a rule can decide or a script can do. No model types it, counts it or judges it.
2. **Agent:** what the rules don't cover: reading free text, an exception, a choice that needs context.
3. **Person:** what the agent can't settle or isn't allowed to decide.

Only the items that need it go up. If 3 of 300 orders are unclear, a person sees those 3, with the facts and the question, not the whole list. Items that must be saved together go up together, as in the [worked example](#worked-example-expense-reports).

This is for task hubs. In a chat hub an end user is waiting for an answer, so it is agent, then person. Even there, an exact step goes to a script or a base's tool, and an automation can send a scheduled message with no agent.

In a task hub an [automation](automations.md) starts the work, and a [gate](automations.md#gates) can stop a run that isn't needed. When the same exact call is made for each item of a list, the automation can make it itself, with no agent: it reads the items from a tool or a webhook's delivery, calls its own tool once for each (a web tool, or a base's tool that writes the item to a base), or several tools in order, each a Step that an item passes only once the one before is proven ([More than one Step](automations.md#more-than-one-step)), counts the outcomes, and leaves what is left as open items for a person, or, with `hand_off`, sends each to a task of the team it names, shown `handed_off`, never done when it opens, and done when it closes (`unknown` if it is still open after 30 days) ([An Automation That Runs a Tool of Its Own](automations.md#an-automation-that-runs-a-tool-of-its-own)). Work that needs judgment on each item still runs inside an agent's task, with its exact steps (a script, a base's tool, a [list run](#many-items-a-list-run)) done by the platform: keep the agent's own part small, report the numbers the platform gives, and hand over what is left.

## 1. Give each step to the right part

Write the process as numbered steps in plain words, from what starts it to what counts as done. Then give each step one owner:

| The step is | Give it to |
|---|---|
| An exact rule (limits, dates, totals, formats, duplicates) | Over a file: a **script** in a [skill](skills.md), run in the [code sandbox](agents/native-tools.md#code-sandbox-tools). Over saved records: a [tool of the base](bases/postgres-bases.md#writing-tools), which is one SQL function. On every record, whoever writes it: a rule of its table (`check`, `unique`, `references`) |
| A choice between fixed options | Before an automation runs: a [gate](automations.md#gates) on a decisions model. On an end user's message: a `user_message` [monitor](agents/roles-and-settings.md) on one. Inside the agent's work: the agent, through a field with an `enum`, so no other answer can be saved. For many items: a decision [function over a list](functions.md#over-a-list) |
| Reading or writing free text | The agent's model. For many items: an llm [function over a list](functions.md#over-a-list) |
| An exception the rules don't cover | The agent, with instructions for the cases you know |
| Risk or doubt (money, law, a promise, an unclear case) | A person: `transfer_to_team`, with the facts and the question. For one tool's call (a refund past a limit, a payment), an [approval rule](approvals.md) holds the call itself until a team member says yes (or, with its `steps:`, every step's teams) |

**Keep the script where its agent can run it.** A sandbox that agents share has only the skills all of them have: link the skill to each, or set [`sandbox_scope: agent`](agents/roles-and-settings.md#code-sandbox-all-llm-connectors) on its agent. `wayai push` warns when a skill with a script (a file under its `scripts/` folder) is left out.

**Never leave to a model:** arithmetic, counting, and the claim that everything was saved. In a test where agents typed 300 records one by one, some finished runs lost records, and every one of those still reported "300 saved, 0 missing".

## 2. Prove the result

1. A script counts and totals the **input**, and prints both.
2. The base's tool counts and totals what the base **holds** after it saved, compares that with the script's two numbers, and raises when they differ. One call is one transaction, so then nothing of it is saved.
3. The agent may say "done" only with that tool's answer, and quotes its numbers.

The reply, the board status and the agent's own count are claims; the comparison is the proof. It proves only what it compares, so compare the ids and totals that matter: a name copied wrong still passes a count.

**How many items one task suits.** A tool with a `list` argument saves many records in one call, all or none: the [worked example](#worked-example-expense-reports) does. The agent writes that list itself, so plan for tens of lines, and prove the count whatever the number. A tool that saves one record is called once per item: several calls in a round, for at most 50 rounds a turn ([`max_tool_rounds`](agents/roles-and-settings.md#tool-rounds-per-turn-all-llm-connectors), 10 by default, 25 for an agent offered `run_script` on a hub where scripts run). For more:
- **A list run**, when a script can write every call: [below](#many-items-a-list-run).
- **One task per item**: read when the run starts, by an [automation with a source](automations.md#an-automation-with-a-source), or, when the source can send items apart, a [webhook trigger](automations.md#webhook-triggers), or the [API channel](connections.md#api-channel) with an `external_ref` per item.
- **No agent**, for a large list that needs no judgment: an [automation that runs a tool of its own](automations.md#an-automation-that-runs-a-tool-of-its-own), once per item.

### Many items: a list run

When the script can write each call's arguments, let the platform send them: the script writes one row per item to a file in the sandbox, and the agent calls [`run_list`](agents/native-tools.md#run_list) with the tool, the file, the field that names each item, and the count the script printed. Up to 300 rows a list and 900 a turn. The whole list is checked before the first row goes, rows already saved by this conversation are not sent again, and the answer counts the rows, so the model types no call and counts nothing.

1. **Open the tool to lists:** `run_over_list: true` on that tool (a [custom tool](agents/custom-tools.md) or an [MCP tool](agents/native-tools.md#mcp-tools)), only one that is safe to call many times in a row. For a choice or a reading on each item, the tool can be a decision or llm function the agent was given with `run_over_list: true` in `tools.functions`: each row asks it once ([Over a list](functions.md#over-a-list)). A tool marked `irreversible: true` runs over a list only while an [approval rule](approvals.md#what-happens-to-a-held-list) holds it, the whole list waiting for one person's yes (with the rule's `steps:`, every step's).
2. **Set the pace** below the other system's limit: its connection's [`calls_per_minute`](connections.md#rest-api), 60 when unset. At 60, 300 rows take five minutes, which must fit in the turn.
3. **Key each row** by the item's stable id (step 3 below), never a line number.
4. **Prove the result** as above: the answer says what the tool accepted, not what was saved. **In a talk with a person, a tool of a Postgres base runs over a list only within its turn:** rows left for after the turn are refused, unless an [approval rule](approvals.md#what-happens-to-a-held-list) held the list. The list of [an agent that works alone](bases/people-outside.md#an-agent-that-works-alone) goes on after it. For more lines than fit, give the tool a `list` argument, as the [worked example](#worked-example-expense-reports) does.
5. **Keep the success close for a finished list:** [`check_lists_before_close`](agents/roles-and-settings.md#closing-with-open-list-rows-all-llm-connectors) with your success outcome in `check_lists_guarded_outcomes` refuses that close while rows are unknown or not sent.
6. **Choose who tells the end user** of a list that goes on after its turn: WayAI's own message by default, or the agent's turn with [`list_end_turn`](agents/roles-and-settings.md#when-a-list-ends-after-its-turn-all-llm-connectors); on WhatsApp, a `list_end_template_id` for an end after the 24-hour window.

```yaml
# hub.yaml
connections:
  - { name: shop-api, type: Tool, service: REST API, authentication_type: api_key, base_url: https://api.example.com,
      settings: { calls_per_minute: 120 } }   # the shop allows 150 a minute
---
# agents/stock-clerk.yaml; its .md says: "Run the skill's script on the file, then run_list update_stock over
# /workspace/stock.jsonl with key sku and expected_rows the script's count. Report the answer's numbers as they are."
settings: { code_execution_enabled: true }
tools:
  native: [copy_to_sandbox, bash, run_list]
  custom:
    - name: update_stock
      description: Set one product's stock
      method: put
      path: /products/{{sku}}/stock
      connection: shop-api
      idempotency_header: Idempotency-Key
      run_over_list: true
      config: { name: update_stock, description: Set one product's stock, parameters: { type: object, required: [sku, quantity],
        properties: { sku: { type: string }, quantity: { type: integer, minimum: 0 } } } }
```

The script writes `/workspace/stock.jsonl`, one line a product (`{"sku": "A-100", "quantity": 12}`), and prints the count. After a stop midway (a busy shop, the end of the turn), the agent calls `run_list` again with the same file, in this conversation: the rows that took effect are not sent again, and a row whose outcome is unknown goes again only when the answer tells the agent to set `resend`. Give `update_stock` a [`list_lookup`](agents/native-tools.md#run_list) (a GET of the product's stock) and WayAI settles such a row from that answer itself, sending it again only when the look-up proves it missing.

**When the rows come from the agent's own reads**, a [`run_script`](agents/native-tools.md#run_script) script can hand the list to `run_list` itself, with its rows in place of a file: it reads the records, builds the rows, and calls `fns.run_list({ tool, rows, key, expected_rows })`, once. Open `run_list` to code (`{ name: run_list, callable_from_code: true }`) beside the tool's `run_over_list: true` and `callable_from_code: true`. Such a list is never sent within its turn: it goes on after the turn, so plan for the end user to hear the end later, as step 6 sets ([From a script](agents/native-tools.md#run_list)).

**A spreadsheet whose rows need a look-up** (the customer's id for each tax number) takes both, and the model retypes no value. Teach the route in the instructions:

1. `copy_to_sandbox` the attachment, by the path its message names, and `bash` turns the sheet into rows, one JSON object a line, and prints the count.
2. `copy_from_sandbox` keeps `rows.jsonl` with the conversation and answers its `path`, the one a script reads. A CSV or JSON attachment needs neither step, a script reads it as it came, except one with a single line past 60,000 characters (a JSON export often is one line).
3. One `run_script` script reads the rows, looks them up in batches, and hands the list to `run_list`:

```js
const path = 'conversation/rows_1767225600000.jsonl'; // as copy_from_sandbox answered it
const rows = [], ids = new Map();
for (let from = 1, total = 1; from <= total; from += 300) { // one read holds at most 60,000 characters
  const page = await fns.read_file({ path, view_range: [from, from + 299] });
  rows.push(...page.text.split('\n').filter(Boolean).map((line) => JSON.parse(line)));
  total = page.total_lines;
}
const keys = [...new Set(rows.map((row) => row.tax_id))];
for (let i = 0; i < keys.length; i += 200) {
  const found = await fns.find_customers({ tax_ids: keys.slice(i, i + 200) });
  for (const customer of found.data.rows) {
    if (ids.has(customer.tax_id)) throw new Error(`two customers have ${customer.tax_id}`);
    ids.set(customer.tax_id, customer.id);
  }
}
const missing = rows.filter((row) => !ids.has(row.tax_id)).map((row) => row.order);
const ready = rows.filter((row) => ids.has(row.tax_id))
  .map((row) => ({ order_id: row.order, customer_id: ids.get(row.tax_id), amount: row.amount }));
await fns.run_list({ tool: 'save_order', key: 'order_id', rows: ready, expected_rows: rows.length - missing.length });
return { rows: rows.length, missing };
```

`save_order` is a [custom tool](agents/custom-tools.md) of the shop. `find_customers` is a tool of the base that takes a `list` of tax numbers and answers `{ rows }`, one for each customer it found: look up at most 200 keys a call, and let the tool raise when it is given more, since a row it left out would read as not found. A list takes at most 300 rows, and a script hands over one: past that, run the script again for the next rows. Give the agent `list_files` too, so it can find an attachment, or a file it kept, whose path it no longer has.

**When the look-up is large and the work after it is Python's** (an Excel file of 3,000 orders, a reconciliation), let the script save what it read as a file in the sandbox, where WayAI has turned that on ([`output_file`](agents/native-tools.md#run_script)). The model types no row in either direction:

1. One `run_script` call with `output_file: /workspace/orders.jsonl` reads every page, counts them, and returns the rows as `file`:

```js
const rows = [];
let pages = 0, total = null;
for (let page = 1; page !== null; ) {
  const got = await fns.list_orders({ page });
  rows.push(...got.orders);
  total = got.total;       // what the source says it holds
  page = got.next_page;    // null on the last page
  pages += 1;
}
if (rows.length !== total) throw new Error(`read ${rows.length} of ${total} orders in ${pages} pages`);
return { value: { pages, rows: rows.length }, file: rows };
```

2. The agent checks that the answer says the file is saved, with that many rows.
3. `bash` runs the skill's Python on `/workspace/orders.jsonl`, makes the Excel file and prints its own count, which must be the same.
4. `copy_from_sandbox` keeps the Excel file, and `send_files` delivers it.

Count against the source, inside the script: a page that failed to come, or a loop that ended early, leaves a file that looks whole. A source that gives no total needs another count, such as a tool of the base that counts.

## 3. Make a second run harmless

The same file arrives twice, a turn is interrupted, a person asks again. Give each item a **stable id** made from the input (an invoice number, employee plus receipt), built by the script and never invented by the model, and save it as the record's `id`, or in a column that is `unique`.

- In the tool, write `insert … on conflict (id) do nothing`: an item that is there already stays as it is. Let the answer say how many were new.
- Records that must be saved together go in one tool: one call is one transaction, all or nothing.
- For another system's API, set the tool's [`idempotency_header`](agents/custom-tools.md#if-a-call-is-interrupted) if that API reads one.

## 4. Decide what happens on failure

Write the order and the limit of attempts in the instructions. The platform hands a turn that fails or runs out of time to the team, but one that runs out of rounds just ends, with its last calls not run and no word to the team.

1. **Try again**, the same call unchanged, once or twice, for an error that may pass. The same call of a write whose outcome is unknown is [refused until the agent has looked it up](agents/custom-tools.md#if-the-agent-repeats-a-call).
2. **The agent** fixes what it may fix: it reads the source again, or asks the sender.
3. **A person**, after the limit: `transfer_to_team`, saying what was saved, what was not and why.

**Plan how the person's decision ends the work.** Simplest is that the person finishes it: saves what they approve (a [page](pages.md) over the same tools) and closes the task. Handing the task back ([Transfer to Agent](support-inbox.md#transferring)) starts no turn by itself: the agent goes on at the next message.

- **A call that must not run without a person's yes** is held by an [approval rule](approvals.md), not by instructions: the platform holds it, whatever the agent does.
- **Never change data just to pass a refusal.** A refused value is an answer about the input. Send it to a person or back to the sender.
- **An unknown outcome** (a timeout, an interrupted call) is not a failure: the write may have happened. Look the item up by its id first, and repeat only what is missing. Set `irreversible: true` on a [custom tool](agents/custom-tools.md#if-a-call-is-interrupted) that must never repeat, such as a payment, so that an interrupted call goes to your team.

## 5. Close with an outcome you can count

Declare `outcomes` on the hub's closing status ([kanban.md](kanban.md#outcomes)), one per way the process ends. To count them: `wayai analytics sql "SELECT data ->> '$.meta.outcome' AS outcome, count(*) AS tasks FROM conversation GROUP BY outcome"` ([analytics](analytics.md#raw-sql--cost-analysis)).

- Put a status before it that means "saved and checked", and let the success outcome close only from there (`from_statuses`). That blocks a success close from any other stage; only your instructions make the agent run the check before it enters this one.
- The agent closes first and writes its reply last, after every tool call. On email, text written before a tool call is discarded.
- Work that is incomplete stays open, with the team. Never close it as a success.
- A conversation closed for inactivity records no outcome. Set `auto_close_inactive_days` ([hub settings](hub-and-agent-yaml.md#hub-settings)) longer than your team may take.

## 6. Test before it goes live

1. **The script**, on your machine, with a made-up file for each rule.
2. **The base**, in preview: each tool's `examples` run at the push, dry run included. Then `wayai call-toolset-tool --as <invented person>` for each case that must be refused.
3. **One real pass**, in the preview hub: `wayai send-message -f report.xlsx --json "My November expenses."`, then count the records yourself, with a tool of the base called [as an invented person](bases/postgres-bases.md#call-a-tool-as-an-invented-person).
4. **[Evals](evals.md)**, with a [`test_person`](evals.md#play-an-invented-person-of-a-postgres-base-test_person), so that each run starts from the records of `seed.sql`. Cover: everything right, a refused item, a report that `seed.sql` holds already, and a case that must reach a person. Judge what was saved and how it closed, not the reply. Launch it several times; one pass is one sample.
5. Publish the hub when the user says yes. A [production base](bases/README.md#a-production-base) comes first, once WayAI has opened those: until then the process runs on the preview, with invented records.

## Worked example: expense reports

**In words.** An employee sends a spreadsheet with a month's expenses. Each line needs a receipt number, a date in that month and an amount up to 500.00. Finance decides on lines above that. The rest is filed by category.

**Split.** Required fields, dates, limit, duplicates and totals: script. Category: the agent, from a closed list. Saved whole or not at all, and already filed: the base. Above the limit, or refused by the base: Finance, which saves what it approves on a [page](pages.md) over the same tool and closes the task itself from `with_finance`, as `approved_by_finance` or `returned`. That page needs a line of its own under `apps` in `access.yaml`, and WayAI to have [opened pages over a Postgres base](pages.md#a-page-over-a-postgres-base) for you. Until then Finance can only return a report: say so to the user before you build this.

### The base: files under `wayai-ws/bases/expenses--dev/`

`base.yaml` is as in [the guide](bases/postgres-bases.md#a-complete-example), with `base_id: expenses--dev`.

`tables/001_expenses.sql`

```sql
create table expenses (
  id text primary key,                  -- employee and receipt, made by the script: a second run changes nothing
  report_id text not null check (report_id ~ '^E-[0-9]+-[0-9]{4}-[0-9]{2}$'),
  spent_on date not null,
  category text not null check (category in ('travel', 'meals', 'lodging', 'other')),
  description text not null check (description <> ''),
  amount_cents int not null check (amount_cents > 0),
  saved_by text not null                -- the person who sent it, or somebody of Finance
);
create index on expenses (report_id);
create index on expenses (saved_by, spent_on);
```

`tables.yaml`

```yaml
expenses: { owner: [saved_by] }
```

`access.yaml`

```yaml
people:                                  # two organization teams
  Employees: { role: employee }
  Finance: { role: finance }
roles:
  employee: { tools: [save_report], sees: { expenses: own }, changes: { expenses: own } }
  finance: { tools: [save_report], sees: { expenses: all }, changes: { expenses: all } }
agents:
  expense-desk/expense-clerk: { tools: [save_report], records: as_person }
# apps:                                  # once the page of Finance is pushed: a line that matches no page is refused
#   expense-desk/finance: { tools: [save_report] }
```

`people.yaml`

```yaml
ex_employee: { kind: staff, teams: [Employees], values: {} }
```

`seed.sql`

```sql
-- The report of October is filed already.
insert into expenses (id, report_id, spent_on, category, description, amount_cents, saved_by) values
  ('E-104-A1', 'E-104-2026-10', '2026-10-05', 'meals', 'Lunch', 2500, 'ex_employee');
```

`tools/save_report.sql`

```sql
-- about: Saves a checked expense report: every line, or nothing. "new" is 0 when the report was filed before.
-- arg report_id text: as the script printed it
-- arg expected_count integer: the script's count
-- arg expected_total_cents integer: the script's total_cents
-- arg lines list: every line of the script's to_save
-- arg lines[].id text: as printed
-- arg lines[].spent_on date: as printed
-- arg lines[].category travel|meals|lodging|other: what the line was for
-- arg lines[].description text: as printed
-- arg lines[].amount_cents integer: as printed
-- uses: expenses
-- changes
create function tools.save_report(args jsonb) returns jsonb language plpgsql as $$
declare
  v_new int;
  v_count int;
  v_total bigint;
begin
  insert into crm.expenses (id, report_id, spent_on, category, description, amount_cents, saved_by)
    select l ->> 'id', args ->> 'report_id', (l ->> 'spent_on')::date, l ->> 'category', l ->> 'description', (l ->> 'amount_cents')::int, sor.me()
    from jsonb_array_elements(args -> 'lines') l
    on conflict (id) do nothing;
  get diagnostics v_new = row_count;
  -- What the base holds now, against what the script counted.
  select count(*), coalesce(sum(amount_cents), 0) into v_count, v_total from crm.expenses where report_id = args ->> 'report_id';
  if v_count <> (args ->> 'expected_count')::int or v_total <> (args ->> 'expected_total_cents')::bigint then
    raise 'The base would hold % lines and % cents of this report, not what the script counted. Nothing was saved.', v_count, v_total;
  end if;
  return jsonb_build_object('new', v_new, 'saved_count', v_count, 'saved_total_cents', v_total);
end $$;
```

`examples/save_report.yaml`

```yaml
- as: { agent: expense-desk/expense-clerk, bound: {}, for: [ex_employee] }
  args:
    report_id: E-104-2026-11
    expected_count: 2
    expected_total_cents: 5550
    lines:
      - { id: E-104-B1, spent_on: "2026-11-03", category: travel, description: Taxi, amount_cents: 1550 }
      - { id: E-104-B2, spent_on: "2026-11-04", category: meals, description: Dinner, amount_cents: 4000 }
```

### The hub: files under `wayai-ws/hubs/<hub>/`

```yaml
# hub.yaml, the parts this process adds
hub:
  hub_type: task
  kanban_statuses:
    - { slug: received, name: Received, order: 0, color: "#22c55e", isInitialStatus: true }
    - { slug: saved, name: Saved and checked, order: 1, color: "#3b82f6", allowsAgentUpdate: true }
    - { slug: with_finance, name: With Finance, order: 2, color: "#f59e0b", allowsAgentUpdate: true }
    - { slug: closed, name: Closed, order: 3, color: "#10b981", isTerminalStatus: true, outcomes: [
        { slug: filed, name: Filed, from_statuses: [saved] },
        { slug: repeated, name: Already filed, from_statuses: [received] },
        { slug: approved_by_finance, name: Approved by Finance, from_statuses: [with_finance] },
        { slug: returned, name: Returned to the employee, from_statuses: [received, with_finance] }] }
teams:
  - name: Finance
skills:
  - { name: Expense Rules, skill_name: expense-rules, description: "Check and file an expense report. Use for every report." }
connections:
  - { name: Model, type: Agent, service: OpenAI }
  - { name: Expenses, type: Tool, service: Base Toolset, settings: { toolset: tools, base: expenses--dev } }
---
# agents/expense-clerk.yaml; its .md says: "Read skills/expense-rules/SKILL.md and follow it for every report."
name: Expense Clerk
role: pilot
connection: Model
settings: { model: gpt-6.1-sol, max_tool_rounds: 25, code_execution_enabled: true }
skills:
  - name: Expense Rules
tools:
  native: [read_file, copy_to_sandbox, bash, update_kanban_status, close_conversation]
  mcp:
    - { name: save_report, connection: Expenses, keep_in_history: true }
  delegation:
    - { type: team, tool: transfer_to_team, target: Finance }
```

**Order**, as in [From nothing to an agent that answers](bases/postgres-bases.md#from-nothing-to-an-agent-that-answers). Make the base, in Neon or hosted by WayAI, and the organization teams, [linked to the hub](bases/postgres-bases.md#from-nothing-to-an-agent-that-answers) for people who are not members of the organization. Push the hub, named "Expense Desk", **without** the agent's `mcp:` block, and bind it: `wayai bind-toolset-connection --hub <hub> --connection Expenses`. Give the hub its values. Push the base, fill its preview with `wayai bases reset expenses--dev`, and run `wayai sync-mcp --hub <hub> --connection Expenses`. Then add the block and push the hub again. The employee writes in the WayAI app, signed in: a base's tools answer nobody whom WayAI cannot be sure of.

```markdown
<!-- skills/expense-rules/SKILL.md, after its frontmatter -->
1. Copy the attached file with `copy_to_sandbox` to `report.xlsx` and run
   `python3 /skills/expense-rules/scripts/check.py report.xlsx`. Take ids, amounts, `count` and
   `total_cents` only from its output. If it fails, move the task to `with_finance`
   and `transfer_to_team` Finance with its error.
2. If `refused` is not empty or `count` is 0, save nothing. With a line "over the limit", move the task to
   `with_finance` and `transfer_to_team` Finance with every line. Otherwise close as `returned` and reply
   with each row and its reason.
3. Call `save_report` once, with `report_id`, `count` and `total_cents` as printed, and every line of `to_save`,
   values as printed; choose only `category`.
4. If it answers `new: 0`, close as `repeated` and say the report was filed before. Otherwise move the task to
   `saved`, close as `filed` and reply with the numbers it answered.
5. If it refuses, compare your lines with the script's output, mend what you copied wrong, and call it once more.
   Refused again: move the task to `with_finance` and `transfer_to_team` Finance with what it said. Never change a value.
```

```python
# skills/expense-rules/scripts/check.py: B1 employee (E-104), B2 month (2026-11), lines from row 5
import json, sys
from decimal import Decimal, InvalidOperation
from openpyxl import load_workbook

sheet = load_workbook(sys.argv[1], data_only=True).active
employee = str(sheet["B1"].value).strip()
month = str(sheet["B2"].value).strip()[:7]  # a spreadsheet may store 2026-11 as a date
report_id = f"{employee}-{month}"
to_save, refused, seen = [], [], set()
for row, cells in enumerate(sheet.iter_rows(min_row=5, max_col=4, values_only=True), 5):
    if not any(cells):
        continue
    receipt, day, text, amount = (str(c if c is not None else "").strip() for c in cells)
    day = day[:10]
    try:
        cents = round(Decimal(amount) * 100, 6)  # a formula's 59.969999999999999 is 59.97
    except InvalidOperation:
        cents = Decimal(0)
    reason = ("no receipt number" if not receipt else "receipt listed twice" if receipt in seen
              else "no description" if not text else "date outside the month" if not day.startswith(month + "-")
              else "not a valid amount" if cents <= 0 or cents != int(cents)
              else "over the limit" if cents > 50000 else None)
    seen.add(receipt)
    if reason:
        refused.append({"row": row, "receipt": receipt, "reason": reason})
    else:
        to_save.append({"id": f"{employee}-{receipt}",
                        "spent_on": day, "description": text, "amount_cents": int(cents)})
print(json.dumps({"report_id": report_id, "count": len(to_save), "to_save": to_save,
                  "total_cents": sum(x["amount_cents"] for x in to_save), "refused": refused}, ensure_ascii=False))
```

```yaml
# evals/reports/all-lines-saved.yaml
agent: Expense Clerk
test_person: ex_employee
input:
  role: user
  content: "My November expenses."
  attachments: [attachments/november.xlsx]   # two good lines, 55.50 in all
expected:
  role: assistant
  content: "Says that the report was filed: 2 lines, 55.50 in all."
  tool_calls:
    - function: { name: close_conversation, arguments: '{"outcome": "filed"}' }
evaluator_instructions: "PASS only if save_report answered saved_count 2 and saved_total_cents 5550 before the close."
```
