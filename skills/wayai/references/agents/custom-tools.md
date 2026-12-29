# Custom Tools

Create custom API integrations for agents using REST API connections (`type: Tool`, `service: REST API`).

## Table of Contents
- [Overview](#overview)
- [Creating a Custom Tool](#creating-a-custom-tool)
- [Tool Configuration](#tool-configuration)
- [Placeholder System](#placeholder-system)
- [composed_tools (side effects on success)](#composed_tools-side-effects-on-success)
- [Examples](#examples)

---

## Overview

Custom tools allow agents to call external APIs. They require:
1. A **REST API connection** (API Key, Basic Auth or Bearer Token) — declared in `hub.yaml` and created by `wayai push` without its key, or added in the UI with its key typed in. Its key is entered on the connection, never an org credential: set or rotate it with `wayai set-connection-credential` ([Keys entered on the connection](../connections.md#keys-entered-on-the-connection-rest-api-external-resources-mcp-server)). Give it the API's **base URL**: a connection's credential is only sent to its base URL's origin, so a connection that holds a credential takes no tool until it has one, and moving the base URL to another origin clears the credential ([Moving a connection's base URL](../connections.md#moving-a-connections-base-url)). Put the key in a connection header (`{{api_key}}`) rather than only in a tool's: a key is stored for the requests the connection sends, and a tool that later sends it somewhere else (a path off the base URL's, another header) clears the connection's key, which is then entered again ([Keys entered on the connection](../connections.md#keys-entered-on-the-connection-rest-api-external-resources-mcp-server))
2. A **custom tool** attached to an agent — defined in `agents/<slug>.yaml` under the agent's `tools.custom` section

### Hosted agents

An agent on a hosted agent connection ([Claude Agent (Managed)](../connections.md#claude-agent-managed)) calls its custom tools too, and the platform runs each call as it runs a model-connection agent's: the connection's credential stays in WayAI, a write of a tool with an `idempotency_header` sends its call's key there, and an interrupted call is run again, answered as unknown, or handed to your team as [If a call is interrupted](#if-a-call-is-interrupted) describes. A custom tool whose `composed_tools` include `close_conversation` or `update_kanban_status` is not given to a hosted agent: a hosted agent's close or kanban move takes effect only once its reply is delivered, and a composed one would run with the tool, before it. Give the agent those tools themselves instead.

---

## Creating a Custom Tool

### Via Files + CLI (Recommended)

Add custom tools to the agent's YAML file (`agents/<slug>.yaml`) under `tools.custom`, on a connection `hub.yaml` declares (a push creates a REST API connection without its key, which is then set on the connection):

```yaml
# agents/order-agent.yaml
name: Order Agent
role: Pilot
connection: anthropic
tools:
  custom:
    - name: get_order_status
      description: Retrieve the current status of a customer order
      method: get
      path: /orders/{{order_id}}
      connection: my-api-connection    # Must match a connection name
      # no keep_in_history: a status changes, so the agent calls again
    - name: create_ticket
      description: Create a new support ticket
      method: post
      path: /tickets
      body_format: json
      connection: my-api-connection
      keep_in_history: true            # later turns see the ticket it created
```

#### Names in a file

A tool has one name: the one the agent is offered and calls it by. Write it as `name`, and as `config.name` too if the entry has a `config`. A `config.name` decides whenever it states a name, with an `id` or without, so a file pushed again unchanged leaves the tool as the first push did. When the two differ:

- **A new entry** takes `config.name`. `wayai diff` and `wayai push` warn that `name` is not used, and the file reads `config.name` after the push.
- **An entry with its `id`** is renamed by editing `config.name`, or both, and `name` follows. Editing `name` alone beside a `config.name` that states the old name does not rename it: the tool keeps its name, with the warning. With no name in `config` (or no `config`), editing `name` renames it.
- **An entry with no `id`** is matched by `config.name`, then by `name`: editing `config.name` alone renames it, but editing both makes a new tool and removes the old one. Editing `name` alone does not rename it, with the warning.

`wayai pull` lists a `name` the push would not use and asks before replacing the file.

The name must match `^[A-Za-z_][A-Za-z0-9_-]{0,63}$`, which every model provider accepts: letters, digits, `_` and `-`, starting with a letter or `_`, at most 64 characters. A new name or a changed one outside that is refused, and the error names the field to change. Two new entries of one name on an agent are refused too, as is a new entry with the name another entry already has. So is a new or changed name that is a native tool's (`read_file`, `close_conversation`, assigned to the agent or not), or that another tool of the agent goes by, is offered under or has as its label once the push is done (a native, MCP or custom tool), since a call by that name would run only one of them; each refusal names the field to change. A name a stored tool already holds is never refused, so a pulled file pushes back unchanged, except for a tool stored as text, whose `config` is written as a new one ([tool_config Schema](#tool_config-schema)). Adding a native tool to an agent that already has a tool going by its name, or offered under it, is refused too, in the console, through the API and by a push, unless the same push removes or renames that tool. A push refuses a delegation tool added beside another tool going by its name the same way (its own tool's rows for other targets aside, which share the name), and a native or delegation tool added in the same push as an MCP tool of its name, whose MCP tool it writes. A push (and `wayai diff`) refuses an MCP tool added beside another tool going by its name too ([Assigning MCP tools via GitOps](native-tools.md#assigning-mcp-tools-via-gitops-toolsmcp)).

A new custom tool needs a `connection`: an entry with none is refused, naming the agent and the tool, before anything is written. An entry that updates a stored tool and names none leaves the tool on its connection.

A tool already stored under two names, or under a name outside that form, still pushes unchanged, with a warning on every `wayai diff` and `wayai push`: under two names, its calls answer `Tool not found` until you set `name` and `config.name` to one name.

#### Descriptions in a file

A tool has one description: what the agent is told it does. Write it as `description`, and as `config.description` too if the entry has a `config`; either alone is enough, and the other takes it. A `config.description` that states text decides, with an `id` or without, so a file pushed again unchanged leaves the tool as the first push did. When the two differ:

- **A new entry** takes `config.description`. `wayai diff` and `wayai push` warn that `description` is not used, and the file reads `config.description` after the push.
- **A stored tool** changes its text when you edit `config.description`, or both. Editing `description` alone beside a `config.description` that states text changes nothing, with the warning, and blanking it changes nothing either. A pulled file holds both, so edit both.
- **A `config.description` that is blank**, or still holds the old form's `Function description`, states nothing: `description` is used.

`wayai pull` lists a `description` the push would not use and asks before replacing the file.

An agent is not offered a tool with no description, so a new entry with none, or an edit that leaves a tool with none, is refused before anything is written, and the error names the field to fill. `Function description` counts as no text. So a new entry whose only `description` is blank or `Function description` is refused the same way, and so is changing a stored tool's text to either where `config.description` states none: a `config.description` that states text is used.

A tool already stored with no description still pushes unchanged, and other edits to it still save, with a warning on every `wayai diff` and `wayai push`: the agent is not offered it until you write one, and a blank or `Function description` does not count. A pulled file that creates such a tool on another hub is refused, because there it is new.

```yaml
# hub.yaml (connections section)
connections:
  - name: my-api-connection
    type: Tool
    service: REST API
    authentication_type: api_key        # REST API takes api_key, basic_auth or bearer
    base_url: https://api.example.com   # Required for tools on a connection that holds a credential
```

Then run `wayai push` to create the tools on the hub.

### Via UI

1. Hub → Agents → Select agent
2. Tools → Add Tool → Custom
3. Fill in configuration fields

**Tool Name** is the label people see. The agent calls the tool by the `name` in **Tool Configuration**, and that is also the `name` a `wayai pull` writes, so changing Tool Name later changes only the label. To change what the agent calls an existing tool, edit the `name` in Tool Configuration.

A new tool left on the default configuration takes its `name` from Tool Name (`My tool` becomes `my_tool`, with a number added if the agent already has that name or the name is a native tool's). A `name` you write yourself is refused if another tool on the agent goes by it, is offered under it or has it as its Tool Name, or if it is a native tool's, and the error names the field to change. Tools already stored under one name still save any edit that keeps it.

**Description** is required, and it is what the agent is told the tool does: it and the `description` in **Tool Configuration** are one description. Change either and the other follows; change both to different text and Tool Configuration's wins. A tool with no description anywhere is not offered to the agent.

---

## Tool Configuration

| Field | Description |
|-------|-------------|
| `tool_name` | The name the agent calls the tool by: the `name` in `tool_config` |
| `tool_method` | HTTP method: GET, POST, PUT, DELETE, PATCH |
| `tool_path` | URL path — either relative to connection base_url (e.g., `/orders/{{order_id}}`) or a full URL (e.g., `https://api.example.com/orders`). Full URLs are used as-is, ignoring base_url. A connection's credential is only ever sent to its base URL's origin (scheme, host and port), never past a redirect off it: on a connection that holds a credential, creating a tool whose URL leaves that origin, or editing a tool's path or connection so that it does, is refused (UI or `wayai push`); an existing such tool can still be edited in every other field, and its calls go out without the credential, or are refused when their address or body takes it ([A placeholder with no value](#a-placeholder-with-no-value)). A connection with no base URL takes no such tool — nor does one whose base URL has no fixed host (a `{{placeholder}}` host, or no `https://` or `http://` scheme), which has no origin, so its credential is sent nowhere. Publishing, syncing or replicating a hub copies an existing such tool as it is, and its calls are treated the same way. Supports `{{placeholders}}` |
| `tool_config` | OpenAI function schema (auto-generated or custom) |
| `tool_headers` | Additional headers array: `[{key, value}]`. Sent only to the host `tool_path` or the base URL fixes, never one an agent fills in. A redirect to another origin goes on without them and without the connection's headers; a redirect that would resend the body there is refused. |
| `tool_body_format` | Body encoding: `json` (default) or `form` (`application/x-www-form-urlencoded`) |
| `tool_instructions` | AI guidance for when/how to use the tool |
| `keep_in_history` | When `true`, this tool's call and result are kept in the agent's message history across turns. An entry without the key means `false`, on a new tool and on a stored one, so deleting the line turns it off. Write `true` on a new tool unless one of the exceptions in [State vs tool-history](prompt-principles.md) applies. When invoked via a meta tool (`get_tool_schema` or `execute_tool`), this flag AND-combines with the meta tool's own — both must be `true` to remain in history. See [native-tools.md](native-tools.md#meta-tools). |
| `expose_schema_to_llm` | When `false`, the tool's schema is excluded from the agent's inline tool list. Default `true`. The value is `true` or `false`, and a push refuses anything else. This is a prompt-token optimization — the tool stays executable via `execute_tool` (no access-control gating). Set this on the deferred tool itself; the meta tools stay exposed inline. See [native-tools.md](native-tools.md#meta-tools). |
| `idempotency_header` | A header your API reads to recognize a repeated request (e.g. `Idempotency-Key`). A write's call (any method but GET, HEAD, OPTIONS) that the platform records sends a key in it, unique to that call, so your API can tell a repeat of the call from a new one; a call the agent repeats because the first one's outcome is unknown sends the first one's key. A header name: letters, digits and dashes, at most 64; not one the platform sets (`Authorization`, `Content-Type`, `Host`, `Cookie`, …). The key replaces a `tool_headers` entry of the same name. See [If a call is interrupted](#if-a-call-is-interrupted). |
| `replay_override` | `rerun` or `reconcile`: what may follow a call of this tool whose outcome was lost, when you know better than its method. See [If a call is interrupted](#if-a-call-is-interrupted). |
| `irreversible` | When `true`, a call whose outcome was lost is never repeated automatically: a person decides. Default `false`. |
| `run_over_list` | When `true`, an agent that holds [`run_list`](native-tools.md#run_list) may call this tool once for each row of a file in its code sandbox. Default `false`, and an entry without the key turns it off. The **Run over a list** switch in the tool's form. Turn it on only for a tool that is safe to call many times in a row. A tool with `composed_tools` is never run over a list, whatever this says; nor is one with `irreversible: true`, unless an [approval rule](../approvals.md#what-happens-to-a-held-list) holds it. How fast the rows go is its connection's [`calls_per_minute`](../connections.md#rest-api). |
| `callable_from_code` | Whether a script ([`run_script`](native-tools.md#run_script)) may call the tool: `true` or `false`. With no word, a GET (or HEAD, OPTIONS) with no `composed_tools` is open to code; any other method, or a tool with `composed_tools`, is agent only. Never from code, whatever it says: a tool whose host comes from its arguments (its connection has no base URL, or a base URL with no fixed host, so its `path` would choose the host), and a tool on a connection each person signs in to themselves. An entry without the key returns the tool to no choice, and `wayai pull` writes it back where it is set. The **Who may call it** choice on the tool's card. See [Who may call a tool from code](native-tools.md#who-may-call-a-tool-from-code). |
| `callable_from_sandbox` | `true` lets a program the agent runs in its code sandbox call the tool, a read or a write ([Calling tools from a program](native-tools.md#calling-tools-from-a-program)). Off by default, and an entry without it turns it off. Its answers then reach the sandbox, whatever its network setting |
| `list_lookup` | How WayAI settles a call whose answer was lost, by calling a tool of the same agent that only reads: `tool`, `arguments` (each of its arguments from a field of the row, or of the call), `found` (the field of its answer that proves the record) and, optionally, `absent` (`not_found` or `empty`). It serves a list's rows (see [`run_list`](native-tools.md#run_list)) and the agent's own calls of the tool ([below](#a-look-up-of-a-lost-answer)), with `run_over_list` on or off. An entry without the key clears it. The **Look-up for rows whose answer was lost** field in the tool's form, as JSON; the form shows it under the **Run over a list** switch while that is on or the field is set. |

### If a call is interrupted

A turn can be interrupted while a tool call is out (a restart, say), and then whether the call acted
is not known. The platform records, in an agent's turn, each call that may act before it runs, and
what came back after. An interrupted turn can resume from its last finished step, and the calls it
finished are not run again. The turn an end user's message starts resumes this way on every channel,
and so do an agent's turn after a transfer to it, a Copilot suggestion your team asked for, an agent's turn when a consult it started comes back, the turn
an automation, a scheduled trigger, a delegation from another hub or a system message starts (its
instructions, and the data they came with, still in front of the agent), and the turn a scheduled
follow-up or an eval run starts: the follow-up's instructions are still in front of
the agent, the follow-ups after it are still scheduled, and the schedule shows as fired once. When
that consult's turn would have to wait behind another turn, or another turn has answered since, the
consult's answer (or the notice that it timed out) goes to your team instead. A turn interrupted
after its agent wrote its reply goes on from there too: the reply is stored once and spoken once (a
reply interrupted while it was being spoken is spoken again, and charged again by your speech
provider), the work after it (the inactivity follow-ups it schedules, the agent it transfers to) is
done once, and the reply is sent once. When the interruption may have cut its send, it is sent again once: on
Telegram and Instagram marked as a possible duplicate; on WhatsApp only once Meta has not confirmed
the first within a minute, then marked the same way; by email under the same key, so it arrives
once. The notice that a conversation was handed to your team is sent the same way when an
interruption cuts it. A turn the platform cannot resume safely is handed to your team instead, and
nothing is run again: one interrupted while its `user_message` monitor was judging the message or
while a harness-backed agent's turn was starting, one interrupted while a reply check
(an `assistant_reply` monitor) was judging its reply or while an eval run's reply was being scored,
one interrupted after its agent wrote its reply and before the reply was stored that must wait
behind another turn (or that another turn has answered since),
a turn that continues the one before it with files that turn fetched, and one already resumed three
times. An automation's, a trigger's, a
delegation's or a system message's turn that cannot resume is handed to your team only in the first three
of those cases; otherwise (one already resumed three times, say) it is run again from the conversation's
history, or, for a system message the history does not keep, it is not run again and your team is told
it was interrupted. An end user's message's turn that cannot resume is handed to your team in those same
three cases too; otherwise its message is answered by a new turn, as when it first arrived (also when,
interrupted before its agent wrote its reply, the turn would have to wait behind another turn, or another
turn has answered since), unless its voice message or files were not stored before the interruption, when
it is handed to your team. An eval run interrupted while
it was being started fails, and is not run again. A resumed turn does not transcribe a voice message or run its `user_message`
monitor again: it keeps what the interrupted turn got from them. Neither does a new turn that answers the
interrupted turn's message in its place: one started when the message is delivered again (it transcribes
the voice message again only when the interrupted turn had not stored it yet), or one that answers it after
the platform dispatched it again (alone, or together with what arrived meanwhile). A
message delivered again while its interrupted turn's `user_message` monitor was judging it starts no new
turn: that turn is handed to your team. These settings classify the tool for
what a resumed turn does with a lost call:

| What the tool is | What a resumed turn does with a lost call |
|------------------|-------------------------------------------|
| A read (`GET`, `HEAD`, `OPTIONS`), or `replay_override: rerun` | Runs it again. |
| A write with an `idempotency_header` | Runs it again with the same key, which your API recognizes as the repeat. |
| Any other write, or `replay_override: reconcile` | Never runs it again. The agent is told the call's outcome is unknown, and goes on from there. |
| `irreversible: true` | Never runs it again. Unless the platform had recorded that the call took effect (the agent is then told so), the conversation goes to your team, whose notice names the call and its arguments, so a person checks whether it took effect. |

When the agent itself makes the same call again, in this turn or a later one, what happens is in
[If the agent repeats a call](#if-the-agent-repeats-a-call).

When the interrupted turn is not resumed but its message is answered by another turn instead (run again
from the conversation's history; an end user's message answered by a new turn, as above, alone or together
with what arrived meanwhile; or a turn on a message the end user sent afterwards, whose conversation
history holds the interrupted turn's message), that turn is shown each call the interrupted turn made of
a tool that is not a read or `replay_override: rerun`, where it was made, with what is known of it: that
it took effect (with what your API answered), that it did not, or that its outcome is unknown. None of
these calls is run again by the platform. An `irreversible: true` call whose outcome is unknown sends the
conversation to your team, as above, before the new turn's agent runs. A turn on a later message that was
already running when the interrupted turn stopped (two turns at once) is shown these calls from its
agent's next step, after what its agent had already seen, and an `irreversible: true` call whose outcome
is unknown sends the conversation to your team at that step; what its agent did before that step it did
without them. The same holds when, at that moment, the platform was itself already re-running another
interrupted turn: that re-run too is shown the calls from its agent's next step, and a later turn is shown
them even when the re-run has finished first. Every such turn running at once is shown them, whichever of them
answers first, and so is the turn that answers in one's place when it is itself stopped or interrupted. When
a turn the model provider kept refusing waits and then resumes, a turn on a later message whose history holds
its message, started while it runs, is shown the calls it made before it waited. A later turn started while a
turn a restart interrupted runs again, resumed, is not shown that turn's calls.

Set `replay_override: rerun` only on a tool whose second run leaves what the first left (a lookup sent
as POST, an update that sets a fixed value). A write with an `idempotency_header` keeps sending its key
under `replay_override: rerun`; `replay_override: reconcile` takes precedence over the header. All
three are a custom tool's fields, in its YAML and in its form in the console.

```yaml
tools:
  custom:
    - name: create_order
      description: Place an order
      method: post
      path: /orders
      connection: shop-api
      idempotency_header: Idempotency-Key   # each call sends its own key in this header
      keep_in_history: true
    - name: refund_payment
      description: Refund a payment
      method: post
      path: /refunds
      connection: shop-api
      irreversible: true                    # never run again on its own after a lost call
    - name: update_stock
      description: Set one product's stock
      method: put
      path: /products/{{sku}}/stock
      connection: shop-api
      idempotency_header: Idempotency-Key
      run_over_list: true                   # run_list may call it once for each row of a file
      list_lookup:                          # how WayAI settles a call whose answer was lost (below)
        tool: get_stock                     # a GET tool of the same agent
        arguments: { sku: sku }             # its argument: the row's field
        found: data.sku                     # present in its answer: the row took effect
        absent: not_found                   # its 404: the row did not, and is sent again
```

### A look-up of a lost answer

When the answer of an agent's own call of a tool that writes is lost (it timed out, your API answered 5xx), and the tool
has a `list_lookup`, WayAI runs that look-up once, right away, with the values the call was sent with, before the agent
is told anything:

- **Found** (a value at `found`): the call took effect. The agent is told so, with what was found, and the call counts as
  done, as if your API had answered it.
- **Anything else** (an error, no answer in time, or a record not there): nothing changes. The call's outcome stays
  unknown, and a repeat is treated as below. A record not there proves nothing yet, `absent` or not: your API may still
  be acting on a request whose answer was lost, a slow one above all, as for a list's row right after its answer was
  lost.

It never runs when the look-up's tool no longer only reads or the agent no longer holds it, when the call has no value
for one of its arguments, or when the call's answer came back. Nor for a tool of a
[Postgres base](../bases/README.md#postgres-bases): that base settles its own calls, by the id of each. It waits at most 10 seconds in a chat hub, where someone
may be waiting for the answer, and 30 seconds in a task hub, and never into the last 90 seconds of the turn, which are
kept for the agent's answer. It is an ordinary call of the look-up's tool, inside the turn.

### If the agent repeats a call

An agent may make the same call twice: the same tool with the same arguments. The platform sends a repeat or
not by what became of the first call. This holds for an agent's own calls of custom, MCP and native tools,
also through `execute_tool`. The rows of a `run_list` have [their own rule](native-tools.md#run_list), and native
tools differ in [a few ways](#native-tools-that-differ).

**The first call's outcome is unknown**: it timed out, your API answered 5xx, an MCP tool returned an error
of its own, or a turn was interrupted. For 24 hours, in the whole conversation:

| What the tool is | What happens to the same call |
|------------------|-------------------------------|
| A read, or `replay_override: rerun` | It is sent. |
| A write with an `idempotency_header`, or of a [Postgres base](../bases/README.md#postgres-bases) | It is sent with the first call's key, which your API or the base recognizes as the repeat. |
| Any other write, a tool not known to only read, or `replay_override: reconcile` | It is refused, with the values to look up and the agent's tools of the same connection that can do it. Once one of them has answered, the agent can send the call again with `confirm_repeat: true` among its arguments. When the agent has no such tool, the call stays refused, and the agent is told to say so or hand the conversation to a person. |
| `irreversible: true`, whatever else it is | It is not sent, and the conversation goes to your team. |

**The first call took effect**, earlier in the same turn: a call that is not a read or
`replay_override: rerun` is not sent again, and the answer says so. The agent makes one more on purpose with
`another_copy: true` among its arguments. Equal calls the model makes at once, in one response, are all sent,
and so is the same call in a later turn.

A first call your API refused (4xx) changed nothing, so its repeat is sent.

`confirm_repeat` and `another_copy` are the platform's: the refusal tells the agent about them, and your tool
never receives them, unless it has a parameter of that name, which is then the tool's own.

So give an agent that writes a tool that reads the same system, on the same connection. On a tool the platform
cannot tell is a read, say so: `replay_override: rerun` on a lookup sent as POST,
[`kind: read`](native-tools.md#mcp-tools) on an MCP tool that only reads. Otherwise a second identical lookup in
one turn, such as a status the agent checks until it changes, is taken for a repeated write.

#### Native tools that differ

- `bash` and `copy_from_sandbox`: the same call after one that took effect is sent, since the files may have changed.
- `transfer_to_agent`, `transfer_to_team` and `run_list`: a repeat is always a new call.
- `run_script`: a repeat is always a new script. Each call the script makes is judged by these rules on its own, as a call
  of the agent's, and two identical writes in one script count against each other ([see run_script](native-tools.md#run_script)).
- `schedule_followup`, `close_conversation`, `send_back`, `open_page`, `consult_agent` and a `performance` call that writes: a repeat of a
  call whose outcome is unknown runs, and does only what the first had not done. It is not refused and needs no
  `confirm_repeat`.
- `send_files`: such a repeat sends no file the first call tried to send. The answer says which files may have reached the
  end user, and tells the agent to ask the end user first, then send them with another `message_text`.
- `start_consult_thread`: such a repeat waits for the first consult while its answer may still come, and is a new consult once
  it ended.
- `copy_from_sandbox` without `path`: such a repeat is a new copy.
- What a native tool's call did is looked up with these alone: another `bash` command for `bash`; `read_file` or `list_files`
  for `write_file`, `edit_file` and `copy_from_sandbox` with `path`. `delegate_to_hub` has none, so a repeat of one
  whose outcome is unknown stays refused.
- `community_tiers` and `open_pull_request`: a repeat of a call whose outcome is unknown is sent. It changes nothing twice, and
  its answer shows what is there: GitHub refuses a second open pull request for a branch.
- `react_to_message`: a repeat of a call whose outcome is unknown is sent. On the same message it changes nothing and
  answers the reaction as it stands; after a newer end-user message it reacts on that one.

### When a turn ends with a write whose outcome is unknown

The platform, not the agent, says what is still open when a turn ends:

- **The agent is sent back once.** Its reply is held, not sent, and the agent is told which writes of the turn have an unknown
  outcome, with their arguments and times. It can look them up, repeat one as above, or say plainly that it is not known, and
  then writes its whole reply again. Whatever it answers is sent. If that extra model call fails, or gives no answer, the
  reply it held is sent instead. The end user waits, and sees only the reply that is sent; the time is the turn's, as any
  other step's. This is skipped when the turn is near its time limit, has no tool round left, or the conversation was closed or handed over
  meanwhile, and a hosted agent, whose session runs at its provider, is never sent back.
- **Your team gets a note** in the conversation, whatever the agent's last message says: each open write, when it was sent and
  its arguments, and whether the agent looked it up. It is written also when the turn was stopped, interrupted or failed. The
  end user never sees it, the agent doesn't read it, and it bills nothing. An agent's own look-up doesn't take a write off the
  note: check it in the system it was sent to.

A write is open when its outcome is unknown, as [above](#if-the-agent-repeats-a-call), and no repeat of it was sent since. A
write with an `idempotency_header` counts too. A read, a tool the
platform knows only reads, and `replay_override: rerun` never count, unless the tool is `irreversible: true`. Nor does a
native tool that acts only on the conversation itself, where your team sees the result: a transfer, a consult, a close, a
follow-up, `open_page`, `copy_from_sandbox` without `path`. One the team was already given by its own notice (`irreversible: true`) is not
named again. The rows of a `run_list` are not here: a list has [its own note](native-tools.md#run_list). The calls an agent
makes while it speaks in a voice call, and those of a consulted agent, a monitor or an evaluator, are not recorded and leave
no note.

### tool_config Schema

OpenAI function calling format. Required fields: `name`, `description`, `parameters`. A push also takes a `config` sent as JSON text holding that object, and reads it as the object: its name and description count, and the object is what is stored. A tool an earlier push stored as text is not offered to the agent, and a pull writes its `config` as text. Pushing that file writes the object, `wayai diff` lists it as a `tool_config` change, and the agent is offered the tool from then on if it has a description. An entry for that tool with no `config` writes the object too, keeping the text's keys but naming it by the entry's `name`, as an entry with no `config` always does. Saving the tool in the console writes the object as well. A name in the text which the rules above refuse for a new tool is refused when the file's `config` states it, and the tool stays as it is until `config.name` changes. Text nested more than 16 layers deep is refused: write `config` as the object.

```json
{
  "name": "get_order_status",
  "description": "Get the status of a customer order",
  "parameters": {
    "type": "object",
    "properties": {
      "order_id": {
        "type": "string",
        "description": "The unique order identifier"
      }
    },
    "required": ["order_id"]
  }
}
```

> **Note:** `tool_name` follows `tool_config.name` ([Names in a file](#names-in-a-file)). A `wayai push` that changes `config`'s `description` also sets `tool_description` to it, and one left blank or holding the old placeholder takes the entry's `description` instead ([Descriptions in a file](#descriptions-in-a-file)). The agent is told `config.description`, or the entry's `description` if `config` states none, and a tool with neither is not offered to the agent.

---

## Placeholder System

Placeholders are replaced at runtime in URLs, headers, query params, and body.

| Placeholder | Source | Description |
|-------------|--------|-------------|
| `{{api_key}}` | Connection secrets | API key from REST API connection |
| `{{access_token}}` | Connection secrets | Access token (for dual-credential APIs) |
| `{{param_name}}` | AI parameters | Value provided by AI during tool call |

### Where Placeholders Work

- **URL/Path:** `/orders/{{order_id}}/status`
- **Headers:** `Authorization: Bearer {{api_key}}`
- **Query params:** `?token={{api_key}}&id={{order_id}}`
- **Body params:** in any field's value, at any depth: `{ "order": { "ref": "{{order_id}}" } }`. They are merged with the AI-provided body

A tool's configured query and body params can hold a literal key, so, like `tool_headers`, they are sent only to the host `tool_path` or the base URL fixes, never one an agent fills in: a call to such a host goes out with only what the agent gave. A redirect to another origin never carries them: query params are not added to it, and a redirect that would resend the body there is refused.

### A placeholder with no value

An argument has no value when the agent leaves it out or gives `null`. An empty text, `0` and `false` are values, and are sent. A `{{placeholder}}` with no value is never sent as text:

- **An optional argument that is the whole value of a query parameter or of a body field** leaves that parameter or field out, and the rest is sent. In a list, it leaves that element out.
- **In the base URL or the path, beside other text (`"Order {{id}}"`), or for an argument your schema requires,** the call is refused before anything is sent, and the agent is told which value is missing.
- **A credential (`{{api_key}}`) the connection does not hold, or may not send to that host,** refuses the call. An administrator must correct the tool or its connection.
- **A plain name that is neither an argument of the tool nor a credential** (`{{ordr_id}}`) refuses the call, naming it. When the tool has no schema, or one that names no argument, WayAI cannot tell a mistake: each plain name counts as an optional argument, unless the schema says it takes none (`additionalProperties: false`).

A header with such a placeholder is left out, and the call is sent.

**In the query**, `path: /orders?status={{status}}&page={{page}}`:

| The agent gives | Sent |
|---|---|
| `status: open`, `page: 2` | `/orders?status=open&page=2` |
| `status: open` | `/orders?status=open` |
| nothing | `/orders` |

**In the body**, at any depth, `body_params: { order: { id: "{{order_id}}", note: "{{note}}" } }`:

| The agent gives | `order` as sent |
|---|---|
| `order_id: A1`, `note: Ring twice` | `{ "id": "A1", "note": "Ring twice" }` |
| `order_id: A1` | `{ "id": "A1" }` |

A list or an object fills a body field that is only its placeholder, as itself (in a form, as its JSON). Anywhere else it is no usable value, and the call is refused.

#### Sending another API's own placeholders

In `query_params`, `body_params` and the query written into a path, write another API's placeholder with spaces inside the braces. It is sent exactly as written. An email campaign tool, whose mail API fills each recipient's name:

```yaml
body_params:
  subject: "Hi {{ first_name }}, your order is on its way"
```

A form that is not a plain name (letters, digits and `_`, not starting with a digit), such as `{{contact.name}}` or `{{1}}`, is sent as written too. The name of one of the tool's arguments or of a credential, with spaces (`{{ order_id }}`), is refused as a mistake: write it without spaces. In the base URL and the path before `?`, no placeholder is sent as text.

#### Body params stored as text

A tool whose fixed body params were stored as text that is not JSON is refused the same way on every call. A push takes `body_params` only as an object.

### Large answers

WayAI reads up to 4 MiB of an answer, and an agent on a model connection gets it whole. A [hosted agent](#hosted-agents) gets at most the first 100,000 characters of one, with a notice when it was cut, and a `run_list` 8,000 of each call's. Of an answer over 4 MiB, an error's included, the agent gets no more than the first 96 KiB, after a notice that it was cut. The call still counts as it was answered: a write your API accepted took effect and is not repeated. A `composed_tools` entry that reads the answer (`result`, `result.X`, `success_path`) does not run on a cut one, and the others do. A tool that can answer more than its agent gets needs an argument to ask for less, such as a filter or a page.

### Reading values back

The values of a tool's headers, query params and body params, of the query written into its path (`path: /orders?api_key=...`), and of its connection's custom headers, are never shown again once saved. The console, the API and `wayai pull` (and the workspace download) show each entry's name, and its value only when the value is nothing but placeholders (`{{api_key}}`, `Bearer {{access_token}}`, `{{order_id}}`). Any other value, a key or not, reads as `__USE_EXISTING_VALUE__`: `/orders?region=us&id={{order_id}}` reads as `/orders?region=__USE_EXISTING_VALUE__&id={{order_id}}`. A list that only shows them, such as an automation's tools on its page, shows that value as `••••••`. The rest of a path, its segments included, reads as saved, so never type a key into a segment: write `{{api_key}}` there and enter the key on the connection.

Sending `__USE_EXISTING_VALUE__` back keeps the value stored under that name (for a path's query, the stored path's value under the same query name, whatever else the path changes), so saving a form or pushing a pulled file leaves the value as it was. To change a value, type the new one in its place. A save or push that sends `__USE_EXISTING_VALUE__` under a name that holds no stored value (a renamed entry, or a new tool or connection) is refused: type the value itself. `wayai diff` lists a value typed into the file as a change even when it equals the stored one, since it never says whether a value matches.

---

## composed_tools (side effects on success)

Any custom tool can declare `composed_tools` — an array of native tools to execute as side effects after successful execution. Each entry maps parameters from the agent's call or the tool's response onto the native tool's schema.

**Whitelist of native tools usable as side effects:** `update_kanban_status`, `update_state`, `set_state_path`, `schedule_followup`, `close_conversation`.

`close_conversation` takes an `outcome` when the hub's terminal kanban status declares `outcomes` — map it (`outcome: params.<field>`, or a literal such as `outcome: resolved`). Without one the composed close is refused with `invalid_kanban_outcome`, because an agent close executes as the terminal kanban transition — unless the conversation is a re-close that already has an outcome recorded, in which case the stored value is reused and the omission is accepted. A mapped `outcome` is **omitted from the injected schema entirely** when the hub configures no outcomes — there is nothing for the model to choose, so the parameter would be noise. A mapped `new_kanban_status` is always injected; only its enum drops when no status is `allowsAgentUpdate`. In that configuration the parameter is still **required** but carries no allowed values, so use the object mapping form and give it a `description` naming the slugs — with the bare `params.X` string form the model has nothing to go on and the transition gate rejects whatever it guesses.

**Entry fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tool_name` | string | Yes | Native tool to execute (whitelist above) |
| `mappings` | object | Yes | Parameter resolution map (key = native tool param, value = mapping string or object) |
| `appended_description` | string | No | Text appended to the primary tool's description for the AI |
| `success_path` | string | No | Dot-notation path checked in the tool result for business-logic success. Falsy → composed tool skipped |

**Mapping values:**

| Format | Behavior | Example |
|--------|----------|---------|
| `params.X` | Inject parameter `X` into the primary tool's schema; extract from agent's call | `params.target_status` |
| `result.X` | Extract value at path `X` from the tool's response | `result.id` |
| `result` | Use the entire tool response | `result` |
| (other string) | Literal/fixed value | `conversation` |
| Object `{source, type?, description?}` | Same as string source, with type/description overrides for the injected parameter | See below |

**Examples:**

Auto kanban update (simple):
```yaml
composed_tools:
  - tool_name: update_kanban_status
    mappings:
      new_kanban_status: params.target_status
```

With `success_path` (skip on business-logic failure):
```yaml
composed_tools:
  - tool_name: update_kanban_status
    success_path: success
    mappings:
      new_kanban_status: params.target_status
```

Mapping overrides (custom type/description for injected params):
```yaml
composed_tools:
  - tool_name: update_kanban_status
    success_path: data.success
    mappings:
      new_kanban_status: params.target_status
      scheduled_event_date:
        source: params.data_agendamento_iso
        type: string
        description: "Data e hora em formato ISO 8601 (ex: 2026-03-23T10:00:00-03:00)"
```

Kanban + state update (calendar tool):
```yaml
composed_tools:
  - tool_name: update_kanban_status
    appended_description: Select the workflow status based on the action taken
    mappings:
      new_kanban_status: params.target_status
      scheduled_event_date: params.event_date
      event_sid: result.id
      event_description: result.summary
  - tool_name: update_state
    mappings:
      state_slug: appointment
      updates: result
```

---

## Examples

### Example 1: Simple GET endpoint

**Use case:** Fetch order status from an e-commerce API.

```yaml
# agents/support-agent.yaml
name: Support Agent
tools:
  custom:
    - name: get_order_status
      description: Retrieve the current status of a customer order by order ID
      path: /orders/{{order_id}}
      method: get
      connection: my-api
```

```yaml
# hub.yaml (connections section)
connections:
  - name: my-api
    type: Tool
    service: REST API
    authentication_type: api_key
    base_url: https://api.example.com/v1
```

**Connection setup (the key set on the connection: its form, or `wayai set-connection-credential`):**
- Auth type: API Key
- Base URL: `https://api.example.com/v1` (on the connection: `base_url:` in `hub.yaml`, or the connection form)
- API Key: `sk-xxx`

**Headers (connection level):**
```json
{"Authorization": "Bearer {{api_key}}"}
```

**Resulting request:**
```
GET https://api.example.com/v1/orders/ORD-12345
Authorization: Bearer sk-xxx
```

### Example 2: POST with body

**Use case:** Create a support ticket in an external system.

```yaml
# agents/support-agent.yaml
name: Support Agent
tools:
  custom:
    - name: create_ticket
      description: Create a new support ticket with customer issue details
      path: /tickets
      method: post
      body_format: json
      connection: my-api
      keep_in_history: true
```

**AI call generates:**
```
POST https://api.example.com/v1/tickets
Content-Type: application/json
Authorization: Bearer sk-xxx

{
  "subject": "Cannot access my account",
  "description": "Customer reports login issues since yesterday",
  "priority": "high"
}
```

### Example 3: Deferred schema (hidden from inline tool list)

**Use case:** A rarely-used reporting endpoint. Keep its schema out of the agent's prompt to save tokens, but still allow execution via meta tools.

```yaml
# agents/support-agent.yaml
name: Support Agent
tools:
  native:
    - name: get_tool_schema     # Required to discover hidden tools
      keep_in_history: true     # so the schema stays visible after the fetch turn
    - execute_tool              # Required to invoke hidden tools
  custom:
    - name: generate_monthly_report
      description: Generate a detailed monthly account report (rarely needed)
      path: /reports/monthly
      method: post
      body_format: json
      connection: my-api
      expose_schema_to_llm: false   # Schema excluded from inline tool list
```

The agent doesn't see `generate_monthly_report` in its tool list each turn. To use it, the agent calls `get_tool_schema(tool_name="generate_monthly_report")` to fetch the schema, then `execute_tool(tool_name="generate_monthly_report", …)` to run it. The schema lookup is agent-scoped — the meta tools only resolve tools assigned to the calling agent. `expose_schema_to_llm: false` is a token optimization, not access control: any agent with `execute_tool` assigned can still invoke the tool by name. See [native-tools.md](native-tools.md#meta-tools) for history-retention rules and the full setup.

### Example 4: Dual-credential API

**Use case:** API requiring both API key and access token.

**Connection setup (UI):**
- Connector: REST API (`type: Tool`, `service: REST API`) · Auth type: API Key
- Base URL: `https://api.service.com`
- API Key: `key-xxx`
- Access Token: `token-yyy`

**Headers (connection level):**
```json
{
  "X-API-Key": "{{api_key}}",
  "Authorization": "Bearer {{access_token}}"
}
```

---

## Quick Reference

| Operation | Method |
|-----------|--------|
| Create | Edit `agents/<slug>.yaml` → `wayai push` |
| Update | Edit `agents/<slug>.yaml` → `wayai push` |
| Delete | Remove from `agents/<slug>.yaml` → `wayai push` |
| View | `wayai pull` to refresh local files |
