# Designing a process

Read this before creating or reshaping a hub that runs a **process**: work with rules, steps and an end, such as filing expenses, checking orders or registering suppliers. One long prompt that asks a model to do everything will look right in a demo and lose work in use. Split the process first, then write files.

**When not to use this:** a simple conversation (questions, support, booking one slot), or work that is mostly negotiation. Good [instructions](agents/prompt-principles.md) and a few [well-shaped tools](agents/tool-principles.md) are enough there.

**The principle: automation, then agent, then person.** Give each step to the lowest level that can do it **and prove the result**.

1. **Automation:** whatever a rule can decide or a script can do. No model types it, counts it or judges it.
2. **Agent:** what the rules don't cover: reading free text, an exception, a choice that needs context.
3. **Person:** what the agent can't settle or isn't allowed to decide.

Only the items that need it go up. If 3 of 300 orders are unclear, a person sees those 3, with the facts and the question, not the whole list. Items that must be saved together go up together, as in the [worked example](#worked-example-expense-reports).

This is for task hubs. In a chat hub an end user is waiting for an answer, so it is agent, then person. Even there, an exact step goes to a script or an Action, and an automation can send a scheduled message with no agent.

In a task hub an [automation](automations.md) starts the work, and a [gate](automations.md#gates) can stop a run that isn't needed. When the same exact call is made for each item of a list, the automation can make it itself, with no agent: it reads the items from a tool or a webhook's delivery, calls its own tool once for each (a web tool, or a base's tool that writes the item to a base), or several tools in order, each a Step that an item passes only once the one before is proven ([More than one Step](automations.md#more-than-one-step)), counts the outcomes, and leaves what is left as open items for a person, or, with `hand_off`, sends each to a task of the team it names, shown `handed_off`, never done when it opens, and done when it closes (`unknown` if it is still open after 30 days) ([An Automation That Runs a Tool of Its Own](automations.md#an-automation-that-runs-a-tool-of-its-own)). Work that needs judgment on each item still runs inside an agent's task, with its exact steps (a script, a query Action, a [list run](#many-items-a-list-run)) done by the platform: keep the agent's own part small, report the numbers the platform gives, and hand over what is left.

## 1. Give each step to the right part

Write the process as numbered steps in plain words, from what starts it to what counts as done. Then give each step one owner:

| The step is | Give it to |
|---|---|
| An exact rule (limits, dates, totals, formats, duplicates) | Over a file: a **script** in a [skill](skills.md), run in the [code sandbox](agents/native-tools.md#code-sandbox-tools). Over saved records: a [query Action](bases/toolsets.md#query-actions). On every record, whoever writes it: the record type's [field constraints](bases/records.md#field-constraints) |
| A choice between fixed options | Before an automation runs: a [gate](automations.md#gates) on a decisions model. On an end user's message: a `user_message` [monitor](agents/roles-and-settings.md) on one. Inside the agent's work: the agent, through a field with an `enum`, so no other answer can be saved. For many items: a decision [function over a list](functions.md#over-a-list) |
| Reading or writing free text | The agent's model. For many items: an llm [function over a list](functions.md#over-a-list) |
| An exception the rules don't cover | The agent, with instructions for the cases you know |
| Risk or doubt (money, law, a promise, an unclear case) | A person: `transfer_to_team`, with the facts and the question. For one tool's call (a refund past a limit, a payment), an [approval rule](approvals.md) holds the call itself until a team member says yes (or, with its `steps:`, every step's teams) |

**Keep the script where its agent can run it.** A sandbox that agents share has only the skills all of them have: link the skill to each, or set [`sandbox_scope: agent`](agents/roles-and-settings.md#code-sandbox-all-llm-connectors) on its agent. `wayai push` warns when a skill with a script (a file under its `scripts/` folder) is left out.

**Never leave to a model:** arithmetic, counting, and the claim that everything was saved. In a test where agents typed 300 records one by one, some finished runs lost records, and every one of those still reported "300 saved, 0 missing".

## 2. Prove the result

1. A script counts and totals the **input**, and prints both.
2. A query Action counts and totals what the base **holds**, and compares the two numbers itself.
3. The agent may say "done" only with that Action's answer, and quotes its numbers.

The reply, the board status and the agent's own count are claims; the comparison is the proof. It proves only what it compares, so compare the ids and totals that matter: a name copied wrong still passes a count.

**How many items one task suits.** The agent that works a task is a pilot, and a pilot saves one record per call: it can't hold a toolset's [`batch`](connections.md#base-toolset). It may send several calls in a round, for at most 50 rounds a turn ([`max_tool_rounds`](agents/roles-and-settings.md#tool-rounds-per-turn-all-llm-connectors), 10 by default, 25 for an agent offered `run_script` on a hub where scripts run). Typed call by call, plan for tens of items, not hundreds, and prove the count whatever the number. For more:
- **A list run**, when a script can write every call: [below](#many-items-a-list-run).
- **One task per item**: read when the run starts, by an [automation with a source](automations.md#an-automation-with-a-source), or, when the source can send items apart, a [webhook trigger](automations.md#webhook-triggers), or the [API channel](connections.md#api-channel) with an `external_ref` per item.
- **No agent**, for a large file that needs no judgment: a person or a job runs [`wayai bases import run`](bases/records.md#bulk-import).

### Many items: a list run

When the script can write each call's arguments, let the platform send them: the script writes one row per item to a file in the sandbox, and the agent calls [`run_list`](agents/native-tools.md#run_list) with the tool, the file, the field that names each item, and the count the script printed. Up to 300 rows a list and 900 a turn. The whole list is checked before the first row goes, rows already saved by this conversation are not sent again, and the answer counts the rows, so the model types no call and counts nothing.

1. **Open the tool to lists:** `run_over_list: true` on that tool (a [custom tool](agents/custom-tools.md) or an [MCP tool](agents/native-tools.md#mcp-tools)), only one that is safe to call many times in a row. For a choice or a reading on each item, the tool can be a decision or llm function the agent was given with `run_over_list: true` in `tools.functions`: each row asks it once ([Over a list](functions.md#over-a-list)). A tool marked `irreversible: true` runs over a list only while an [approval rule](approvals.md#what-happens-to-a-held-list) holds it, the whole list waiting for one person's yes (with the rule's `steps:`, every step's).
2. **Set the pace** below the other system's limit: its connection's [`calls_per_minute`](connections.md#rest-api), 60 when unset. At 60, 300 rows take five minutes, which must fit in the turn.
3. **Key each row** by the item's stable id (step 3 below), never a line number.
4. **Prove the result** as above: the answer says what the tool accepted, not what was saved.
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
  if (found.meta.truncated) throw new Error('more matches than one answer holds');
  for (const customer of found.data) {
    if (ids.has(customer.tax_id)) throw new Error(`two customers have ${customer.tax_id}`);
    ids.set(customer.tax_id, customer.id);
  }
}
const missing = rows.filter((row) => !ids.has(row.tax_id)).map((row) => row.order);
const ready = rows.filter((row) => ids.has(row.tax_id))
  .map((row) => ({ external_id: row.order, customer_id: ids.get(row.tax_id), amount: row.amount }));
await fns.run_list({ tool: 'save_order', key: 'external_id', rows: ready, expected_rows: rows.length - missing.length });
return { rows: rows.length, missing };
```

`find_customers` is a [query Action](bases/toolsets.md#parameters-timezone-and-limit) with an `Array(String)` parameter and `limit: 200`, the most rows one call answers: look up at most 200 keys a call, and stop when an answer says `truncated`, since a row it left out would read as not found. A list takes at most 300 rows, and a script hands over one: past that, run the script again for the next rows. Give the agent `list_files` too, so it can find an attachment, or a file it kept, whose path it no longer has.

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

Count against the source, inside the script: a page that failed to come, or a loop that ended early, leaves a file that looks whole. A source that gives no total needs another count, such as a query Action that counts.

## 3. Make a second run harmless

The same file arrives twice, a turn is interrupted, a person asks again. Give each item a **stable id** made from the input (an invoice number, employee plus receipt), built by the script and never invented by the model, and save it as the record's `external_id`. A create with no `external_id` always adds a new record.

- A `create` Action on an id that exists replaces the record. Add `precondition: { field: version, op: is_null }` to refuse it instead and keep the first one ([create-only](bases/toolsets.md#create-update-and-create-only)).
- Records that must be saved together go in one [composite Action](bases/toolsets.md#composite-actions): all or nothing.
- For another system's API, set the tool's [`idempotency_header`](agents/custom-tools.md#if-a-call-is-interrupted) if that API reads one.

## 4. Decide what happens on failure

Write the order and the limit of attempts in the instructions. The platform hands a turn that fails or runs out of time to the team, but one that runs out of rounds just ends, with its last calls not run and no word to the team.

1. **Try again**, the same call unchanged, once or twice, for an error that may pass. The same call of a write whose outcome is unknown is [refused until the agent has looked it up](agents/custom-tools.md#if-the-agent-repeats-a-call).
2. **The agent** fixes what it may fix: it reads the source again, or asks the sender.
3. **A person**, after the limit: `transfer_to_team`, saying what was saved, what was not and why.

**Plan how the person's decision ends the work.** Simplest is that the person finishes it: saves what they approve (a [page](pages.md) over the same Actions) and closes the task. Handing the task back ([Transfer to Agent](support-inbox.md#transferring)) starts no turn by itself: the agent goes on at the next message.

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
2. **The base**, in preview: each query Action's `samples` run at push.
3. **One real pass**, in the preview hub: `wayai send-message -f report.xlsx --json "My November expenses."`, then count the records yourself (`wayai records`).
4. **[Evals](evals.md)**, with a [seed fixture](evals.md#seed-fixtures-fixture--repeatable-mutating-evals) so that each launch starts from the same records. Cover: everything right, a refused item, the same file twice (a fixture that already holds the records, in a set of its own), and a case that must reach a person. Judge what was saved and how it closed, not the reply. Launch it several times; one pass is one sample.
5. [Promote the base](bases/config-as-code.md#environments-preview-production-promote) and publish the hub when the user says yes, then bind the production hub's toolset connection: publishing doesn't.

## Worked example: expense reports

**In words.** An employee sends a spreadsheet with a month's expenses. Each line needs a receipt number, a date in that month and an amount up to 500.00. Finance decides on lines above that. The rest is filed by category.

**Split.** Required fields, dates, limit, duplicates and totals: script. Category: the agent, from a closed list. Saved whole, and already filed: query Action. Above the limit, or still incomplete after two checks: Finance, which saves what it approves and closes the task itself from `with_finance`, as `approved_by_finance` or `returned`.

### The base: files under `wayai-ws/bases/<base>/`

```yaml
# record-types/expenses.yaml
id: expenses
name: Expenses
json_schema:
  type: object
  x-access: [{ shared: true }]   # a pilot reaches no type without x-access; shared: every record, whoever writes to the hub
  required: [report_id, date, category, description, amount_cents]
  properties:
    report_id: { type: string, pattern: "^E-[0-9]+-[0-9]{4}-[0-9]{2}$" }
    date: { type: string, format: date }
    category: { type: string, enum: [travel, meals, lodging, other] }
    description: { type: string, minLength: 1 }
    amount_cents: { type: integer, minimum: 1 }
---
# actions/save_expense.yaml
id: save_expense
record_type: expenses
operation: create
description: Save one checked expense line, always with its external_id. Never replaces a saved one.
precondition: { field: version, op: is_null }
writable_fields:   # types `data` for the agent, which else reads the fields as plain text
  - { field: report_id }
  - { field: date }
  - { field: category }
  - { field: description }
  - { field: amount_cents }
---
# actions/check_report_saved.yaml
id: check_report_saved
description: Whether a report is saved whole, by the count and total the script printed.
params:
  - { name: report_id, type: String }
  - { name: expected_count, type: Int64 }
  - { name: expected_total_cents, type: Int64 }
samples: [{ report_id: E-104-2026-11, expected_count: 2, expected_total_cents: 5550 }]
query:
  lines: { records: expenses, where: data.report_id = $report_id }
  keyed: { from: lines, where: external_id != null }   # a line saved without its id doesn't count
  answer:
    columns:
      complete: count(lines) = $expected_count and count(keyed) = $expected_count and coalesce(sum(lines.data.amount_cents), 0) = $expected_total_cents
      saved_count: count(lines)
      saved_total_cents: coalesce(sum(lines.data.amount_cents), 0)
      saved_ids: keyed.external_id
```

The toolset `expense-clerk` lists both Actions ([toolsets](bases/toolsets.md#toolsets)). Seed fixture `no-expenses` holds no records and lists `expenses` under `exclusive_record_types`.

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
  - { name: Expenses, type: Tool, service: Base Toolset, settings: { toolset: expense-clerk, base: expenses--dev } }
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
    - { name: save_expense, connection: Expenses, keep_in_history: true }
    - { name: check_report_saved, connection: Expenses, keep_in_history: true }
  delegation:
    - { type: team, tool: transfer_to_team, target: Finance }
```

**Order.** Push the base first: a production `expenses` and its preview `expenses--dev` ([config-as-code](bases/config-as-code.md)). Then create the hub **without** the agent's `mcp:` block: a push is refused while the toolset isn't bound. Bind it with `wayai bind-toolset-connection --connection Expenses`, add the block and push again, which also gives the agent `transfer_to_team` to the new team.

```markdown
<!-- skills/expense-rules/SKILL.md, after its frontmatter -->
1. Copy the attached file with `copy_to_sandbox` to `report.xlsx` and run
   `python3 /skills/expense-rules/scripts/check.py report.xlsx`. Take ids, amounts, `count` and
   `total_cents` only from its output. If it fails, move the task to `with_finance`
   and `transfer_to_team` Finance with its error.
2. If `refused` is not empty or `count` is 0, save nothing. With a line "over the limit", move the task to
   `with_finance` and `transfer_to_team` Finance with every line. Otherwise close as `returned` and reply
   with each row and its reason.
3. Call `check_report_saved` with the printed `report_id`, `count` and `total_cents`. If `complete` is already
   true, close as `repeated` and say the report was filed before.
4. Save each line of `to_save` with `save_expense`, several calls at once, values as printed; choose only
   `category`. "Precondition not met" means that id is already saved: go on. Any other error: the same call
   once more.
5. Call `check_report_saved` again. If `complete` is true, move the task to `saved`, close as `filed` and
   reply with the numbers it answered.
6. If not, save the lines whose id is not in `saved_ids` and check once more. Still not complete: move
   the task to `with_finance` and `transfer_to_team` Finance with the answer. Never change a value.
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
        to_save.append({"external_id": f"{employee}-{receipt}", "report_id": report_id,
                        "date": day, "description": text, "amount_cents": int(cents)})
print(json.dumps({"report_id": report_id, "count": len(to_save), "to_save": to_save,
                  "total_cents": sum(x["amount_cents"] for x in to_save), "refused": refused}, ensure_ascii=False))
```

```yaml
# evals/reports/all-lines-saved.yaml; a fixture needs the hub's seed connection (evals.md)
agent: Expense Clerk
fixture: no-expenses
target_base: expenses--dev
input:
  role: user
  content: "My November expenses."
  attachments: [attachments/november.xlsx]   # two good lines, 55.50 in all
expected:
  role: assistant
  tool_calls:
    - function: { name: check_report_saved, arguments: '{"report_id": "E-104-2026-11", "expected_count": 2, "expected_total_cents": 5550}' }
    - function: { name: close_conversation, arguments: '{"outcome": "filed"}' }
evaluator_instructions: "PASS only if check_report_saved answered complete: true before the close."
```
