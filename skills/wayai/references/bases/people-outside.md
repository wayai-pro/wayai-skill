# People outside your staff

Open this when patients, families, suppliers or drivers shall see and change their own records in a
[Postgres base](postgres-bases.md). It says how the files name such people, what each of them reaches, and what a
push refuses. Read the guide of Postgres bases first.

## Table of Contents
- [What works today](#what-works-today)
- [The idea](#the-idea)
- [The clinic](#the-clinic)
- [Who reaches what](#who-reaches-what)
- [The new words](#the-new-words)
- [Traps](#traps)
- [Rules that work by a link](#rules-that-work-by-a-link)
- [An automation](#an-automation)
- [An agent that works alone](#an-agent-that-works-alone)
- [Try your assistant as a customer](#try-your-assistant-as-a-customer)
- [When a call is refused](#when-a-call-is-refused)

## What works today

- **You can push the files below to a preview**, and the examples of the push run as such people.
- **A hub's page can call the tools of a Postgres base**, once WayAI opens it: [A page over a Postgres base](../pages.md#a-page-over-a-postgres-base). Until then its calls are refused, and nothing is sent. A page of an organization's app can too, for members of the organization only: nobody from outside opens one.
- **A page connects real people.** Whoever registers through a page, or is registered by your team from a page over
  their conversation, is connected to the new record. Your team cannot yet connect a person to a record that was there before.
- **An automation can call them too**, once WayAI opens it: [An automation](#an-automation). Until then its calls are refused, and nothing is sent.
  The same goes for [an agent that works alone](#an-agent-that-works-alone).
- **An eval can play them**, somebody new too: name one as the scenario's
  [`test_person`](../evals.md#play-an-invented-person-of-a-postgres-base-test_person).
- **You can be one of them yourself**, in the chat of a preview hub: [Try your assistant as a customer](#try-your-assistant-as-a-customer).
- A person of `people.yaml` from outside, or with `links`, cannot be played by hand (`--as`) yet.
- The database needs version 10 of WayAI's kernel or a later one. An older one refuses the new words as unknown: run
  `wayai bases connect <base>--dev --neon` again, which upgrades it and keeps every record.

## The idea

**One record stands for a person: their card.** Ana's card is her row in `patients`. WayAI keeps which account is
connected to which card, and gives it with each call. The database then shows Ana the records that name her card, and
no others. A name or a phone number in a message connects nobody.

**Somebody new makes a card in their own call**, where the files allow it: Nina books her first visit and is registered with
it. The card is hers because WayAI made its id for her before the call. Nobody has checked who she is.

**This is called a person's own records:** the card that they made, and what names it in a table that you open with
`{ started: … }`. Another account outside reaches them only where your team connects it to the same card, or where the
record names a card of its own too. Whoever holds the person's phone writes from their account, as the levels below say.
**They also see what your team adds to that card there:** a visit that Reception books for Nina is in her list. She typed
her name herself, so check who she is before your team adds anything to that card.

**A word says what somebody is**: `patient`, `parent`, `driver`. A word leads to a table of cards and gives a role. One
person can have several cards: a mother has her own and those of her children.

**A level says how sure WayAI is who writes.** `message`: the message came from the connected account, so whoever holds
that phone passes. `app`: they are signed in to the WayAI app. What opens at `message` opens at `app` too.

## The clinic

Patients book and cancel visits by chat or on a page, for themselves and for their children. Somebody new is registered
with the first visit, and a parent can add up to four children. Results open only in the
app, and only through a link that the clinic's team made.

`tables/001_clinic.sql`

```sql
create table patients (
  id text primary key default gen_random_uuid(),
  name text not null,
  phone_said text,
  origin text not null default 'staff'
);
create table slots (
  id text primary key default gen_random_uuid(),
  doctor text not null,
  starts_at timestamptz not null,
  booked int not null default 0 check (booked <= 1)
);
create index on slots (starts_at, id);
create table visits (
  id text primary key default gen_random_uuid(),
  patient_id text not null references patients,
  slot_id text not null references slots,
  status text not null default 'booked' check (status in ('booked', 'cancelled')),
  seats int not null default 1,
  note text
);
create index on visits (patient_id);
create index on visits (slot_id);
create table results (
  id text primary key default gen_random_uuid(),
  patient_id text not null references patients,
  title text not null,
  body text not null
);
create index on results (patient_id);

-- Counts the visits of everybody, whoever books: so free_times is true, and no time is booked twice.
select sor_rule.kept_total('visits', 'seats', 'slot_id', 'slots', 'booked', 'status', '{booked}');
```

`tables.yaml`

```yaml
patients: { whose: { patients: id } }             # a record of it stands for a person
visits:   { whose: { patients: patient_id } }
results:  { whose: { patients: patient_id } }
slots:    { shared: true }                        # everybody reads all of it, so no names in here
```

`access.yaml`

```yaml
links:
  patient: { to: patients, role: family, start: 1, by_teams: [Reception], find: find_patients, more_people: team, rest_after: 400 days }
  parent:  { to: patients, role: family, start: 4, by_teams: [Reception], find: find_patients, more_people: team, rest_after: 400 days }
people:
  Reception: { role: reception }
  Doctors: { role: doctor }
roles:
  anyone:
    tools: [free_times]
  family:
    tools: [my_people, my_visits, book_visit, add_child, cancel_visit, my_results]
    sees: { patients: { started: message }, visits: { started: message }, results: { linked: app } }
    changes: { patients: { started: message }, visits: { started: message } }
  reception:
    tools: [free_times, find_patients, day_list, book_visit, cancel_visit]
    sees: { patients: all, visits: all }
    changes: { patients: all, visits: all }
  doctor:
    tools: [day_list, write_result]
    sees: { patients: all, visits: all, results: all }
    changes: { results: all }
  reminder:
    tools: [day_list]
    sees: { patients: all, visits: all }
agents:
  clinic/front-desk: { tools: [free_times, my_people, my_visits, book_visit, add_child, cancel_visit, my_results], serves: [patient, parent] }
apps:
  clinic/my-visits: { tools: [free_times, my_people, my_visits, book_visit, add_child, cancel_visit, my_results], serves: [patient, parent] }   # a page for users
  clinic/desk: { tools: [free_times, find_patients, day_list, book_visit, cancel_visit, write_result] }                              # a page for the team
automations:
  clinic/visit-reminder: { role: reminder }
```

`people.yaml`

```yaml
ex_rosa: { kind: staff, teams: [Reception], values: {} }
ex_drlee: { kind: staff, teams: [Doctors], values: {} }
ex_ana: { kind: outside, links: { patient: [{ id: ex_p1, by: team, level: app }] } }
ex_mia: { kind: outside, links: { patient: [{ id: ex_p2, by: team, level: message }], parent: [{ id: ex_p3, by: team, level: message }] } }
ex_new: { kind: outside, new: { patient: { id: ex_wr1, level: message }, parent: { id: ex_wr2, level: message } } }
ex_rosa_with_new: { kind: staff, teams: [Reception], values: {}, acts_for: { id: ex_new, new: { patient: { id: ex_wr1, level: message } } } }   # the page over the talk of somebody new
```

`tools/book_visit.sql`

```sql
-- about: Books a free time for a patient. Somebody new is registered with it.
-- arg slot text: the id of the time, from free_times
-- arg for_whom text?: the id of the patient, from my_people or find_patients. Left out: the person asking, or the customer whose talk is open
-- arg name text?: the name of somebody who is not registered yet
-- uses: patients, visits, slots
-- starts: patient
-- changes
create function tools.book_visit(args jsonb) returns jsonb language plpgsql as $$
declare who text := coalesce(args ->> 'for_whom', sor.my_record('patient')); made text;
begin
  if args ->> 'for_whom' is null and not exists (select 1 from crm.patients where id = who) then
    if args ->> 'name' is null then raise 'Nobody is registered yet. Ask for the name of the patient.'; end if;
    insert into crm.patients (name, origin) values (args ->> 'name', 'self') returning id into who;
  end if;
  insert into crm.visits (patient_id, slot_id) values (who, args ->> 'slot') returning id into made;
  return jsonb_build_object('visit', made);
end $$;
```

`examples/book_visit.yaml`

```yaml
- { as: { agent: clinic/front-desk, bound: {}, for: [ex_ana] }, args: { slot: ex_s2 } }
- { as: { agent: clinic/front-desk, bound: {}, for: [ex_new] }, args: { slot: ex_s2, name: Nina Example } }
- { as: { app: clinic/my-visits, bound: {}, for: [ex_mia] }, args: { slot: ex_s2, for_whom: ex_p3 } }
- { as: { app: clinic/desk, bound: {}, for: [ex_rosa] }, args: { slot: ex_s2, for_whom: ex_p2 } }
- { as: { app: clinic/desk, bound: {}, for: [ex_rosa_with_new] }, args: { slot: ex_s2, name: Nina Example } }
```

`tools/add_child.sql`

```sql
-- about: Registers a child of the person asking, to book visits for.
-- arg name text: the name of the child
-- uses: patients
-- starts: parent
-- changes
create function tools.add_child(args jsonb) returns jsonb language plpgsql as $$
declare child text := sor.new_record('parent');
begin
  insert into crm.patients (name, origin) values (args ->> 'name', 'self') returning id into child;
  return jsonb_build_object('patient', child);
end $$;
```

The other tools are ordinary ones, as in [the sales base](postgres-bases.md#a-complete-example). `my_visits` reads
`crm.visits` without asking whose they are: the database gives it only those of the person asking.

## Who reaches what

| Who asks | Reaches |
|---|---|
| Ana, by chat, connected to her card | Her visits. Of her results: nothing, and the answer says that they need the app |
| Ana, in the app, connected by Reception | Her visits and her results |
| Mia, with her own card and her son's | Both, together. `book_visit` books for herself, unless she says for whom |
| Somebody with no card | `free_times`, `book_visit` and `add_child`. The last two make their first card |
| Reception | Every patient and visit, no result |
| Reception, on a page over Nina's talk | The same. A new patient whom they register there with `book_visit` is Nina's card |
| Rosa of Reception, who is a patient too | Each tool by the one role that has it. When both have it, the call asks which is meant, and nothing runs until it is said |
| The automation `clinic/visit-reminder` | What the role `reminder` sees, for nobody |

**One role decides in each call. Roles are never added.** A person who is a clerk and a driver acts as one of them.

## The new words

**`tables.yaml`**

- `whose: { patients: patient_id }` says that `patient_id` holds the card of the person whose record it is. The card's own
  table writes `whose: { patients: id }`.
- A table can name several kinds of card: `whose: { suppliers: supplier_id, drivers: driver_id }`. One of them is
  enough to open a record.
- The column is `text`, and a real link: `patient_id text not null references patients`. The card's id is text, unique, and
  random: `id text primary key default gen_random_uuid()`. A number from a counter is refused: after a
  restore it would be given again, and an old link would open the record of somebody new.
- A child writes `parent` as before, and a shared table names nobody.

**`access.yaml`**

- `links` names the words (`staff`, `customer`, `anyone` and `nothing` are taken). `to` is the table of the cards,
  `role` the role they give (without it, the role with the word's own name). `by_teams` are the teams that may connect somebody, `find` the tool with which they find the card: it only
  reads, and their role has it. Leave both out where people only make their own records.
- `start: 4` lets a person make up to four records of this word for themself. **Without `start` only your team makes them.**
  The role sees and changes the table of the cards with `{ started: … }`. A card that a team set aside counts too.
- `rest_after` (`400 days`) lets a link rest when the account was silent for so long: the person then reaches nothing by it
  until an admin of the base wakes it. Leave it out, and no link rests for silence.
- For later, when your team connects people: `more_people` (`admin`, or `team`: who adds a second account to a card), `checks` (`desk`, `call_back`,
  `write_back`, `chat`: how a team may check who somebody is), `unseen: at_once` (see the next line).
- On its first day a link that a team made opens only the tables that the team's role sees **whole**: `all`, or `parent` of
  such a table. A teacher who sees their own marks cannot open those of other teachers at once. With `unseen: at_once`
  everything opens at once.
- A role of people outside says `{ started: message }`, `{ linked: app }` or `parent`. `linked` counts only links that a
  team made after a check, `started` also what the person made themself. The level is `message` or `app`.
- `serves: [patient, parent]` on an agent or a page opens it to people with these words. **Without `serves` it is for your
  staff alone**, and customers as before.
- `anyone` is the role of every person outside, connected or not. It has only `tools`, and all tables of those are `shared`.
- `apps` can name a page, `hub/page`: the hub by its name, and the page by its short name. `automations` gives an
  automation, `hub/automation`, a role of its own. The hub is a preview that is bound to the base, as for an agent. Published, the line is that of its production hub.
- **A new name changes nothing in the base.** When a team, a hub or an automation is renamed, what is live goes on
  working. The next push refuses the old name: write the new one, and the same line stays.
- **What is deleted leaves a line that nobody can use**, until you push without it. A page is known by its hub and its
  short name: a new page with the same short name in the same hub gets the line of the old one.
- A team and people outside never have the same role.

**A tool that makes a card**

- Its first lines say `-- starts: patient`, one word for each tool, so whoever approves the files sees it.
- `sor.my_record('patient')` gives the id of the person's one card of this word. If they have none, it gives the id of a new
  one, and you insert the record. If they have several, it refuses and says "Which one?".
- `sor.new_record('parent')` always gives the id of a new one, as for a second child. A call makes one new card.
- **Insert the card without its id**, and read it with `returning id`. The database puts in the id that you were given. A
  second card in the same call gets another id, and then the whole call is refused.
- When your team uses the tool, both mean the end user whose talk is open beside the page. Without one both refuse, and
  `sor.my_record` says "Say which patient." So take the id of the patient as an argument too, as `book_visit` does.
- A member of your team who is an end user too can start a card of their own, where no team of theirs has the tool. The answer
  then says that it was made for them.

**`people.yaml`**: `kind: outside`, with `links` as WayAI would send them, and `new` with the ids of the cards that they may
make. `acts_for` beside a member of the staff is the end user whose talk is open. An example with such a person is for that person alone.

**Read `who_may` before you publish.** The push says there in plain words who comes to read what, such as "message: whoever
holds the phone, or takes over the number, reads: patients, visits", and which team can open what it does not see itself.
**These lines and the warnings of a push help you to read your files. They prove nothing:** they know the ready-made rules
and some common traps. What a tool answers, and what it says when it refuses, is for you to check.

## Traps

- **A table with `by` is closed to people outside** until the hub holds "every value" of it: a school's `marks` with
  `by: [class]` answers a parent with nothing when the hub holds only class 4b.
- **What your staff writes about a person goes into a table of its own**, with `{ linked: app }` or for no outside role at
  all. Whoever sees a record sees every column that a tool returns.
- **A shared table has no names in it.** `free_times` shows free times, not who has the others.
- **"Already used" can tell a secret.** When people outside write to a table with a unique rule, a refusal can tell them that somebody
  else has the same value. The push warns of it, unless they see every record behind the rule.
- **A card's id is given once.** No tool can choose or change it, nor can a trigger or a rule: name the other columns in
  your `insert`, and the database gives the one from `sor.my_record` or `sor.new_record`, or else a random one, after your last trigger has run. Read it from a trigger that runs
  after the insert, or with `returning id`. Show the id of a card only where somebody needs it.
- **Old links outlast your files.** If a file in `tables/` changes ids or makes the table anew, if a word leads to another
  table, or if a word that you took away comes back, an old link could open the record of somebody else. The push
  warns of these. It cannot see that a file gave the names of two people to each other's records.
- **Whose a record is changes only for somebody who sees every owner,** those it had and those it would have. The owners are
  the cards in its `whose` columns, or in those of its `parent`. This holds for your staff and for pages too, wherever a
  table has `whose`. A driver who does not see the supplier cannot change `driver_id` on that supplier's delivery, but can
  still say that it has arrived. A tool that changes such a column names the tables of all these cards in `uses`.
- **People outside set your side of a record once.** The staff owner, the team and the columns in `by` can be written on a
  new record; on one that exists only your staff changes them.
- **What people started themselves is checked by nobody.** They wrote the name. Open with `{ started: … }` only what a stranger
  may see and write.
- **One call of a person outside changes at most 50 records.** One that would change more is undone.
- **An answer names only the records that the person asking may see**, for your team too. What a rule wrote elsewhere is in the history.
- **"Take an open job" is a request.** A driver may not make a job theirs that they cannot see. Show what is open in a
  `shared` table without names (`openings`), give drivers a tool that writes a record of their own (`requests`, with
  `whose: { drivers: driver_id }` and a link to the opening), and let your staff accept it with a tool that changes the job.
- **A rule in `rules.yaml` sees every record, so it can give one to somebody else.** Read each one with care, and any
  trigger that fills a `whose` column by itself.
- **A role should see what it changes.** A change that says no "where" reaches records that the role may change and not
  see. The push warns of such a role.
- **A number can tell what others have:** a kept total, a credit limit, a number that counts on. The push asks about each
  one that people outside can meet, unless they see all the records behind it. For free places in `slots` it is what you want.
- **No tool may ask the server for its own counts** (`pg_class`, `pg_stat_…`, sizes, `ctid`): they count the records of everybody.
- **An error must not tell what is there.** Say the same for a record that is not there and for one that is not theirs, as
  `cancel_visit` does: "There is no such visit."

## Rules that work by a link

Orders name their customer, a credit limit counts them, and the customer goes to another seller. The first seller may still
have an old order, and could learn from the limit what the customer orders now. So **in a base with `links` the push refuses a
credit limit, a kept total or a unique rule that works by a link to a record that can come to somebody else**. There are
three ways out:

- **Make that record the `parent`**: `orders: { parent: customers, link: customer_id }`. The orders then go along with their
  customer, and whoever sees the customer sees them all. A seller of a single order no longer sees it for being its seller. Not
  for bookings that count the places of an event: as children of the event, they would follow its host and no longer the customer.
- **An order with lines, and a total of them:** a child goes one level deep, so the lines follow the customer too. Let their link
  to the order carry the customer along, and the database itself keeps the two together:

  ```sql
  alter table orders add unique (id, customer_id);
  create table lines (
    id text primary key default gen_random_uuid(),
    customer_id text not null references customers,
    order_id text not null,
    price numeric not null,
    foreign key (order_id, customer_id) references orders (id, customer_id)
  );
  create index on lines (customer_id);
  create index on lines (order_id, customer_id);
  select sor_rule.kept_total('lines', 'price', 'order_id', 'orders', 'amount');
  ```

  with `lines: { parent: customers, link: customer_id }`. Write it just so: no column that may be empty or is computed, no
  `on update` or `on delete`, no `deferrable`, `not valid` or `not enforced`. An order that has lines then stays with its
  customer. For another customer, write a new order.
- **Keep the rule on a record that nobody can give away**, such as a table where only the id says who sees it. This fits only
  where whoever sees one order of a customer may know the sum of all: a limit that several sellers share tells each of them what
  the others sold.

A unique rule may name such a link when it also has the one column in it that says who sees the records: `unique (customer_id,
event_id)`, where nothing but `customer_id` limits the bookings. With a seller beside it, others may see some of the same customer's records.

Two things the push cannot see. A trigger that copies a part of a link into another column, with a unique rule on that
column, tells the same: leave such copies out of unique rules. And when a tool changes a code or an id that other records
name, a refusal tells that there is one: let no tool of people outside change it.

## An automation

An automation of a hub that is bound to the base calls the base's tools for itself, with nobody asking. It needs both:

- **A line in `access.yaml`**, under `automations`, with its role. Without the line the base refuses every call.
- **Its data access**, `access_values` in its file. While that was never set, it calls nothing.

A call reaches only what the hub's values, the automation's access and the role all allow, and in a run that a person or an agent
started, only what they reach too.

- An answer comes as `{ "data": … }`. To read items from a tool, write its `path` from there: `data`, or `data.visits`.
- Each item's change is made once, however often it is sent. When nobody can say whether it was made, the item stays
  unknown. **Run open items again** then asks the base about a change of Step `main`, for 29 days. One of a later Step, or one
  made before the connection was bound to another base, waits for a person: look at the records.
- An approval rule holds its calls as any other tool's.
- A script that calls the automation's tools cannot use a Postgres base yet: each such call is refused, a read too, and nothing is sent. Use a tool Step.
- An automation that opens tasks for a list cannot read that list from a Postgres base yet. One that sends messages can, as below.

### A message to the people linked to a record

A tool lists tomorrow's visits, and the patient of each gets a reminder on WhatsApp. The automation names no phone. It says which
field holds the patient's id, and WayAI writes to whoever is linked to that record:

```yaml
    items:
      from: visits_tomorrow              # a tool of the base that only reads
      path: data
      contact: { started: { patient: patient_id } }  # a word of `links`, and the item's field with that record's id
      key: [visit_id]                    # one message for each visit; without it, one for each patient
      max: 200
      variables: { "1": item.day }
    action: { type: send_message, channel: whatsapp, connection: WhatsApp Main, template: visit_reminder }
```

- **`started`** reaches everybody whose link to the record stands: people whose record was started for them in a talk or by themselves, and those your team checked. A link that ended or rests (`rest_after`) does not count.
- **`linked`** reaches only those whose link your team checked. It is for later: teams cannot connect people yet, so today it reaches nobody.
- **A hub admin approves the automation in production, not each change of its tool.** When you publish the base with another list in
  that tool, the next run writes to the people of the new list. Check the list on the preview before you publish it.
- **It writes only to people who have a WhatsApp conversation with this hub.** Everybody linked to the record gets the message, once for each item.
- **Who gets nothing** is counted on the run: **No linked person**, **Link not checked by the team**, **Not known to this hub**.
  In an older hub, **Not known to this hub** can be many: people whose last message is old may count there too. Once they write again, the next run reaches them.
- **The link is looked at again just before each message.** If it ended, or if the person was blocked, asked to stop, or is deleting their account, nothing is sent, and the item says why.
- **`max` counts the messages too**, one for each person and item, those sent before included. With more, nothing is sent to anybody. On a preview hub, a run of more than 50 messages is refused whole in the same way.
- A push to the base, or in production a publish, in the middle of a run stops it before its next group of up to 100 people. The next run goes on with those who are left.
- It works on WhatsApp only. It takes no `steps`, and fills the template from the item alone.

## An agent that works alone

An agent that a schedule or an event starts, with nobody writing to it, can call the base's tools for itself: it looks
for public tenders each morning, say, and saves one record for each. It needs all three:

- **`alone` on its line in `access.yaml`**, with a role. Without it the base refuses the call, and the answer says so.
- **Its own data access**, `access_values` in its file. While that was never set, it calls nothing. `{}` counts as set.
- **An automation that opens a task and starts the agent** (`run_agent`), or an automation's Route or item that opens one for it.

```yaml
roles:
  collector:
    tools: [find_tenders, save_tender]
    sees: { tenders: all }
    changes: { tenders: all }
agents:
  tenders/radar: { alone: collector }                              # works alone, and serves nobody
  tenders/desk: { tools: [find_tenders], alone: collector }        # serves people with find_tenders, and works alone too
```

A call reaches only what the hub's values, the agent's values and the role all allow, and in a task opened for an
item, only what its automation reaches too.

**Give this role as little as you can.** Alone, the agent reads web pages, files and event data that strangers wrote, and such a text can
tell it what to do. It can then do all that the role allows, and nothing more. So let it add records, not change or delete those
of others, and leave out tables with names, prices or notes that it does not need. Hold what must not go wrong with an approval rule:
the card says that the agent acts for nobody.

What the agent remembers from one task to the next is such a text too: a state with the scope `user`, which all tasks of the automation share, and
the summaries of earlier conversations. Somebody who wrote in one task can be in them, and the next task still works alone.
Leave both out for such an agent, or give it a role that this cannot harm.

**With a person, this role is gone.** In a talk, what the person may do counts, never the role of `alone`. In the agent's
own task the role ends for good as soon as one of these happens, and each later call is refused:

- somebody writes in the task, or answers a question that the agent asked the team;
- somebody changes the task's state from outside, through the API;
- somebody moves its card to a status that starts a turn;
- the agent consults another agent, or a call is made there;
- a person holds the task. When they give it back without a word, the agent goes on.

It never works alone in a task that another agent started (`start_automation`), in a consult, in a voice call, as Copilot, on a person's own AI
plan, or in an eval. The next task that the automation opens is a new one, with nobody in it.

- A list that the agent sends is one call for each row, each saved once.
- When nobody can say whether a change was made, the agent finds out with exactly the same call, in the same task, within a day.
- A script of the agent (`tool_script`) calls the base as the agent does.
- It may put a file that it downloaded onto a record: which one, [Files of a conversation](postgres-bases.md#files-of-a-conversation) says. It cannot open the file of a record.

## Try your assistant as a customer

In the WayAI app, your own messages to the assistant are those of your staff: you get your team's tools, and never a card. To meet it
as a customer does, the person opens the chat of the **preview** hub in the WayAI web app, and in the ⋮ menu picks **Talk as a customer** ("Falar como
cliente"). Only they can: no command does it, and a production hub does not offer it.

- **It begins a new conversation**, and in that one they have no team, no role and no value of their own, for as long as it lasts: only what any
  customer signed in to the app has with that assistant. A line at the top says so, also to a colleague who opens it in Support. The phone app goes on with the same conversation but shows no such line, so try it in the web app.
- **In a chat hub their open conversation ends for it.** If somebody of the team is answering there, the app asks first. In a task hub it is one more task.
- **"Talk as the team again" ends it.** After that, or once it closes by itself, their next message is from your staff again. So look for the line before you judge an answer.
- **They book for real in the preview base.** The first visit makes a card of their own account, and the next time that they talk as a
  customer the assistant finds it. To begin without a card, [reset the preview base](postgres-bases.md#push-pull-and-reset): it deletes every record there, so it needs their yes.
- **The assistant still remembers them.** What it keeps about a person is the same in both kinds of conversation. To try as somebody new, use an account with no memory in that hub, or clear it.
- **A page for customers over [a base of the earlier form](README.md#a-base-of-the-earlier-form) is not part of it:** it still opens with what they see as staff. Judge
  such a page with an account outside your team. One over a Postgres base shows them what a customer sees.
- It shows level `app`. What opens at `message` opens there too, but only a message from a phone shows what a phone alone opens.

## When a call is refused

| Code | Means |
|---|---|
| `not_linked` | This person is connected to no record that this tool works on. It never says whether one exists |
| `which_word` | Two different roles of this person have the tool. `words` lists them: ask the person, and call again with `as` and a new id. On a page: [`WHICH_ROLE`](../pages.md#a-page-over-a-postgres-base) |
| `not_allowed` | The agent, the page or the role does not have the tool, or it serves only the staff. Of an agent that works alone: its line does not say `alone`, or that role does not have the tool |
| `card_there` | The new id was used already, by a call whose answer was lost. WayAI sends the call again with another one |
| `too_many_changes` | The call would change more than 50 records of a person outside. Nothing was changed |
| `23P01` | It overlaps with one that is there already, by a rule of yours (`exclude`) |
