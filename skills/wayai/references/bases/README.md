# Bases

Open this the moment a task needs business records: customers, orders, bookings, invoices. It says what a base is, where its
records can be kept, how a hub uses it and what is not open yet. To build one, go on to [postgres-bases.md](postgres-bases.md).

A **base** is where an organization keeps its records. Hubs hold conversations; a base holds what they are about. It is a
**Postgres base**: you write its tables, who may see and do what, and its tools as SQL and YAML files, and an agent or a
page calls those tools. It belongs to the organization, not to a hub, and several hubs can use one. Each base is a pair:

- the **preview** (`sales--dev`), where you work, with invented records;
- the **production** base (`sales`), for real ones, once WayAI has [opened that](#a-production-base).

`wayai publish` publishes a hub, never a base.

## Table of Contents
- [Which one do I take?](#which-one-do-i-take)
- [Postgres bases](#postgres-bases): [in your own Neon project](#a-base-in-your-own-neon-project), [hosted by WayAI](#a-postgres-base-that-wayai-hosts), [a production base](#a-production-base)
- [The organization's documents](#the-organizations-documents)
- [A base of the earlier form](#a-base-of-the-earlier-form)

## Which one do I take?

The records are kept in one of two places. Tables, access, tools, tests and commands are the same in both.

| | In your own Neon project | Hosted by WayAI |
|---|---|---|
| Take it when | You want the database in an account of your own, or need an extension or many people at once | It is open to you and you want to begin at once |
| Who can make one today | An organization that WayAI has admitted, for previews. The create says when yours is not | The create says when your organization cannot |
| Make it | `wayai bases create sales --name "Sales"` | The same, with `--host wayai` |
| Connect the preview | `wayai bases connect sales--dev --neon`, after a sign-in at Neon | Nothing to do: it is ready |
| Login of the database | WayAI holds it, and nobody has to see it | None |
| `base.yaml` | `storage: postgres` | `storage: postgres` and `host: wayai` |
| Neon account | Your own | None |
| Where it is | US East, or São Paulo when the records must stay in Brazil | You cannot choose |
| Size | That of your Neon plan | None is promised yet: start with a few tables |
| Many people at once | Up to a few calls at the same moment | One call after another. A few wait; more are told to try again, an agent's call and a page's only after up to 25 seconds |
| Extensions | [Eight](postgres-bases.md#the-rules-of-each-file) | None |
| Looking into the database | At Neon, in its SQL editor | Nobody can: only through the base's tools |
| Backup | WayAI makes none: see to it at Neon | Of production, its last 30 days: an admin of the base [takes it back](postgres-bases.md#take-production-back-to-an-earlier-state). Of the preview, none |
| Cut it off | `wayai bases disconnect`: the records stay at Neon | Not possible |
| Delete the preview | The records stay at Neon | They are kept, and come back with the base. With `--purge`, only on the person's yes, they are gone for good |
| **Real records** | **Only in [production](#a-production-base)**, once WayAI has opened it for the organization | The same |

**A preview is for invented data only, in both.** The place is chosen at the create and never changes. The files
fit both: pull them, change `base.yaml`, and push them to a base of the other kind.

**Where it is not open, the create makes nothing and says why.** Never promise a person a base before the create has worked.

| It says | Do |
|---|---|
| Postgres bases that WayAI hosts aren't available for this organization yet | Take Neon, or ask WayAI |
| Postgres bases aren't available for this organization yet: WayAI admits organizations one by one | Ask WayAI |
| Postgres bases aren't available yet | Ask WayAI |
| Built-in bases are no longer made | The command asks for a base of the [earlier form](#a-base-of-the-earlier-form), or for a new preview of one. Make a Postgres base |

## Postgres bases

```bash
wayai push bases/<base-id>--dev               # tries the files in the database, shows it, asks, publishes
wayai pull bases/<base-id>--dev               # the files that are live
wayai bases reset <base-id>--dev [-y]         # deletes every record of the preview, and loads the invented ones again
wayai bases connection <base-id>--dev         # the connection and the published tools, never a login
```

- **A create makes two empty bases:** the production one and its preview, `<base-id>--dev` unless `--preview-name` names it.
  If the preview is refused, the production base stays: make the preview with `wayai bases create-preview`, which copies no files.
- **An id never changes.** Choose one that lasts, in lowercase.
- **Work on the preview, and show before you do.** First the `--dry-run` of a push, then the person's yes. A reset needs a yes too.
- **Its tools in a hub.** Give a preview hub's **Base Toolset** connection the toolset `tools`, the one
  every Postgres base has, and the preview base: a push binds it
  ([`../connections.md`](../connections.md#base-toolset)). A tool sync then asks the database for its
  published tools and their arguments. A tool that writes says "Changes records in the base." at the start
  of its description. A production hub is bound to the production base, once
  WayAI has opened it ([A production base](#a-production-base)). An organization connection bound to one serves the organization's [apps](../pages.md#a-page-over-a-postgres-base) alone, never a hub.
  A `chat` hub with such a connection keeps one open conversation per person on each channel, not one in all.
- **Which calls are served:**

  | Call | Served |
  |---|---|
  | An agent's, while it answers one person's own message, sent in the WayAI app by that person signed in, with nobody else in the conversation | Yes |
  | One by hand, [as an invented person](postgres-bases.md#call-a-tool-as-an-invented-person) | Yes |
  | An agent's in an [eval that names a `test_person`](../evals.md#play-an-invented-person-of-a-postgres-base-test_person), as that person | Yes |
  | The same on WhatsApp, Instagram or Telegram, for [somebody from outside your staff](people-outside.md) | Once WayAI opens it |
  | An [automation's run](people-outside.md#an-automation), for itself | Once WayAI opens it |
  | [An agent that works alone](people-outside.md#an-agent-that-works-alone), for itself | Once WayAI opens it |
  | A [page's](../pages.md#a-page-over-a-postgres-base), for the person who looks at it | Once WayAI opens it |
  | Any other: an agent on a person's own AI plan, a message by email or in a conversation an automation moved to one, a voice call, a delegated task, a consult, an eval that names no `test_person` | No: refused before it is sent. Nothing is read or changed, and no approval is asked |

  A tool the sync did not record as only reading counts as one that writes: sync again after a change in the base.
- **What each person sees** is decided by the base, by who they are and the values they hold:
  `wayai access explain` shows both ([access.md](access.md#wayai-access-explain)). An answer names what was left out, and why.
- **An approval rule holds a call as it holds any other tool's.** Approved, it is made once, for the person whose message
  asked for it. It is not made when somebody else has written in the conversation since, an automation has moved it to another channel, or the
  person may no longer make it.
- **A change is never made twice.** WayAI gives each one an id and writes it down before it sends it, and the base does one id
  once. When no answer comes, WayAI asks again under the same id. Still without one, the agent is told that it is
  not known, never done or not done, and so is the team. The agent finds out by making exactly the same call again,
  within a day and in the same conversation. When an approval rule holds that call by then, it is not sent and nobody is
  asked: look for the change in the base. The same call of a tool marked `irreversible` goes to your team instead. A read without an answer is asked once more.
- **After a change that was made**, the same call again in the same turn is refused as already done, unless the agent asks for
  [another copy](../agents/custom-tools.md#if-the-agent-repeats-a-call); in a later turn it is a new change.
- **What a change answers** says how many records it changed, and names up to 50 of them.
- **Read what the sync warns about.** It names a column the base limits records by that is no dimension of
  the organization, or for which the hub has no value (those tables will give nothing), each role that has
  `all` on such a table, and tools an agent still has that the base no longer does. It also compares the
  access file with the hub, and names each agent the file does not have and each tool an agent has that the
  file does not give it, for people or for its work alone: those calls are refused. For an agent whose tools are `as_person` it does **not**
  check that the people it acts for have a role with the tool, and says so. It compares what agents have at
  that moment, and a push syncs before it assigns: sync again after giving an agent a tool.
- **Publishing the hub** copies no binding. Until its production connection is [bound to the production base](#a-production-base),
  its tools are refused there.
- **Not there yet, in either place:** a library of documents ([files.md](files.md) is for those), an import of a whole file of
  records, triggers, webhooks that come in and stored credentials. Records come in by the base's
  tools, called by an agent, a page or an [automation](people-outside.md#an-automation), and on a preview from `seed.sql`.
  A command for one of these is refused, is not charged, and says what to do instead.

### A base in your own Neon project

```bash
npm install -g neon                                # Neon's own command line
neon login                                         # the person signs in, in the browser
wayai bases connect <base-id>--dev --neon          # makes the database and connects it; --dry-run first
wayai bases disconnect <base-id>--dev [-y]         # cuts it off, and erases the login that WayAI holds
```

- **`--neon` makes the database.** The command names the Neon organization and the region and asks once; pass
  `--yes` only after the person has agreed to what `--dry-run` says. It installs the kernel (WayAI's access code in the
  database) and gives WayAI both logins, shown to nobody. If it stops half way, or the kernel is older than the CLI's, run it
  again. It works only in a project that it made itself and says why it refuses another. A base that has both logins keeps
  them; `--new-passwords` makes new ones and stops the old, so ask first. All its options: `wayai bases connect --help`.
- **With a database that is there already**, `wayai bases connect <base-id>--dev` asks for its login: the connection string
  that Neon shows for the role `wayai_run`, on the direct host, not the pooler, of a database in `us-east-1` or `sa-east-1`.
  A person types it at the prompt, or a script pipes it to `--login-stdin`. It is never a command argument, and never asked
  for in a chat. Pushing takes a second login, of the role `wayai_publish`: `--for-changes` reads it the same way. Connecting
  again forgets that one.
- **WayAI asks the database what it is before keeping the login.** It is refused, and the login erased, unless
  WayAI's kernel (the access code installed in the database) is there in version 5 to 17, on Postgres 18.7 or a
  later 18, and was installed as a preview's. Tools that change records need version 9: below it they are refused,
  and `wayai bases connect <preview-id> --neon` offers the upgrade of a database it made.
- **Another database cuts the hubs off.** Connecting again with a new password of the same database (the same
  host and database name) keeps every binding. Any other database cuts off everything bound to the base, also
  after a `disconnect`: `connect` says how many hubs that is, never which, and asks. A script passes the number
  it was told, `--cut-bindings <n>`. Each hub is then bound again by somebody who may change it.
- **Delete** keeps the login of a connected base unless it purges, and says so: run `wayai bases disconnect` to erase it,
  before the delete or after. A base that is brought back is not connected: connect it again.

### A Postgres base that WayAI hosts

```bash
wayai bases create sales --name "Sales" --host wayai   # makes sales and its preview sales--dev, which is ready
```

- It needs `@wayai/cli` 0.3.589 or later. **[What to know while you build on it](postgres-bases.md#when-wayai-hosts-the-database)**.
- Its `base.yaml` also says `host: wayai`. Files that say so are refused by a base in your own Postgres.
- If the command says that the preview is not connected, run `wayai bases connect sales--dev`, which asks for nothing.
- **Its production** is made by the first `wayai bases promote sales`, empty: nobody connects it, and there is no login, key or Neon account. It needs the Solo or the
  Team plan, and WayAI to have [opened it](#a-production-base) for the organization. It can be [taken back](postgres-bases.md#take-production-back-to-an-earlier-state) to any moment of its last 30 days, and WayAI keeps no other copy of it: say so before real records go in.

### A production base

A production base is for real records, in a database of its own, never the preview's. **WayAI opens those at Neon
organization by organization, and those that it hosts apart from them. Until its kind is open to the organization, none can be connected or used.** To tell, run `wayai bases connection <base-id>`: it says so
while production databases can't be connected, and so does the base's page in the app. At Neon the database needs version 13 of WayAI's kernel or a later
one. Of a base that WayAI hosts, all below holds but what is said of Neon, of logins and keys, of connecting and of cutting off: there is none of it. Never tell a person that their production base is ready before that command says that it is connected and on. How it works once it is open:

| Act | Who | Where |
|---|---|---|
| Name and remove the base's admins | The organization's owner | The app, with a two-step code |
| Make the database at Neon and connect it | An admin of the base, who is an admin of the Neon organization too | `wayai bases connect <base-id> --neon`, with a two-step code |
| Connect a database that has WayAI's kernel already | An admin of the base | `wayai bases connect <base-id>`, with a two-step code |
| Publish a change, which is tried first: at Neon on a copy of its database, where WayAI hosts it in the database itself, which undoes it | Anyone who may push to its preview, signed in themselves: no API token | `wayai bases promote <base-id>` ([how](postgres-bases.md#publish-a-change-to-production)). With `--dry-run` it is only tried |
| Approve a change that deletes something or gives somebody more access | An admin of the base | The app alone, on the base's Approvals page, with a two-step code |
| Turn it on again, or from off to read-only | An admin of the base | The app, with a two-step code |
| Make it read-only, or turn it off | Anyone who manages the whole organization | The app, or `wayai bases stop <base-id> [--read-only]` |
| Take one that WayAI hosts back to an earlier state ([how](postgres-bases.md#take-production-back-to-an-earlier-state)) | An admin of the base | The app alone, with a two-step code |
| Cut it off | An admin of the base | The app, or `wayai bases disconnect <base-id>`, with a two-step code |

- **Its admins** are the organization's owner and up to 50 members whom the owner names. The app shows them on the
  base's page (Settings → the organization → Bases → the base), and `wayai bases connection <base-id>` lists them.
- **The two-step code** is asked even where the organization does not require one. In a terminal the person runs
  `wayai 2fa verify` first. It is theirs to enter: never ask for it in a chat.
- **Off, read-only, on.** Off, WayAI sends nothing to the database. Read-only, records can be read and none changed.
  On, both. **A database that was just connected is off, and its first published change turns it on.** Once somebody set the state, only an admin
  of the base turns it on again, in the app. A new password of the same database leaves the state as it was.
- **Its hubs.** A production hub uses the production base, and a preview hub the preview base, never the other way round. The order: publish the base,
  then publish the hub, which [connects production by itself](../connections.md#base-toolset). Which calls are served is as on a preview, without the invented people:
  an agent, while it answers one person's own message in the WayAI app, and once WayAI opens each of them, a message on WhatsApp,
  Instagram or Telegram, an automation, an agent that works alone and a page.
- **When something goes wrong, `wayai bases stop <base-id>`** turns it off at once, with no question and no code. The
  connection stays, so it can be turned on again in the app. The command never opens a base further.
- **Cutting off** stops WayAI's use of the database and erases the login. The database and its records stay as they
  are. When the login cannot be erased at once, WayAI keeps trying and both the app and `connection` say so until it
  is done; to be sure sooner, change the password in the database. For a key of the Neon project that can take up to
  seven days; to be sure sooner, end it at Neon.
- **Connecting and publishing need the Solo or the Team plan**, as publishing a hub does. What is live stays live without one, and can be turned off and on and cut off.
- **`--neon` makes the production database, and only a person runs it**, in a terminal of their own: it takes no `--yes`
  and no `--json`. First it asks WayAI whether this person may connect the base and whether WayAI can keep the project's
  key, and stops there with nothing changed when not. The person then signs in to Neon in the browser. That sign-in is
  for this run alone: the command asks Neon to end it, checks, and says so when Neon did not. It says in a few lines what
  it makes, where, and who can read the records, and asks once. Then it makes a **new** Neon project, never the preview's, with an
  empty database, and gives WayAI the daily login and a key of that one project. The login of the database's owner
  never reaches WayAI, and neither WayAI nor the command keeps the password of the login that
  changes tables.
- **Settle the region with the person before they run it**, since the command does not ask and the region can never be
  changed. It is US East. Only when the records must stay in Brazil, give them the command with `--region sa-east-1`
  (São Paulo): each action then takes a little longer.
- **How far one can go back.** On a paid Neon plan the new project keeps the changes of the last 7 days; on the free one, which
  is for trying out, 6 hours at most. WayAI makes no backup: later than that only one of your own helps. A project that was there
  already keeps its own history window. The database stops when a limit of the free plan is used up, or a spending limit that is set to
  suspend it is reached.
- **Keep "IP Allow" off** for the project at Neon: WayAI's servers have no fixed address.
- **If the base's project was renamed, or somebody else made it where the person cannot see it**, the command makes a second one: say no
  to "New Neon project" then.
- **Stopped half way, run it again.** It finds the project by its name and goes on, or says which option finishes it.
  Before it gives WayAI a new daily login of a project that is there already, with `--new-passwords` too, it says in
  which Neon organization the project is, and asks whether that is the person's own: anybody can give a project that name.
  `--new-passwords` makes the daily login and the key anew.
- **Connecting again takes the key again**, even to the same database: `--neon` gives it by itself, right after the
  login. After a `connect` without it, WayAI has no key until `--neon` runs. A change that passed its rehearsal counts
  no more once the base is connected again or its key is replaced: rehearse it again.
- **Its kernel is updated by the same command.** It is refused until a preview of the base has that version. Then it is
  tried on a copy of the database at Neon, which is deleted after it, and only then done.
- **The key opens the whole Neon project** and has no end. WayAI keeps it in its vault, for rehearsing a change and,
  later, publishing it.
  `wayai bases connection <base-id>` says whether WayAI has one, or still has to erase one that the base no longer uses.
  To take it back, end it at Neon (the organization's Settings → API keys).
- **What no approval in WayAI stops:** whoever can sign in to that Neon organization can read, change and delete every
  record there. So can a coding agent in a browser that is signed in to it. Keep that sign-in to few people, and have
  two admins there: WayAI cannot let anybody in. WayAI makes no backup of the database.
- **`--for-changes` is for previews.**
- **Deleting the base** touches nothing in the database, and WayAI keeps the login: cut it off before the delete, or
  after it with `wayai bases disconnect <base-id>`.

## The organization's documents

Policies, manuals, price lists and an FAQ are files, not records. A Postgres base does not hold them yet: they go into a
skill of the hub. [files.md](files.md) says how, and how to use a knowledge base that an organization has already.

## A base of the earlier form

A base whose `base.yaml` does not say `storage: postgres`, with folders such as `record-types/` and `actions/`, is of the
earlier form, which some messages call a **built-in base**. It keeps working as it is, and no new one can be made, nor a new preview of one. New work
goes into a Postgres base, and nothing moves its records there by itself. This guide teaches only its
[documents](files.md#set-it-up). For the rest its commands explain themselves: `wayai bases --help`,
`wayai record-types --help`, `wayai records --help`, `wayai toolsets --help`. Its configuration changes in a preview alone, and
`wayai bases promote` takes it to production, on the user's yes to its dry run.
