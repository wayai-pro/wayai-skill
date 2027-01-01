# Access: who reaches which records

Open this to decide who sees and changes which records of a base, or when somebody sees too little or too much.

A person's access to a [Postgres base](postgres-bases.md) comes from two places:

- **Their role in the base**, which the base's `access.yaml` gives to an organization team: which tables
  and tools, and whether all records or only their own. You write it: [the rules of each file](postgres-bases.md#the-rules-of-each-file).
- **The values they hold**, such as the region `south`, where a table is limited by a **dimension**, such as `region`. Dimensions and
  values belong to the organization, and are the subject of this page. A base that has no table limited by a dimension still needs
  [the hub's values](#give-the-hub-its-values).

The role `customer` and people outside your staff hold no values: they reach what is theirs, and what the base shares with everybody
([people-outside.md](people-outside.md)).

## Table of Contents
- [Dimensions and values](#dimensions-and-values)
- [Assigning values](#assigning-values): [who sets each layer](#who-sets-each-layer), [the hub's values](#give-the-hub-its-values)
- [What a call may reach](#what-a-call-may-reach)
- [A person's kind](#a-persons-kind), and [who is customer-facing](#who-is-customer-facing)
- [`wayai access explain`](#wayai-access-explain)
- [Two switches beside the values](#two-switches-beside-the-values): [every person's records](#every-persons-records-person), [create contacts](#creating-contacts-contact_create)
- [The deny list and person links](#person-links-and-the-deny-list)
- [Limits](#limits)

## Dimensions and values

An organization defines its dimensions and each dimension's values. Each has a fixed **id** (what a base's
files and the assignments name) and an editable **label** (what people read).

```bash
wayai dimensions list [--org <org_id>] [--json]
wayai dimensions create <dimension> --label <label>
wayai dimensions relabel <dimension> --label <label>
wayai dimensions add-value <dimension> <value> --label <label>
wayai dimensions relabel-value <dimension> <value> --label <label>
wayai dimensions retire-value <dimension> <value>
wayai dimensions restore-value <dimension> <value>
```

- **Who.** Listing needs organization membership; every change needs an organization admin, and an API token holding `org:admin` may make them. `--org` names the organization, else the workspace's (`wayai-ws/wayai.yaml`). The same lists live in the app under Settings → Organization → Access (`/settings/organizations/<orgId>/access`).
- **Ids** are ASCII letters, digits, `_` and `-`, starting with a letter or digit, up to 32 characters (`class`, `7A`, `north-campus`). They go to the base as they are written, so put no personal data in them. `*` is never an id. An id never changes: change the label instead.
- **Limits.** At most 8 dimensions per organization, and at most 100 values per dimension, retired ones counted.
- **A value is never deleted, only retired.** WayAI cannot see which records hold a value, so a retired value keeps matching the records that hold it. It cannot be assigned anywhere new; where it is already assigned (the same person, hub or agent, in the same read or write list), it stays and keeps working. `restore-value` makes it assignable again. A dimension has no delete either.

In a base, a table is limited by a dimension when its lines in `tables.yaml` name the column that holds the value
([the rules of each file](postgres-bases.md#the-rules-of-each-file)). That column is never empty.

## Assigning values

An assignment names, per dimension, the value ids its holder may **read** and may **write**:

```yaml
region:
  read: ["south", "north"]
  write: ["south"]
```

- **Write stays within read**: every value in `write` must be in `read`, unless `read` is `["*"]`.
- **`["*"]`** reaches every value of the dimension, later ones too. It stands alone in its list. It is never automatic, not even for admins.
- **A dimension the assignment leaves out reaches nothing** in the tables it limits, and so does a layer that was never
  assigned, except an agent's (below).
- Every dimension and value must be the organization's own. A write replaces the whole assignment.

### Who sets each layer

| Layer | Set by | Where | Never assigned |
|---|---|---|---|
| Org member values | An organization admin, signed in as a person | Settings → Organization → Access → Organization members → the member → **Access values** | Reaches nothing |
| Hub values | An organization admin, signed in as a person, on a **production** hub | Settings → Organization → Access → Hubs → **Hub values** | Reaches nothing |
| Hub public values (not used by a Postgres base) | The same | Settings → Organization → Access → Hubs → **Public values** | Reaches nothing |
| Hub admin values | An organization admin, signed in as a person (a hub admin never sets their own) | Hub → Users → the admin → **Access values** | Reaches nothing |
| Hub team member values (not used by a Postgres base) | A hub admin, signed in as a person: one assignment per person per team | Hub → Users → the team member → **Access values** | Reaches nothing |
| Organization team member values | An organization admin, signed in as a person: one assignment per person per organization team, carried to every hub team linked to it, and used in every [app](../pages.md#apps) the team opens | Settings → Organization → Teams → the team → the member → **Access values** | Reaches nothing |
| App values | An organization admin, signed in as a person: one assignment per app, for both its sides. They narrow what its pages reach for each viewer | Settings → Organization → Apps → the app → **Access values** | Reaches nothing |
| Hub user values (not used by a Postgres base) | A hub admin, signed in as a person | Hub → Users → the hub user → **Access values** | Reaches nothing |
| Agent values | A hub admin, on a **preview** hub, or an API token holding `hub:admin` | The agent's page in the app, or `access_values` in `agents/<slug>.yaml` with `wayai push` | **Narrows nothing**: the agent reaches what its hub and the person it serves reach. One that [works alone](people-outside.md#an-agent-that-works-alone) calls nothing |

- **People's values are a person's to assign.** An API token is refused every assignment but an agent's, whatever its permissions. The CLI assigns agent values only (`access_values`); every other layer is set in the app.
- **A preview hub uses its production hub's hub values and public values**, so they are set on the production hub. A preview never published has none, and reaches nothing.
- **Agent values are config**: set on the preview hub, carried to production by `wayai publish`, and shown read-only on production. In `agents/<slug>.yaml`, leaving `access_values` out keeps what is stored, `null` clears it (the agent narrows nothing again), and an assignment replaces it whole. A push that changes them needs `hub:admin` on the hub.
- **Hub user values** go only on a hub user whose access was granted, never on a contact recorded automatically when they wrote in, and never hold `*`.
- **Team member values** go on the person's membership of one team; a person in several teams gets the union of those teams' values. An invite not yet accepted matches the person who signs in with its email address. Deleting a team removes its members' values.
- **Organization team member values** are kept once, on the person's place in the organization team, and every hub team linked to it carries them as that member's team member values; they are never changed in the hub. A person who is also an organization member uses their organization member values instead, on every hub and in every app: the team's roster marks them so and offers no values of the team's for them.
- **An agent with its own values that can run code needs a sandbox of its own** ([Limits](#limits)).

### Give the hub its values

**Do this for every hub that uses a base, before you test a change.** An organization admin sets them under Settings → Organization → Access → Hubs →
**Hub values**, on the production hub; its preview uses them. A hub with no value to write for a dimension has its changes refused, also in a
table that this dimension does not limit. For a hub that need not be kept to some values, give every dimension `["*"]`, to read
and to write.

## What a call may reach

A call of a base's tool carries two things, and a record must fit both:

1. **What the hub and the agent together let anybody reach**: the hub's values, cut down by the agent's own where it has some.
2. **The values of the one person the call is for**, from one source, the first that applies:
   1. a member of the organization: their org member values;
   2. else an admin of the hub: their hub admin values;
   3. else: those of each of their organization teams, kept apart, because each counts only for the role that team gives.

- **Sources are never added together**, and an empty one does not fall back to the next. So somebody who is made an admin of the
  hub no longer brings their teams' values: set their hub admin values.
- **A customer comes with none.**
- **More than 1,000 value ids** in one call, each counted to read and to write, names nobody: assign `["*"]` in place of a long list.
- Every value is read again for each call, so a change holds from the next one.
- A call whose person WayAI cannot be sure of is not made. A lookup that fails never makes a call reach more.
- On a page the person is whoever looks at it; in an app, the app's values stand where the hub's stand.
- An automation, and an agent that works alone, come with a role of their own and no person: [people-outside.md](people-outside.md#an-automation).

## A person's kind

What a person is on the hub, checked in this order; the first that matches wins:

1. **Organization member** of the hub's organization: staff.
2. **Hub admin**: staff.
3. **Member of a hub team**, through an organization team too: staff.
4. **Hub user** whose access was granted: a customer.
5. **Everyone else**, such as a contact who writes on WhatsApp: a customer, or somebody [outside your staff](people-outside.md).

**Only a verified identity makes a person.** A conversation's person counts as themselves only while
they write on a channel that verifies its sender: the app (their signed-in account), WhatsApp,
Instagram or Telegram. A message from any other channel, such as email or an API channel (whose
email address is free text), makes them **everyone else** until the conversation has answered them
and they write on a verified channel again. `wayai send-message` writes on the app channel as you, but a
[Postgres base](postgres-bases.md) does not take it as yours: to ask one through an agent, write in the WayAI app itself.

### Who is customer-facing

An agent with the role `pilot`, `pilot_specialist` or `pilot_advisor` is customer-facing, and so is every call in a conversation
whose person is no team member, and every call of a [user page](../pages.md#user-pages). Of a [knowledge base](files.md#set-it-up)'s documents such a call reads
only the file types marked `shared: true` ([files.md](files.md#file-types)). In a Postgres base it reaches what the person's role and
links there give, and an agent for people outside your staff needs `serves` ([people-outside.md](people-outside.md)).

## `wayai access explain`

```bash
wayai access explain --agent <agent_id> [--hub <uuid|folder>] [--user <user_id>] [--json]
```

Says what a call of one agent would carry for one person: their kind, each layer of values, and which layer took a value away. **Its last lines are
about Postgres bases**: whom a call for their own message in the app would name, from which source their values come, and which values do not
count. The agent id is the `id:` that `wayai pull` writes in `agents/<slug>.yaml`; the hub is `--hub`, else the workspace's. It reads only, and needs
read access to the hub.

- **Without `--user`**, signed in as a person: about yourself. With an API token: about nobody.
- **With `--user`** for anyone but yourself: needs an organization admin. Only an organization admin sees person ids, team ids and the values of teams.
- A person is named by their own id alone, as staff (with their organization teams) or as a customer. It names nobody when they are on the
  [deny list](#person-links-and-the-deny-list), or when WayAI cannot confirm that they are still a member of the organization: an
  organization admin can add them again.
- Somebody invited to a team by email who has not accepted yet may be explained as a customer and named as staff in the call.
- It says when a preview hub was never published, and so has no hub values.
- A layer that cannot be read answers an error to try again, never a smaller set.

It does not read the base: which role a team has there is in the `access.yaml` that is live (`wayai pull bases/<base>`).

## Two switches beside the values

An assignment may also hold one of two reserved keys. Each has one value, is never automatic, and is set with a switch where the values
are edited, or for several people at once in the lists of organization members and of a team.

### Every person's records (`$person`)

`$person: { read: ["*"], write: ["*"] }`. On a page over a hub, it lets its holder **search people in the
[person picker](../pages.md#asking-the-person-to-choose-someone)**. A Postgres base does not read it: there, a role that sees all records says `all`.
Org members, hub admins and team members may hold it, and agents that are not customer-facing. A write that gives it to anybody else is refused.

### Creating contacts (`$contact_create`)

`$contact_create: { read: ["*"], write: ["*"] }`. Its holder may **add somebody new to the [contact book](../automations.md#the-contact-book)
from that picker**, one at a time, for a front desk that books for people who call for the first time. They must be able to search
there already, so they hold `$person` too. It edits, deletes and lists nothing. Org members and team members may hold it. Whoever manages the
contact book needs no switch.

## Person links and the deny list

- **The deny list** holds ids of people that the organization denied, such as the previous owner of a phone number that was given to
  somebody else. A call for one of them is refused by every base. `wayai contacts deny-person <person_id>` denies,
  `undeny-person` lifts it, `denied-persons` lists them.
- **A person link** (`wayai contacts link-person`) says that somebody is also an earlier identity, such as after a new number. **A
  Postgres base does not read it.** There, a person is connected to a record by the base's own links, and somebody who comes back with a
  new number is connected again: [people-outside.md](people-outside.md).
- `wayai contacts lookup-person <person_id>` says whom an id belongs to.
- **Who:** a person signed in to WayAI, never an API token. Linking needs `org:write` over the whole organization, the rest an organization admin.

## Limits

- **Values bind only people who cannot change the hub.** A hub admin, or anyone who can write the hub's config, can give an agent other
  values or write an automation. For them values narrow what an agent fetches, but are no boundary.
- **An organization admin gets nothing by being one.** Assign yourself values, and join a team that has a role, like anyone else.
- **Shared conversations.** Values limit what a call fetches, not who reads the conversation afterwards.
- **Shared sandboxes.** An agent that has access values of its own and can run code needs a sandbox of its own: set its `sandbox_scope` to `agent`
  ([Code sandbox](../agents/roles-and-settings.md#code-sandbox-all-llm-connectors)), turn its sandbox off, or clear its values. A
  write that would leave it otherwise is refused.
