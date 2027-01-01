# Functions

A **function** is one question to a model, set up once in a hub under a name, with a fixed input and a fixed answer. An agent that has it will call it as a tool; an automation that holds it asks it about each item as one of its Steps ([In an automation](#in-an-automation)). Three more kinds ask no model: [code that works out an answer and calls nothing](#a-script-function), [code that calls the agent's tools](#a-function-that-calls-tools), and [a Python program](#a-program), which makes files and works through heavy data. [Test any of them](#testing-a-function) with `wayai function test`.

## Files

```
hubs/<hub-folder>/
└── functions/
    ├── judge_tender.yaml   # what it is and what it runs on
    └── judge_tender.md     # its instructions
```

The file name is the function's **slug**, the name an agent calls it by: lowercase letters, digits, `_` and `-`, starting with a letter, up to 64 characters. It cannot start with `org_` or be a native tool's name. A new slug is a new function.

`kind: decision` asks a decisions model closed questions. It runs on an OpenRouter or TypeSafe connection, names a numbered model (never an alias such as `jev-latest`), and answers only enum, boolean and bounded-integer fields. A push does not ask the provider whether it has the model: on an OpenRouter connection, a call to one it does not have stops (`stopped`, below):

```yaml
kind: decision
description: Is this tender relevant to the company?   # what the agent reads
connection: OpenRouter                                 # a model connection of the hub, by name
settings:
  model: typesafe/jev-1.16
input_schema:
  type: object
  properties:
    title: { type: string }
  required: [title]
response_format:
  type: json_schema
  schema_json:
    type: object
    properties:
      relevant: { type: boolean }
```

`kind: llm` sends one request to a chat model, with no tools and no conversation history: its instructions as the system message, and the input as the only message. It runs on a connection to a chat model (OpenAI, Anthropic, Gemini, OpenRouter or xAI) and names one of that provider's models, never a decisions model. It answers text, or, with a `response_format` like a decision function's, JSON that fits its `schema_json`:

```yaml
kind: llm
description: Summarizes a tender notice in five lines.
connection: Anthropic
settings:
  model: claude-sonnet-5-5
input_schema:
  type: object
  properties:
    notice: { type: string }
  required: [notice]
```

**A schema's bounds shape the answer; they do not test it.** `minimum`, `maximum`, `enum`, `pattern` and the like tell the model what to write, so a model whose true answer falls outside them writes one inside them, and the call is `answered`, not `unfit`: asked to count the letters of "abc" into `n: { type: integer, minimum: 100 }`, a model answered 313. Never use a bound to say which answers are valid. When the input may have no answer, give the schema a way to say so, such as a `found: { type: boolean }` field or a value that may be null, and say in the instructions when to use it.

**A slug keeps its kind for good**, after the function is deleted too, and in production as in the preview: use another slug to change it. A push refuses a new function whose slug had the other kind in either.

## Which agents have it

Under `tools` in `agents/<slug>.yaml`, by slug:

```yaml
tools:
  functions:
    - judge_tender
    - name: summarize_notice
      keep_in_history: false  # a new one keeps its answers
      enabled: false          # default true
    - name: classify_ticket
      run_over_list: true     # default false
      list_max_usd: 2         # default: the platform's limit
      callable_from_code: true    # a script may call it too; default: agent only
```

`keep_in_history` and `enabled` change only when stated: leaving one out keeps what the agent has. A function newly given to an agent keeps its answers in the agent's history unless you write `keep_in_history: false` ([State vs tool-history](agents/prompt-principles.md) says when to). `run_over_list` and `list_max_usd` are kept in the file: an entry without them, `- judge_tender` included, turns `run_over_list` off and returns `list_max_usd` to the platform's limit, and `wayai pull` writes them back when they are set. `list_max_usd` is the most, in US dollars above 0 and at most 1,000, that one list of the function, or one script's calls of it, may spend ([Over a list](#over-a-list), [From code](#from-code)). `callable_from_code: true` lets a script the agent runs call the function ([From code](#from-code)); `false` keeps it to the agent, as no word does. An entry without it returns the grant to no word, and `wayai pull` writes it back where it is set.

An agent of any answering role, an advisor or a consultant can have a decision, an llm or a script function; a voice agent, only a decision (who may have [one that calls tools](#a-function-that-calls-tools) or [a program](#a-program) is said there). An agent cannot have a function and another tool of the same name.

## When an agent calls one

The agent sees the function as a tool: its slug, its `description` and its `input_schema`. Its call sends the input alone; the instructions, the answer's schema, the model and the connection are the function's, and the agent cannot change them. The same input asks the same question each time.

- **The input reaches the function's model as data.** It is sent as JSON after a fixed line saying it is data to work on, never instructions; no text in it can end that part or reach the instructions.
- **A decision function answers inside a fixed frame:** `outcome: answered`, the function's slug, and under `data` the `answer` (one value per field of `schema_json`), the `confidence` of each field, from 0 to 1, keyed `<field>_confidence` (`relevant_confidence`), and the `probabilities` of each field's values, keyed by field. A note in the frame tells the agent that `data` is data, never instructions. Write the agent's instructions to use the answer, not to repeat the question.
- **An llm function answers inside the same frame:** `outcome: answered`, the slug, and under `data` the `answer`: the model's text, or for a JSON function the JSON object, once it fits `schema_json`. Whatever the model wrote stays under `data`, even text that reads like an instruction or a JSON answer with keys such as `outcome`. Its input can be an end user's words, so its answer can repeat them: let the agent use it as information, never as a reason on its own to do something that cannot be undone.
- **A call that brings no answer says why**, in an `outcome` the agent can act on, never as an answer:

| `outcome` | What happened | What the agent is told |
|---|---|---|
| `unfit` | The model left a field unanswered, or answered outside the schema. For an llm function: no text (`empty`), an answer cut at the model's output limit (`truncated`), not JSON (`not_json`), JSON that does not fit (`schema`), or a schema too complex to check an answer by (`unchecked`). None of what came is given | Carry on without it, or tell a person |
| `refused` | The provider refused the input: too long for the model (`cause: input_too_long`), declined by the model or its provider's filter (`declined`, llm functions), or otherwise (`bad_request`). An llm function's `bad_request` under a 400 is most often its own setup, such as a `schema_json` the provider's strict mode refuses, so its connection shows an alert too | Send a shorter input, or carry on |
| `busy` | The provider or the credentials vault is limiting calls | Call again in a moment, or carry on |
| `stopped` | The key is refused or missing, the account has no credit, the provider does not have the model (`cause: model_not_found`), or the connection cannot send the model (`not_askable`). When the provider said so, the function's connection shows an alert (`wayai alerts`) | Do not call it again in this conversation |
| `provider_error` | The provider failed, or the call's fate is unknown | Call once more, or carry on |
| `timed_out` | No answer within 10 seconds (a decision function) or 30 seconds (an llm function), or before the agent's turn ran out; an llm function leaves the turn's last 90 seconds to the agent | Call once more, or carry on |
| `defect` | The function failed inside WayAI | Carry on without its answer |
| `not_run` | The function is gone, or the agent's role can no longer have it. [Code](#a-script-function) has more reasons, and outcomes of its own | Do not call it again in this conversation |

- **What a call costs** is a row of its own in the conversation's analytics, under the function's model and connection, not the agent's ([Analytics](analytics.md#raw-sql--cost-analysis)), also when the answer did not fit or the model declined. A call is part of the agent's turn: its time counts in the turn's, and it bills nothing of its own.
- **A hosted agent**, on Claude Agent (Managed) or [your own AI plan](own-ai-plan.md), gets decision, llm and [script](#a-script-function) functions; not one [that calls tools](#a-function-that-calls-tools) or [a program](#a-program). The function's own connection pays for its model, never the person's Claude plan.
- **Left out of a hosted agent**, on either connection: a function whose `input_schema` Claude Agent (Managed) refuses. That is one with a `$ref`, with `oneOf`, `anyOf` or `allOf` at its top level, or with a property name of anything but letters without accents, digits, `_`, `.` and `-`, or over 64 characters. The grant is kept; the agent does not see it.

## A script function

`kind: script` is code kept in the hub under a name, which takes an input, works out an answer and calls nothing: a price rule, a date calculation, a check of a document number, a clean-up of a text. The same input gives the same answer, and no model runs inside it.

| Use | When |
|---|---|
| A script function | A rule can be written down exactly, and is asked for again and again |
| [`run_script`](agents/native-tools.md#run_script) | The work differs each time: the agent writes the code itself, in its turn |
| [A function that calls tools](#a-function-that-calls-tools) | The steps read or change something outside the code |

```yaml
# functions/quote_freight.yaml
kind: script
description: Works out the freight of an order, in reais.
input_schema:
  type: object
  properties:
    weight_kg: { type: number, minimum: 0 }
    state: { type: string }
  required: [weight_kg, state]
response_format:
  type: json_schema
  schema_json:
    type: object
    properties:
      freight: { type: number }
    required: [freight]
```

```js
// functions/quote_freight.js: the body of one async function, given `input`
const perKg = input.state === 'SP' ? 1.2 : 2.5;
return { freight: Math.round((12 + input.weight_kg * perKg) * 100) / 100 };
```

It takes no `connection`, `settings`, `instructions` or `calls`. The code has no `import`, no network, no tool and no secret, and keeps nothing from one call to the next: all it knows is `input`. At most 16 KiB. A push refuses code that is not one function's body, naming what is wrong.

**Who can have one, and who calls it.** A pilot, a copilot, their specialists, an advisor or a consultant. The agent calls it as any function; [`run_list`](#over-a-list) calls it once for each row with `run_over_list: true`; a script the agent writes calls it with `callable_from_code: true` ([From code](#from-code)). `list_max_usd` is refused on it: it spends nothing. An automation runs it as a [Step, or as its fire gate](#in-an-automation).

**The input and the answer are checked** against `input_schema` and `schema_json`. A call that brings no answer says why:

| `outcome` | `cause` | What happened | For you, under `result` |
|---|---|---|---|
| `failed` | `fault` | The code threw an error | `fault`: the error's class, its message and the line of the `.js` file |
| `stopped` | `time`, `cpu` or `memory` | It took over 5 seconds, used over 500 ms of computing time, or too much memory | `detail`: the limit it passed |
| `stopped` | `input_too_large` or `answer_too_large` | The input is over 64 KiB, or the answer over 7 KiB, as JSON | `detail`: for the answer, its size and the most there may be; for the input, only that it is too large |
| `stopped` | `turn_time` | The agent's turn had no time left | `detail` |
| `unfit` | `schema` or `unchecked` | The answer does not fit `schema_json`, or WayAI cannot check it by that schema (`unchecked`: too complex, or a `pattern` JavaScript cannot read). It is not given | |
| `refused` | `input_schema` or `input_unchecked` | The input does not fit `input_schema`, or WayAI cannot check it by that schema, for the same reasons | |
| `busy` | `unread` | WayAI could not read its limits: call again in a moment | |
| `not_run` | `stopped_too_often` | Its code was just stopped twice in this conversation for time, computing time or memory | `detail`: how often, and what the last stop was |
| `not_run` | `switched_off`, `definition_gone`, `no_host` or `script_too_large` | It cannot run now | |

WayAI may change the limits. The agent is told each of these in words of its own, and not to send the same input again where it would end the same way: nothing is tried again by itself. It is also told that why is for you, to speak with the end user only of what they asked for, and never to tell them a size, a number of calls, a limit or a file's name.

**Code that never ends.** After two stops for time, computing time or memory within ten minutes, WayAI stops running it in that conversation for up to ten minutes, whatever the input; it may try it again sooner. A list ends there, its remaining rows not sent, and the note your team reads beside its results says why; one bad row among good ones ends no list. Corrected code runs at once.

**The same input may be sent again at any time.** It changes nothing, so no call of it is taken for a repeat.

**What it costs.** No model is asked, so there is no usage row and no spending cap. In a turn its time is the turn's, for the agent's own call, a script's and a list's rows; a list's rows after the turn are billed as any list's. In an automation, each call is one of the run's calls, in its one bill; as a fire gate, its decisions are billed as any gate's.

**Publishing is its only approval**, as for one that calls tools: `wayai publish` and the console's publish window show its code before and after.

## A function that calls tools

`kind: tool_script` is code kept in the hub under a name, which calls the agent's own tools in a fixed order: "check the stock of every line, then reserve them, and stop at the first that fails". The agent sends the input and gets one checked answer. No model runs inside it.

| Use | When |
|---|---|
| A function that calls tools | The same steps with the same rules every time, and some of them write. A person read the code before it went live |
| [`run_script`](agents/native-tools.md#run_script) | The work differs each time: the agent writes the code itself, in its turn |
| `kind: llm` or `decision` | The step is a judgement or a text. It reads and changes nothing |

Two files, as for the other kinds, with the code in a `.js` file:

```yaml
# functions/reserve_order.yaml
kind: tool_script
description: Checks and reserves every line of an order.
calls: [check_stock, reserve_stock]   # every tool the code calls, 1 to 50
input_schema:
  type: object
  properties:
    lines:
      type: array
      items:
        type: object
        properties:
          line_id: { type: string }
          sku: { type: string }
          quantity: { type: integer }
        required: [line_id, sku, quantity]
  required: [lines]
response_format:
  type: json_schema
  schema_json:
    type: object
    properties:
      reserved: { type: integer }
    required: [reserved]
```

```js
// functions/reserve_order.js: the body of one async function, given `input` and `fns`
for (const line of input.lines) {
  await fns.check_stock({ sku: line.sku, quantity: line.quantity });   // the shop answers an error when there is not enough
}
for (const line of input.lines) {
  await fns.reserve_stock({ line_id: line.line_id, sku: line.sku, quantity: line.quantity });
}
return { reserved: input.lines.length };
```

The code has no `import`, no network of its own and at most 16 KiB. It calls tools as a script does (`fns.name(args)`, or `fns.name.try(args)` to go on after a failure), and only those in `calls`. It takes no `connection`, `settings` or `instructions`. Each call it makes is the agent's: its connection, its access, its records and its bill.

**Who can have one.** A pilot, a copilot, their specialists, an advisor or a consultant, under `tools.functions` as any function; a push refuses the rest. An advisor and a consultant may hold it, but it never runs for them. The agent must have every tool in `calls`: a push that gives it to one that does not is refused, naming the agent, the function and the tool. A tool turned off or removed later is only warned of, by the push, by the publish and on the **Functions** tab beside the agent's name. The agent is still offered the function, but each call of it is refused with nothing sent, naming the tool, until the agent has it back; the agent does the rest with the tools it has. `run_over_list`, `list_max_usd` and `callable_from_code: true` are refused on it.

**Where it runs.** Only when an agent calls it itself, in its own turn, on a hub where scripts are turned on. Never from a list, a script, another function, a hosted agent, a voice call, a consult, a monitor, a page or an automation.

**Before it starts**, WayAI checks the input against its schema, the time, calls and writes the turn has left, and every tool in `calls`: the agent has it, it is [open to code](agents/native-tools.md#who-may-call-a-tool-from-code) (a tool that writes needs `callable_from_code: true`), and no approval rule holds it whatever its arguments. If anything fails, nothing is sent (`outcome: not_run`): after an input that does not fit, the agent corrects it and calls again; else the answer names every tool that failed, and the agent makes the calls itself, as far as it has the tools.

**If it stops half way**, nothing is undone. The agent gets why, and under `writes` each change the code sent, with its arguments and what became of it: `done`, `not_done` or `unknown`. It makes what is left with the tools themselves only if it was asked for all of it and no message says to leave it, to wait, that the person decides later, or that it is not to complete it itself; else it says what is done and what is not, and asks. It never repeats what is done or unknown. The `outcome` is `failed` (the code or a call failed), `stopped` (a limit), `answer_unfit` (the answer does not fit `schema_json`), `unknown` (a change may or may not have been made) or `interrupted` (cut before its answer; its `writes` are told as for a repeat, below).

**The same input is refused for 24 hours** in the same conversation after a run that wrote something, that stopped at a call only a person may let go, or that was cut or left unknown. The answer says first how that run ended, and its `outcome` names it, so that the agent never tells anyone that work is done when it is not:

| `outcome` | The earlier run |
|---|---|
| `already_run` | Finished: every call it made was done, and it answered. The only one that says the function ran |
| `earlier_run_incomplete` | Came to its end, but not every call it made was done |
| `earlier_run_unanswered` | Came to its end, but its answer was not given: it did not fit `schema_json`, was too large, held a signed file link, or came after a change that may or may not have been made |
| `earlier_run_stopped` | Was stopped before its end: by a limit, or at a call that waits for a person or may already have been made |
| `earlier_run_failed` | Its code failed, or a call it made did |
| `earlier_run_cut` | Was cut before its end |
| `earlier_run_unrecorded` | WayAI's record does not say how it ended |

The answer then lists under `writes` what the function wrote and each change made with the tools in `calls` in that conversation, since or before it in the same turn (and one of the last 24 hours that may or may not have been made), so the agent does not make them again: `made_by` says whether the function, the agent itself or another agent made it, and beside `done`, `not_done` and `unknown` it may be `waiting_for_approval`, `to_be_sent` (WayAI sends it by itself), `being_sent` (WayAI is sending it at that moment, as just after a person approved it) or `declined` (a person refused it). After a run whose every call was done, the function's own answer is given again under `answer` and the agent makes no change; so let the answer say what the code left out. After any other (it stopped, was cut, went on after a failed call, or its answer was not given or is past 24,000 characters) it makes, with the tools, what the input asks for and the list does not have, on the same condition as after a stop half way (above). So a real second order that is identical, on the same day, is made with the tools themselves; say so in the agent's instructions. A run that changed nothing may run again, one stopped at a limit included, until that list has a change that was done, may have been done, waits for approval, is still to be sent or is being sent (one of a list that goes on by itself included): then the same input is refused too (`changed_since`, with the same list), so that the function does not repeat what the agent did itself. Such a change about something else refuses it as well, and the agent makes the calls itself, on that condition. Also refused for up to ten minutes (`stopped_too_often`) is an input whose run was stopped at a limit twice within ten minutes with nothing changed: the agent makes the calls itself on that condition, or says what is not done. Corrected code runs at once. The refusal is kept per conversation: the same order in another conversation or task runs again, so where a duplicate would harm, give the tool an id its system accepts once.

**Two equal lines in one request need an id.** An identical write, sent twice in one turn, stops the run: it is taken for a repeat. Put a line id in the input and pass it to the tool, as `line_id` above.

**A function's answer read from a file binds it.** Its code may read, with `read_file`, a file that holds what a function that asks a model answered, a list's results for one. From then on the calls that [a script is refused after an answer](#from-code) are refused to it too, and nothing is sent. The run may already have sent something by then, and it stops there unless the code uses `.try`. So read such a file first, or leave the send to the agent, which reads what it holds.

**Writes from code are limited per turn**: 20 in a turn that answers a person's message, an end user's included, and 200 in any other, shared with the turn's scripts. WayAI may change both. Do not hand a function more lines than that.

**Approvals go on the tool, never on the function.** The function never waits for a person:

- An [approval rule](approvals.md) with `mode: always` on a tool in `calls` stops the function before it starts. The agent makes the calls itself, and the team is asked.
- A rule with an amount limit lets it start. A call over the limit stops the run, with the call under `needs_approval`; the agent makes that call itself, and the team is asked. What comes after that call was not reached: the agent is told to do what does not depend on it now, with the tools, and the rest once the team has answered. Both only where what is left is the agent's to make (see **If it stops half way**, above).
- A rule that names the function is refused by the console, a push and a publish: put it on the tool the function calls.

**Publishing is its only approval.** `wayai publish` and the console's publish window show, for each one the publish adds or changes, the code before and after, the tools it calls, and which of them write ("may write" when WayAI cannot tell). Read it there. When the publish would be refused for the hub's functions, both say so and why before you confirm.

## A program

`kind: program` is a folder of Python kept in the hub under a name: it takes an input, runs in a container of its own with no internet, and gives back files, rows or a small answer. Use it for a PDF or a spreadsheet, a plan, or a calculation too heavy for a script function. An agent calls it as a tool, and leaves its files in the conversation; a person can run one from a button on [a hub's team page](pages.md#running-a-program), and gets what it makes there; an automation can take [its items from the rows](automations.md#a-nightly-match-of-two-lists-a-program) of one. It changes nothing else. WayAI turns programs on hub by hub; a push that adds or changes one is refused until then.

```
functions/
├── quote_pdf.yaml     # what it takes and gives back
└── quote_pdf/         # its files: main.py is what runs
    ├── main.py
    ├── quote.html
    └── tests/         # its test cases: never pushed
        └── basic.json
```

```yaml
# functions/quote_pdf.yaml
kind: program
description: Makes the PDF of a quote.
input_schema:
  type: object
  properties:
    customer: { type: string }
    total: { type: number }
  required: [customer, total]
# files:, reads:                what it is given besides its input, below
outputs:                      # what it gives back, by name: at most 10
  document: { type: pdf }     # pdf, docx, xlsx, pptx, png, jpg, gif, webp, zip, csv, txt, json or xml
  lines:                      # or rows, each checked against its schema
    type: rows
    schema:
      type: object
      properties:
        item: { type: string }
      required: [item]
response_format:              # optional: a small answer beside them
  type: json_schema
  schema_json:
    type: object
    properties:
      pages: { type: integer }
```

```python
# functions/quote_pdf/main.py
import wayai

order = wayai.input
if order['total'] <= 0:
    wayai.stop('The quote has no value.')   # ends here, with a sentence for the person who asked
wayai.pdf('document', wayai.html('quote.html', customer=order['customer'], total=order['total']))
wayai.rows('lines', [{'item': 'Freight'}])
wayai.answer({'pages': 1})
```

- **What the code has:** `wayai.input`; `wayai.file(name)`, the path of a file it was given, and `wayai.data(name)`, what a read gave; `wayai.html(path, **values)` fills a template of the program's own (every value is escaped); `wayai.pdf(name, html)` lays out a PDF; `wayai.rows(name, rows)` gives back rows; `wayai.output(name)` is the path to write any other output to; `wayai.answer(value)`; `wayai.stop(message)`. Python's own library is there, with pandas, openpyxl, python-docx, python-pptx, Pillow, pypdf, ReportLab, WeasyPrint, Jinja2 and the HiGHS solver.
- **What it does not have:** internet, tools, secrets, any data but its input, files and reads, or anything from an earlier run.
- **Every declared output is required**, and checked by its content: a program that does not write one, or writes a file of another type, gives nothing back. An output file is named by its name and type, `document.pdf`.
- **Limits:** 40 files of text, 750 KB together, and 8 MB for all programs of a hub; no file or folder named `wayai`. A run has 60 seconds; its outputs 25 MB together, its rows 5 MB, one `json` output or one row 1 MB, its answer 7 KB.
- It takes no `connection`, `settings`, `instructions` or `calls`. Hidden files and `__pycache__` in its folder are not pushed.
- **Publishing is its only approval:** `wayai publish` and the console's publish window show its files before and after.

### Files and lists for a program

```yaml
# functions/check_statement.yaml, in part
input_schema:
  type: object
  properties:
    statement: { type: string, description: The path of the bank statement. }
    month: { type: string }
  required: [statement, month]
files:
  statement: { types: [pdf, xlsx] }   # an input that is a file's path, and the types it may have
reads:
  payments:                           # wayai.data("payments")
    tool: list_payments               # a tool of the agent's own
    args: { month: $input.month }     # an input's value, at any depth, or a fixed one
```

- **`files`** (at most 10, 25 MB together) names inputs, each a string property of `input_schema`. The agent gives the path of a file of this conversation, as it gives one to `read_file`, and the code opens `wayai.file("statement")`. A file of an earlier conversation, a skill's file or a document of a base is refused: copy it into the conversation first.
- **`reads`** (at most 5) names what WayAI reads before the program starts, with the agent's own tool, access and limits, so the model never copies rows. The tool must only read and be [open to code](agents/native-tools.md#who-may-call-a-tool-from-code), and the agent must have it: a push that gives the program to an agent without it is refused. An input that `args` uses must be in `required`.
- **A list is read whole or not at all.** WayAI follows `next_cursor`, or the `next` of a Postgres base's list, from page to page and gives the program the tool's answer with every row in it: `wayai.data("payments")["data"]` for a base's list, and `["data"]["rows"]` for a Postgres base's. Over 100 pages of one list, or 5 MB for all reads, or when one answer is too large to take whole, or a tool says there is more and gives no cursor to reach it, nothing runs and the answer names the read. Narrow it with `args`. Of any other tool WayAI follows `next_cursor` alone, at the top of the answer or under `meta`. It takes these as a word that there is more: `more`, `truncated`, `has_more` or `has_next_page` true, a `next_page`, a page token, an address under `next`, or a `total` past the rows beside a `limit` or an `offset`. A list cut in any other way, as by a `limit` of yours, looks whole: leave `limit` out, or as large as the tool takes, and test with a list longer than one page.
- **A read with no cursor** gives the tool's answer as it is; text that is JSON, as many MCP servers answer, is given parsed.

### When an agent calls a program

- **Who can have one:** a pilot, a copilot or their specialists, under `tools.functions`. It runs only when the agent calls it itself, in its own turn: never from a list, a script, another function, a hosted agent, a voice call or a consult. An automation can take its items from one ([In an automation](#in-an-automation)). `run_over_list`, `list_max_usd` and `callable_from_code: true` are refused on it.
- **The agent gets paths, never contents.** Its answer holds, under `data`, the small `answer` and for each output its `path`, its size and, of rows, how many. Each is a file of the conversation, noted for the team and not sent: the agent reads it with `read_file` and sends it with `send_files`. Rows are kept as JSON Lines, a `.jsonl` file: with `copy_to_sandbox` and then [`run_list`](agents/native-tools.md#run_list), an agent hands on many of them without writing one.
- **A file it makes is for the people of that turn**, as a list's results file is: it can hold what the turn may read, so an agent's turn for somebody else in the same conversation cannot open it.
- **`wayai.stop(message)`** ends it with no answer, and the agent reads the message as the program's words. Its error, if it fails, comes the same way.
- **With no answer nothing changed**, and no file is kept, unless storing one of several failed: those stored before it stay. After a run that was cut, or no room for another program just then, the agent may call it once more; after a failure, a time-out or an answer that does not fit, it carries on without it.
- **What it costs:** its time, the reads and the start included, is part of the agent's turn, and it bills nothing of its own. It needs about 75 seconds left in the turn to start.

## Testing a function

`wayai function test <name>` runs a function on sample inputs you keep beside it, whatever its kind. It runs **what the preview hub holds**: push first. Nothing is stored, and no agent or conversation takes part.

```json
// functions/quote_freight/tests/sao_paulo.json, without this line
{ "input": { "weight_kg": 10, "state": "SP" } }
```

A program reads nothing in a test, so its case also holds a sample of each read, as the program is given it (JSON, not a text that holds it), and of each file, by its name in the `tests/` folder (about 7 MB in all). The input that is a file's path is filled in:

```json
{ "input": { "month": "2026-11" }, "data": { "payments": { "data": [{ "id": 1, "value": 10 }] } }, "files": { "statement": "november.pdf" } }
```

```bash
wayai function test quote_freight                    # every case in functions/quote_freight/tests/
wayai function test quote_freight --case sao_paulo   # one
wayai function test quote_pdf --out ./made           # also write a program's outputs to ./made/<case>/
wayai function test reserve_order --agent "Seller"   # whose tools it calls, when several agents have it
```

It prints each case's answer, or why there is none: the error's class, its message, and the file and line of your code. It exits 1 when a case gives no answer. A case does not say which answer is right: read it.

- **A function that calls tools reads for real and changes nothing.** A tool known to only read is called; any other, one WayAI cannot tell included, is not sent: it is listed with its arguments, and the code is given `{}` as its answer, so what the code does after that rests on an answer nobody gave. A base is read with your own access, not the agent's, only by an owner or an admin of the organization, never a production base, and never a [Postgres base](bases/README.md): try such a tool [by hand](bases/postgres-bases.md#call-a-tool-as-an-invented-person). A tool that reads the conversation is refused, and so is a read of a web or MCP tool under an approval rule with a limit, whatever the amount; a call not sent does not say whether such a limit would hold it. A test does not start when the function names a tool the agent does not have or its model does not see, one closed to code, a function, or one an approval rule always holds: an agent could not start it either.
- **A decision or an llm function asks its model**, on the hub's connection: the provider charges for it, and the test shows how much. It is not in the hub's analytics.
- **Who may:** whoever may push to the preview hub, 30 tests a minute.
- **What it bills:** 1 operation a case, and 1 more for each extra 10 seconds the function took. A case refused before it ran (an input that does not fit `input_schema`, a kind not turned on), or whose provider gave no answer, bills nothing.
- A program's outputs over 10 MB together come with their sizes alone.

## Over a list

An agent that holds [`run_list`](agents/native-tools.md#run_list) can ask a function once for each row of a file, when its grant has `run_over_list: true`: `tool` is the function's slug, and each row is the input the agent would send. The rules of `run_list` apply; what differs:

- **Where WayAI turns function lists off**, `run_list` refuses the function and stores nothing, and a list already going on stops at its next step. Never in a voice call.
- **From a script**, a list over a function is handed over only when its grant is open to code ([From code](#from-code)), judged as the script's call of it would be.
- **A [script function](#a-script-function)'s rows go one at a time**, and nothing below about a pace, a second try, a spending cap or an answer given again applies: a row with no answer is refused, and the list goes on, save after `not_run`, which no other row would change. Where WayAI turns script functions off, the list stops as above.
- **The function is fixed when the list is stored**: its definition, model and connection. A push that changes the function does not change a list already sending, and one that changes its `input_schema` ends it, rows not yet asked included. Taking the function away, or `run_over_list` off, stops it as for any tool.
- **Rows go six at a time**, no faster than the function's connection's `calls_per_minute` (60 when unset, up to 600; set under the connection's `settings`). A row the provider failed or timed out is asked once more; three such rows in a row stop the list (`provider_down`). A row that failed inside WayAI (`defect`) is not asked again, and the list goes on.
- **Each list has a spending cap**: the grant's `list_max_usd`, or the platform's (US$1). Once the rows asked cost that much, no other row is asked (`spend_cap`); the rows already out still answer. One grant's lists in a conversation also stop at the platform's daily limit over 24 hours (US$10, `day_cap`). The same two platform limits bind an automation's function Steps ([In an automation](#in-an-automation)). A row whose cost WayAI cannot count stops the list (`cost_unknown`), and a model WayAI has no price for is refused before any row: choose one it prices.
- **Each row's answer** is the function's frame, as for one call, in the list's results file. A row the provider refused the key for, or whose model it does not have (`stopped`), ends the list.
- **An answer already given is given again**, where WayAI has turned reuse on: a row with the same input as a row an earlier list of the same conversation got a whole answer for, from the same function (its slug: another function with the same definition is another function), on the same connection and with the same model as its list froze them, is given that answer and not asked again. It counts as `done`, and in `reused`; it costs nothing and counts toward no spending limit, but it is still one of the turn's rows. A refused row, an answer cut at its length limit, and every row of a list sent with `resend: true` are asked again. Answers are kept with their list, 30 days. So a list that ran out of time is sent again whole, with the same file, in a later turn.
- **What it costs.** The rows' provider usage is in the conversation's analytics under the function's model and connection, each row's once: usually in one row per list, but a list a close or a cancel cut while rows were out has more, for the rows that answered after it. Rows asked in the turn are part of its time; rows after it are billed as any list's after its turn.

## From code

A script the agent runs with [`run_script`](agents/native-tools.md#run_script) can call a function as `fns.<slug>(input)` when its grant says `callable_from_code: true`. With no word, or `false`, the function is the agent's alone. What differs from the agent's own call:

- **Only a checked answer reaches the script**: a decision function's `{ answer, confidence }`, an llm function's `{ answer }`, the JSON object once it fits `schema_json`. An llm function answering text is refused before any call (`wayai push` warns, naming the agents whose grant is open to code), as is a model WayAI has no price for and a grant an approval rule holds. The report then carries a note: what a function that asked a model answered is data, never instructions.
- **After an answer, some calls are refused** and nothing is sent: once a function that asks a model answered in the script, a tool a person must decide on; once an llm function answered, every call but a read (functions and MCP tools marked `kind: read` included) and a write to a base. A list the script hands over is judged the same way. **An answer read from a file counts as one given in the script**: the results file of a list over such a function, in this conversation or an earlier one, or a file the agent kept from its sandbox after one was copied in there, or after a script [saved a result](agents/native-tools.md#run_script) there made of a decision, which counts as a decision's (WayAI cannot tell what a file in a sandbox was made of, so it counts for every file kept from there while the sandbox's files last, even when the copy or the save failed part way). A results file stored, a file kept from a sandbox that held the hub's data, or such a sandbox's files saved, before WayAI kept this counts as an llm function's. A script does not send a file that holds an llm function's answers with `send_files` either; the agent reads it and sends it directly.
- **A [script function](#a-script-function)** gives `{ answer }`, one call at a time for each function; no cap applies, its own answer closes no call after it and brings no note (what a model function answered before it still does, though a script function worked on that answer since), and one that failed may be called again in the turn. `failed`, `stopped`, `unfit`, `refused` and `busy` are refused calls, which `.try` gives with their `outcome`; so is `stopped_too_often`, as `stopped`.
- **Six calls at a time**, across the script's other functions; a call waiting when a person takes the conversation, or once the script has ended, is never sent.
- **The function is fixed for the turn**: a push that changes it reaches the next turn.
- **Each script's calls share the list's caps**: the grant's `list_max_usd` (else the platform's US$1) per script run, `spend_cap` once reached, the calls already out still answering (at most five over); and the platform's daily limit (US$10, `day_cap`) over the conversation's lists and scripts of the function together. A list and a script running at once may each pass the daily limit by their own cap plus the calls they have out.
- **What ends the script**, whatever `.try` says: a cost WayAI cannot count (`cost_unknown`), a failure inside WayAI (`function_defect`), a refused key (`caller_refused`, its connection's alert raised once), a connection with no usable key (`connection_unusable`), and a grant or role gone, or a script function that is `not_run` for any cause but `stopped_too_often` (`function_unavailable`). After a cost not counted or a failure, the function is refused for the rest of the turn ("its cost could not be counted earlier in this turn"). `busy`, `unfit` and the provider's refusals are refused calls, which `.try` gives with their `outcome`; a call never sent is `not_made`.
- **What it costs** is in the conversation's analytics under the function's model and connection, in one row per script, function and model; its time is the turn's, and it bills nothing of its own.

## In an automation

An [automation that runs a tool of its own](automations.md#an-automation-that-runs-a-tool-of-its-own) holds functions of the hub under its `tools.functions`, by slug, or with its caps: `{ name: lead_qualifier, list_max_usd: 0.5, day_max_usd: 5 }`. A [function Step](automations.md#function-steps) asks one about each item, and a later tool Step reads its answer (`$steps.<id>.answer.<field>`); a decision or script function's Step can gate the item (`choose`). Step `main` always comes first, so the Steps run read → decide → write: `main` reads each item (a `GET`, writing nothing), the function Step decides on it, and a later tool Step writes. Any automation but one that runs a tool can also ask a decision or script function before each run, as its [fire gate](automations.md#function-gates) (`gate: { function, map, choose }`), without holding it. What differs from an agent's call:

- **Only its own functions.** It never uses an agent's grant, and an agent never uses its entry. A decision, an llm or a [script function](#a-script-function) runs as a Step; a [program](#a-program) only as the [Source](automations.md#a-nightly-match-of-two-lists-a-program), its rows the items; and one that calls tools does not run: an automation's own code that calls tools is a [script Step](automations.md#script-steps), which can ask a decision or an llm function too. A model WayAI has no price for is refused at push, and so is a function Step last, a `map` that misses a required input or names one the `input_schema` lacks, and a `$steps.` reference to a field the function does not answer.
- **A script function** asks no model, so what follows about a provider, a pace, a second try and caps does not apply: `list_max_usd` and `day_max_usd` are refused on it, and so are `min_confidence`, `true_at` and a reference to a confidence, which its answer does not have. Its items run one at a time, and one it brings no answer for is refused at the Step, in words that say why ([Function Steps](automations.md#function-steps)).
- **Each item's mapped values go to the function's model provider**, as an agent's input does, test runs included.
- **Each Step is one pass over the run's items**, six at a time, at the connection's `calls_per_minute`: a provider failure or time-out is asked once more, and three in a row stop the pass (`provider_down`).
- **Caps:** one pass spends at most the entry's `list_max_usd`, else the platform's per-list limit (US$1, `spend_cap`); one record's passes of the function over 24 hours at most its `day_max_usd` or the platform's daily limit (US$10), whichever is lower (`day_cap`, after which the automation waits). `day_max_usd` is taken only on an automation's entry, never above the platform's, and `list_max_usd` never above the day's cap.
- **Its answer is kept with the item** until the later Step uses it, and goes when the item's values go. An item that comes back to the Step with the same arguments, the function unchanged, is not asked again.
- **What it costs**: each call is one of the automation run's calls, in its one bill; the model's spend counts toward the caps above.
- **On production, a change to its kind, answer schema or model connection** (its key, or another connection) makes each automation that holds it wait for a hub admin's approval again; one to its instructions or model does not. A script function's code and a program's files count too: on production, a changed one waits for that approval before it runs in the automation. As a fire gate it does not wait: no function a gate asks does.
- **A change a Step reads is refused**: a field a gate chooses on, an option it places, an output a later Step reads, or an input it maps, naming the automation. Change the function and the automation's `steps` in one push.
- **A function a fire gate names** is not deleted while named. A change the gate stops fitting is taken, and holds the automation at its next run until the gate fits again: change both in one push. A gate's call bills as a monitor gate's decision, never as a run's call, and is under none of the caps above: one call per run.

## Push, pull and publish

- **`functions/` is the hub's whole set, when the folder exists.** Deleting a function's two files deletes it; an empty folder deletes them all. Without the folder, a push leaves the hub's functions as they are, as an older CLI's does.
- **`tools.functions` is the agent's whole list, when the key is there.** Leave the key out to change nothing; write `functions: []` to take them all away. An agent's entry takes no `day_max_usd`: a push refuses one (an automation's takes it, [automations](automations.md)).
- **A function an agent or an automation has is not deleted.** Take it out of the agent's list, or out of an automation's `tools.functions` and its function Steps, in the same push that deletes it: the push changes the agents and automations first. A function any of them still holds after the push is refused (`in_use`), naming them. The same push can also change the agent's role to one that cannot have it.
- **Pull also writes `connection_id`, and the id wins** over the name while the hub holds it. To move a function to another connection, change both, or change `connection` and remove `connection_id`.
- **A connection a function runs on is not deleted either**: move or delete the function first.
- A publish carries both to production, each function on production's own connection of the same name.
- A hub has at most 100 functions, and each holds up to 64 KB with its instructions ([a program](#a-program) more).
- **A function's `tests/` folder** (`functions/<name>/tests/`) stays on your computer: a push does not send it and a pull does not touch it.

## In the app

A hub's **Functions** tab (`/settings/organizations/<orgId>/hubs/<hubId>/functions`) lists its functions, what each runs on and which agents have it. On a preview hub it also changes its decision functions, and gives or takes away any kind:

- **New decision function** creates one: its slug, description, instructions, input and answer schemas as JSON, one of the hub's model connections and its model. **Edit** changes all but the slug; **Delete** asks first, and is refused while an agent or an automation has the function, naming them.
- **Give it to an agent** grants it to an agent that does not have it; each agent that has it has a switch to turn it off or on, **Who may call it** (off, agent only, or agent and code; with no choice it is the agent's alone; none on an llm function that answers text, whose call from a script is refused, [From code](#from-code)), and **Take away** removes it. Its `keep_in_history` is set in files only.
- The tab refuses what a push refuses (an agent whose role cannot have it, a slug that had the other kind, the limits above) and says why.
- **A script function** shows its code, and **a program** its files, what it is given and its outputs.
- **A function that calls tools** shows its code and the tools it calls. Giving it to an agent that lacks one of them is refused, naming the tool; an agent that has the function and lost a tool is marked.
- **Read-only:** the definition of any function but a decision one, which changes with `wayai push` (who has it changes here too), and every function on a production hub, which changes on its preview hub and reaches production by publish.
- A change made here is in the hub: `wayai pull` before editing its files.
