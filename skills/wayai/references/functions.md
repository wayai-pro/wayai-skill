# Functions

> **Not available yet.** A push saves a hub's functions, but no agent can be given one, and nothing runs them. Do not plan a hub around them, and do not offer them to the user. Until this note is gone, a push that lists one under an agent's `tools.functions` is refused for that agent's entry, and a push with a `functions/` folder says that nothing runs them.

A **function** is one question to a model, set up once in a hub under a name, with a fixed input and a fixed answer. An agent that has it will call it as a tool.

## Files

```
hubs/<hub-folder>/
└── functions/
    ├── judge_tender.yaml   # what it is and what it runs on
    └── judge_tender.md     # its instructions
```

The file name is the function's **slug**, the name an agent calls it by: lowercase letters, digits, `_` and `-`, starting with a letter, up to 64 characters. It cannot start with `org_` or be a native tool's name. A new slug is a new function.

`kind: decision` asks a decisions model closed questions. It runs on an OpenRouter or TypeSafe connection, names a numbered model, and answers only enum, boolean and bounded-integer fields:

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

## Push, pull and publish

- **`functions/` is the hub's whole set, when the folder exists.** Deleting a function's two files deletes it; an empty folder deletes them all. Without the folder, a push leaves the hub's functions as they are, as an older CLI's does.
- **`tools.functions` is the agent's whole list, when the key is there.** Leave the key out to change nothing; write `functions: []` to take them all away.
- **A function an agent has is not deleted.** Take it out of the agent's list in the same push. The same push can also change the agent's role to one that cannot have it.
- **Pull also writes `connection_id`, and the id wins** over the name while the hub holds it. To move a function to another connection, change both, or change `connection` and remove `connection_id`.
- **A connection a function runs on is not deleted either**: move or delete the function first.
- A publish carries both to production, each function on production's own connection of the same name.
- A hub has at most 100 functions, and each holds up to 64 KB with its instructions.
