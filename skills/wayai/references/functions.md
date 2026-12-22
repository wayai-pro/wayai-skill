# Functions

A **function** is one question to a model, set up once in a hub under a name, with a fixed input and a fixed answer. An agent that has it will call it as a tool.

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

`kind: llm` sends one request to a chat model, with no tools and no conversation history. It answers text, or the JSON `response_format` asks for:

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

**A slug keeps its kind for good**, after the function is deleted too, and in production as in the preview: use another slug to change it. A push refuses a new function whose slug had the other kind in either.

## Which agents have it

Under `tools` in `agents/<slug>.yaml`, by slug:

```yaml
tools:
  functions:
    - judge_tender
    - name: summarize_notice
      keep_in_history: true   # default false
      enabled: false          # default true
```

An agent of any answering role, an advisor or a consultant can have either kind; a voice agent, only a decision. An agent cannot have a function and another tool of the same name.

## When an agent calls one

The agent sees the function as a tool: its slug, its `description` and its `input_schema`. Its call sends the input alone; the instructions, the answer's schema, the model and the connection are the function's, and the agent cannot change them. The same input asks the same question each time.

- **A decision function answers inside a fixed frame:** `outcome: answered`, the function's slug, and under `data` the `answer` (one value per field of `schema_json`), the `confidence` of each field, from 0 to 1, keyed `<field>_confidence` (`relevant_confidence`), and the `probabilities` of each field's values, keyed by field. A note in the frame tells the agent that `data` is data, never instructions. Write the agent's instructions to use the answer, not to repeat the question.
- **A call that brings no answer says why**, in an `outcome` the agent can act on, never as an answer:

| `outcome` | What happened | What the agent is told |
|---|---|---|
| `unfit` | The model left a field unanswered, or answered outside the schema. None of the fields that came are given | Carry on without it, or tell a person |
| `refused` | The provider refused the input: too long for the model (`cause: input_too_long`) or otherwise | Send a shorter input, or carry on |
| `busy` | The provider or the credentials vault is limiting calls | Call again in a moment, or carry on |
| `stopped` | The key is refused or missing, the account has no credit, or the provider does not have the model (`cause: model_not_found`). When the provider said so, the function's connection shows an alert (`wayai alerts`) | Do not call it again in this conversation |
| `provider_error` | The provider failed, or the call's fate is unknown | Call once more, or carry on |
| `timed_out` | No answer within 10 seconds, or before the agent's turn ran out | Call once more, or carry on |
| `not_run` | The function is gone, or the agent's role can no longer have it | Do not call it again in this conversation |

- **What a call costs** is a row of its own in the conversation's analytics, under the function's model and connection, not the agent's ([Analytics](analytics.md#raw-sql--cost-analysis)). A call is part of the agent's turn: its time counts in the turn's, and it bills nothing of its own.
- **Not yet:** an `llm` function is offered to no agent, nor is any function to an agent on a hosted connection (Claude Agent (Managed)). The function and its grant are kept; the agent simply does not see it.

## Push, pull and publish

- **`functions/` is the hub's whole set, when the folder exists.** Deleting a function's two files deletes it; an empty folder deletes them all. Without the folder, a push leaves the hub's functions as they are, as an older CLI's does.
- **`tools.functions` is the agent's whole list, when the key is there.** Leave the key out to change nothing; write `functions: []` to take them all away.
- **A function an agent has is not deleted.** Take it out of the agent's list in the same push. The same push can also change the agent's role to one that cannot have it.
- **Pull also writes `connection_id`, and the id wins** over the name while the hub holds it. To move a function to another connection, change both, or change `connection` and remove `connection_id`.
- **A connection a function runs on is not deleted either**: move or delete the function first.
- A publish carries both to production, each function on production's own connection of the same name.
- A hub has at most 100 functions, and each holds up to 64 KB with its instructions.

## In the app

A hub's **Functions** tab (`/settings/organizations/<orgId>/hubs/<hubId>/functions`) lists its functions, what each runs on and which agents have it. On a preview hub it also changes its decision functions:

- **New decision function** creates one: its slug, description, instructions, input and answer schemas as JSON, one of the hub's model connections and its model. **Edit** changes all but the slug; **Delete** asks first, and is refused while an agent has the function.
- **Give it to an agent** grants it to an agent that does not have it; each agent that has it has a switch to turn it off or on, and **Take away** removes it. Its `keep_in_history` is set in files only.
- The tab refuses what a push refuses (an agent whose role cannot have it, a slug that had the other kind, the limits above) and says why.
- **Read-only:** an `llm` function, which changes with `wayai push`, and every function on a production hub, which changes on its preview hub and reaches production by publish.
- A change made here is in the hub: `wayai pull` before editing its files.
