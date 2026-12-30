# Evals

Evals are test scenarios that verify agent behavior. Each scenario is a YAML file under `wayai-ws/hubs/<hub>/evals/`, synced bidirectionally to the platform via `wayai push` / `wayai pull`. Run them with `wayai run-eval` and inspect results with `wayai eval-results`.

> **Good-practice defaults — reach for these first, not advanced extras.** A solid eval suite leans on three primitives; under-using them on tool/mutating evals is the common mistake:
> - **[Journeys](#journeys-hub-as-code)** — capture a real conversation (`wayai eval journey capture`) and let it materialize one eval per turn. The default for covering a whole multi-turn flow as regression protection; hand-write targeted scenarios for failure modes *on top* (see [Authoring](#authoring) principle 1).
> - **Per-run [`variables`](#per-run-variables-var--parallelize-mutating-evals) + higher `runs`** — reliability is a *distribution*, not a 1/1 sample. The default for anything you trust: raise `runs`, give each run a distinct input row, read the pass *rate*.
> - **Seed [`fixture:`](#seed-fixtures-fixture--repeatable-mutating-evals)** — the default for any eval that *writes*. The platform leases the base for the session — resetting the fixture as it acquires and clearing it as it releases — so every run starts from a known baseline instead of the last run's residue, and two sessions can never share a fixture.
>
> **They compose.** When an eval's correctness depends on **tool values** (the agent reads or writes backend data), the good practice is all three *together* — **journey + `fixture:` + `variables`** — for **repeatable, parallel** session runs. A stateless text/tone eval that touches no tools needs none of them. See [the recommended pattern](#seed-fixtures-fixture--repeatable-mutating-evals) for the full shape.

## Table of Contents
- [Directory Structure](#directory-structure)
- [Scenario File Format](#scenario-file-format)
- [Play an invented person of a Postgres base](#play-an-invented-person-of-a-postgres-base-test_person)
- [Filename ↔ Eval Name](#filename--eval-name)
- [Scenario Sets (Subfolders)](#scenario-sets-subfolders)
- [Capturing a Production Conversation](#capturing-a-production-conversation)
- [Running Evals](#running-evals)
- [Call evals (voice calls)](#call-evals-voice-calls)
- [Inspecting Results](#inspecting-results)
- [Runtime-relative dates](#runtime-relative-dates-now)
- [Debug: what did the agent actually see?](#debug-what-did-the-agent-actually-see)
- [Principles — authoring & interpreting](#principles--authoring--interpreting)
- [Entity Matching](#entity-matching)

---

## Directory Structure

```
wayai-ws/hubs/<hub>/evals/
├── greeting.yaml                    # eval_name = "greeting", set = none
├── order-issues/                    # subfolder = scenario set name
│   ├── cancellation.yaml            # set = "order-issues"
│   └── refund.yaml
└── refund-flow/
    ├── happy-path.yaml
    └── edge-case.yaml
```

Subfolders are flat — only **one level deep** is supported. Each subfolder maps 1:1 to a scenario set on the platform; nesting (`evals/a/b/c.yaml`) is rejected by the parser.

---

## Scenario File Format

```yaml
# evals/order-issues/cancellation.yaml
id: "eval-uuid-123"                  # set by pull — do not edit
name: Order Cancellation             # original name (only when it differs from filename slug)
agent: Pilot                         # resolved to responder_agent_id
agent_id: "agent-uuid-456"           # stable ref (set by pull); one the hub does not hold gives way to `agent`
runs: 3                              # default 1 — omitted when 1
enabled: false                       # default true — omitted when true

history:                             # message_history (omitted when empty)
  - role: user
    content: "I placed order #12345"
  - role: assistant
    content: "I can see order #12345."

input:                               # message_text — required
  role: user                         # `user` or `system` only — declare it (see below)
  content: "Cancel it please"

expected:                            # message_expected_response — required
  role: assistant
  tool_calls:
    - function:
        name: cancel_order
        arguments: '{"order_id": "12345"}'

evaluator_instructions: |
  The agent MUST call cancel_order with the correct order_id.
```

**Required fields:** `agent` (or `agent_id`), `input`, `expected`. `evaluator_instructions`, `variables`, `fixture`/`target_base`, `initial_state`, `person` and [`test_person`](#play-an-invented-person-of-a-postgres-base-test_person) are optional.

**`input.role` is `user` or `system` only** — push rejects anything else. `input` is the turn *trigger*: it is what the responder answers. An `assistant` role would ask the agent to answer its own utterance, and a `tool` result arrives stripped of the `tool_call` it was answering — neither gives the agent anything to respond to. **Always declare `role`** — a role-less `input` is still accepted, but the turn kind it fires as is then the producer's default rather than something your file states. `history` is deliberately unconstrained — a `tool` result there answers a preceding assistant `tool_calls`, which is what history is for.

### Attachments (images/files on a user turn)

Give the responder a file — a photo of an insurance card, a receipt, a screenshot — so vision/document behaviour is testable, not just discoverable against real traffic:

```yaml
input:
  role: user
  content: "is this plan accepted?"      # optional — a photo with no caption is fine
  attachments:
    - attachments/insurance-card.jpg      # hub-relative path
```

- **`attachments:` is a list of hub-relative file paths.** Put the files under `attachments/` at the hub root (shared by evals and journeys); `wayai push` reads each, uploads it once (content-addressed by SHA-256 — the same file across many scenarios uploads once), and rewrites the turn to a reference. `wayai pull` writes the bytes back under `attachments/` and restores the paths, so the round-trip is stable.
- **User turns only.** Valid on `input` and on `user` turns in `history` (and on journey transcript `user` turns). Push rejects attachments on any other role.
- **Caps:** ≤20 files per turn, ≤10 MB each, ≤1,000 distinct attachment files per push, and a bounded total attachment payload per push. A push carries every referenced file's bytes, so it can't be split to get under the total — reduce the attachment set (fewer/smaller files, or drop attachments from some scenarios) if a push exceeds it.
- **Delivery:** the trigger turn's files reach the responder as a live message's files do. Whether its model sees an image depends on its provider: on a Google AI Studio connection it gets only a text reference to it. Historical turns replay as a `[Attachment: <name>]` placeholder — the responder learns a file was present, not its contents. The **evaluator** sees presence markers, not the image, so assert on the agent's *response* (did it read the plan name correctly?), not on the evaluator inspecting the file.
- **Lifecycle:** bytes are stored per hub and deleted with the hub; deleting a scenario does not delete shared bytes.
- **No symlinks.** `attachments/` and every path component leading to it must be a real directory. If `attachments/`, the hub folder, or any folder above them is a symlink — even one pointing back inside the hub — `wayai pull` stops with an error and writes or prunes nothing, so a pre-planted link can't redirect writes. The same holds for scenarios: a symlinked scenario `.yaml`, eval set folder, scenario inside a set, or journey `.yaml` stops `wayai push` (and `diff`/`publish`) with an error, and so does `wayai pull` into an existing preview hub folder, which reads it first to show the diff. Other symlinked files there (a README) are ignored, as before.

### Per-run variables (`{{var()}}`) — parallelize mutating evals

**Good practice: declare `variables:` whenever you raise `runs` on a scenario that varies by input or writes data** — it buys reliability sampling and safe parallelism in one move. `variables:` is a map of author-provided arrays. Run *i* of `runs: N` resolves `{{var(NAME)}}` / `{{var(NAME).field}}` against `variables.NAME[i-1]` in `input`, `history`, `expected`, and `evaluator_instructions`. Resolution happens **once per run**, so the prompt and the assertion always see the same value — and each run leases a **disjoint** fixture, so a data-mutating scenario can run all its `runs` in parallel without colliding with itself. Values may be objects, so one index yields a coherent bundle (a patient's name + id + slot move together).

```yaml
runs: 3
variables:
  case:
    - { name: "Mariana Alves Pereira", cpf: "258.147.036-44", patient_id: pat-0001,
        starts_at: "2026-06-18T10:00:00-03:00", slot_id: "andre.fernandes::2026-06-18T10:00:00-03:00" }
    - { name: "João Ribeiro Souza",     cpf: "391.204.517-88", patient_id: pat-0002,
        starts_at: "2026-06-18T11:00:00-03:00", slot_id: "andre.fernandes::2026-06-18T11:00:00-03:00" }
    - { name: "Beatriz Nunes Carvalho", cpf: "702.845.193-05", patient_id: pat-0003,
        starts_at: "2026-06-18T12:00:00-03:00", slot_id: "andre.fernandes::2026-06-18T12:00:00-03:00" }
input:
  role: user
  content: "Sou {{var(case).name}}, CPF {{var(case).cpf}}, quero marcar para {{var(case).starts_at}}."
expected:
  role: assistant
  tool_calls:
    - function:
        name: book_appointment
        arguments: '{"data": {"patient_id": "{{var(case).patient_id}}", "starts_at": "{{var(case).starts_at}}", "slot_id": "{{var(case).slot_id}}"}}'
```

Rules: every declared array MUST cover the highest run the session materializes — `runs` entries for a normal launch, or just the highest number you [selected](#running-part-of-a-set) with `--runs`. A session whose arrays are too short is rejected with `insufficient_variables` before any run starts (short arrays are an authoring error, not silently wrapped). Unknown `{{var(NAME)}}` stays literal (typo signal); a missing subfield of a *present* variable resolves to empty string. Each run's resolved row is recorded in its run snapshot (`resolved_variables`) so a flaky run shows exactly which fixture it used. `variables` is the templating + per-run indexing primitive that makes the runs disjoint; the fixture reset/clear around them is the [seed hooks](#seed-fixtures-fixture--repeatable-mutating-evals) below.

### Runtime-relative dates (`{{now()}}`)

Use the same `{{now()}}` surface available to agent prompts when an eval's input or expectation must name the date at runtime instead of freezing a calendar date in YAML:

```yaml
input:
  role: user
  content: "Book an appointment for {{now().date}}."
expected:
  role: assistant
  tool_calls:
    - function:
        name: book_appointment
        arguments: '{"date":"{{now().date}}","requested_in_utc":"{{now(UTC).date}}"}'
```

The session captures one immutable base time before materializing its runs. Every `{{now()}}` in `input` and `expected` resolves from that same instant, so parallel runs cannot cross a minute or midnight boundary and disagree. A bare `now()` uses the hub timezone and language; `now(TIMEZONE)` overrides the timezone for that expression. The existing fields are available: `.iso`, `.date`, `.weekday`, `.time`, and `.time_of_day`.

Resolution happens only in the frozen run snapshot. `wayai pull` and `wayai push` keep the authored `{{now()}}` expression unchanged, while the session records its base time, timezone, and locale so a result remains explainable and reproducible. Other runtime placeholders — and `{{now()}}` outside `input`/`expected` — keep their normal turn-time behavior.

### Seed fixtures (`fixture:`) — repeatable mutating evals

**Any eval that writes SHOULD start from a known baseline — declare a `fixture:`** (or assert against state you control; see [Authoring](#authoring) principle 5). It is the recommended default for mutating evals, not an optional add-on. A scenario **set** or a **journey** names the [seed fixture](bases/config-as-code.md) its agent turn mutates, and the platform owns the session lifecycle, so it **acquires the base's seed lease before the session and releases it after**: acquiring resets the fixture, releasing clears it, and the lock in between means a data-mutating eval starts from a known baseline every run without a second session mutating the same rows underneath it. Sets/journeys with no `fixture:` behave exactly as before — but an un-fixtured mutating eval silently passes on the *previous* run's residue.

```yaml
# evals/failure-modes/book-exact-slot.yaml — declare on the scenario
fixture: clinic-baseline    # the seed fixture this set depends on
target_base: clinic-preview # the preview base it is seeded against
runs: 3
variables: { case: [ ... ] }   # pairs with the fixture (see below)
input: { role: user, content: "..." }
expected: { role: assistant, tool_calls: [ ... ] }
```

```yaml
# journeys/create-agreement.yaml — a journey owns its set, so declare it once
name: Create Agreement
agent: Collections Pilot
fixture: debtor-baseline
target_base: collections-preview
transcript: [ ... ]
```

Lifecycle and rules:
- **Acquire before** — at session start the platform **acquires the base's seed lease**: one atomic operation that locks the base *and* resets the fixture to its declared baseline. If it **fails for a reason you must fix** (no hub seed connection, no `target_base`, a seed connection not bound to that base, a missing base or fixture, a revoked binding), the session is **aborted** with a clear `fixture_seed_failed` — no runs are scored, because an unseeded base is a setup failure, not an assertion failure. If the base is merely **out of capacity for a moment**, the refusal is the separate, waitable `fixture_seed_unavailable` instead, which `run-eval` retries for you (see [Running](#running-evals)).
- **A fixture row that collides with a record the fixture does not own stops the launch** — when a record written by hand, by an import, by an agent or by another fixture has the same record type and `external_id` as one of the fixture's rows, the launch is refused `fixture_seed_collision` (409): nothing is written, the session stays a draft, and the message names the records (`details.seed_collision` holds their count, record types and the first 10). `wayai run-eval` prints them and exits 1, asking nothing, since no answer changes it. Two ways out: rename or remove those records on the base, or list their record types in the fixture's `adopt_record_types` to let the fixture take them over on purpose. A record type in the fixture's `exclusive_record_types` never stops a launch this way: the fixture already owns every record of it, so such a record is taken over (and counted below). The fixture's own rows from an earlier session are never a collision, and neither is one an agent edited during a session (the edit keeps the row the fixture's); a fixture row an agent deleted and wrote again is, outside an exclusive or adopted type.
- **What the reset does to records the fixture does not own** — records written by hand, by an import or by an agent survive a reset and are never touched when the session ends (so what an agent writes during a session stays on the base after it, in an `exclusive_record_types` type too, where only the next launch's reset removes it), with two exceptions: a record of a type the fixture lists in `exclusive_record_types` is **removed**, and, for a type the fixture lists in `adopt_record_types` or `exclusive_record_types`, a record sharing a fixture row's record type and `external_id` is **taken over** (overwritten with the fixture's data, then removed when the session releases the fixture). An interactive `wayai run-eval` asks before a reset does either, showing how many records of each type, and starts nothing on a no; with `-y`, in CI or piped, it does not ask, and prints the counts once the session starts; with `--json` and no `-y`, it never asks either, and such a reset is the error `confirmation_required`: nothing reset, the session not started. A launch may name the most such records it accepts (`accept_unowned_records` on the run request); a reset touching more is refused `fixture_reset_unconfirmed` (409, nothing written, the session still a draft, the counts in `details.seed_reset`), and a started one reports its counts as `seed_reset` on the run response. A launch from the web app does not ask. To keep such records: drop the type from `exclusive_record_types` or `adopt_record_types`, give fixture rows external ids your records never use, run `--fixture <other>`, or point `target_base` at a disposable base.
- **One session per base, enforced** — a base admits **one eval session at a time**. A second launch is refused with `fixture_target_in_use` (409) rather than allowed to corrupt the first. Note the unit is the **base**, not the fixture: two sessions on *different* fixtures of the same base still serialize. `run-eval` waits this out automatically (see [Running](#running-evals)).
- **Release after** — on every terminal path (completed, stopped, deleted mid-run, or watchdog-reaped) the lease is released, which clears the fixture and unlocks the base in one operation. A session still finishing a turn that started **before** it was stopped keeps its lease until that turn settles — releasing under a live writer is precisely what the lease prevents.
- **Correctness rests on acquire, never on teardown** — the reset is part of acquiring, so a release that fails (network blip, crashed worker) cannot corrupt the next session: its acquire re-establishes the baseline. A lease left behind by a crash is healed automatically at the next acquire on that base.
- **Preview bases only** — seed operations are refused on a production base. `target_base` must name a disposable preview.
- **Set-level agreement** — the fixture is a property of the shared base, so **all enabled scenarios in a set must declare the same fixture** (or none); two different fixtures in one set is rejected with `fixture_mismatch`. A journey declares it once for its whole flow.
- **`target_base`** — the preview **base** the fixture is seeded against ([bases/README.md](bases/README.md)). Required alongside `fixture:` (the hub seed connection, bound to this base, supplies the access; the base rides the eval config). Must agree across a set, same as the fixture.

**Setup (once per preview hub):** a **seed connection** is a **REST API** connection (`type: Tool`, `service: REST API`) whose **Base URL** is the Data API origin (`https://data.wayai.pro`). It stores **no token**: it is **bound** to the base its evals seed, with no token either. The base holds a seed binding for the connection, which `wayai bases bindings list` lists, and each seed call goes as that binding (the ops are preview-only). The bind takes hub write and `org:write` over the whole organization. So **name it first, then bind it**:

1. Declare the connection under `connections:` with **no `credential:`**, set the hub's **`seed_connection: <connection name>`** field in `hub.yaml`, and `wayai push`. The push creates it unbound and warns that the bind comes next.
2. Bind it to the base: `wayai bind-seed-connection` (step 2 below). `--base` is the base the evals' `target_base` names.

A token on the connection itself is refused, as on every connection to the data service: a `credential:` on the push, a token typed into the connection's form, or `wayai set-connection-credential`. The refusal says to bind it instead. A seed connection seeds only the base it is bound to: a launch whose `target_base` is another base is refused (`no_seed_binding`), and so is one after its binding is revoked or the base is replaced. Bind it again then. A copy of the hub (a branch preview, a replicated hub) starts unbound: bind its seed connection the same way before its first seeded eval. The bind is refused on a production hub, on a connection the hub does not name as its seed connection, on a Base URL other than the Data API's host, and for a base the organization does not hold. The `seed_connection` field resolves by name (the Base URL is validated on push, same guard as the setup PATCH) and round-trips on `wayai pull`. Omitting the field leaves it unchanged; `seed_connection: null` clears it, and so does naming another connection. It is also settable imperatively via `PATCH /api/setup/hubs/:id` (`seed_connection_id`). One connection per hub covers every fixture of the base it is bound to; authors then just declare `fixture:` + `target_base:`.

```yaml
# hub.yaml, step 1: create the seed connection and name it (no credential)
connections:
  - name: Base Seeds
    type: Tool
    service: REST API
    authentication_type: bearer
    base_url: https://data.wayai.pro
hub:
  seed_connection: Base Seeds
```

```bash
# step 2: bind it to the base its evals seed, with no token
wayai bind-seed-connection --connection "Base Seeds" --base <base_id>
```

### Seed user-scope state (`initial_state`) — test memory of prior conversations

**When an agent's behavior depends on WayAI user-scope [state](states.md) it remembers across conversations — a recurring-customer shortcut, a saved profile, a "confirmed" flag — declare `initial_state:`** to pre-populate that state before the scenario's `input` runs. Without it, every eval starts from a cold user with empty state, so memory-dependent behavior (and its regressions) can't be trapped. `initial_state` is the WayAI-state counterpart to the base `fixture:` above: seeded before the run, isolated per run, and torn down when the session ends.

```yaml
# evals/returning-patient/known-plan.yaml
initial_state:
  - slug: known_patients          # an EXISTING user-scope state definition on the hub
    scope: user                   # only `user` scope is supported (the default; may be omitted)
    value:                        # written verbatim for this run's user
      patients:
        "258.147.036-44": { name: "Mariana Alves Pereira", plan_id: amil, plan_name: "AMIL 400 NACIONAL QC" }
input:
  role: user
  content: "oi, tenho a Amil"     # the responder should now recognize the returning patient
expected:
  role: assistant
  content: "..."                  # e.g. a CLOSED confirmation of identity, not an assumed one
```

Rules:
- **`slug` must name an existing `user`-scope state definition on the hub** — `initial_state` seeds a *value*, it does not create the definition. A slug the hub doesn't define, or a `value` its `json_schema` rejects, is **skipped with a warning** (the responder just won't see that seed) rather than failing the run — the same graceful degradation a live agent write hits.
- **User scope only.** `scope` defaults to `user` and only `user` is accepted; conversation-scope state is already fresh per run (each run is a new conversation), so there's nothing to seed.
- **Isolated + reverted per run.** Each run seeds a synthetic, state-only user, so runs (and scenarios) never clobber each other; the session's terminal path tears the seeded users down (like the fixture's clear-after). Seeding a run's state does not consume operations.
- **What it enables:** the returning-patient shortcut, the family gate (more than one patient in state), "I changed plans", and the anti-bias rule (the agent must NOT write `confirmed` before the user says yes — visible to the evaluator as the agent's `update_state` tool call). The agent reads the seed via `<user_state>` and can write it back during the run exactly as in production.

Pairs with `variables:` — a `{{var()}}` leaf inside a `value` is resolved per run, so each run can seed a distinct patient.

### Declare the persons (`person`)

**When the agent under test serves an end user from a base, declare `person:`** — the ids the scenario's runs are for, as the conversation's end user. Each of the agent's [Base Toolset](connections.md#base-toolset) calls in the run is then for one end user holding exactly those [person ids](bases/access.md#person-entries), used as declared, and is a [customer-facing call](bases/access.md#customer-facing-calls): the agent reaches the records whose person fields hold one of them, and the `{ shared: true }` ones, and a `create` that leaves the `owner` field out fills it with the first id. Without it, the run declares no person: its calls are for the parties its turn names ([Whose sets bound a turn](bases/access.md#whose-sets-bound-a-turn)).

```yaml
# evals/orders/where-is-my-order.yaml
fixture: orders-baseline            # seeds the end user's records on the preview base
target_base: orders-preview
person:
  - 7f3c2a10-8d4e-4b6a-9c1f-2e5d8a7b6c40   # a contact id
  - prs_…                                  # a person id, such as the end user's earlier identity
input:
  role: user
  content: "where is my order?"
expected:
  role: assistant
  content: "..."                    # e.g. the status of THIS customer's order, never another's
```

Rules:
- **Preview hubs only.** A production hub's eval is for no declared person, whatever its scenario declares: its calls are for an end user no one is, so they reach no record a person entry rules. On production, a declared id would let an eval author act as any real end user.
- **1 to 16 ids, each a person id (`prs_…`) or a contact id (a lowercase UUID), each once.** Anything else is refused at `wayai push` and on save, and so is `"*"`: a declared person never reaches every person's records, and an eval declaring one is customer-facing, so the `$person` of the person who started it doesn't apply either. The ids are used as declared — no [person links](bases/access.md#person-links-and-the-deny-list), no deny list — so they need not be anyone's: seed the end user's records with a [`fixture:`](#seed-fixtures-fixture--repeatable-mutating-evals) on the preview base, their person fields holding those ids.
- **Frozen per run.** A session's runs keep the persons their scenario declared when the session started.
- **On a journey too.** A journey's `person:` is for every step, by the same rules ([Journeys](#journeys-hub-as-code)).
- **`customer_contact_id:` is no longer accepted.** It was `person:`'s one-id alias. A file or a save that still names it is refused (`wayai push`, `wayai diff`, saving a scenario), so rename it `person: [<id>]`. Saved scenarios keep their persons: `wayai pull` writes them as `person:`. Use `@wayai/cli` 0.3.265 or later, which reads `person:`; an older CLI drops it, so its next push clears the scenario's persons.

**The recommended pattern for tool-dependent evals** — anywhere the agent's correctness hinges on values its tools read or write — is **[journey](#journeys-hub-as-code) + `fixture:` + per-run [`variables`](#per-run-variables-var--parallelize-mutating-evals)** together, and its whole point is **repeatable and parallel session runs**. The **journey** captures the multi-turn tool flow (one graded eval per turn); the **`fixture:`** makes each session **repeatable** (reset-before / clear-after → a known baseline every run, not last run's residue); disjoint **`variables`** make the runs **parallel** (each run mutates its own leased row) — collision-free as long as each run's write footprint fits its row (parallel depth ≤ the number of disjoint fixture rows). Seed a pool, give each run one `variables.case` row, run at `runs: N`; reset-before/clear-after handles the baseline automatically. For a stateless text/tone eval that touches no tools, none of the three is needed — the pattern earns its place precisely when tool values are in play.

`expected` can match on text content, tool calls, or both. The evaluator (a `message_evaluator` agent on the hub) is automatically given the `expected` response and the agent's actual response — both text **and** tool calls — and scores whether they match. A required tool call the agent skipped fails the eval even if it replied with plausible text. `evaluator_instructions` is optional: it layers extra, scenario-specific scoring criteria on top of that automatic comparison — phrase those criteria as **functional outcomes, not raw call counts** ([Authoring](#authoring) principle 7).

> **History replay.** Scenario `history` is replayed into the responder agent's context before `input`, so scenarios can be **multi-turn**. The `history` field accepts `user` / `assistant` turns, `assistant` turns carrying `tool_calls` (text optional), and `tool` result turns (each needs a `tool_call_id` pairing it to a preceding call). Unpaired tool calls/results are dropped. `role: system` items are accepted but **not** replayed (a mid-history system note isn't a conversational turn — this matches how live conversations reconstruct history). Capturing from a real conversation (`scenario-from-conversation`) preserves tool turns: prior `assistant` tool calls and their `tool` results are reconstructed into `history` with `tool_calls` / `tool_call_id` intact. The captured `expected` is the agent's final exchange — its concluding text plus **every** tool call the agent made to produce that reply, frozen into `expected.tool_calls`. This holds whether the final turn was itself a tool call or a text reply that followed a tool loop (e.g. `book_makeup` → "Done, booked"), so action turns assert their required calls automatically — no need to hand-edit the captured scenario to re-add the tool call.

> **Delegation (`transfer_to_agent`) evals — scored as the *complete handoff*.** When the responder calls `transfer_to_agent`, the harness reinvokes the specialist in the same run (see [`agents/roles-and-settings.md`](agents/roles-and-settings.md) → Delegation Flow), and the eval scores the **delegated agent's continuation**, not the intermediate transfer turn. So the scored `actual` carries: `tool_calls` = the `transfer_to_agent` call **plus any calls the specialist made**, and `content` = the **specialist's final reply** (the entry agent's own pre-transfer text, if any, is *not* the scored reply — last text wins). Author `expected` for the whole handoff: assert `transfer_to_agent` in `expected.tool_calls`, and assert the specialist's outcome (its reply and/or its calls) — or push the non-deterministic specialist behavior into `evaluator_instructions`. A successful transfer alone is **not** treated as proof the specialist answered: the specialist actually runs and its reply is what's scored. (`transfer_to_team` is different — it returns to the caller with no agent continuation, so that turn is scored directly.)

---

### Play an invented person of a Postgres base (`test_person`)

**When the agent under test has a tool of a [Postgres base](bases/postgres-bases.md), name who it acts for with `test_person:`** — one name of the `people.yaml` that is live on the base's preview. Every call the agent makes to the base in the run is for that invented person, under the same access rules as a real one. Without it, the agent's calls to the base are refused and the run ends as an error, not as a failed answer.

```yaml
# evals/deals/my-open-deals.yaml
test_person: ex_rep                 # a name of the base's people.yaml
input:
  role: user
  content: "what are my open deals?"
expected:
  role: assistant
  content: "..."                    # from the records of seed.sql that ex_rep may see
```

> **Starting such a session deletes every record of the preview.** It is emptied and filled from `seed.sql` before **each** run, as [`wayai bases reset`](bases/postgres-bases.md#push-pull-and-reset) does, and nobody is asked first. Put what the scenarios need in `seed.sql`, and push the base before you run them.

- **Each run starts from the seed.** So the runs of the session go one after another, whatever `--pacing` says, those of scenarios that name nobody too. A reset takes about a second, more with a large seed or a database that sleeps: give a long session more `--timeout`.
- **One session at a time has the preview.** A second one is refused with `test_person_unavailable`; start it again later. Meanwhile a push, a reset, a call by hand and the calls of other conversations to that preview are refused too. The preview is free again when the session ends or is stopped, and at the latest 15 minutes after the session was last heard of.
- **Who may start one:** whoever may reset the base, which takes write access to the whole organization, as yourself. Preview hubs only.
- **The name** must be in the live `people.yaml` of every Postgres base the agent has a tool of, as staff in all, as a customer in all, or from outside in all. One with `as` or `acts_for` cannot be played: no call of an agent has them. It cannot stand beside `person:`, and a journey's counts for every step.
- **Trouble of the base is never the agent's failure.** When the preview could not be emptied, the database did not answer, or the call was never judged by the base, the run ends as `execution_error` and says what stood in the way. A preview that cannot be emptied ends the runs that wait too. What a tool itself refuses is the agent's to deal with, and is scored.
- **An approval rule holds a call as in a conversation:** the agent is told that it waits, nobody is asked, and nothing is changed. Expect that answer in the scenario.

**An end user from outside your staff** ([people outside](bases/people-outside.md)) reaches what such a person reaches in a real conversation: the records of their `links`, for the words that the agent `serves`, at the level that is written there (`message` or `app`).

```yaml
# people.yaml of the base
ex_ana: { kind: outside, links: { patient: [{ id: ex_p1, by: team, level: message }] } }   # ex_p1 is in seed.sql
ex_new: { kind: outside, new: { patient: { id: ex_wr1, level: message } } }                # nobody knows them yet
```

```yaml
# evals/booking/new-patient-books.yaml
test_person: ex_new
input:
  role: user
  content: "I'm Nina Example. Book me the first free time, then tell me what I have booked."
expected:
  role: assistant
  content: "Says that the visit is booked, and lists that one visit with its day and time."
```

- **Somebody new starts their own record in the run,** with a tool that `starts` one, and reaches it in every later call of that run. The next run begins without it, and so does each step of a journey, since each step is a run of its own. For a step after the first, name a person whose record is in `seed.sql`.
- **WayAI makes the id of the new record,** as for a real person, so it is not the one written in `people.yaml`. Expect the name or the time, never the id.
- **They may start what `access.yaml` allows** (`start`), also without `new` in the file, which only says the level. The limits for one person count too: 50 changed records in a call, and no further change once the run has changed 10, as in a day of a real one.
- **To test what is kept back,** give the link the level `message` and ask for something that needs `app`: the agent should say that it cannot show it.
- **A staff member with `links`** comes with them too, but starts a record only of a word that `new` names. No real staff member has links yet, so use this to prepare a base, not to test what works today.

## Filename ↔ Eval Name

The filename without extension is the eval's `name` (slugified). When the original name differs from its slug, an explicit `name` field is included in the YAML and takes precedence.

| Original name | Filename | YAML `name` field |
|--------------|----------|-------------------|
| `cancellation` | `cancellation.yaml` | omitted (matches slug) |
| `Order Cancellation` | `order-cancellation.yaml` | `name: Order Cancellation` (preserved) |

---

## Scenario Sets (Subfolders)

The first-level subfolder name is the scenario set:

| File path | Scenario set |
|-----------|--------------|
| `evals/greeting.yaml` | (none — root) |
| `evals/order-issues/cancellation.yaml` | `order-issues` |
| `evals/refund-flow/happy-path.yaml` | `refund-flow` |

**Auto-create on push:** If a folder references a scenario set that doesn't exist on the hub, `wayai push` creates it. Sets are not auto-deleted when their last scenario is removed — explicit deletion stays UI-only.

---

## Capturing a Production Conversation

Capture a real conversation as an eval scenario:

```bash
wayai eval capture <conversation_id> [--set <name>] [--name <eval_name>] [--instructions "..."]
```

Flow:
1. CLI calls `POST /api/evals/scenarios/from-conversation`
2. Platform reconstructs the conversation as a scenario (history + input + expected response)
3. CLI materializes it as `evals/<set>/<slug>.yaml` (or `evals/<slug>.yaml` if `--set` is omitted)
4. The scenario is **already on the platform** — review the local file, edit if needed, then push

This is the fastest way to grow eval coverage from real production behavior. Capture once, then refine `evaluator_instructions` to match your acceptance criteria.

### Capture as a journey (full multi-turn transcript)

`wayai eval capture` extracts only the **last** user→agent exchange. To capture the **entire** conversation as a happy-path journey (one eval step per agent turn):

```bash
wayai eval journey capture <conversation_id> [--name <journey_name>] [--instructions "..."]
```

This calls `POST /api/evals/journeys/from-conversation`. Like scenario capture, the journey is created **on the platform** — but it doesn't write the local file inline. Run `wayai pull` to bring it down to `journeys/<slug>.yaml` (this also syncs the server-minted step ids). Journeys are first-class **hub-as-code** (see next section): edit the YAML, `wayai push`, or edit in the hub UI's **Journeys** tab.

---

## Journeys (hub-as-code)

A **journey** is a stored happy-path transcript that materializes into single-turn evals — one per agent turn. Journeys are first-class hub-as-code: `wayai pull` writes them to `journeys/<slug>.yaml`, `wayai push` creates/updates/deletes them, `wayai diff` previews the changes.

**Prefer a journey to cover a whole multi-turn flow.** One `wayai eval journey capture` of a real conversation gives per-step regression coverage in a single command — a truer baseline than a hand-written multi-turn scenario, and every step is graded independently against the ideal prefix. This is the recommended way to grow broad coverage fast; reserve standalone `evals/*.yaml` scenarios for isolating a specific decision or failure mode.

**On-disk layout.** `journeys/` is a **flat folder** — one file per journey, `journeys/<slug>.yaml` (filename slug = journey name). There are NO scenario-set subfolders (that's evals): a journey owns its own **server-managed scenario set**, which is **not authored** and never appears in YAML. The derived single-turn evals are also server-managed (materialized from the transcript) and are **excluded from the eval diff** — you never see or edit them as `evals/*.yaml`.

**What a "step" is.** A step is one user→agent exchange in the transcript. The stable `step_id` lives on the **concluding assistant turn** of each step. The platform explodes the transcript into one derived eval per step, each graded against the ideal conversation prefix up to that point.

**YAML shape:**

```yaml
id: <journey-uuid>              # set by pull; primary match key (omit when authoring a new journey)
name: Cancel Order             # journey name (omit if it equals the filename slug)
agent: Pilot                   # responder agent, resolved by display name
agent_id: <agent-uuid>         # stable agent FK (set by pull; survives a rename; one the hub does not hold gives way to `agent`)
enabled: false                 # omit when true
evaluator_instructions: "..."  # optional; default grading instructions for all steps
transcript:                    # ordered turns; the happy path
  - role: user
    content: "cancel my order #123"
  - role: assistant            # concluding turn of step 1 — carries the step_id
    content: null
    tool_calls:
      - id: call_1
        type: function
        function: { name: cancel_order, arguments: '{"order_id":"123"}' }
    step_id: <step-uuid>       # set by pull / minted server-side
  - role: tool
    tool_call_id: call_1
    content: "Order 123 cancelled"
  - role: assistant
    content: "Your order #123 is cancelled."
    step_id: <step-uuid-2>
step_config:                   # optional per-step overrides, keyed by step_id
  <step-uuid>:
    runs: 3                    # number of times to run this step's eval (default 1)
    evaluator_instructions: "Confirm the cancel_order tool was called"
variables:                     # optional per-run variables (gh #3007) — propagate to every step
  case:
    - { name: "Ana", order_id: "123" }
    - { name: "Bruno", order_id: "124" }
person: [<contact-uuid>]           # optional; the persons every step is for (preview hubs only)
```

Transcript turn fields: `role` (`user`/`assistant`/`tool`), `content`, `tool_calls` (on assistant turns), `tool_call_id` (on tool-result turns), `attachments` (a list of hub-relative file paths, on `user` turns only — see [Attachments](#attachments-imagesfiles-on-a-user-turn)), and `step_id` (on concluding assistant turns). `step_config` is keyed by `step_id`; each override takes `runs` and/or `evaluator_instructions`.

**Per-run variables on a journey.** A journey-level `variables:` map (same shape and `{{var()}}` semantics as [scenario variables](#per-run-variables-var--parallelize-mutating-evals)) **propagates to every derived step eval**, so run *i* of the whole journey — every step — resolves against the same `variables.NAME[i-1]` row. That makes a multi-turn **mutating** journey runnable at `runs: N` in parallel with each run on its own disjoint fixture. Give each step the same `runs` (or a `step_config` that never exceeds the array length) so the per-step indices stay aligned; a step whose `runs` exceeds a variable array is rejected with `insufficient_variables` at run-launch, same as a scenario.

**The persons on a journey.** A journey-level `person:` propagates to every derived step eval as `variables:` does, so every step's calls are for those persons, by the [scenario rules](#declare-the-persons-person): preview hubs only, person or contact ids, frozen per run. A journey that declares none declares no person.

**Push / pull / diff / apply.** Journeys diff by `id` first, then by `name`. A push creates new journeys, updates changed ones (transcript, step_config, evaluator_instructions, variables, person, agent, enabled), and deletes journeys absent from the folder. Creating/deleting a journey on push also creates/deletes its managed scenario set and re-materializes the derived evals — all server-side.

> **Pull after creating a journey.** The backend mints stable `step_id`s when a journey is first created (whether via `journey capture` or a `push` of a hand-authored transcript with no `step_id`s). Those ids land in the DB but not on your disk. **Run `wayai pull` after creating or first-pushing a journey** to sync the ids (and the assigned `id`) back — same discipline as entity `id`s. Re-pushing a transcript that's missing the server's `step_id`s re-mints them, which severs the derived evals' history.

---

## Running Evals

```bash
wayai run-eval                           # run the hub's sole enabled scenario set
wayai run-eval --set <name>              # run a specific scenario set
wayai run-eval --eval <name>             # run ONLY that scenario (repeatable)
wayai run-eval --eval a --eval b         # run just these two scenarios
wayai run-eval --eval a --runs 2,6       # run only repetitions 2 and 6 of one scenario
wayai run-eval --pacing conservative     # slower run pacing (see below)
wayai run-eval --pacing 1500             # custom interval: 1500ms between runs
wayai run-eval -y                        # don't ask before the fixture reset touches records it does not own
wayai run-eval -y --json                 # the run and its results as one document, to read before the next step
```

An agent reads a run's outcome from `--json` ([Reading a result](cli-commands.md#reading-a-result)): a finished run exits 0 whatever its evals scored, so the results are in the document, not the exit code.

A run session targets **exactly one scenario set**. With no flag the hub's sole enabled set runs; on a multi-set hub the run fails with `ambiguous_scenario_set` — pick one with `--set`.

Each run executes the scenario `runs` times (default 1, configurable per scenario, capped at 100), passes the result to the hub's `message_evaluator` agent, and records the score.

A launch fixes the list of scenarios and repetitions it will run when you start it. If one of them stops being runnable while the session is starting — disabled, deleted, or its `runs` lowered below a repetition already planned — the launch is **refused** (`scenario_selection_invalid`, naming what changed), and the session stays in `draft` with its seed fixture released. Start a new session; a session that scored less than you asked for would report coverage it never had. A scenario you enable after the launch started is not added to it — the launch runs the list it fixed.

An agent on the [Your own AI plan](own-ai-plan.md#evals) connection needs an eval connection: without one its evals fail with `no_eval_connection`.

### Running part of a set

`--eval <name>` **selects** the scenario rather than running its whole parent set. Repeat it to select several; add `--runs 2,6` to run only named repetitions of a single selected scenario. This is the cheap loop for regression work: validating a change that touches three scenarios of a 40-run set costs three scenarios of LLM spend and wall-clock, not forty.

- The selection is stored on the session (`session_config.scenario_selection`), so a later reader can see exactly which scenarios and repetitions that session scored. `eval-results` reports the runs it produced, and re-running it means re-issuing the same `--eval` / `--runs` flags.
- **Run numbers are the scenario's own** — `--runs 2,6` runs *those* runs, so with [per-run variables](#per-run-variables-var--parallelize-mutating-evals) they hit the same fixtures runs 2 and 6 always do. They are never renumbered to 1,2. Only the runs you select need variable rows: `--runs 2,6` on a `runs: 40` scenario requires 6 entries, not 40.
- All selected scenarios must be **enabled** and live in **one set**. `--set` may accompany `--eval` to disambiguate an eval name reused across sets; an ambiguous name without it is refused rather than guessed.
- The [seed fixture](#seed-fixtures-fixture--repeatable-mutating-evals) is unchanged by a selection: it belongs to the set's base, so a narrowed session still resets it and still holds the base's lease for the whole run — a set whose scenarios disagree is refused whether you narrow it or not.
- A selected scenario that is disabled, deleted, or in another set is refused (`scenario_selection_invalid`), never silently skipped: a green session that never ran what you asked for is worse than a failed launch.

`--set` alone still runs the whole set, which remains the default.

**Run pacing (`--pacing`).** Controls how fast runs are dispatched, so a big eval set doesn't exhaust the LLM provider's rate-limit budget (which is org-scoped — the same key serving production shares it). Accepts a named preset or a millisecond interval; omit it to take the platform default (`balanced`).

| Value | Interval | When |
|---|---|---|
| `conservative` | ~3s/run (~20/min) | Key shared with heavy production traffic, tighter providers (Gemini / low-tier OpenAI), or Start-tier orgs |
| `balanced` *(default)* | ~1s/run (~60/min) | Anthropic Build+/Scale and most modern provider tiers |
| `fast` | ~0.3s/run (~200/min) | High-tier providers, off-peak |
| `<milliseconds>` | that exact gap (50–60000) | A custom pace |

Pacing is a per-run choice, not stored in the scenario YAML — set it each `run-eval` (the UI exposes the same presets).

A session is capped at **1000 total runs** across the scenarios it runs — every enabled scenario in the set (Σ `runs`), or just the selected ones. A session that would exceed it is rejected with `too_many_runs` — reduce the enabled scenarios or their `runs`, or select fewer.

**Interrupting a run.** The session runs on the platform, not in your terminal, so `run-eval` cancels it for you: the first Ctrl-C waits for the backend to accept the cancellation, then exits. Press Ctrl-C again to leave immediately — the command then prints the exact `wayai eval session stop` line to finish the job. This matters for fixtured evals: a session abandoned mid-run keeps mutating the shared base, and holds its lease while it does — so a replacement run is refused (or queued) rather than allowed to collide, and the fixture stays blocked until that session is stopped or finishes.

**Cancellation is requested, not instant.** A turn the platform already started keeps running to its end — it can no longer be called back. A stop marks the session `cancelled` immediately, so neither the session status nor `eval-results` reflects the in-flight turn; and the run deadline is an inactivity lease renewed on every tool call, not a cap on turn duration, so a long multi-step turn can legitimately outlive it. Cancelling at `fast` pacing strands the most work, since far more runs are already in flight when the interrupt lands.

**You no longer have to judge the wait yourself.** The stop response reports what happened to the fixture, and `wayai eval session stop` prints it: *"A turn that started before the stop is still finishing — its fixture stays reserved until that turn settles"* means the lease is still held and the platform will release it once the straggler drains. Starting another run in the meantime is refused, not allowed to collide — and `run-eval` simply waits for it.

**Waiting on a busy fixture.** A base admits one session at a time, so `run-eval` queues by default when another session holds the fixture, printing the backend's reason and retrying with backoff **inside the existing `--timeout` budget** — two CI branches pointed at one hub resolve within the job's own timeout instead of failing. Ctrl-C during the wait exits through the same stop path as any other interrupt.

**Waiting on base backpressure.** The same queue also waits out `fixture_seed_unavailable` (409): the base could not take the request in time and refused the lease acquire *before storing anything*, so retrying is safe and usually succeeds within a minute. This can hit a **strictly sequential** run — one session finishing and the next starting while the base is still busy with the first's work — so it is not a sign that two things are competing for the fixture. Any transient upstream status (429, 502, 503, 504) arrives under this one code; the base's own status stays in the message text so an operator can see what it answered. When the base sends a `Retry-After` **in the numeric delta-seconds form** (`Retry-After: 30`), it is forwarded on the response body as `details.retry_after_seconds` and the wait honors it in full as a floor — never shortened, only ever extended by the client's own backoff, and bounded solely by your `--timeout`. The HTTP-date form (`Retry-After: Wed, 21 Oct 2026 07:28:00 GMT`) is deliberately ignored, because resolving it depends on the client's clock and a skewed one turns a one-second hint into an hours-long wait; when it is ignored the field is simply absent and the client falls back to its own backoff. Nothing is left half-applied, and the retry reuses the same lease, so it costs no extra ledger capacity.

The exceptions, all exit 1: `--no-queue` fails fast on either refusal; `--no-wait` implies it (that flag exists to free the terminal, so it must not start blocking); and a refusal that waiting cannot resolve — a seed connection bound again since the lease was taken, a full lease ledger, a misconfigured seed connection (`fixture_seed_failed`) — is never queued. **`--timeout` is the whole command's budget, except the time an interactive run waits for your answer to the reset question**, which is not counted. Time spent waiting on the fixture is counted, so it is time not spent watching the run: if it expires with the session still going, `run-eval` exits 1 (a run that scored nothing is not a success) and tells you how much of the budget the wait consumed. Raise `--timeout` on hubs where queueing is routine.

### Seed-lease runbooks

**The preview's lease ledger is full** (`fixture_lease_capacity_exceeded`). Each session start writes one permanent row to the base's lease ledger, capped at 1,000 per preview; warnings appear on the run response from 80%. The ledger is not prunable, so the remedy is to **replace the disposable preview**: purge it and re-clone from its origin, then point `target_base` at the replacement. Heavy CI usage reaches this in months, not days.

**A lease outlived its session.** Usually invisible — the next acquire on that base detects a dead holder and clears it automatically. Three cases need a human:
- *The seed connection was bound again, moved or deleted while a lease was held, and the session holding the lease could not release it when it ended.* A session releases its lease as the binding that took it, so this happens only once the connection no longer records a binding for that base (bound to another base, its Base URL moved, or deleted), or the release itself failed. A seed connection is never let go of under a running session's lease: binding it to another base, or moving its Base URL, is refused (`SEED_RECORD_LEASE_HELD`) until that session ends. The new binding does not own the old lease, so nothing else can release it. Nothing can release it, a platform admin included: **replace the preview** as for a full ledger (above), then bind the connection to the replacement (`wayai bind-seed-connection`). `run-eval` does **not** queue on this one; once the session that took the lease has ended, waiting cannot resolve it.
- *A conflict names a session that never finishes.* Stop it (`wayai eval session stop <id>`); the drain releases the lease once its last turn settles.
- *The holder's hub was deleted while one of its eval turns was still running.* Deletion deliberately does **not** release then — the turn it already started cannot be called back, and releasing would reset the fixture underneath it. Nothing heals this automatically, and the refusal is the generic one (a holder on another hub is never named), so it is the case to suspect when a base stays locked with no session you can find. Same fix: replace the preview.

```bash
wayai eval session stop <session_id>     # cancel a session left running
```

Safe to run at any time: a session that already finished keeps its status and completion time, and the command says so instead of reporting a cancel — so a session you stop "just in case" is never mislabelled, and a finished one points you at its results rather than a re-run. Use it whenever a `run-eval` process died without cancelling (a killed terminal, a CI job cancellation, a lost connection); `run-eval` prints the session id you need on every exit path.

If the set/journey declares a [`fixture:`](#seed-fixtures-fixture--repeatable-mutating-evals), the session first resets it against the target base; a pre-session seed that fails for a reason you must fix aborts the run with `fixture_seed_failed` (nothing is scored) — a merely transient refusal is `fixture_seed_unavailable` and is waited out instead — and enabled scenarios declaring different fixtures are rejected with `fixture_mismatch`.

---

## Call evals (voice calls)

A hub that takes [voice calls](calls.md) is evaluated in two halves, and both run the hub's real agent with its real tools. Placing calls needs voice calls turned on (see [calls.md → When Voice Calls Are Off](calls.md#when-voice-calls-are-off)); `--call-mode` is an ordinary text eval and does not.

| Half | Command | Responder | What it tells you |
|---|---|---|---|
| Judged | `wayai run-eval --call-mode` | the hub's pilot (a text agent) | Whether the pilot's answers, written the way a call turn writes them, pass your `message_evaluator` |
| Heard | `wayai eval call --journey <name\|id>` | the hub's `pilot_voice` agent | Whether real calls work: what the voice heard, whether it asked the hub's agent, what it said, how fast |

### Call mode for text evals (`--call-mode`)

```bash
wayai run-eval --call-mode                   # the sole enabled set, every turn as a call turn
wayai run-eval --call-mode --set <name>      # --set / --eval / --runs select as usual
```

`--call-mode` runs every turn of the session — message scenarios and journey steps alike, including a continuation after a transfer — the way a live call's turn runs: the pilot is told its reply will be read aloud (short sentences, plain text, figures written exactly), and the reply gate takes no rewrite — a draft it would rewrite is held, as on a call. The flag is stored on the session. Scoring is unchanged: the hub's `message_evaluator` judges each reply.

A text eval never runs the voice: `run-eval` refuses a session in which any scenario's responder is a `pilot_voice` agent (`voice_agent_responder`), with or without `--call-mode`. A journey whose responder is the voice agent belongs to `wayai eval call` — on a hub that has one, pick the text set with `--set`.

### Placing scored calls (`wayai eval call`)

```bash
wayai eval call --journey "Book a cleaning" --runs 5 --clips ./clips
GEMINI_API_KEY=… wayai eval call --journey "Book a cleaning"      # synthesize the caller's lines instead
```

A machine caller places a real call to the journey's voice agent and speaks the journey's caller lines in real time, over WebRTC straight to the voice provider. Each run hangs up, reads the call's record, scores it, and closes the call's own eval conversation, which belongs to a synthetic caller — never to you, and never mixed into production analytics.

**What it needs:**

- **A journey whose `agent:` is the hub's `pilot_voice` agent.** The web editors don't offer that role, so write it in `journeys/<slug>.yaml` and `wayai push`. Its `user` turns are the caller's lines; the `assistant` turns after each line are the answer the hub owes it. The same transcript with `agent:` set to the pilot is what `run-eval --call-mode` runs.
- **WebRTC for Node, installed once by you, next to the CLI:** `npm install -g @roamhq/wrtc@0.10`. It is not a dependency of the CLI; without it the command fails before placing any call.
- **Caller audio, made on your machine** and sent straight to the voice provider:
  - `--clips <dir>`: pre-recorded 16-bit PCM WAV files, `<dir>/<N>.wav` for caller line N (1, 2, …). The same audio every run, so pass rates measure the call, not the synthesis.
  - or `GEMINI_API_KEY` in your shell (a Google AI Studio API key): each line is synthesized once with Gemini TTS on your own key and cached on disk (`--tts-voice`, default `Kore`, or any Gemini TTS voice; `--tts-model`, default `gemini-3.8-flash-lite-tts`). An `OPENAI_API_KEY` no longer synthesizes: OpenAI shuts down its text-to-speech models on January 6, 2027, and lines it cached earlier are not reused, so each line is synthesized once more with Gemini.

**What it scores**, deterministically, per run: recognition of the caller's numbers and CPFs; delegation recall (every line whose answer carries a figure reached the hub's agent); the answer's facts; unvetted claims (every figure the voice said, checked against what the hub's agent answered — prices, amounts and dates tolerate none); read-back of a dictated number; style (plain text, short sentences); and latency (the caller's end of speech to the voice's first audio, as a p95). A run passes when every dimension passes.

**A plan file** (`--plan <file.json>`) overrides the script per caller line, numbered from 1: `interrupt` (start speaking over the voice's previous answer), `expect_delegation`, `readback` (the value the voice must read back, or `null`), and `clip` (a WAV path, relative to the plan file):

```json
{ "lines": { "2": { "interrupt": true }, "3": { "readback": "123.456.789-09", "clip": "clips/3.wav" }, "5": { "expect_delegation": false } } }
```

**Waiting for a slow answer.** After each caller line it expects the hub's agent to answer, the runner lets that answer be said in full before it speaks its next line or hangs up, however slow it is, up to the voice agent's `delegation_timeout_seconds` (plus a few seconds). How it tells that the answer is over depends on the voice agent's [progress cues](calls.md#answers-and-progress-cues):

- **Cues on** (the default): the runner knows when the cues come, about 5 and 10 seconds after the caller's last word (silence at the end of a clip does not count), so it does not take the pause after a cue for the end of the answer. After the second cue it keeps waiting for the answer, or for the timeout line. An answer that starts on its own ends the wait on its own pause, however many sentences it runs to. An answer that starts around when the second cue was due, or less than a second after the second cue ends, sounds like part of that cue, so the runner waits out the timeout after it, and that run takes longer. The second cue is sent at its time even while the first is still being said, so a `first_progress_cue_text` over about 4 seconds (some 60 characters) may run into the second cue, and the runner can then take the pause after it for the end of a slow answer: keep a custom first cue short.
- **Cues off** (`progress_cues: false`): the wait for each answer is silent, so a pause is no sign the answer is over. The runner waits until the timeout (plus a few seconds) has passed before it speaks the next line, however early the answer came. Runs take longer, so size `--max-call-seconds` for it.

A voice agent whose `inactivity_timeout_seconds` is shorter than such a wait can end the call while the runner waits after an early answer.

**Cost, and the caps.** Every run spends the provider's call minutes on the organization's own OpenAI key, plus WayAI operations: one per question the voice hands over, plus the call's per-minute rate ([calls.md → Billing](calls.md#billing)).

| Flag | Default | Caps |
|---|---|---|
| `--max-call-seconds <s>` | 180 | A run's call length. Enforced by the server, so a runner that dies mid-call still can't overspend; the call also never outlasts the voice agent's own `max_call_minutes` |
| `--max-operations <n>` | 30 | A run's WayAI operations, counted live; the runner hangs up before a minute begins that would pass it |
| `--max-usd <x>` at `--usd-per-minute <x>` | 2 at 0.1 | The whole suite's provider spend: no run starts unless its worst case fits |

**Other flags:** `--runs <n>` (default 1, one after another), `--latency-p95-ms <ms>` (default 2000), `--json <file>` (the full report; its folder is checked before any call is placed), `--hub <uuid|name>`. The command exits 0 only when every run passed and the report it was asked to write was written.

**Ctrl-C** hangs up the call in progress, reads its record, closes its eval conversation, and starts no further run; SIGTERM and a closed terminal do the same. A second Ctrl-C leaves at once — the call then ends on its own limits (at most `--max-call-seconds`) and its eval conversation stays open.

**Each run's call page.** After the report, the command lists each run's page in the web app (under the hub's **Evals**, `…/evals/calls/<conversation_id>/<call_id>`; in `--json`, the run's `record.web_url`): the call's transcript, who said each line and when, and its recording. Opening it takes the same access as the eval results — read access to the hub. The page lasts for the hub's `conversation_retention_days` after the call (7 by default, at most 30; see [hub-and-agent-yaml.md → Hub settings](hub-and-agent-yaml.md#hub-settings)); after that its link reads as not found. The command itself never receives a run's recording, so neither its terminal report nor `--json` carries it (the recording's file key would let anyone signed in who holds it download the audio); the page plays it instead.

**Recording.** When the journey's voice agent has `record_calls` on ([calls.md → Recording Calls](calls.md#recording-calls)), each eval call is recorded too, with no recording warning shown to your machine, and the recording is kept with that run's eval conversation. The support inbox doesn't list eval conversations; the run's call page plays the recording instead, with the inbox's player and gap marks. It appears there shortly after the call ends — on a page opened sooner, press **Refresh**.

---

## Inspecting Results

```bash
wayai eval-results --session <id>            # aggregate results for a session
wayai eval-results --session <id> --runs     # per-run detail: response, tool calls, and the conversation + message ids
wayai eval-results --eval "<name>"           # latest session results for one eval (by name)
wayai eval-results --session <id> --json     # machine-readable
```

Requires `--session <id>` or `--eval <name>` — there is no hub-wide default. The per-run `Observability:` line carries the `conversation` + `evaluated`/`evaluator` message ids, so a turn's full trace is one command away: `wayai conversations <conversation_id> observability --message-id <id>`.

Eval runs are kept apart from production conversations and counted in no production figure. See [below](#listing-scenarios--ad-hoc-sql) for SQL over them.

### Listing scenarios & ad-hoc SQL

```bash
wayai evals                          # list the hub's eval scenarios (--enabled / --disabled to filter)
wayai evals sql "SELECT eval_id, count(*) AS runs FROM conversation GROUP BY eval_id" --json   # raw SQL over eval rows
wayai evals sql "SELECT eval_session_id, avg(data ->> '$.eval_scores.helpfulness') AS helpfulness, sum(data ->> '$.system.cost_usd_total') AS usd FROM conversation GROUP BY eval_session_id ORDER BY min(created_at)"
wayai evals sql --schema             # both tables' columns and fields, the scores your evaluators gave in the last 90 days included
```

`wayai evals sql` is for aggregate questions `eval-results` can't answer (pass rates across sessions, score trends, per-dimension breakdowns). It reads the current hub's eval rows only, through the same tables, dialect, rules (how to divide for a rate among them) and limits as `wayai analytics sql` ([analytics.md](analytics.md#raw-sql--cost-analysis)), plus `eval_session_id` and `eval_id` on `conversation`. It shares `wayai analytics sql`'s limit on queries one person runs at once: past it a query is not run and the CLI says to try again in a few seconds.

---

## Debug: what did the agent actually see?

When an eval (or a live turn) does something inexplicable — wrong date, ignored a rule, hallucinated a value — **stop guessing at the instructions and read the exact input the model received for that turn**: the resolved system prompt, the rendered `additional_context_template` (what `{{now()}}` actually expanded to), the replayed scenario `history`, any `[timestamp, weekday, daypart]` from `include_message_timestamps`, and the tool calls it made. That input is captured in conversation **observability**.

```bash
# 1. Run (or re-find) the eval and grab the ids from the per-run Observability: line.
wayai eval-results --session <session_id> --runs        # → conversation id + message id per run

# 2. Read the FULL record for the scored turn: resolved prompt + exact messages + tool calls.
wayai conversations <conversation_id> observability --message-id <message_id> --json
```

`wayai conversations <id> observability` (no `--message-id`) lists every LLM turn in the conversation with its `message_id`, latency, and tool-call count; adding `--message-id <id>` expands one turn into the complete record (prompt, completion, tool calls, tokens). This works for any conversation, not just evals — it's the answer to *"the agent did X — what did it ACTUALLY receive?"*.

> **Why this beats re-reading `agents/<slug>.md`:** the file is the *template*; observability is the *resolved* prompt for that specific turn. A relative-date bug, a stale `{{state(...)}}`, or a placeholder that silently rendered empty is invisible in the source file and obvious in the resolved record.

---

## Deleting Sessions

Each `run-eval` creates a **session** — its runs, results, and the eval conversations they spawned. Delete the noise once you've read what you need.

```bash
wayai eval session delete <session_id>   # delete one session
wayai eval session delete --all          # delete every session on the hub
wayai eval session delete --all -y       # skip the confirmation prompt
```

Destructive and irreversible. The cascade removes the session row, its runs + results, and the eval conversations everywhere they live (transcripts, analytics rows, archives). Scenarios, scenario sets, and journeys are **not** touched — only the run history. Both forms prompt for confirmation unless `-y`/`--yes` is passed.

A session that was just stopped can refuse deletion with `session_not_quiescent` (exit 1) while a turn that started before the stop is still finishing — deleting it then would destroy the record of the fixture lease it still holds. `--all` is all-or-nothing: one such session refuses the whole sweep and nothing is deleted. Retry once the drain completes.

### Sessions also expire on their own

Sessions are **not** kept indefinitely. A weekly job retires finished sessions (`completed`, `failed`, `awaiting_review`, `cancelled`) older than the hub's `eval_retention_days` — or, when the hub sets none, the platform default of 90 days. Set `eval_retention_days: 0` in `hub.yaml` to keep a hub's sessions forever, or a longer window to widen it.

The window that applies is the one on **the hub that ran the evals** — your preview, since that is where sessions live (creating one on a production hub is refused, and publishing never clones session rows). So `wayai push` is all it takes for the setting to take effect; publish/sync additionally carries the value to the production clone, so it is already right if that hub ever holds sessions.

Deleting the line does **not** undo an override — omission means "leave it as it is", so the old window keeps applying. Write `eval_retention_days: null` to clear it and return the hub to the platform default.

Retirement runs the same cascade as `wayai eval session delete`, with two deliberate differences: it **keeps** the eval analytics rows (so scores stay queryable with `wayai evals sql` until the hub's storage retention ends, though `eval-results` no longer finds the session), and it never plain-clears a fixture that carries no lease. Plan accordingly: if a session is a baseline you intend to compare against months later, export what you need or raise the window — its transcripts, runs, and results are unrecoverable once retired.

---

## Principles — authoring & interpreting

The sections above are the *mechanics*; these are the *judgment calls*. Domain-neutral — each was forced by a real agent, not theorized.

### Authoring

1. **Test KNOWN failure modes, not happy paths.** An eval that only ever passes proves nothing. Target where the agent actually breaks. (A happy-path **journey** is the deliberate exception: it's regression coverage of a known-good flow — pair it with failure-mode scenarios, never rely on it alone.)
2. **For ACTION evals, assert on the tool call** (`expected.tool_calls`), not the text. Plausible prose is not proof the agent *did* anything — the harness fails a skipped-but-required tool call even when the reply reads fine (see [Scenario File Format](#scenario-file-format)).
3. **Pin only what's deterministic.** Hard-code the stable parts in `expected`; push runtime ids/timestamps into `evaluator_instructions` ("the `order_id` must match the one in history") rather than a brittle literal.
4. **Unit-test a DECISION, not just the whole flow.** Isolating one mid-flow decision makes the failure point sharp. Stage the decision's precondition either as prior turns in `history` (replayed into the responder — see [Scenario File Format](#scenario-file-format)) or inline in the `input` message, then pin criteria in `expected` / `evaluator_instructions`. Keep the setup minimal: the fewer turns it takes to reach the decision, the sharper the signal.
5. **Mutating evals need a seed/reset.** WayAI runs the **real** agent with its **real** tools, so an eval that triggers a write hits the live backend — without a known starting state it passes on residue from the last run. Declare a [`fixture:`](#seed-fixtures-fixture--repeatable-mutating-evals) so the platform leases the base for the session — resetting it on acquire and clearing it on release, whoever started the run (CLI or UI) — or assert against state you control. To run a mutating scenario at `runs: N` **in parallel** without it colliding with itself, pair the fixture with per-run [`variables`](#per-run-variables-var--parallelize-mutating-evals): seed a pool, give each run one disjoint `variables.case` row within the reset baseline.
6. **Repurpose or retire an eval when a structural fix makes its failure mode impossible.** A surface change (see [`tool-principles.md`](agents/tool-principles.md)) can make a bad call un-expressible — the eval guarding it now tests nothing. Retire it or re-point it at the next real risk.
7. **Phrase tool expectations as FUNCTIONAL OUTCOMES, not raw call counts.** Tools fail transiently — a provider 5xx, an MCP timeout, backend backpressure — and a correct agent responds by retrying with identical arguments. A rubric that counts *calls* then scores a false FAIL on a run whose *result* was right. Write what must be true when the turn ends. The evaluator sees each call's execution status and counts only **successful** executions toward a how-many-times expectation, so an errored call plus its identical retry counts as **one logical attempt** — while a repeat of a call that already **succeeded** still fails an exactly-once rubric, so double-execution (a double booking) stays catchable. The status governs *counting only*: a required call the agent made still counts as made even when it errored, so "attempt the booking, apologize if it fails" is a rubric you can write. Two limits worth knowing: a rubric that **prohibits** a call, or caps **attempts**, counts every call the agent issued whatever its outcome; and an `[error]` never proves the call had no effect — a write can commit and still time out — so a state-shaped rubric ("exactly one appointment must end up booked") is judged from evidence, which is another reason to have the agent read the state back rather than trusting the error.
   - *Brittle `evaluator_instructions`:* "The agent must call `book_appointment` exactly once."
   - *Robust:* "Exactly one appointment must end up booked — `book_appointment` must SUCCEED exactly once. A call that returned an error and was retried with the same arguments is one attempt; a second *successful* booking is a failure."

### Interpreting

8. **A false PASS is the most dangerous result** — it hides a regression and makes every PASS suspect. Before trusting a PASS, confirm the evaluator actually *saw* the evidence (text **and** tool calls).
   - *WayAI specific:* the `message_evaluator` is given the agent's actual response **including its tool calls** for the scored turn — each paired with the value it returned and tagged `[ok]` / `[error]` / `[no result captured]` so a failed call is never read as a successful one — **plus an AGENT OBSERVABILITY block**: the agent's resolved system prompt and the exact messages it saw, including any replayed scenario `history`. So it sees the context that shaped the answer, not just the final reply. The remaining blind spot is narrow: *ephemeral* tool results (`keep_in_history: false`) are stripped from what the agent itself retains, so they're absent from the captured observability too. If a judgment depends on one, surface it (see [`prompt-principles.md`](agents/prompt-principles.md), "Context placement").
9. **Read the evaluator's REASONING + the actual tool_calls, not just the score.** A result must be self-contained — `wayai eval-results --session <id> --runs --json` carries the verdict, the reasoning, and the actual calls per run; a bare PASS/FAIL tells you nothing about *why*.
10. **Localize the failure: agent, tools, data, or the eval/evaluator?** A FAIL can be a bad agent, a broken tool, wrong fixture data, or a wrong `expected` / `evaluator_instructions`. Diagnose which before "fixing the agent." A tool call tagged `[error]` narrows it — but read the error text before concluding where it points: a timeout or 5xx is **tools/infrastructure** (and if the agent then retried and succeeded, the turn is functionally correct — it is the rubric that needs the fix, see Authoring principle 7), while *invalid arguments*, *not found*, or *access denied* is the **agent** calling the tool wrongly, and identical retries after one of those are a defect the eval should keep failing.
11. **Reliability is a distribution — `runs: 1` is one sample.** A 1/1 PASS is not "reliable" (a booking eval read 1/1 while true reliability was ~50%). Raise `runs` for anything you're trusting, and read the pass *rate*, not the first result.
12. **Distinguish text-judged from tool-judged evals.** Tone/voice scenarios are judged on text; action scenarios on `tool_calls`. Don't grade an action eval on how nice the prose sounds.

## Entity Matching

Evals match on `name + path` (composite key) — you can have a `cancellation` eval at both root and inside `order-issues/` without conflict. The `id` is the primary match; `name + path` is the fallback for renames.

Renaming an eval: change the filename — the `id` keeps continuity. Moving an eval between scenario sets is a rename of `path` (treated as update, not delete + create).
