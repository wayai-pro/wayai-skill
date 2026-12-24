# First-time setup (cold start)

Continues [SKILL.md → First-time setup](../SKILL.md#first-time-setup-cold-start): from signing in to the hub answering test messages and going live. Section names without a file ("Connections & Credentials → OAuth connection handoff") are sections of SKILL.md.

## Table of Contents
- [Phrasing templates (use verbatim)](#phrasing-templates-use-verbatim)
- [State machine](#state-machine)
- [Deeplinks (canonical URLs — never breadcrumbs)](#deeplinks-canonical-urls--never-breadcrumbs)
- [Rules](#rules)

## Phrasing templates (use verbatim)

- **Agent action** — act silently ([How to talk to the user](../SKILL.md#how-to-talk-to-the-user)).
- **User handoff** — exactly one URL, one action, one return signal:
  - "Open `<URL>`. Do `<one action>`. Tell me when done."

## State machine

Rows 1–1c, the install and the every-session check for updates, are in [SKILL.md → State machine](../SKILL.md#state-machine): run them first, then continue here.

| # | Detection (from `status --json` or env) | Action |
|---|---|---|
| 2 | `auth.logged_in: false` | Agent runs `wayai login` (opens browser). User handoff: "Open the page that just opened. Sign in or sign up. Tell me when done." |
| 3 | `auth.logged_in: true`, `orgs: []` | Ask once: "What name should your WayAI account use? (usually your company name)". Then agent runs `wayai org create "<name>"` and re-runs `status --json` to pick up the new org. (Manual fallback only if the CLI create errors: open `https://app.wayai.pro/settings/organizations/new`.) |
| 3b | `git rev-parse --show-toplevel` fails (cwd is not in a git repo) | The CLI requires git for workspace detection. **Before acting, surface the resolved cwd and confirm with the user** — handoff: "I'll keep your setup in this folder: `<cwd>`. OK, or a different folder?" This prevents accidentally initializing a repo in `~` or another unintended directory. After confirmation, agent runs `git init` in cwd. Then checks `git config --global user.name` and `git config --global user.email`; if either is empty, asks the user once for their name and email and runs `git config --global user.name "<name>"` / `git config --global user.email "<email>"`. A GitHub remote is not required for the onboarding flow — only set one up later if the user wants the GitOps/CI loop. |
| 4 | `workspace.scoped: false` and `repo_scope_blocker: null` | Agent runs `wayai init --org <active_org.id>` — writes the org binding into `wayai-ws/wayai.yaml`, the repo's one committed workspace manifest. |
| 4b | `workspace.scoped: false` and `repo_scope_blocker` is set | **Do NOT run `wayai init`** — it rewrites `wayai-ws/wayai.yaml` and cannot fix a repo whose two config files disagree. For `kind: "conflict"`, tell the user both organization ids and ask which one this repo belongs to, then delete or correct the root `.wayai.yaml`. For `kind: "invalid"`, show the named file and its `detail` and ask the user to fix it. Re-run `status --json` afterwards. |
| 5 | Workspace scoped, hub goal not yet known ([Decide vs ask](../SKILL.md#decide-vs-ask)) | User handoff: "What should your assistant do, and who will talk to it?" |
| 6 | No LLM credential created for the chosen provider (one naming no service doesn't count: a push never picks it) | User handoff with the state-6 credential deeplink below, filled with the connector name (OpenAI, Anthropic, Google AI Studio, …) and a key name: "Your assistant needs a key from an AI provider (OpenAI, Anthropic or Google) to answer. Open `<URL>`. Paste your key there, set Expires on to the expiry date you chose at the provider (leave it empty if none), and save. Tell me when done." Then go on to row 8; the push links the saved key, and row 9 handles a push that still warns the connection has no key. |
| 7 | Hub needs an OAuth connection (WhatsApp / Instagram / MCP OAuth) | Apply the **OAuth connection handoff** (Connections & Credentials → OAuth connection handoff): send the full-path connections deeplink for the connector, wait for completion, then `wayai pull -y`. The same handoff applies any time an OAuth connection is needed later, not only here. |
| 8 | Prerequisites met | Read [`references/canonical-example/README.md`](canonical-example/README.md) once for end-to-end wiring (and [designing-a-process.md](designing-a-process.md) first when the hub will run a process: steps, rules and an end), then generate `wayai-ws/hubs/<hub>/hub.yaml` + `agents/*.yaml` + `agents/*.md` from the user's description (per-domain refs in [SKILL.md → Reference Documentation](../SKILL.md#reference-documentation) for individual shapes), then `wayai create -y --json` to create + push the new hub (`wayai push -y` also auto-creates when the workspace has just this one new folder). |
| 9 | Push succeeded | If the push warned that a connection "was created without its key" (with `--json`, in the document's `diff.warnings`), resolve it first. If no credential exists for that provider and the person did not name it, try another provider before asking for a key: add that provider's connection to `hub.yaml` (a push links the organization's key for it when exactly one was created for its service, and warns again when there are none or several); in every agent file that names the keyless connection, the summarizer's included, set `connection:` to the new one, delete the `connection_id:` line (an id the hub holds wins over the name), and put a model of that provider in `settings.model`; remove the keyless connection from `hub.yaml`; then push once. That push creates the new connection, moves the agents and deletes the keyless one, which it keeps while anything still names it. Ask for a key (row 6) only when no provider has one, or when the person named this provider. If a credential exists for that provider, add `credential: "<name>"` to that connection in `hub.yaml` in place of its `no_auth: true` line, and push again. The connection already exists, so only `credential:` links one now. Agent runs `wayai send-message --json`, reads its `status` and reply, fixes and tests again per [Decide vs ask](../SKILL.md#decide-vs-ask), then ends with the three-line report ([How to talk to the user](../SKILL.md#how-to-talk-to-the-user)). |
| 10 | User asks to make it live | Agent runs `wayai publish`. If it reports that publishing needs a paid plan, hand the person the publish deeplink below to upgrade and publish in the UI. |

## Deeplinks (canonical URLs — never breadcrumbs)

| State | URL |
|-------|-----|
| 3 (org create — manual fallback) | `https://app.wayai.pro/settings/organizations/new` |
| 6 (credential pre-fill) | `https://app.wayai.pro/settings/organizations/<org_id>/credentials?service=<connector name, e.g. OpenAI>&name=<key-name>&prefill=true` |
| 7 (OAuth connection) | `https://app.wayai.pro/settings/organizations/<org_id>/hubs/<hub_id>/connections?connector=<whatsapp\|instagram\|mcp-server>` |
| 10 (publish — manual fallback) | `https://app.wayai.pro/settings/organizations/<org_id>/hubs/<hub_id>/overview?action=publish` |

## Rules

- Detect, don't assume — every step starts with a fresh `wayai status --json`.
- User handoffs get one URL, one action, one return signal.
- Never invent URLs outside the table above. Never instruct "go to Settings → …" — always a deeplink. For non-onboarding URLs see [`references/navigation.md`](navigation.md).
- Hub scoping: infer the goal, channel and LLM provider from the request and what already exists; ask only for what is missing and blocking ([Decide vs ask](../SKILL.md#decide-vs-ask)).
- Do not commit anything created during onboarding unless the user asks. The question about [saving work](saving-work.md) waits for the first change after it.
