# Build a Postgres base

Open this to build a base: its tables, who may see and do what, and the tools an agent calls. You need to know SQL. The
records are kept in the customer's own Neon project or in a database that WayAI hosts, and this guide is for both:
[which one to take](README.md#which-one-do-i-take). Which calls WayAI serves: [README.md](README.md#postgres-bases).

## Table of Contents
- [What works today](#what-works-today)
- [From nothing to an agent that answers](#from-nothing-to-an-agent-that-answers)
- [When WayAI hosts the database](#when-wayai-hosts-the-database)
- [A complete example](#a-complete-example)
- [Push, pull and reset](#push-pull-and-reset)
- [Rehearse a change of production](#rehearse-a-change-of-production)
- [Publish a change to production](#publish-a-change-to-production)
- [Take production back to an earlier state](#take-production-back-to-an-earlier-state)
- [Call a tool as an invented person](#call-a-tool-as-an-invented-person)
- [The rules of each file](#the-rules-of-each-file)
- [Writing tools](#writing-tools)
- [Speed](#speed)
- [Instructions for the agent](#instructions-for-the-agent)
- [When something is refused](#when-something-is-refused)

## What works today

- **Work on a preview, with invented data.** A production base can be connected, published to and used by production hubs
  only once WayAI has opened that for the organization: [how to tell, and how it works](README.md#a-production-base).
- **An agent can read and change records**, for the one person whose message in the WayAI app it answers. A change
  is made at most once, and an approval rule can hold it ([README.md](README.md#postgres-bases)).
- **A page of a hub or of an app can too**, for the person who looks at it, once WayAI has opened it: [how to write one](../pages.md#a-page-over-a-postgres-base).
- **People outside your staff**, such as patients or suppliers: a push takes who they are and what they reach, and its
  examples run as them, and so can an eval. A page can connect a real one to a new record: [what works today](people-outside.md#what-works-today).
- **An eval reaches the preview as an invented person**, and empties the preview before each run:
  [`test_person`](../evals.md#play-an-invented-person-of-a-postgres-base-test_person). Prove each tool first with its examples, and
  [call it by hand as an invented person](#call-a-tool-as-an-invented-person).

## From nothing to an agent that answers

**A person who never opens a terminal can build a base with a coding agent beside them.** The agent installs the
command lines, runs every `wayai` command, writes the files, and tells the person in plain words what each step says.
Some things only the person does, and the agent stops and asks for them:

| Only the person | When |
|---|---|
| Sign in to WayAI: the agent runs `wayai login`, the person approves it in the browser | Before step 1 |
| Make an account at Neon (neon.com), and approve its sign-in in the browser, after the agent runs `neon login` | Step 1, at Neon |
| Say yes to making the database, after the agent has told what `--neon --dry-run` says | Step 1, at Neon |
| Decide who is on which team and who holds which value, and set it in the web app | Steps 2 and 3 |
| Say yes to publishing the hub once, and pick a plan when it needs a paid one | Step 3 |
| Say yes to a push, after the agent has told what it changes, what it deletes and who may do what | Step 6 |
| Say yes to a reset, after the agent has told that every record of the preview is deleted | Step 6 |
| Ask the finished agent something in the WayAI app, and judge the answer | Step 8 |
| Say yes to publishing a change, and approve in the web app, with their own sign-in and two-step code, one that deletes something or gives somebody more access | [Once WayAI opens production](#publish-a-change-to-production) |
| Run `wayai bases connect sales --neon` for the production base, sign in to Neon for it, and answer its question. The agent [settles the region](README.md#a-production-base) with them first | [Once WayAI opens production](README.md#a-production-base) |

**The agent adds `--yes` only after the person said yes to that very step**, and never asks for a password, a
connection string or a key: no step needs one in the chat.

**Begin with a hub and its agent** ([first-time-setup.md](../first-time-setup.md)): the base's files name them.

1. **Make the base and its database**, in one of the two places. The place never changes.

   **In the customer's own Neon project:**
   ```bash
   wayai bases create sales --name "Sales"    # makes sales, and its preview sales--dev
   npm install -g neon                                           # Neon's own command line
   neon login                                                    # the person approves it in the browser
   wayai bases connect sales--dev --neon --dry-run               # says what it will make, and where
   wayai bases connect sales--dev --neon --yes                   # after the person's yes; makes and connects the database
   ```
   The logins go straight to WayAI: nobody sees or copies one. Stopped half way, run the last line again.
   **Keep the database in US East** (`us-east-1`, the default), where WayAI runs, for people in Brazil too. Add
   `--region sa-east-1` (São Paulo) only when the records must be stored in Brazil: each action then takes a little
   longer. The region can never be changed.

   **Hosted by WayAI**, only where WayAI has turned that on for the organization, with `@wayai/cli` 0.3.589 or later
   (`wayai --version`; `wayai update` on the person's yes):
   ```bash
   wayai bases create sales --name "Sales" --host wayai   # makes sales and sales--dev, and connects sales--dev
   ```
   No account and no login.

   In both, `wayai bases connection sales--dev` says whether the preview is connected. **From here on every step is the same.**
2. **Make the organization teams** that `access.yaml` names, in the web app: Organization settings → Teams.
   A role is given to a team, never to one person: for one person, make a team of one.
   **Somebody who is not a member of the organization needs one step more**, or the base takes them for a customer and refuses
   them: offer the team to **Production and preview hubs**, and link a team of the hub to it
   ([organization teams](../hub-and-agent-yaml.md#organization-teams)).
3. **Make the dimensions** your tables are limited by, if any (`wayai dimensions create region --label Region`,
   then `wayai dimensions add-value region south --label South`). Who holds which value is set in the web app,
   for people and for the hub ([access.md](access.md#assigning-values)).
   **Give the hub its values too, to read and to write.** Without a value to write, changes are refused, whoever asks: an organization
   admin does it under Settings → Organization → Access → Hubs → **Hub values**, on the **production** hub, whose values its
   preview uses. **A preview hub that was never published has none, and its changes are refused: publish it once**, on the person's yes.
   This matters **even when no table here uses the dimension**: a hub that holds only some values of `region`, or may
   only read them, is refused in a table without a column `region`. Give it every value of that dimension, to read and to write.
4. **Push the hub before the base.** Give the preview hub a **Base Toolset** connection with the toolset
   `tools` and the base `sales--dev`, and push the hub: that [connects it](../connections.md#base-toolset). The access file can only name agents of
   hubs that are bound to the base, and an agent it does not name is refused every call. Name the agent "CRM assistant"
   of the hub "Sales" as `sales/crm-assistant`, or by its exact name, `CRM assistant`. The name of its file alone,
   `crm-assistant`, is neither: a push refuses it and lists the names that can be written.
5. **Write the files** into `wayai-ws/bases/sales--dev/`: start from [the example](#a-complete-example). When WayAI hosts the
   base, `base.yaml` has one line more: `host: wayai`.
6. **Publish them, and fill the preview with your invented records.**
   ```bash
   wayai push bases/sales--dev --dry-run    # shows everything, publishes nothing
   wayai push bases/sales--dev --yes        # after the person's yes. In a terminal without --yes, it asks
   wayai bases reset sales--dev --yes       # after another yes: empties the preview, and loads the records of seed.sql
   ```
7. **Give the agent the tools.** `wayai sync-mcp --hub <hub> --connection "<name>"` reads the published
   tools; read what it warns about. [Assign them to the agent](../connections.md#base-toolset),
   push the hub, and sync once more. Then
   [call each tool by hand](#call-a-tool-as-an-invented-person), as each person of `people.yaml`, and
   read the answers: an example proves that a call works, not what it answers.
8. **Ask the agent in the WayAI app**, signed in as somebody on one of the teams. `wayai send-message` cannot stand in for
   this: the base does not take its message as yours, and no later one in that conversation. If an answer lacks something,
   `wayai access explain --hub <hub> --agent <agent_id> --user <user_id>` says what the base knows of that person.

## When WayAI hosts the database

The files, the tools, their examples, push, pull, reset, calls by hand, agents, evals and pages (where WayAI has opened them) are the same as at
Neon. This differs:

| | A base that WayAI hosts |
|---|---|
| Neon, and the logins | None. Never run `connect` with `--neon`, `--login-stdin` or `--for-changes` |
| `base.yaml` | Also says `host: wayai`; `wayai pull` writes it. The host never changes: to move to Neon, make another base |
| Looking into the database | Nobody can, not even its owner. Read and change records with the base's tools, called [as an invented person](#call-a-tool-as-an-invented-person) |
| Extensions | None, not even those that a base in your own Postgres may have. A file that needs one (`citext`, `pg_trgm`, `btree_gist`, …) is refused |
| How long a push may work | About 35 seconds; one that takes more is undone whole. Start with a few tables |
| Calls while a push or a dry run works | Told to try again. An agent's call and a page's first try again by themselves for up to 25 seconds; a page's call that a person approved and an automation's Source, a few times within 10 minutes; a list and an automation's Step wait and go on. A call by hand is told so at once |
| New versions of the kernel | WayAI brings your base up to date by itself, right after a call. For a few seconds other calls are told to try again, as while a push works. Never run `connect` for it |
| The version's number | May jump, say from 1 to 34, when the base was at rest between two pushes. Nothing is missing |
| Its production | The first `wayai bases promote` makes it, empty, with `--dry-run` too. Never run `connect` for it. A trial runs in production itself, which undoes it: calls go on, each after the step that runs. While the change is published they wait, as while a push works, so promote a large change at a quiet hour |
| Backup of production | Its last 30 days: [take it back](#take-production-back-to-an-earlier-state) to before a publish, or to any moment. What changed since then is lost, so still read the approval page with care |

## A complete example

A small sales base: a rep sees and changes their own deals, a manager those of the regions they hold, and a
customer sees their own. Every file of it is here. Copy them into the folder of your base, then write your own
teams and your own agent into `access.yaml`, `people.yaml` and `examples/`. Its role `customer` is for a trial with invented
people: for real ones, write [links](people-outside.md#the-idea) instead.

`base.yaml`

```yaml
base_id: sales--dev
storage: postgres
```

`tables/001_sales.sql`

```sql
-- Ids are text. owner_id holds a person's id in WayAI, team the id of an organization team,
-- region a value of the organization's dimension "region". What limits a record is never empty.
create table stages (
  id text primary key,
  position int not null unique
);
insert into stages (id, position) values ('new', 1), ('talking', 2), ('won', 3), ('lost', 4);

create table contacts (
  id text primary key default gen_random_uuid(),
  name text collate "C" not null,
  owner_id text not null,
  team text not null,
  region text not null
);
create index on contacts (name, id);
create index on contacts (owner_id);
create index on contacts (region);

create table deals (
  id text primary key default gen_random_uuid(),
  contact_id text not null references contacts,
  title text not null,
  stage text not null default 'new' references stages,
  amount numeric(12,2) not null check (amount >= 0),
  owner_id text not null,
  team text not null,
  region text not null,
  updated_at timestamptz not null default now()
);
create index on deals (updated_at, id);
create index on deals (owner_id, updated_at);
create index on deals (contact_id, updated_at);

create table deal_notes (
  id text primary key default gen_random_uuid(),
  deal_id text not null references deals,
  note text not null,
  written_at timestamptz not null default now()
);
create index on deal_notes (deal_id, written_at);
```

`tables/002_region_totals.sql`

```sql
-- For deals_summary, when a region has very many deals: the index holds every column that the sum
-- and the row rules read, so the table itself is not read.
create index deals_by_region on deals (region, stage) include (amount, owner_id, contact_id, team);
```

`tables.yaml`

```yaml
stages: { shared: true }                          # everybody with a tool on it reads all of it
contacts: { owner: [owner_id], customer: id, team: team, by: [region] }
deals: { owner: [owner_id], customer: contact_id, team: team, by: [region] }
deal_notes: { parent: deals, link: deal_id }      # as visible as its deal
```

`access.yaml`

```yaml
people:
  Sales Reps: { role: rep }                       # an organization team, by its exact name or its id
  Sales Managers: { role: manager }

roles:
  rep:
    tools: [find_deals, get_deal, deals_summary, add_note, move_deals]
    sees: { contacts: own, deals: own, deal_notes: parent }
    changes: { deals: own, deal_notes: parent }
  manager:
    tools: [find_deals, get_deal, deals_summary, add_note, move_deals]
    sees: { contacts: region, deals: region, deal_notes: parent }
    changes: { deals: region, deal_notes: parent }
  customer:                                       # whoever is no staff of yours; no team is named for it
    tools: [find_deals]
    sees: { contacts: customer, deals: customer }

agents:
  sales/assistant:                                # hub/agent; the hub is bound to the base already
    tools: [find_deals, get_deal, deals_summary, add_note, move_deals]
    records: as_person
```

`people.yaml`

```yaml
# Invented people, for examples and calls by hand. Nobody in WayAI has these ids.
ex_rep: { kind: staff, teams: [Sales Reps], values: {} }
ex_manager: { kind: staff, teams: [Sales Managers], values: { region: { read: [south], write: [south] } } }
ex_customer: { kind: customer, contact: ex_contact_1 }
```

`seed.sql`

```sql
-- Invented records: every push tries the examples on them, and a reset fills the preview with them.
insert into contacts (id, name, owner_id, team, region) values
  ('ex_contact_1', 'Example Works', 'ex_rep', 'ex_team', 'south'),
  ('ex_contact_2', 'Sample Foods', 'ex_other', 'ex_team', 'north');
-- 8 deals of ex_rep, then 2 of somebody else
insert into deals (id, contact_id, title, amount, owner_id, team, region)
  select 'ex_deal_' || n, 'ex_contact_1', 'Example deal ' || n, 100 * n, 'ex_rep', 'ex_team', 'south' from generate_series(1, 8) n;
insert into deals (id, contact_id, title, amount, owner_id, team, region)
  select 'ex_deal_' || n, 'ex_contact_2', 'Sample deal ' || n, 100 * n, 'ex_other', 'ex_team', 'north' from generate_series(9, 10) n;
insert into deal_notes (deal_id, note) values ('ex_deal_1', 'Asked for an offer.');
```

`tools/find_deals.sql`

```sql
-- about: Lists deals, the one that changed last first. For counts and sums use deals_summary.
-- arg stage new|talking|won|lost?: only deals in this stage
-- arg title text?: a part of the title
-- pages
-- uses: deals
create function tools.find_deals(args jsonb) returns jsonb language plpgsql stable as $$
begin
  return (select sor.page(jsonb_agg(d), args, '{updated_at,id}') from (
    select id, title, stage, amount, region, updated_at from crm.deals
    where (args ->> 'stage' is null or stage = args ->> 'stage')
      and (args ->> 'title' is null or strpos(lower(title), lower(args ->> 'title')) > 0)
      and (sor.after(args, 1) is null or (updated_at, id) < (sor.after(args, 1)::timestamptz, sor.after(args, 2)))
    order by updated_at desc, id desc limit sor.page_limit(args)) d);
end $$;
```

`examples/find_deals.yaml`

```yaml
- as: { agent: sales/assistant, bound: { region: { read: ["*"], write: ["*"] } }, for: [ex_rep] }
  args: { stage: new, limit: 5 }
- as: { agent: sales/assistant, bound: { region: { read: ["*"], write: ["*"] } }, for: [ex_customer] }
  args: {}
```

`tools/get_deal.sql`

```sql
-- about: Shows one deal, with its contact and its notes.
-- arg id text: the id of the deal, from find_deals
-- uses: deals, contacts, deal_notes
create function tools.get_deal(args jsonb) returns jsonb language plpgsql stable as $$
declare v jsonb;
begin
  select to_jsonb(d) || jsonb_build_object(
      'contact', (select c.name from crm.contacts c where c.id = d.contact_id),
      'notes', coalesce((select jsonb_agg(n.note order by n.written_at, n.id) from crm.deal_notes n where n.deal_id = d.id), '[]'))
    into v from crm.deals d where d.id = args ->> 'id';
  if v is null then raise 'There is no such deal, or this person may not see it.'; end if;
  return v;
end $$;
```

`examples/get_deal.yaml`

```yaml
- as: { agent: sales/assistant, bound: { region: { read: ["*"], write: ["*"] } }, for: [ex_rep] }
  args: { id: ex_deal_1 }
```

`tools/deals_summary.sql`

```sql
-- about: Counts the deals in each stage and says what they are worth together.
-- uses: deals
create function tools.deals_summary(args jsonb) returns jsonb language plpgsql stable as $$
begin
  return (select jsonb_build_object('stages', coalesce(jsonb_agg(s), '[]'))
    from (select stage, count(*) as deals, sum(amount) as amount from crm.deals group by stage order by stage) s);
end $$;
```

`examples/deals_summary.yaml`

```yaml
- as: { agent: sales/assistant, bound: { region: { read: ["*"], write: ["*"] } }, for: [ex_manager] }
  args: {}
```

`tools/add_note.sql`

```sql
-- about: Writes a note on a deal.
-- arg deal_id text: the id of the deal, from find_deals
-- arg note text: the note, in one or two sentences
-- uses: deals, deal_notes
-- changes
create function tools.add_note(args jsonb) returns jsonb language plpgsql as $$
declare v_id text;
begin
  insert into crm.deal_notes (deal_id, note) values (args ->> 'deal_id', args ->> 'note') returning id into v_id;
  return jsonb_build_object('id', v_id);
end $$;
```

`examples/add_note.yaml`

```yaml
- as: { agent: sales/assistant, bound: { region: { read: ["*"], write: ["*"] } }, for: [ex_rep] }
  args: { deal_id: ex_deal_2, note: Wants to talk again in March. }
```

`tools/move_deals.sql`

```sql
-- about: Moves several deals to another stage. The answer says how many were moved, and which were not.
-- arg ids list: the deals to move
-- arg ids[] text: the id of one deal, from find_deals
-- arg stage new|talking|won|lost: the new stage
-- uses: deals
-- changes
create function tools.move_deals(args jsonb) returns jsonb language plpgsql as $$
declare
  v_ids text[] := array(select distinct jsonb_array_elements_text(args -> 'ids'));
  v_moved text[];
begin
  with moved as (
    update crm.deals set stage = args ->> 'stage', updated_at = now() where id = any (v_ids) returning id)
  select coalesce(array_agg(id), '{}') into v_moved from moved;
  -- A deal that this person may not change is skipped without an error, so the two numbers are compared.
  return jsonb_build_object(
    'says', format('%s of %s changed', cardinality(v_moved), cardinality(v_ids)),
    'not_changed', to_jsonb(array(select id from unnest(v_ids) id where id <> all (v_moved) order by id)));
end $$;
```

`examples/move_deals.yaml`

```yaml
# Two of these ten are somebody else's: the answer is "8 of 10 changed".
- as: { agent: sales/assistant, bound: { region: { read: ["*"], write: ["*"] } }, for: [ex_rep] }
  args:
    ids: [ex_deal_1, ex_deal_2, ex_deal_3, ex_deal_4, ex_deal_5, ex_deal_6, ex_deal_7, ex_deal_8, ex_deal_9, ex_deal_10]
    stage: talking
```

## Push, pull and reset

**`wayai push bases/<base>`** compares the files with what is live, has the database run all of them and undo it
again, shows what that would change, delete and allow, and asks. Then it publishes exactly that. All of it goes
live, or nothing.

- **`--dry-run`** stops before the question. It does run in the preview's database: the table files, the tools, `seed.sql`
  and every example (in your own Postgres 30 seconds at most), and then the database undoes all of it. No record, table or tool changes, only
  the number of the next version may jump. It does not check what a tool answers, how fast it is with as many records as real use has,
  or what is in the hub: the HTML of its pages, its agents' instructions, and the values it gives to people. WayAI charges nothing for it. It wakes a database that sleeps. An agent's call
  that comes in meanwhile waits, and fails if that takes too long.
- `--yes` publishes without the question: read a dry run first.
- **`based_on` in `base.yaml`** is the version your files are based on. `push` and `pull` write it: commit it.
  When somebody else has published since, `push` says that yours would undo it, and asks; with `--yes`, or in a
  script, it stops unless you add `--over-live`. Bring their version in first: commit your files, `wayai pull`,
  put your changes back in.
- **When no answer comes**, `push` asks again for a while, then says that it does not know. Run the same command
  again: it finds out first, and never publishes the same push twice.
- After a push that changed tools, sync the hub again (`wayai sync-mcp`). An [app](../pages.md#connecting-an-app-to-a-postgres-base)'s tools are read again by the push itself.

| Exit code | Means |
|---|---|
| 0 | Published, or nothing to change |
| 1 | Refused: something must be mended, and it says where |
| 3 | Nothing was changed; try again later |
| 4 | Another version is live than the one your files are based on |
| 5 | Not known yet whether it is live: run it again |

**`wayai pull bases/<base>`** brings the files that are live, comments included, and asks before it overwrites one
that you changed. A file that only you have stays, and the next push publishes it: delete what should be gone.
What was published another way than `wayai push` cannot be pulled.

**`wayai bases reset <preview>`** deletes every record of the preview and its whole history, and fills it with what
the published `tables/` and `seed.sql` put in. It asks first. It takes the records of the version that is live,
not of your local files, so push first.

**While an [eval](../evals.md#play-an-invented-person-of-a-postgres-base-test_person) runs on the preview** it has the preview to
itself: a push, a dry run, a reset, a call by hand and an agent's calls in other conversations are refused with "try again later" until it is over.

WayAI keeps the text of the files that are live and of your last rehearsal, a dry run's too, comments included.
**Write nobody's real name, email or phone number in a file, comments included.**

## Rehearse a change of production

Once WayAI opens production bases, `wayai bases promote <base-id> --dry-run` answers whether the files that are live on the preview would work on the
real records. It runs them on a short-lived copy of the production database, or, when WayAI hosts the base, in that database itself, undoes them, and publishes nothing.

- **What goes.** The files that are live on the preview, never your local ones: push first. Without `seed.sql`, `people.yaml` and `examples/`. Teams, agents, pages
  and automations become those of production; one that is not published yet is a warning: publish the base first, then its hub. A base with several previews takes `--from <preview-id>`.
- **What it says.** Passed or failed, the file, a sentence on why, whether no, some or many records change, and how many seconds the calls of the
  base wait. Of a passed one also whether an admin has to approve it, what to look at first, and who may do what after it. Never what the database said, since that can hold an end user's record: it says that something
  is deleted, and only the approval page says what. Don't write a file that tries to get a record out.
- **Good for 24 hours**, and for the last rehearsal only. A Neon project runs one at a time, and 20 in 24 hours.
- **The person signs in** (`wayai login`): an API token cannot rehearse.

| It says | Do |
|---|---|
| The change takes too long | Split it. For another type in a large table: a new column, filled in parts, then let the tools use it |
| The tool … is used by a hub that is published | Publish both names, then the hub with the new one, then take the old one away |
| A tool does not fit the tables of production | An older tool uses a column that is gone: change the tool |
| It would take away values that the history does not have | Two files: one empties, a later one deletes |
| The preview and production run different versions of the kernel | Bring the older one up to date with the newest CLI |
| Records in production break a rule, or are there twice | The preview's records are invented. Look at those of production, in your own database or with the base's tools, and mend them or the file |
| Nobody knows | Neither passed nor failed: run it again in a few minutes |

Exit codes: 0 passed; 1 failed or refused, mend it; 3 no result, run it again later; 5 not known.

## Publish a change to production

Once WayAI opens production bases, `wayai bases promote <base-id>` tries the files that are live on the preview, as `--dry-run` does, and publishes them by itself when that
passes. It needs the newest `@wayai/cli`. Tell the person what changes and who gets to see what, and run it on their yes.

**An admin of the base approves first** when the change deletes records, a table or a field, when somebody gets more access than they had, or when WayAI cannot tell. The command then ends with
the page's address and publishes nothing, and WayAI mails the admins. Never on a base's first publish, which has no records yet, nor for a new table, column or tool that only your own team uses. A new table that is filled from
another one does ask, as does any changed line of `tables.yaml`, a changed policy, a column that takes the old name of another, and a file in `tables/` that names a function of `rules.yaml`, or changes a view while there is one. So look yourself at a tool whose SQL you changed, and at a
step that gives records to somebody else, or copies them into a table that others see: what a tool shows within its caller's rights is not compared.

1. Tell the person what the command lists under "Look at these first", in words of teams and people, never of a role by its name alone. Then give them the address. What exactly is deleted, and how many records, only the page shows.
2. They approve with their own sign-in and two-step code, within 24 hours. That publishes at once. The decision is theirs: never tell them to approve.
3. `wayai bases promote <base-id> --status` says how it stands. Ask again after a few minutes, never in a tight loop.

**When people change records between the trial and the publish**, it can delete or change more than was tried. Then nothing is published, and WayAI tries and publishes the same change once more by itself. An approved one shows its new
numbers on the page and is approved again. If that happens twice, run the command again at a quieter hour.

| It says | Exit code | Do |
|---|---|---|
| Live | 0 | Nothing |
| An admin of the base approves it first | 3 | Go through its points with the person, and give them the address |
| Passed, and not published yet | 3 | It was only tried: run the command without `--dry-run` |
| The rehearsal has no result that counts | 3 | Do what the sentence below it says, then run the command again. No file is wrong |
| Being published, or the rehearsal runs | 5 | Ask with `--status` in a few minutes |
| Not published, and the same change can be published again | 3 | Run the command again, or ask the person to approve it again |
| Not published, or the rehearsal did not pass | 1 | Nothing of it is live. Mend what it names, push, run the command again |
| Published, and something else is live now | 4 | Another change came after it, or the database was taken back: look at what is live |
| Not known | 5 | It may be live, and it may not. Look in the database before anything else, and count on neither |

- **The base first, then its hub.** Publishing or syncing a hub is refused, with nothing changed, while an agent, an automation or a page of it uses a tool that the production base
  does not have, or has with other arguments. The refusal names each tool. To take a tool away, publish the hub without it first, then the base.
- **A rehearsal does not prove everything.** It does not call the tools on the real records, so an older tool that needs a column the change deletes can pass and
  then fail. It does not test two people at the same moment either. Tell the person so when the change touches either.
- **While a change is published, the calls of the base wait**, a few seconds at most as the rehearsal measured. One that waits too long is
  ended and changes nothing. After it, a call of a tool that is gone, takes other arguments, or changes records where it only read
  is refused with nothing changed, until the hub has its new tools.
- **Production hubs get the new tools by themselves**, within a few minutes: WayAI reads the tools of the base again for each production hub that is bound to
  it. It takes away a tool that is gone, and gives no agent one: a tool that is new in the base, or that it has again, reaches an agent when its hub is published or synced.
- **There is no way back by command.** To undo a change, push the older files to the preview and publish them. What a change deleted does not come back that way.
- **When the page or a mail asks to reset a password in Neon**, the person does it soon: WayAI could not close its own login for publishing. Without that notice there is
  nothing to do about it.

## Take production back to an earlier state

Only of a base that WayAI hosts. A database in your own Neon project is taken back there: open its production branch and choose
Restore, then say the moment on the base's page, under **People and their records**.

- **If only a tool is wrong, correct it and promote it.** Then nothing is lost. Go back only when records are wrong or gone.
- **An admin of the base does it in the app**, on the base's page: **Go back to before this** beside a publish, or a time. The page
  shows what would be lost, and asks once. No command does it. `wayai bases moments <base-id>` shows the moments, and how the last return stands.
- **It takes two to three minutes.** No call is answered meanwhile, and nothing is published. Then the base works again by itself, in the state it
  had: on, read-only or off. By a time, it comes back up to two minutes earlier than asked, never later.
- **Everything since that moment is lost in the base**: records, tables, tools and versions. Records that were deleted since come back.
  What left the base stays: messages, payments, files on records, conversations. Automations do not repeat what they did, and a
  call that was sent before and is sent again is refused with `taken_back`: look at the records, and make the change again only if it is not in them.
- **People who were linked to a record since then** are paused, since that record may be gone: **People and their records** on the page resumes them.
- **It can be undone for 30 days**, as one more entry in the same list.
- The next promote lists again what was taken back, and asks for an approval again where it deletes something.

## Call a tool as an invented person

```bash
wayai call-toolset-tool --hub <hub> --connection "<name>" --tool find_deals --args '{"limit": 3}' --as ex_rep
```

It calls one tool of the preview as somebody in `people.yaml`, through an agent of the hub, and prints what an agent
would get: the answer, and under `left_out` what was kept back and why. It also says who was played, through which agent, and what the
hub and that agent may reach.

- **Before the first call:** push the hub, push the base, run `wayai bases reset`, and sync the hub's tools (steps 4 to 7). Without the reset the
  preview has no records, and an invented customer reaches none.
- **`--as` takes a name of the `people.yaml` that is live**, not of your local file: push first. A person of
  `kind: outside`, or one with `links`, cannot be played by hand yet: an [eval](../evals.md#play-an-invented-person-of-a-postgres-base-test_person) and the examples of a push run as them. Nobody else can be played, a real
  person never.
- **`--agent`** names the agent when `access.yaml` names several of this hub, written as in that file: `--agent sales/assistant`. The call
  does not check that the agent was given the tool in the hub.
- **Only on a preview.** A tool that changes records changes the preview's: `wayai bases reset` puts the invented ones back.
- **An approval rule does not hold it.** When one holds the tool for agents, the command says so before anything is sent, and asks.
  In a script it stops unless you add `--yes`: add it only after the person said yes.
- **The call id it prints** is for the same call alone, on the same base: another person, tool or argument under it is refused.
- **Who may:** whoever may push the base and change the hub, with their own `wayai login`. An API token is refused.
- The base's history shows the invented person as the one asking, and in the call's id who really asked. Each call counts as an agent's
  call does. One person can make 30 a minute.

| Exit code | Means |
|---|---|
| 0 | Done. If its answer was lost it says so. Call a read again for one; never a change, which would be made a second time |
| 1 | Refused: something must be mended, and it says what |
| 3 | Nothing was changed; try again later |
| 5 | Not known whether it ran: run the command it prints, which has the call's id and never runs it twice |

## The rules of each file

- **Names.** Every table, tool and role is `[a-z][a-z0-9_]*`, at most 63 characters. A tool is `tools/<name>.sql`,
  holds `create function tools.<name>`, and has its examples in `examples/<name>.yaml`. The names `run_sql`, `change_sql`
  and `sql_tables` are kept for WayAI's own.
- **YAML.** Quote whatever must stay a text and does not look like one: `"007"`, `"1.50"`, `"True"`, `"*"`. No
  anchors and aliases, and no key twice.

**`tables/`** holds changes, not the state: `001_….sql`, `002_….sql`, run in the order of their names, so give every
number the same length.

- **A published file never changes again**, not even for an index or a comment. Write the next file.
- Tables are made in the schema `crm`, which a table file does not name and a tool does.
- A function of yours has a name that Postgres's own functions do not have: not `format`, `concat` or `now`. The push
  warns, because by the arguments of a call Postgres might run yours where a tool meant its own.
- No id, link, file or column that says whose a record is has a collation with `deterministic = false`: it takes one text
  for another. On a name or a title it is fine.
- A `team` column, and one under `by`, is text and `not null`. So make the owner's and the customer's too, unless a
  record may be nobody's: then no `own` and no customer reaches it.
- A generated column that a rule reads must be `stored`.
- **It takes two files to delete a column or a table that holds something**, or a part of a composite type that a
  column has: one that empties it, and a later one that deletes it. Else the push is refused, because the history would
  not have what was there. A `not null` column first needs `alter column … drop not null`. Both may go in one push.
  Where a ready-made rule names what goes (a gapless number, a closed month, a kept total, a credit limit), the refusal
  lists its triggers: the first file drops them. A closed month can also refuse to empty a column and still be needed:
  then the first file drops its trigger, and writes the rule again at its end.
- **Another type for a column** is fine as long as every record says the same afterwards, as with a bigger number type.
  One that changes values (rounds, cuts, empties) is refused: make a new column, fill it with an `update`, and delete
  the old one in the two steps above.
- No table is `unlogged`: Postgres empties such a table when its server ends without warning.
- A file that deletes something, or has Postgres write a table anew, runs twice inside the push, once to see what it
  does. Write it so that it does the same each time.
- A file that a preview took already cannot change. When one stands in the way of a base for real records, mend the
  files and make a new preview.
- A table file cannot create an extension, and a base has only these: `btree_gist`, `btree_gin`, `pg_trgm`, `unaccent`,
  `fuzzystrmatch`, `citext`, `pgcrypto` and `pg_stat_statements`. Any other one in the database, in whatever schema, stops
  every push until it is dropped.
- A column of the type `file` holds the id of one file: `alter table orders add photo file; create index on orders
  (photo);`. It needs that index, and it is never a list, a part of another type or a computed column: for several files
  make a table with a record for each. It needs version 12 of WayAI's kernel. A tool puts one there with
  [an argument of the kind `file`](#files-of-a-conversation). No table or type of yours is called `file`. A rule that copies a file into a shared table
  lets everybody who reads that table open the file.
- Make no range type of your own: use one of Postgres (`daterange`, `tstzrange` and the like), or two columns.
- A function of yours is never `immutable`: declare it `stable`. So an index and a generated column cannot use it: write
  what it does into them, or index a column that a trigger fills.

**`tables.yaml`** says whose records each table holds. A table without a line is refused.

- `owner` lists the columns with a person's id, `customer` names the column with the contact's id, `team` the one
  with a team's id, and `by` the columns that hold values of a dimension: **column and dimension have the same name**.
- `parent` and `link`: a child is as visible as its parent, one level deep. A line of an order's line links to the order.
- `shared: true` opens the table to everybody with a tool on it, customers too.
- `whose` names the record that stands for a person outside your staff: [people outside your staff](people-outside.md).

**`access.yaml`** is the only file that grants. It names no values: who holds `south` is set in WayAI.

- A limit is `own`, `own_team`, `customer`, `parent`, a column under `by`, or `all`.
- `own_team` is the team whose line gave the role. A team has one role, so a rep and their manager need different
  teams, and a person on two teams has both roles. When somebody moves, take them off the old team.
- `all` looks at no values: **somebody whose role says `all` sees every region**, whatever they hold.
- For the role `customer` write `customer`, and `parent` for a child table. `all`, `own`, `own_team` and a column under `by` are
  refused. It gets `shared` tables too.
- `agents` and `apps` only narrow. A tool must be in the person's role and in the agent's line.
- **A hub with no value for a dimension reaches nothing** in the tables limited by it, and one with only some values reaches nothing in the tables without its
  column, `shared` ones aside. Give the hub a value or
  "every value"; a preview hub uses its production hub's values.
- `alone: <role>` on an agent's line is the role of [an agent that works alone](people-outside.md#an-agent-that-works-alone), with nobody writing to it.
- `links`, `serves`, `automations`, `{ linked: app }` and the role `anyone` are for
  [people outside your staff](people-outside.md): patients, families, suppliers.

**A toolset** is a named list of tools at the top of `access.yaml`. It saves writing the same tools in many lines:

```yaml
toolsets:
  sales: [find_deals, get_deal, deals_summary]

roles:
  rep:
    toolsets: [sales]                             # the tools of sales, and these two
    tools: [add_note, move_deals]
```

- A role has the tools of its `toolsets` and of its `tools` together. On a line of `agents` or `apps` a toolset only limits, as
  `tools` does there. Such a line says `tools`, `toolsets` or both, but no toolset beside `tools: as_person`.
- **Keep tools that change records out of a toolset that readers use.** A tool added to a toolset goes to every role, agent and
  page that names it. The push lists each of them: `roles.rep.tools: now also find_contacts, through toolset sales.`
- The role `customer` and the roles of people outside your staff list their tools one by one.
- A toolset lists tools, never another toolset. Its name is no tool's and no word of these files, such as `tools` or `customer`.
- The hub's connection still gets every tool of the base: toolsets change nothing there.

**`people.yaml`** invents people for the examples and for [calls by hand](#call-a-tool-as-an-invented-person): `kind: staff` with `teams` and `values`, or `kind: customer` with
`contact`, the id of a record in `seed.sql`. Give them ids of your own such as `ex_rep`. The id of a real person is refused.

**`examples/<tool>.yaml`** holds at least one call for each tool: `as` (the agent, or the page as `app: clinic/desk`, its `bound`, and `for` whom) and
`args`, nothing else. The bound is what the hub and the agent may reach: `{ region: { read: ["*"], write: ["*"] } }`. The
records it needs go into `seed.sql`. An example proves that the call works, not what it answers.
A tool that only an automation uses needs no agent: `- { as: { automation: sales/weekly-digest, bound: {} }, args: {} }`, with a line
of `automations` in `access.yaml` and no `for`. A real run reaches what the hub and the automation's own access let it reach, and
nothing while that access is unset: `bound` is what you say they will be, for this example alone.

**`seed.sql`** holds invented records. It cannot use a team's name: write the id, or an invented one such as
`ex_team`, which no `own_team` will match. A push looks for one thing only: the WayAI id of a real person, in
`people.yaml` and `examples/`. **It finds no name, email or phone number, and does not look into SQL**: check yourself.

**`rules.yaml`** lists the trigger functions that must see every record, whoever asks, such as a check against double
booking. Leave the file out until you have one: such a function passes all limits. Ready-made rules need no
line there: write `select sor_rule.gapless_number('invoices', 'number');` and the like in a table file.
`sor_rule.kept_total` and `sor_rule.credit_limit` need a real link: `contact_id text references contacts`. Only these
lines make the triggers of a ready-made rule: a push refuses a trigger of yours that runs a function of `sor_rule` itself.

**A function in `rules.yaml` does its whole work itself.** A push refuses in it:

- A call of another function of yours, `crm.name(...)`: write its work into this one. Written without `crm.`, the push
  may take it, and then the call of the tool is refused.
- The word `execute`, **in a comment or as a column's name too**: write the SQL out, or choose another word.
- `for update`, `for share` or `lock table` on a table that has a trigger whose function is not in `rules.yaml`. Put
  that function there too, or lock only the other table: `for update of <its name>`.

**What hangs on the table it writes would run with its rights.** So a push refuses, on a table that a function in
`rules.yaml` writes and on one where `sor_rule.kept_total` keeps a total:

- A trigger of yours whose function is not in `rules.yaml`: put it there too.
- A function of yours in a check or in a trigger's `when`: write it out with the functions of Postgres, or check it in a
  trigger whose function is in `rules.yaml`. The check of another table may call one, that of a type may not.
- A volatile function of Postgres there, such as `random()` or `clock_timestamp()`: `now()` is fine, and so is
  `default gen_random_uuid()`. Once `rules.yaml` names a function, this holds for your other tables too.

## Writing tools

One tool is one SQL function for one purpose. **It checks no access**: the database gives it only the records this
person may see, and refuses a change of any other. Its first lines are what the agent and WayAI read:

| Line | Says |
|---|---|
| `-- about: …` | What it is for: the agent chooses by it |
| `-- only: …` | What it gives, when that is not all: `-- only: open deals`. The description then ends with it |
| `-- arg name kind: …` | An argument. Kinds: `text`, `integer`, `number`, `boolean`, `date`, `date-time`, `list`, `object`, [`file`](#files-of-a-conversation), or choices, `new\|won\|"in progress"`. A `?` after the kind: it may be left out |
| `-- pages` | It takes `limit` and `next`, and answers with `sor.page` |
| `-- uses: a, b` | Every table it reads or writes, also through a trigger. **For a child table, its parent too** |
| `-- optional: a` | A table it does without when the person may not see it |
| `-- changes` | It writes |

- **What lies in a list or an object** has lines of its own: `-- arg lines list: …`, then
  `-- arg lines[].product_id text: …`; for an object `-- arg address object: …`, then `-- arg address.city text: …`.
- **Who asks:** `sor.me()` is the person's id, `sor.my_team()` their team, and `sor.mine('region')` the one value they
  may write. The last two refuse when there are several, and say which: let the agent pass it as an argument.
- **Long lists** end with `limit sor.page_limit(args)`, and their order ends with `id`, as in `find_deals`. The
  answer then says whether there is more, and what to send as `next`.
- **Let a tool count.** An agent miscounts a list. Give it a summary tool.
- **A search by part of a name says so.** Asked for "Example 1", an agent took "Example 15" for it. Answer an exact match
  apart from the others, or say in `about` that it finds parts.
- **Say in words what failed**: `raise 'There is no such deal, or this person may not change it.'` The agent reads it.
- **One call is one transaction.** If the tool raises, or one record is refused, none of it happened.
- **No `merge into`**, in a tool, a function or a rule: a push refuses it, since it could show a record that somebody else was
  given at that moment. Write `update`, or `insert … on conflict … do update`.
- **A text in quotes with a backslash before a quote** (`'\'`) is refused, since a setting decides where it ends. Write
  `E'\\'`.
- **Two calls at the same moment.** Until it ends, a call that writes under a parent (the deal of a note), or that says anew
  whose a record is, holds that parent or that person's record, so that nobody gives it to somebody else meanwhile. Others
  that write there come after it, and take up the places of the base while they wait. So a slow tool should not hold a
  record that many use. A record that nobody can give away is never held, nor is what another link names (a branch, a
  product).
  Where a tool writes under several, let it take them in the order of their ids. Two calls that wait for each other are found
  after a second: one is undone whole, with the code `40P01`, and WayAI sends it once more by itself.
- **A link is written by the tool or by a trigger, not computed** (`generated always as`), where it, or what it is computed
  from, stands in a unique rule, or where it leads to a parent with `whose`. A computed one is filled in too late for
  anybody to look at it. The push refuses one to such a parent. One in a unique rule it warns of, and refuses in a base for
  people outside your staff.
- **An old record can name somebody else's by now:** the invoice of a customer who went to another seller. Where a credit
  limit, a kept total or a unique rule works by that link, whoever has the old invoice can work out what the next seller's
  invoices add up to, or change the total. The push warns of each such rule. The way out is to make the customer the `parent`
  of the invoice, which then goes along. A base for people outside your staff [must take it](people-outside.md#rules-that-work-by-a-link).
- **Whoever gives a record away because nothing is in it locks it first**: `perform 1 from crm.deals where id = … for update;`,
  then look, then change the owner. Without the lock a call that ran at that moment can still put something there.
- **Changing many records:** `update … where` skips, without an error, each record that this person may not see or change.
  Compare the two numbers, and refuse or say "8 of 10 changed", as `move_deals` does.
- **A customer reads what a tool answers.** A tool in the role `customer` returns no internal note and no staff id. An answer
  also names the tables that were left out, and why, with their names in the database.

**Which customer is which contact.** For real people outside your staff, use the [links](people-outside.md#the-idea) of
`access.yaml`, never the older role `customer`: nothing in WayAI fills
that role's table of people. For a trial of it with invented data only, the database's owner can write the link by hand, one
row for each person, in Neon's SQL editor: `insert into sor.customer (id, contact_id) values ('<person id>', '<contact id>');`.
A reset deletes these rows: write them again after it. This is no way to run a real base, and it will be replaced.

### Files of a conversation

**Not open to everybody yet.** Where it is closed, a call that names a file is refused in plain words and nothing is sent; the
tool still works without the file. **Production is opened apart from previews**, so give the argument a `?` while production hubs use the tool and it is closed
there. A production base that is off or read-only takes no file, and one that is off opens none.

`-- arg photo file?: the photo that the customer sent` takes one file, and `-- arg photos list: …` with
`-- arg photos[] file: …` several. The agent names a file of this conversation, `conversation/lid.jpg`. WayAI
copies it to the base first, and the tool gets its id: write that into a column of the type `file`.

- **Which file.** One of this same conversation, and only these two:
  - one that a person attached: the person it is with, or the team in a message to them;
  - one that the agent downloaded or made in its sandbox and copied out with `copy_from_sandbox`, before anything of the hub went into that sandbox.
- **What counts as something of the hub:** a list's or a script's results, a document, an answer that a program in the sandbox got from a tool, and any file
  copied in that could not go on a record itself, such as one of another conversation. After that, no file from this sandbox goes on a record, until a new, empty sandbox
  starts. So let the agent download and copy out first. What it only reads, such as a tool's answer in the talk, changes nothing.
- **Never** a file that the agent sent, a skill's, a library's, or one of another conversation.
- **What WayAI doesn't check** in a file from the sandbox: where it was downloaded from, and whether the agent typed something into it that it had read. A file of a skill
  can be copied out too. So put nothing in a skill that the readers of your records may not see.
- **Who sends one.** An agent's own call, one at a time, also of [one that works alone](people-outside.md). Not a list, a script, the sandbox, an automation's
  own Step, an eval, a voice call or a call by hand: those can call the tool only without a file, so give it a `?` when they use the tool.
- **In an example** write an invented name, `args: { order: o1, photo: lid }`: a preview takes it for a file, and nothing is copied.
- **How much.** 25 MiB for one file; 10 files and 50 MiB for one call. One message written in the app, or sent with
  `wayai send-message`, carries less: about 7 MB, all its files together.
- **If a file cannot be copied, the call is not made**: the agent is told that nothing was sent.
- **With an approval rule**, whoever decides sees the name, type, size and time of each file. The bytes are copied once it is approved, so a
  file deleted from the conversation before that is not sent.
- **Never put an id of a file together in SQL, or take one as `text`.** WayAI refuses such an id in any argument that is not of the kind
  `file`. The base takes only the id of a file that came with the call, or of one on a record that this person may see.

**A file comes back out** when a tool answers with a column of the type `file`. The agent never gets the file's id: it gets a short
name, `base-file/…`, with the file's own name, type and size. The name opens for 15 minutes, for that agent, in that conversation, for
the person the tool was called for. After that the agent calls the tool again. The name stops sooner when that person's access or the
base's connection changes, when a base that WayAI hosts goes back in time, or the file is erased. After you restored a database of your own, the names end
once you say the moment on the base's page. It doesn't stop because a tool changed the record since: the database decides who
sees a file when the tool runs, not when the name is opened. A file that this person may not see reads "(a file that
does not open here)", and one that was erased reads "(a file that was erased)". A tool that answers with more than 50 files is told to ask for fewer.

- **The agent looks at it** with `read_file` and the short name: a text, a picture (up to 3.7 MB) or a PDF (up to 8 MB). A hosted
  agent reads only texts. In one turn it can look at about 12 MB of such pictures and PDFs. It is told
  which files it could not look at, so that it can tell the person.
- **Your staff get it in the app** with `send_files`: a card with the file's name. Only the person who asked can open it, while the short
  name lasts. The rest of the team see its name alone.
- **A customer gets a copy** with `send_files`, when the tool was called for that customer. If the copy fails, nothing is sent. Later the agent
  can send that copy again, or read it if it is a text, only for the same customer and while the base still holds the file.
- **An agent that works alone can put a file on a record, but can't open one from a record later.** A short name opens for a person,
  and such an agent works for nobody. If it must use what a file says later, have it save the text in a column too.
- **A page shows it or saves it for the person who looks**, on web, for its own 15 minutes: a picture in the page, a PDF in WayAI's viewer, and a file of every type as a download that the person agrees to ([Showing and Saving a File on a Record](../pages.md#showing-and-saving-a-file-on-a-record)). A page puts no file on a record.
- **Not from anywhere else:** not in the sandbox, a script, a list, an automation, an eval or by hand. A record's file also goes
  onto no other record and into no library.
- **Whoever got a copy keeps it.** Deleting the record doesn't take it back from the chat. A text that the agent read stays in the
  conversation's history, like any other answer of a tool.

### Erasing files, and taking them with you

Deleting a record, emptying its `file` column, or publishing a change that deletes the column, erases no file: WayAI doesn't see which files your records still name. An organization admin erases them on the base's page
in the web app, under **Files on records**. The page shows each file's id, name, size, date and who brought it, by that person's id. It asks for the admin's own sign-in: the CLI, an API token and
WayAI's staff can't do it. It works on a preview and on a production base.

- **An erased file is gone for good**, at once for everybody and within minutes from storage. Its id stays in your records and says "(a file that was erased)". A call that
  is sent again, an upload that was late or a database that you restored doesn't bring it back.
- **A base that WayAI hosts and that goes back in time** keeps all its files, and a record that comes back opens its own again. The page marks each file whose record may be gone by that. A file that you erased stays erased.
- **A Postgres of your own that goes back in time** is restored in place, in the same Neon branch: its files open as before. WayAI doesn't see the restore: say its moment on the base's page, under
  **People and their records**. Until then, a short name given before it still opens for the rest of its 15 minutes. For WayAI, another branch is another database, and no file of before opens there.
- **All files of one person**: show only that person's id, then erase. It takes what they sent and what an agent brought for them.
- **What a person's id does not find**: a file that somebody on your team brought *about* them. It counts as brought by your team member. Look for it in the list, or have a tool
  of yours show which file ids stand on that person's records, for a person of your team to check.
- **When a person deletes their WayAI account**, the files that they brought are erased with it. The records stay in your database.
- **What stays**: the record that names the file, the copy in the conversation it came from, and any copy that an agent sent. "Delete conversation data" removes those of the
  conversation, and never a file on a record. A call that waits for approval still has the conversation's file: once approved, it puts a new copy on the record.
- **When you leave**: an admin of the base downloads all files as ZIPs, with their two-step code. Each file is named by the id that stands in your database, and `files.csv` says its name, type,
  date and who brought it. A file that is brought after you pressed **Download all files** is in the next download. When the base is deleted for good, all its files go with it.
- **Files are not checked for viruses.** Tell your staff.
- **A rule that copies a file into a shared table lets everybody who reads that table open the file.**
- Never search in a column of files: it holds ids, not names. Keep the file's name or subject in a text column beside it.

## Speed

- **The row rules read columns too**: the owner, team, customer and `by` columns of the table, whoever asks. An
  index saves a sum from reading the table only if it holds them all: `deals_by_region` in the example.
- Index what limits the records, together with what orders the list: `(owner_id, updated_at)`.
- **A push warns of each table that has no such index**: `deals: no index begins with contact_id`. It refuses nothing. It names the
  file to write, such as `tables/003_deals_index.sql`: `create index on deals (contact_id);`. A small table may stay without one.
- The first call after the database slept takes one to two seconds. Opening a page whose tools read the base starts the database a moment before the page asks.

## Instructions for the agent

- **Leave `keep_in_history` on for a base's tools**, as a new tool has it. With `false` the agent does not see its earlier
  calls in the next turn, and takes back answers that were right.
- **Give it room**: at 2,048 tokens for an answer, a list of 50 records is cut in the middle. Use 4,096.
- Tell it to name what an answer leaves out ("I see only your own deals"), to take numbers from a tool and
  never count, and to tell an end user no names of tables and no ids.

## When something is refused

| It says | Do |
|---|---|
| This is not a team of the organization | Write the exact name of an organization team, or its id. Not a hub's own team, and not a person: make a team of that one person |
| No agent of a hub that this base is bound to has this id or name | [Push the hub, which binds it](../connections.md#base-toolset), first. Then write one of the names it lists |
| No page of a hub that this base is bound to, nor of an app that uses it, is called so | Push the hub or the [app](../pages.md#connecting-an-app-to-a-postgres-base), which binds it, first. Then push the base again, with one of the names it lists. An app that was made again needs a new push of the base |
| No automation of a hub that this base is bound to is called so | The same: push the hub first, then write one of the names it lists |
| WayAI takes no more requests from you for now | Wait as long as it says, then run the same command again. Exit code 3: nothing was changed; 5: run it again to learn whether the push is live |
| The tool … has no example | Every tool needs one, run on `seed.sql` |
| Migration … would lose records or values | Empty the column or table in one file, delete it in a later one |
| … writes the table … anew, and its records do not say the same | Make a new column and fill it, in place of another type for the old one |
| It has the tool …, but may neither see nor change … | Give the role the table under `sees`, or take the tool from it |
| The toolset … does not exist | List it under `toolsets` at the top of `access.yaml`. A single tool stands under `tools` |
| There is a tool called … too | Give the toolset a name that no tool has |
| Another version is live | `wayai pull`, or `--over-live` if you mean it |
| This person is not in the people.yaml that is live | Write one of the names it lists, or add the person and push |
| The access.yaml that is live names several agents of this hub | Add `--agent` with one of the names it lists |
| You may not write this record in … with this … | One of those values is outside what the caller may write. Most often the hub itself does not have it ([step 3](#from-nothing-to-an-agent-that-answers)): `wayai access explain` shows both |
| You may write no record in … here, whatever its values | Most often the hub's values: it holds none to write for a dimension, also one that this table has no column for ([step 3](#from-nothing-to-an-agent-that-answers)). Else the person's role or values: `wayai access explain` |
| WayAI calls the tools of a Postgres base only for one person at a time | Somebody else wrote in this conversation, or the person is not signed in. Start a new conversation: a new message in this one does not help |
| An agent's answer says a table was left out | `wayai access explain`: the person or the hub lacks a value or a role |
