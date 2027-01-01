# Pages

A **page** is a small working tool a hub offers its people: a coach entering swim-meet results at the pool, a back-office review queue, an athlete checking their own results. It is one self-contained HTML file plus a manifest. The page reads and writes the hub's [bases](bases/README.md) through the hub's **Base Toolset** connections ([connections.md](connections.md#base-toolset)), calling only the toolset tools its manifest names. A team page may also call tools of the hub's **MCP Server** connections, on the hub's own credential or with each person's own account ([MCP Server Tools](#mcp-server-tools)). A page is an [MCP Apps](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) view, and WayAI is its host. A coding agent that knows MCP Apps already knows the page API.

Pages are hub config: you write them in the hub folder, push them to a preview with `wayai push`, and publish them with the rest of the hub. Each page serves one audience: the hub's **team**, or its **users**, each of whom reaches only their own records and shared ones ([User Pages](#user-pages)).

Start a page with `wayai page new <slug>`, which writes one already styled like the app, and read [Designing a Page](#designing-a-page) before you change its look. After each push, `wayai page check <slug>` runs the page the way the app does and tells you whether it works ([Checking a Page](#checking-a-page)).

An organization can also hold pages outside any hub, grouped in **apps**: [Apps](#apps).

> **Where people open them.** A conversation's menu (**⋮**) lists only the hub's pages with `show_in_conversation: true`, in their `order`, on web and in the mobile app, for team members and users alike; it has no **All pages**, and a hub with none flagged shows no pages there. Every page a person may open, flagged or not, is in the web's **Apps** entry and the mobile app's **Apps** tab. On web, a Hub User given access on the Users tab opens a user page from the menu of their own conversation with the hub, the one `https://app.wayai.pro/chat/<hubId>` opens, before its first message too; in the mobile app, from the overflow menu (**⋮**) of that same conversation, opening it in the same full-screen sheet as a team page. On web, a team member opens a team page from the Support nav: from a conversation's header menu, and from the Support nav's **Pages** item, which opens the navigation bar's **Apps** entry filtered to the hub of the conversation in view, listing every page that hub offers them, with **Show all pages** to list every hub's. On web, the navigation bar's **Apps** entry, after Community, shows to anyone offered at least one page of either audience, and to an owner or admin of an organization or a member of one of its teams, whether or not any of its [apps](#apps) admits them (with none, the entry reads "You have no pages yet."): one list, grouped by organization, with the [apps](#apps) they may open first and then the hubs, each hub's pages under its name, a published preview's under its live hub's name: the team pages of the hubs whose Support conversations they see, and the user pages of the hubs where they were given access on the Users tab, with a **User** tag on the user pages when they have both. An app with one page is a row that opens it; an app with several is a row that shows or hides them. On web so is a hub with several, its previews' pages counted with its own, while a hub with one page shows it under the hub's name; in the mobile app a hub's pages always show. An app and its preview stand next to each other, each marked; so does a page of a live hub and the same page of its previews, each marked with its hub's version. Hubs whose organization is not shown to the person come last, under **Other hubs**. The organizations' names show when there is more than one group, and while one organization is chosen. An organization filter, shown when more than one organization lists something, narrows the list to one, **All organizations** first. It is an icon in the list's header, colored while an organization is chosen; with eight or more organizations its menu opens on a search, and the choice is remembered in that browser for the person's next visit. A search finds a page by its title, description, or its hub's, app's or organization's name (an organization found by its name keeps everything it lists), and an environment toggle, shown when the listed apps and hubs are in both preview and production, narrows the list to one. A page opens beside the list, outside any conversation; the list can be hidden to give the page the width, and on a narrow screen the page fills the window and the arrow at the left of its bar, in place of the close, leads back to the list. In the mobile app, a team member opens a page from a support conversation's overflow menu (**⋮**); the page opens in a full-screen sheet over the conversation, closed by its close button or by dragging its top bar down. The mobile app's **Apps** tab (**Pages** in app versions released before it), after Community, shows to the same people as the web's **Apps** entry, and lists the same apps and hub pages in the same groups, with the same organization filter in its header, its choice remembered on that phone for the person's next visit. Each page opens in the same full-screen sheet, a hub's as a page of the audience it is listed under; the back button at the left of its bar leads back to the tab. Its header has the same environment toggle, shown when the listed apps and hubs are in both preview and production; its choice is not remembered, so each launch of the app lists both. It has no search. In either app, a page also opens from a page card an agent sent in the conversation ([Page Cards](#page-cards)).

## Table of Contents
- [Folder Layout](#folder-layout)
- [The Manifest](#the-manifest): [MCP Server Tools](#mcp-server-tools), [A Page Over a Postgres Base](#a-page-over-a-postgres-base)
- [Who Sees a Team Page](#who-sees-a-team-page)
- [User Pages](#user-pages)
- [Page Cards](#page-cards)
- [Push, Pull, Diff and Publish](#push-pull-diff-and-publish)
- [Checking a Page](#checking-a-page)
- [Apps](#apps): [Publishing an App](#publishing-an-app), [An App's Connections](#an-apps-connections), [Moving a Hub's Page to an App](#moving-a-hubs-page-to-an-app)
- [Writing a Page as an MCP Apps View](#writing-a-page-as-an-mcp-apps-view)
- [Live Refresh](#live-refresh)
- [Designing a Page](#designing-a-page)
- [Libraries](#libraries)
- [The Sandbox: What a Page Cannot Do](#the-sandbox-what-a-page-cannot-do)
- [Limits](#limits)

## Folder Layout

```
hubs/<hub-folder>/
└── pages/
    ├── results/
    │   ├── page.yaml      # the manifest
    │   └── index.html     # the page: one self-contained HTML file
    └── review-queue/
        ├── page.yaml
        └── index.html
```

- **The folder's name is the page's slug**: lowercase letters, digits and single hyphens between them (`swim-results`), at most 64 characters. You can leave `slug:` out of `page.yaml`; if you write it, it must match the folder's name.
- **A slug never changes.** Relabel a page through `title`. Renaming the folder makes a new page and deletes the old one.
- **A page is both files.** The CLI refuses a page folder with only one of them, a `page.yaml` that is not a YAML object, a slug other than the folder's name, or HTML that is empty or over the size cap. It never skips such a folder, because a skipped page would be deleted on push.
- **Your other files are left alone.** The CLI ignores any folder in `pages/` that holds neither file, and any loose file in `pages/`. Pull writes only `page.yaml` and `index.html`. When a page is deleted, pull removes only those two files, so you can keep a page's sources beside it.

## The Manifest

```yaml
# pages/results/page.yaml: for the coaches
slug: results
title: Resultados
description: Enter times and placings per athlete and race
audience: team
team_writes: true               # team users without a grant may write through this page
teams: [Coaches]                # only these teams' users see it (people with a grant on the hub always do)
show_in_conversation: true
order: 1
params:                         # what a link or a page card may open the page with: a JSON Schema object
  type: object
  properties:
    athlete: { type: string }
tools:                          # the names the page calls them by must be unique across the manifest
  - { connection: swim-base, tool: list_athletes, notify: none }
  - { connection: swim-base, tool: update_result, notify: summary }
  - { connection: swim-base, tool: delete_result, notify: summary }
  - { connection: swim-base, tool: team_points,   notify: none }
```

| Field | Required | Meaning |
|-------|----------|---------|
| `slug` | No (the folder's name) | The page's immutable id |
| `title` | Yes | 1–120 characters; what menus show |
| `description` | No | Up to 500 characters, but it reads best as one short sentence: the mobile app's **Apps** tab shows at most 2 lines of it under the title and a page card at most 3, each ending in an ellipsis, the web's **Apps** entry shows it whole only on hovering the page's row, and the conversation's menu shows titles only. Push warns over 100 characters ([The Design Warnings](#the-design-warnings)) |
| `audience` | Yes | `team` or `users` ([User Pages](#user-pages)) |
| `team_writes` | No (`false`) | A team page's: lets team users without a grant on the hub run the page's tools that change data, not only its reads ([Who Sees a Team Page](#who-sees-a-team-page)). On an [app's page](#apps) it lets the members of the organization teams that open the app do so. Push refuses it on a user page |
| `teams` | No (unset: every team) | A team page's: up to 20 of the hub's team names, as `hub.yaml` names them. Only team users on one of them see the page; people whose grant on the hub includes `conversation:read` still see it ([Who Sees a Team Page](#who-sees-a-team-page)). Push refuses it on a user page, an empty list, or a name listed twice |
| `user_writes` | No (unset) | A user page's: lets each user run its tools that change data, on the records that the base gives them ([User Pages](#user-pages)). Push refuses `true` on a team page |
| `show_in_conversation` | No (`false`) | Lists the page in the conversation's menu (**⋮**), on either audience, on web and in the mobile app; a page without it is not listed there. It never decides who may open a page: a page without it, of either audience, opens from the web's **Apps** entry and the mobile app's **Apps** tab ([Where people open them](#pages)) |
| `pickers` | No (unset: none) | A team page's: `[persons]` lets the page ask the person using it to choose one contact or end user in WayAI's own dialog ([Asking the Person to Choose Someone](#asking-the-person-to-choose-someone)). Push refuses it on a user page, an empty list, any other name, or a name listed twice |
| `link_hosts` | No (unset: none) | A team page's: up to 10 external sites the page may ask WayAI to open, each an exact host (`www.example.com`), never a wildcard, or `{ host: www.example.com, allow_query: true }` when its links carry a `?` or a `#` ([Opening an External Link](#opening-an-external-link)). Push refuses it on a user page, an empty list, a host named twice, anything but an exact host, and known link shorteners, paste sites and request collectors |
| `allow_messages` | No (unset, which is `false`) | Either audience's: lets the page put text in the person's own message box in the conversation it was opened from, for them to send or not. It never sends ([Putting Text in the Person's Message Box](#putting-text-in-the-persons-message-box)) |
| `design` | No (unset, which is `app`) | Either audience's: `app` keeps WayAI's look, `free` gives the page a look of its own. It changes only push's design warnings, never how the page runs ([WayAI's Look or the Page's Own](#wayais-look-or-the-pages-own)). Push refuses any other value |
| `order` | No (`0`) | Menu position, 0–1000, lowest first; pages of equal order sort by slug |
| `params` | No | A JSON Schema whose root is `type: object`, at most 16 KiB of JSON: the values a link or a [page card](#page-cards) may open the page with |
| `tools` | No (`[]`) | Up to 50 tools the page calls, each `{ connection, tool, notify }`; on a team page also an optional `alias`, and an MCP Server tool's `credential` and `kind` ([MCP Server Tools](#mcp-server-tools)) |
| `functions` | No (unset: none) | A hub's team page's: up to 20 of the hub's programs the page may run, each by its slug ([Running a Program](#running-a-program)). Push refuses it on a user page or an app's page, an empty list, and a name listed twice or that a tool is called by |

**A link with params.** A page's link carries all its params in one query parameter, `page_params`, holding them as one JSON object, URL-encoded: the `results` page opened on one athlete, `{"athlete":"giovanna-izzo"}`, is `https://app.wayai.pro/pages/<hubId>/results?page_params=%7B%22athlete%22%3A%22giovanna-izzo%22%7D`, with the hub's `hub_id` from `hub.yaml`. A [user page](#user-pages)'s link also carries `audience=users` (`…/my-results?audience=users&page_params=…`); without it the link names a team page, and the user page shows as not available. An [app's page](#apps)'s link carries `page_params` the same way, on `/pages/org/<org_id>/<app_id>/<slug>`. Each param written as its own query parameter (`?athlete=giovanna-izzo`) is ignored without a message, and so is a `page_params` that is not a JSON object or is over 4,096 characters of JSON: the page opens with no params. The page hears only the params its `params:` schema accepts at that moment; the rest are dropped.

**Each tool** names a hub connection by its name in `hub.yaml` (`connection:`) and a tool by its name in that connection's synced tool list (`tool:`). The page calls a tool by its name alone: on a team page its `alias` when the entry states one, else its tool name. No two entries may be called by one name, even across connections, and an alias may not be another entry's tool name. Push refuses an entry when:

- the hub has no connection of that name, or two connections share it;
- the connection is not a Base Toolset, nor on a team page an MCP Server connection;
- the connection is not bound, and [the push does not bind it](connections.md#base-toolset);
- on a user page, the toolset of a [knowledge base](bases/files.md) can write files; the refusal says what it reaches ([User Pages](#user-pages));
- the tool is not in the connection's synced tool list, or is turned off there (sync its tools first: `wayai sync-mcp --connection "<name>"`);
- the tool hands back a signed file URL, which a page never receives.

**`notify`** (`none`, the default, or `summary`) is the most the conversation's agent hears of the page's calls to that tool. Put `summary` on the tools whose calls the agent should hear of: in practice, the write tools. A user page's tools are all `none`, and so is an [MCP Server tool](#mcp-server-tools)'s: push refuses `summary` on either, since the agent hears nothing of those calls.

- **What is noted:** a `summary` call that the tool answered, made on web from a page opened from a conversation's header. It is noted in that conversation, and the agent reads the note on its next turn.
- **Only where the person may send:** a call is noted only when the person using the page may send a team message in that conversation, and, when the conversation has a contact, only once that contact is approved. A pending or blocked contact's conversation is never noted, and a page call never approves a contact.
- **What a note holds:** the page, the team member who called, and, per tool, the number of calls and the ids of the records they answered (UUIDs only, at most the newest 10). Never the arguments, field values or any text from the page. One note per person and page, updated in place until the agent has read it.
- **Never noted:** a `none` call, a call the tool refused or that failed, a page opened from the **Apps** entry, a page in the mobile app, every call of a user page, and every call to an [MCP Server tool](#mcp-server-tools).

The platform decides whether a Base Toolset tool reads or writes from the toolset, never from the manifest. Anyone a page lets write may call any tool it declares, and anyone it offers reads only may call any of its Base Toolset read tools (never an [MCP Server tool](#mcp-server-tools)), each with any arguments that tool's schema accepts, whatever the page's own code does ([Who Sees a Team Page](#who-sees-a-team-page), [User Pages](#user-pages)), so declare only the tools the page needs. The base's own rules (its `access.yaml`, and what each tool checks: [postgres-bases.md](bases/postgres-bases.md)) still hold for every call.

### MCP Server Tools

A team page may call a tool of one of the hub's MCP Server connections ([connections.md](connections.md#mcp-server)), beside its Base Toolset tools: one page can combine a base with other systems. An app's page calls those of the organization connections the app references ([An App's Connections](#an-apps-connections)), the same way. Its entry states `credential: hub` or `credential: viewer`, and may state `kind` and an `alias`:

```yaml
tools:
  - { connection: swim-base, tool: search }
  - { connection: crm, tool: search, alias: crm_search, credential: hub, kind: read }
  - { connection: erp, tool: my_orders, credential: viewer, kind: read }
```

- **`credential: hub`:** every call carries the connection's own credential, so it acts with the hub's account on that system, and the system cannot tell the people using the page apart. A connection each person signs in to themselves ([connections.md](connections.md#referencing-an-organization-connection)) refuses such a call. Only a person who may write on the page may call it, whatever its `kind`; a person who may only read is refused, with nothing sent. On an app's page the credential is the organization's, and the members of the teams that open the app may call it only when the page sets `team_writes: true`.
- **`credential: viewer`:** every call carries the account of the person using the page, which they connected themselves, so the system decides what that person may read and change. Only on a connection each person signs in to ([Each Person's Own Account](#each-persons-own-account)). A person who may only read on the page calls only the tools declared `kind: read`; one who may write on the page (`wayai.viewerLevel: "write"`) calls every one, and the system still decides for them.
- **`kind`:** `read`, `write` (the default) or `delete`. The builder declares it, since the platform cannot know what another system's tool does. On web and in the mobile app the host asks the person to confirm a `delete` before it is sent; a wrong `kind` is not caught.
- **`alias`:** the name the page calls the tool by, `tools/list` names it by, and the host confirms it by. Give one when two connections share a tool name.
- **Push and publish refuse** such an entry on a user page, `kind` or `credential` on a Base Toolset tool, `notify: summary` on it, an MCP Server tool that states no `credential`, `credential: viewer` on a connection people do not each sign in to, a tool the connection's synced tool list lacks or has turned off, and a connection whose URL is one of WayAI's own data hosts (reach a base through a Base Toolset connection). Publish judges the entry against production's own connections, and a page it refuses fails the publish.
- **Never noted:** the agent hears nothing of a call to an MCP Server tool, so its `notify` stays `none`.

**What a call answers.** The tool's text blocks, its `structuredContent` when that is an object, and its own `isError`. Images, files and any other kind of block are dropped. An answer over **1 MiB** is not read: the call answers `isError` saying so, and the tool may already have run, so keep such a tool's answers small (page through results). Arguments are checked against the tool's schema from the connection's last sync, which is no bound on what the system accepts. A connection that is down, refuses or has lost its credential answers only its own calls with `isError`; the page and its other tools keep working, so show the error beside that system's part of the page.

**Budgets.** These calls count toward the same limits as the page's base calls ([Limits](#limits)), and take from the hub's share they leave. No limit is the other system's protection: when the platform cannot count a call, it lets it through. That system's own rate limits apply too, and its refusal reaches the page as `isError`.

**No live refresh.** WayAI never hears of a change in another system, so `wayai.refresh` never rises for one. Read again after the page's own writes, and when the person asks.

**Which connections the page has.** The host context's `wayai.connections` lists each MCP Server connection the page declares, in `page.yaml`'s order, as `{ connection, credential }`, and on a `viewer` one `connected` too ([Each Person's Own Account](#each-persons-own-account)). Whether the person may call a `hub` one is `wayai.viewerLevel`: only at `write`. An older app version sends no `wayai.connections`, or no `connected`, so read them when present and otherwise call the tools and show what they answer:

```js
const crm = (hostContext.wayai.connections || []).find((c) => c.connection === 'crm');
const canCallCrm = hostContext.wayai.viewerLevel === 'write';   // true for a `hub` connection
const erp = (hostContext.wayai.connections || []).find((c) => c.connection === 'erp');
const erpReady = erp?.connected !== false;                       // a `viewer` connection: false until they connect
```

**From the CLI.** [`wayai page check --external`](#checking-a-page) calls the `hub` ones as you; without it, nothing is sent to that system. Any other `wayai login` session is refused such a call, and a `delete` is never sent from one. A `viewer` one is never called from the CLI, with `--external` too: only the person, in the WayAI web or mobile app, uses their own account.

#### Each Person's Own Account

A `credential: viewer` tool calls the other system as the person using the page, with the account they connected to it themselves ([connections.md](connections.md#referencing-an-organization-connection)). An organization admin first marks the connection as one each person signs in to; each person then connects under Settings › Account › Your connections, where they can also stop letting pages use the account, or disconnect. Nobody connects for them.

- **Never anyone else's account.** A call is made with the account of the person signed in to the WayAI app, never one the page names, never the hub's or the organization's credential, and never another person's: when they have not connected, have not let pages use it, or their sign-in there has ended, the call is refused with nothing sent.
- **Only in their own app session.** A `wayai login` sign-in, an API token, an MCP client and a session WayAI's staff open as the person are refused such a call.
- **Production and a preview apart.** A production hub's or app's pages use the account connected for production; a preview's use the one connected for that preview alone, which the person connects separately, so a page that is not published never acts as them unasked.
- **A read is a read.** A tool declared `kind: read` is refused, nothing sent, when its server says at the connection's last **Sync tools** that it can change things, and until a sync has read what the server says: an organization admin syncs the connection's tools once after marking it, or after converting it from a hub's own.
- **What the page hears.** The tool's own answer, or a refusal with `isError: true`, a text for the person and one of these `structuredContent.code`s, never the other system's error, an address or whose account it is:

| `structuredContent.code` | Why | What to show |
|---|---|---|
| `ACCOUNT_NOT_CONNECTED` | They have not connected their account for this place | That this part needs their account; WayAI shows the way to connect |
| `ACCOUNT_NOT_ALLOWED` | They connected it, but do not let pages use it | The same |
| `ACCOUNT_SIGN_IN_AGAIN` | Their sign-in there has ended | The same |
| `ACCOUNT_CALL_REFUSED` | Not called, for any other reason: not a member, too many calls, the label above | The text |
| `ACCOUNT_CALL_UNKNOWN` | It began and did not finish: whether it ran is not known | The text. Never repeat it on your own: let the person check and try again |

- **WayAI shows the way to connect, never the page.** On web, when the page opens with a `viewer` connection they are not connected to, or a call answers one of the first three codes, WayAI checks the person's own state and, when they can act, shows a bar under the page's top bar, outside the page, naming the system, with a button that opens Your connections at that connection in a new tab. Once they come back to the page's tab, the bar goes, and the page hears `connected: true` in a `host-context-changed` notification: call again then, or when the person asks. The mobile app shows a line saying to connect on the web, and starts no sign-in. A page cannot open a sign-in, and must not send people a link of its own.
- **`connected` is a yes or no**, as the page opened (and on web as WayAI checks it since): never why not, or which account. It grants nothing: every call is decided again.

### A Page Over a Postgres Base

A page of a hub or of an [app](#apps) can call the tools of a [Postgres base](bases/postgres-bases.md), once WayAI has opened that for it. It writes the same `tools:` lines and makes the same `tools/call`. What each person reaches is said in the base's `access.yaml`, never by the page.

**Give the page a line under `apps`**, by its hub or its app, and its slug. It has only the tools of that line, and a page with no line has none:

```yaml
apps:
  clinic/desk: { tools: [find_patients, day_list, book_visit] }                       # a team page: no `serves`
  clinic/my-visits: { tools: [my_visits, book_visit], serves: [patient, parent] }     # a user page
  front-desk/agenda: { tools: [day_list, book_visit] }                                # a page of the app "Front desk"
```

| Who looks | What they reach |
|---|---|
| A person of the hub's team, on a team page | What their teams' roles see, by the tools of the page's line |
| The same, with the page opened over a conversation (on web) | The same, nothing more. A tool that registers somebody new makes the record of that conversation's end user. While WayAI cannot prove who that is, such a tool says so |
| A member of the organization, on a page of an app | The same as on a team page. On a page without `team_writes: true`, a team's member only reads ([Apps](#apps)) |
| A person using a user page | Only the records that are theirs ([people outside your staff](bases/people-outside.md)). So does somebody of the team who opens it |

- **The person is who is signed in, in their own session of the WayAI app.** An API token, an MCP client and a session WayAI's staff open as the person get nothing. A `wayai login` sign-in, `wayai page check` included, is served as that person on a preview, never on production. A name, an email or an id in the arguments changes nothing of who is asking.
- **A user page opens only for people who were given access to the hub** (*Who sees one*, [User Pages](#user-pages)). Members of the organization see none.
- **An answer comes as `{ "data": … }`**, with what the tool answered under `data`.
- **A change is made once.** WayAI names each press, so the same call made again after a lost answer is the same change. A second press after an answer is a new one: turn the button off while a call is open.
- **A base answers a few calls at the same moment.** A page's call beyond those waits for its turn, up to 25 seconds, and so does one made while the base is being published; then it says to try again. So let one tool answer all that the opening screen shows, and open with that one read.
- **An approval rule can hold a change** ([When a Call Waits for Approval](#when-a-call-waits-for-approval)). Before it is sent, WayAI looks again at what the person may do. If they left the team, or the conversation has another end user by then, it is not sent, and the request and the page say so.
- **Not yet:** a file: a tool that takes one is refused.
- **A tool that deletes runs at once.** The host asks nobody, so the page does, in a [dialog](#controls-dialogs-and-icons).

**A page of an app** has four rules more:

- **The app reaches the base through an [organization connection](#an-apps-connections), which the push makes.** Name the connection and its preview base in [`app.yaml`](#connecting-an-app-to-a-postgres-base). Such a connection is for apps alone: a hub binds the base itself, with a connection of its own. One that a hub uses cannot be bound to a Postgres base.
- **One line serves the preview and production.** Write it from the day the app exists: a promotion asks for no new push of the base. An app deleted and made again is another app, whose pages have nothing until the base is pushed again. A line that matches no page is refused at the push, which lists the names you can write.
- **Publish the base first, then the app.** A promotion is refused, changing nothing, while production's base lacks a tool that a page uses, or has it with other arguments. A publish of the base that would take away a tool that a page of a published app uses is refused too.
- **A tool that waits for an approval is refused, not held.** An app has nobody to ask. When a hub that the app [declares](#apps) has an approval rule for the tool, each call of it from the app's pages is refused, and `wayai app diff` and `wayai app push` say so before. So is a change whose rule there names another base than the app's: a rule keeps its base when a connection moves. Remove it, or take its hub out of the hubs the app reads; on the app's own base the rule would refuse the calls too. A promotion takes the declared hubs as they are: a preview hub that production's app declares keeps its rules' force there. Only declared hubs are asked: a rule of any other hub does not stop an app, and one that declares no hub is stopped by none, which `wayai app diff` says too.

A refusal has `isError: true`, a text for the person, and sometimes a `structuredContent.code`:

| `code` | What it means | What to do |
|---|---|---|
| `CHANGE_UNKNOWN` | Nobody knows yet whether the change was made | Say so, keep what the person typed, and offer "Check". It makes **the same call with the same arguments**: WayAI then finds the first one, or makes it now, and never both. When the text says to look at the records first, show them, and the text: it says how to go on. After a reload of the page, read the records first |
| `WHICH_ROLE` | The person can do this in more than one role. `roles` lists them | Ask which, and make the call again with `_meta: { "wayai/as": "<role>" }`. Only a role of that list is taken, and a call that waits for an approval takes none |

After such a check the answer can be `{ "done": true, "note": … }`, without `data`: the change was made the first time, and what the tool answered then is not given again. Read the records.

```js
async function book(slot, role) {
  const result = await request('tools/call', { name: 'book_visit', arguments: { slot }, ...(role && { _meta: { 'wayai/as': role } }) });
  const said = result.structuredContent || {};
  if (said.code === 'WHICH_ROLE') return askRole(said.roles, (chosen) => book(slot, chosen));
  if (said.code === 'CHANGE_UNKNOWN') return offerCheck(result.content[0].text, () => book(slot, role));
  if (result.isError) return showError(result.content[0].text);
  if (said.data) return drawVisit(said.data);   // the changed row and the day's total, from the answer: no read
  loadVisits();   // `done: true` has no `data`: read again, with what is drawn left on screen
}
```

**After a save, draw what it answered instead of reading again.** So let a tool that changes a record answer with everything on the screen that it changes: the record as the page shows it, and each count and sum. Read again only when the answer does not hold all of that, and then everything on the screen that the save can change ([Live Refresh](#live-refresh)).

[Live Refresh](#live-refresh) works as for any base, with two differences: a change made in the database itself, outside WayAI, raises nothing, and nor does your page's own change once the page has read again through the same connection.

## Who Sees a Team Page

A team page is offered to everyone who may see the hub's conversations: an organization member or hub admin whose grant on the hub includes `conversation:read`, and each of the hub's team users. A page that sets `teams` is offered to the team users of those teams only; the grant holders still see it. Names are matched exactly as the teams are named when the page opens, so a team renamed or deleted after the push stops admitting its users until the manifest names it again, and a misspelled name admits no one: check it against `hub.yaml`'s teams. What the page does for them depends on whether they may write:

- **Everything the page declares:** a grant on the hub that includes `conversation:write`, or a team user on a page that sets `team_writes: true`.
- **Reads only:** everyone else. The platform runs only the tools that only read: on a Postgres base those without `-- changes`, on a knowledge base a file `list` or `get`. Any other tool, including one it cannot classify, is refused with nothing changed, as an `isError` result whose text says the person can view the page but not change data through it. Design the page so it still works for them: show the data, and expect its writes to be refused.

On web and in the mobile app, the page's top bar, drawn by WayAI outside the page, shows a reads-only viewer **View only**, and the page hears it as `wayai.viewerLevel: "read"` in the [host context](#what-every-page-gets): hide or disable its write controls then. The host itself refuses such a viewer's call to a tool it knows is not a read, without sending it, with the same kind of result: `isError: true`, a text for the viewer, no `structuredContent`. A call whose kind the host does not know (the platform could not read the kinds as the page opened) is sent, and the platform runs it only if it is a read. The platform refuses a write either way.

Anyone else does not see the page. The base records each write a page makes as made by **the person using it**, never by the page.

**Whose records.** Each call is for the person using the page alone: what their role in the base and their values let them reach, within the hub's values ([What a call may reach](bases/access.md#what-a-call-may-reach)).

**Creating a record for someone else** (a booking for a patient who phoned): the page passes the id of that person's record as an argument of the tool, found with a search tool of the base. A tool that registers somebody new makes the record of the end user of the conversation the page is open over ([A Page Over a Postgres Base](#a-page-over-a-postgres-base)).

## User Pages

A user page (`audience: users`) serves the hub's users: each person using it reaches only their own records and shared ones, through the hub's Base Toolset connections, as a customer-facing agent does. On a Postgres base it needs a line under `apps` with `serves` ([A Page Over a Postgres Base](#a-page-over-a-postgres-base)).

```yaml
# pages/my-results/page.yaml: for the athletes
title: My results
audience: users
show_in_conversation: true      # also in their conversation's menu; leave it out for Pages only
tools:                          # notify is always none
  - { connection: athlete-base, tool: list_my_results, notify: none }
```

**Who sees one.** The hub's **Hub Users**, signed in to the WayAI app: people given access to the hub (Hub → Users tab), and, on an account-mode hub (`support_model: account`), the end users it adds automatically the first time they write to it and the hub admits their contact. A Hub User whose entry is disabled sees none, and neither does one the hub has blocked (*Blocked people*, below). An end user added automatically is admitted to the hub's user pages, but the WayAI apps give them no way in yet: the hub is not in their app, so no conversation header offers them its pages, and they cannot send in the hub's in-app chat, which access on the Users tab gives. On web, a Hub User given access on the Users tab opens a user page from the header of their own conversation with the hub ([Where people open them](#pages)): its menu (**⋮**) lists, under **Pages**, the hub's user pages with `show_in_conversation: true`, in their `order`. In the mobile app they open it from that conversation's overflow menu (**⋮**), which lists the same pages. On web the navigation bar's **Apps** entry lists every user page they may open, tagged **User** beside any team pages, and opens one beside the list; the mobile app's **Apps** tab lists them under **User** beside any team pages, opening one in the full-screen sheet. A user never sees a team page there. Organization members, hub admins and team users do not see a user page unless they are also a Hub User of the hub; someone who is both sees the team pages from the Support nav, the user pages from their own conversation, and both, told apart, in the **Apps** entry and the mobile app's **Apps** tab.

**Whose records.** Each call is for the person using the page, signed in to WayAI. They reach the records whose links name them, for the words of `serves`, and `shared` tables: [people outside your staff](bases/people-outside.md). From a [knowledge base](bases/files.md) they read the file types marked `shared: true`. An id in the arguments changes nothing of who is asking.

**Blocked people.** The page is **not available to their account** when the hub has blocked them, whether the block names their account or any phone, email or Instagram id of the contact the organization's contact book links to their account (as the hub sees the book: its scope tags and environment), read again on every open and every call: the page's read and each call are refused with `PAGE_USER_UNAVAILABLE`, nothing is sent to the base, and on web and in the mobile app the page shows "This page is not available to your account." in place of the page. The list of user pages is refused too, so no conversation offers them one, and they are told nothing more than that. The same 403 answers the page's read and each call when the book links several contacts to their account, or one outside the hub's scope tags or environment, since the hub can't tell whether it blocked that contact. Unblocking gives the pages back from their next open or call; a contact awaiting approval keeps them. A block does not touch team pages.

**Which toolsets it may declare.** A Postgres base's, and a knowledge base's that only reads: one with a file `put` or `delete` is refused, at the push, at a publish, before every call, and when a change of the connection would bring one in ([Base Toolset](connections.md#base-toolset)).

**What a user can do.**

- **Reads only, by default.** The platform runs only the tools that only read, as for a team page's read-only viewer ([Who Sees a Team Page](#who-sees-a-team-page)); any other tool is refused with nothing changed.
- **Writes, only with `user_writes: true`,** and only what the person's role in the base may change. A tool that `starts` a record makes the person's own, without the page knowing their id. A `shared` table that this role may change is changed for everybody: give no such tool to a user page.
- The page's top bar shows **View only**, and the host context carries `wayai.viewerLevel: "read"`, on a page without `user_writes: true`; with it, `write`.
- The base records each write a user page makes as made by the page itself, labelled with its title, never by the person using it, for the person the call is for.

**Why writes are opt-in.** Without a page, a user's writes go through the agent and its instructions. A page with `user_writes: true` lets the user call each write tool it declares directly, with any arguments the tool's schema accepts, whatever the page's own code does: the person using a page can send any call the page could. Set it only for changes you would let a user make on their own, such as an athlete correcting their own race times.

**Don't let a tool tell what is not theirs.** A tool that answers "this number is taken" tells a person that somebody else's record holds it. Make ids random, and let a refusal say no more than the person may know.

**Live refresh.** A user page never hears another user's activity. Its `wayai.refresh` rises when the person comes back to the page: on web, when the app's browser tab is shown again after it was hidden; in the mobile app, when the app comes back from the background, or the conversation's screen is shown again with the page open ([Live Refresh](#live-refresh)). Read again then, and after the page's own writes.

**Limits.** Each person may make 30 calls a minute through one user page, and a hub's user pages together make at most 200 requests a minute to its bases, on top of the limits every page shares ([Limits](#limits)). A call past any of them gets `RATE_LIMIT_EXCEEDED` with `retry_after_seconds`.

## Page Cards

An agent can send the person it is talking to a **page card**: a message in the conversation that opens one of the hub's pages, with params, such as the coaches' `results` page opened on one athlete (`{ athlete: "giovanna-izzo" }`). It sends one with the native tool `open_page` ([agents/native-tools.md](agents/native-tools.md#open_page)), which a pilot or pilot specialist may hold:

```yaml
# agents/pilot.yaml
tools:
  native:
    - open_page
```

**Which pages the agent is offered.** Only those the conversation's person can open where they read the card. Called with no `page`, the tool lists them, with each one's audience (`team` or `users`), title, description and `params` schema, and sends nothing; called with a `page`, it checks again before it sends, so a page deleted, or a person who lost access, since the listing gets no card.

- **The hub's team pages, on any channel,** when the person's WayAI account holds a team user or hub admin entry on the hub (a team user only those with no `teams`, or naming one of their teams). Not to a person whose access to the hub comes only from an organization grant.
- **In the WayAI app** (a conversation on the app), also the hub's user pages, when the person may open them ([User Pages](#user-pages)): a Hub User the hub has not blocked, whose account the contact book links to no contact or to one the hub sees. Their account must hold its Hub User entry itself: an invitation they have not accepted yet, which opens the pages to them from the app, is not enough for a card. A team member chatting with the hub in the app is offered its team pages too, and its user pages when they are also a Hub User.
- **On any other channel** (WhatsApp, Instagram, Telegram, email, the API): the team pages only, and the card reaches the person as a link. An end user there has no WayAI sign-in, so no card is offered to them.
- **Nobody else:** a conversation with no person, an eval run, and a Copilot or background agent's turn, whose output is for the team.

**Params.** The card keeps only the params the page's `params` schema declares and accepts when it is sent, and the tool's answer lists those it dropped (`dropped_params`). Opening a card checks them again against the page's schema at that moment, so a card older than the page's latest manifest opens with what that manifest accepts. A card whose page was deleted since, or that the person viewing it may not open, shows **Page not available**.

**What each surface shows.** On web and in the mobile app, the card: the page's title, at most 3 lines of its description, and **Open**. A user page's card opens it over the conversation as its header does, for the person in their own conversation. A team page's card opens it over the support conversation for the team; in a team member's own conversation, it opens where the web's **Apps** entry and the mobile app's **Apps** tab open a team page, as its link does, never over that conversation. Everywhere else, and in older app versions, the card is its fallback text (a team page's card sent in the app shows its link in app versions released before it):

- **a team page:** its title and a link to the page with the card's params; a link too long for a message goes without them, and the page opens with none. On a phone with the mobile app 1.1.3 or later (iPhone or Android), the link opens the page in the app, in its full-screen sheet over the **Apps** tab. Anywhere else it opens on web in the **Apps** entry, beside its list; on an iPhone with app 1.1.1 or 1.1.2, in an in-app browser, where the person signs in;
- **a user page:** its title and "Open this in the latest version of the WayAI app."

The fallback goes out as any message of the agent's does on the conversation's channel: on WhatsApp and Instagram only within 24 hours of the person's last message; an email conversation stores the card without sending it. Later in the conversation the agent reads its card back as that fallback text, so also tell the person in your reply what the page is for.

## Push, Pull, Diff and Publish

- **The `pages/` folder is the desired set, when it exists.** A hub folder with a `pages/` folder sends every page in it. If `pages/` is empty, push deletes every page.
- **Without a `pages/` folder, push leaves the hub's pages as they are.** So a folder an older CLI wrote never deletes a page. To delete one page, delete its folder.
- **Pull** writes each page's folder whenever the hub has pages, removes the folders of deleted pages, and removes `pages/` once the hub has none. `page.yaml` comes back with its defaults left out.
- **Diff** shows pages under **Pages:**: `+ <slug>` added, `- <slug>` deleted, and `~ <slug>: <fields>` changed, where `html` in the field list means the HTML changed. Every push-time refusal above prints with push's other warnings, and the push writes none of the refused pages. A page the push leaves in place keeps every connection it names from being deleted by that push.
- **Publish** copies the preview's pages to production, by slug. The publish summary lists added, updated and removed pages under **Pages**. Every publish that syncs a change checks every page again against **production's own** connections and synced tool lists, the pages it does not change included, and a page production refuses fails the publish, naming its issues. A publish with nothing to sync (`Production is already up to date`) checks nothing.
- **A connection not bound yet is checked only partly when a page is copied.** A toolset connection's binding never travels with a copy. So on a first publish, a new preview or a CI branch preview, each toolset connection arrives unbound, and its pages are still copied. Only the checks that need the binding wait: on a user page whether the toolset only reads files ([User Pages](#user-pages)), and signed file URLs on both. The page calls nothing through that connection until it [is bound](connections.md#base-toolset), which a publish does by itself on a Postgres base. The first publish that syncs a change after production is bound checks the page fully; binding it alone is no change to publish.
- **Push and diff say where each page appears**, by the rule in [Where people open them](#pages): a page with `show_in_conversation: true` appears in the conversation menu and in Pages (the web's **Apps** entry and the mobile app's **Apps** tab); any other page in Pages only. They print one line for each page they carry, under **Where pages appear**, for example `page "results": conversation menu and Pages, for team members` or `page "team-board": Pages only, for team members`. The line is information: it never stops a push. `wayai page check` prints the same line as **Appears in**, and `wayai page new` prints it for the page it writes.
- **The publish list names the external sites.** When a page gains a site in [`link_hosts`](#opening-an-external-link), or a site gains `allow_query`, the list a person confirms before publishing names the page and the site, for a hub and for an [app](#apps), in the CLI and in the app.
- **Design warnings never stop a push.** Push and diff also print a warning for each design rule a page breaks, in the same block, marked `(design)`: [The Design Warnings](#the-design-warnings).
- **A push checks only the pages it writes.** Pushing a page the hub already holds unchanged checks nothing, so a CI branch preview takes back its own pages. Pushing a changed or new page is held to every rule, so a preview's connection to a knowledge base must be bound before you push a page that calls it; one to a Postgres base [binds in the same push](connections.md#base-toolset).

## Checking a Page

```bash
wayai push
wayai page check results            # the page the preview holds, run as you
wayai page check results --json     # the same report, for a script or an agent
wayai page check results --images   # also images of the page, to look at what you wrote
wayai page check orders --external  # also call the page's MCP Server read tools, on the live system
```

`wayai page check <slug>` runs the page your preview hub holds, signed in as you, in a headless browser on your machine, inside the same pages shell and under the same sandbox as the WayAI app, and prints:

- **Appears in:** where the page appears ([Push, Pull, Diff and Publish](#push-pull-diff-and-publish)).
- **Shell** and **Page:** whether the shell loaded, and whether the page initialized: it sent `ui/initialize`, then `ui/notifications/initialized`.
- **Errors:** what the page itself raised: uncaught script errors, anything the sandbox's content policy blocked (a `fetch`, an image from the Internet), `console.error` lines, and each library that did not load, by name (marked `library`: cdnjs unreachable or answering an error, or a name the sandbox does not admit). Lines marked **Shell note** come from the shell around the page, never from your page, and fail nothing.
- **Tool calls:** each call the page made, by tool, with its outcome: `ok`, `tool error` (the tool answered an error), `refused` (the bridge refused the call, with its reason: the page was pushed again since it opened, a tool not in `page.yaml`, arguments its schema refuses, a rate limit), `failed` (no answer), or `not sent`.
- **Refused:** each other request the host refused (`ui/message`, `ui/update-model-context`, …), with why. A `ui/open-link` is always here: a check opens nothing, and no person clicks in it. On a page that declares `link_hosts` the reason says whether the address itself would be refused in the app ([Opening an External Link](#opening-an-external-link)).
- **Warnings:** values written into markup, and nested frames or WebRTC, as push warns about them ([The Design Warnings](#the-design-warnings)), read from the HTML the preview holds. Listed only when there are some; they fail nothing.

A check reads no base's file, saves nothing and opens nothing: `wayai/read-image` is answered with a transparent 1×1 PNG, read from nowhere, a file on a record too, by any short name, every save (`wayai/save-file`, `ui/download-file`) as saved, written nowhere, and `wayai/open-file` as opened, though no one clicked: in the app it needs the person's click ([Opening a Base's PDF](#opening-a-bases-pdf)).

It exits 1 unless the page initialized, raised no error, and every call it sent answered `ok`. It ends once the page initialized and has been quiet for a moment, or after `--timeout` seconds (20 by default).

- **What it sends.** By default only calls to tools the toolset classifies as reads go through the bridge, runs of the page's [programs](#running-a-program) (each billed as in the app), and calls to a tool `page.yaml` does not declare, which the bridge refuses before any tool runs (the check fails, as the page would in the app); any other call is answered as not sent, and reported. `--writes` sends writes too, as you, to the preview's bases. A call that the host would confirm as a delete is never sent. A Postgres base's tool that deletes is a write here, so `--writes` sends it.
- **[MCP Server tools](#mcp-server-tools) (`--external`).** Without `--external`, no call to one is sent. A preview hub has its own bases but no copy of another system, so with it each call reaches **the live system**, as you, on the hub's (or the app's) connection: the tools declared `read`, and with `--writes` too those declared `write` or with no `kind`. A `delete` is never sent, and the platform refuses one from the CLI anyway. You need the write level on the page, as in the app. With `--images`, the dark-theme run repeats those reads and sends no write.
- **What it fetches.** Each file the page loads from a listed library's cdnjs directory, on your machine, as the app does on a viewer's: the request carries the file's URL and no WayAI sign-in. Nothing else the page asks for leaves your machine.
- **What it runs.** The page and its tools as the preview holds them, with your own access, in light theme, in English (`--locale pt` or `--locale es` for another) and with no params (`--params '{"meet":"m1"}'` opens it with params, as a link to the page carries them; a key or value your `params` schema does not accept is refused, as the app would drop it). The page's frame is the size the web app gives a page beside the list of pages, 916×660 in a 1280×720 window, and the page is told that size and no safe-area insets, as on web. When the `index.html` in your folder differs from the one the preview holds, it says so: push first.
- **Images (`--images`).** The check also writes a PNG of the page's frame at each size the web app gives a page: beside the list of pages (916×660), with the list hidden (1216×660) and a phone's (390×784, a 390×844 portrait window under the page's bar). They are taken in the same run: the frame is resized, the page is told its new size as on web, and each image is taken once the page has settled again. Then the check runs the page once more in the dark theme for the same three images; that run sends no write, even with `--writes`, so with `--writes` it shows what the first run wrote.
  - **What an image shows.** The page's frame only. In the app the host draws around it: the page's title and hub in a bar above it, with its close or its back to **Apps**, and on web the navigation rail and the list of pages beside it. Do not draw them again in the page.
  - **The phone's width** is the web host narrowed, not the mobile app: no touch pointer, and no safe-area insets.
  - **Where they go.** Into a new folder in your system's temporary folder, or inside the folder `--images-dir <folder>` names (which implies `--images`; it may not be inside the hub folder). The report lists each file, `--json` under `images` (`file`, `theme`, `frame`, `width`, `height`), and the dark run's findings under `otherTheme`. An image holds the preview's records as you can see them: it stays on your machine, and nothing is uploaded; treat it as you would the data.
  - **What it costs.** A check spends your budget on the page (60 calls a minute on a team page, 30 on a user page, and 150 across the hub's pages): one unit per toolset connection the page's tools use for reading the page, then one per call the page makes. With `--images` the dark run repeats the page's opening reads, and a page that reads again when it hears a new size reads again at each of the two later sizes in each run. A refused call fails the check. `--timeout` applies to opening the page and again to each later size.
  - The check exits 1 when either run fails, and says which.
- **Sign-in.** It needs your **browser sign-in** (`wayai login`). An API token (`wayai login --token`, or `WAYAI_TOKEN` in the shell) is refused, so it does not run from CI; when `WAYAI_TOKEN` is set it is sent instead of your sign-in: unset it first.
- **Which pages.** Team pages you can open. A user page opens only for the hub's Hub Users, so it is reported as not offered to you unless you are one. It refuses a production mirror's folder and a hub folder never pushed.
- **A browser.** It uses the headless browser Playwright installs (the error names the exact `npx playwright-core@<version> install chromium-headless-shell` command) or Google Chrome.
- **An app's page.** `wayai page check <slug> --app <folder>` runs a page of one of the organization's [apps](#apps) instead, as its preview holds it, with everything above unchanged; `--app` takes the app's folder or the id its `app.yaml` holds, and is refused together with `--hub`. It runs at your own level: for an owner or admin of the organization that is always the write level, so the check passes the same with or without `team_writes`, and only a member of the team shows what the page lets them do. The note about a different `index.html` compares the app folder's, and names `wayai app push`.

## Apps

An **app** is a group of up to 20 pages that belongs to the organization rather than to a hub, opened together by the organization's teams. Each app has a **preview** side, where its pages are written and checked, and a **production** side, which a promotion updates.

**Who does what, and where.**
- **In the web app** (Settings › Apps), an owner or admin of the organization chooses the hubs whose conversation and agent figures an app reads, adds the [organization connections](#an-apps-connections) its pages call, chooses which organization teams open each side, sets its access values, and deletes it. The CLI writes none of these, except a connection to a [Postgres base](#connecting-an-app-to-a-postgres-base). They can also create, rename and promote an app there.
- **With the CLI**, you create it (`wayai app create`), write its pages (`wayai app pull`, edit, `wayai app push`, then `wayai page check <slug> --app <folder>`), and publish it (`wayai app publish`), which promotes the preview to production. A push reaches the preview only. [Publish only with the person's OK](#publishing-an-app).
- **Who opens it:** the organization's owners and admins, and the members of the organization teams the side admits. On web they open it from the navigation bar's **Apps** entry: it lists the apps each person may open under their organization, each page opening beside the list at `/pages/org/<org_id>/<app_id>/<slug>`; `/pages/org/<org_id>/<app_id>` opens the app's only page, or shows its pages in the list. An app with no page yet is listed only to people who may build it. The organization's owners and admins have **Manage apps in Settings**, an icon beside the organization's name (at the top of the list when no name shows). In Settings › Apps, each page listed under a side is a link to it on that side. An app's page takes [params](#the-manifest) and opens other pages of its own app on its own side, on web and in the mobile app ([Linking to Another Page](#linking-to-another-page)). One open there is not refreshed when the app changes. In the mobile app the **Apps** tab lists the same apps and opens an app's page in a full-screen sheet over the tab, as on web; it has no **Manage apps in Settings**, and a link to `/pages/org/...` opens on web, never in the app. `wayai page check --app` runs them from the CLI.

**The folder.** One folder per app under the organization's folder:

```
org/apps/<app-folder>/
├── app.yaml               # which app, written by `wayai app pull`, and its connections to Postgres bases
└── pages/
    └── overview/
        ├── page.yaml
        └── index.html
```

- **`app.yaml`** holds `app_id` (the preview side's id), and, as the last pull read them, `name`, `production_app_id` and `declared_hub_ids` (the hubs it reads). You write one field, `connections` ([below](#connecting-an-app-to-a-postgres-base)), and a pull keeps it. A push sends `pages/` and `connections`: `wayai app rename` changes the name, Settings › Apps the hubs.
- **The `pages/` folder is the app's whole list.** A push sends every page folder in it, so removing a page's folder deletes that page, and an app folder with no `pages/` (or an empty one) deletes every page. Each page folder follows a hub's rules ([Folder Layout](#folder-layout)): both files, the folder named by the slug, your other files left alone.
- **A first pull names the folder after the app** (`Finance dashboards` → `finance-dashboards`), and refuses when a folder of that name holds anything else. Rename the folder freely afterwards: `app.yaml` names the app.
- **What the files can't say about an app and its pages** (who it is for, rules its pages keep) goes in an `AGENTS.md` beside `app.yaml`, written after the first pull: see [Workspace Memory](../SKILL.md#workspace-memory). A push sends none of it.

**The commands.** Each reads the organization this repo is scoped to (`wayai init`).

```bash
wayai app list                         # the apps, both sides' ids, and the folder holding each
wayai app create "Finance dashboards"  # both sides, empty; prints what a person still sets, with the link
wayai app pull "Finance dashboards"    # first pull: by name or either side's id
wayai app diff finance-dashboards      # what a push would change
wayai app push finance-dashboards      # asks first; -y skips the question
wayai page check overview --app finance-dashboards
wayai app status finance-dashboards    # both sides, and what a publish would change or be refused for
wayai app publish finance-dashboards   # shows the list, then asks
```

- **`create`** run again with the same name answers the app you already made, never a second one. `wayai app rename <app> "<new name>"` renames both sides; the folder keeps its name.
- **`status`** changes nothing. It shows each side's pages, the teams that open it, its organization connections by name and the hubs it reads; never an address, a credential or a person's email.

- **`diff` and `push`** take the folder or the app's id; with none, the folder you are in, or the only app folder. The platform decides what changes: pages created (`+`), changed (`~`, with the fields, `html` among them) and deleted (`-`), and each page it refuses (`!`), which a push writes none of, keeping the page the app holds. A `(warning)` line stops nothing: it is about a site in [`link_hosts`](#opening-an-external-link), or about a tool of a Postgres base that an [approval rule](#a-page-over-a-postgres-base) makes every call of refused, or that none stops, or that the base does not have yet. A connection of `app.yaml` is listed when the push makes it (`+`) or cannot (`! not connected`, with the reason). A push with refusals or failures exits 1.
- **`pull`** writes the preview's pages, removing `page.yaml` and `index.html` of a page the app no longer holds. When the folder's pages differ from the preview's, it lists the differences and asks first; `-y` skips the question.
- **Access.** `list`, `pull` and `diff` take read access to the organization, the others its write access. `create`, `push` and `publish` ask a sign-in for a two-step code (`wayai 2fa verify`) when you or the organization turned two-step verification on. Your browser sign-in or an API token with those grants works, but `create`, `rename` and `wayai page check --app` take your browser sign-in only, and a token's `status` and `publish` name teams and hubs by id and show no organization connections.

**What an app's page may hold.** Everything a hub's team page may, with these differences; a push refuses a page that breaks one, naming why:

- **Always a team page.** `audience` is `team`. Who opens it is the app's, never the page's: `teams` is refused, and so are `show_in_conversation` and `allow_messages`, since an app's page opens in no conversation.
- **Its tools come from the organization's connections.** A page's `tools:` may name a Base Toolset or [MCP Server](#mcp-server-tools) connection [the app references](#an-apps-connections) and a tool it holds.
- **Who may change data from it:** the organization's owners and admins always; the members of the organization teams that open the app, on a page that sets `team_writes: true`. On any other page a team's member reads only: it opens **View only** (`wayai.viewerLevel: "read"`), its Base Toolset reads run and its `credential: viewer` tools declared `read`, and every other write, and every other MCP Server tool, is refused ([Who Sees a Team Page](#who-sees-a-team-page)).
- **A record created for someone else** (a booking for a patient) names its people itself, as on [a hub's team page](#who-sees-a-team-page); where that takes `$person`, it is the viewer's own, never the app's.
- **What `team_writes: true` opens** to every member of those teams, on that page alone:
  - **The page's tools that change data.** The base still decides what this person may change, by their role and values. It records each write as made by the person.
  - **Its [MCP Server tools](#mcp-server-tools)** on `credential: hub`, the ones declared `read` too. They act with the organization's credential, and access values never reach the other system: every member can do there whatever the tool does. A `credential: viewer` tool acts with each member's own account instead, so the system decides what they may do there; its tools not declared `read` are opened to them the same way.

  It reaches production only by a promotion, never by a push. `wayai app diff` lists it among a page's changed fields. In Settings › Apps such a page is marked **Teams can change data**, and before a promotion is confirmed, **Promote** lists the pages it opens to the teams' changes, those it closes, and the teams that open production, as `wayai app publish` does. A team added to production later can change data through the pages already marked there too.
- **Which records a viewer reaches:** what their organization teams' roles in the base give, within the app's own access values and the viewer's ([who sets each layer](bases/access.md#who-sets-each-layer), [what a call may reach](bases/access.md#what-a-call-may-reach)). An app with no values reaches nothing in a table that a dimension limits.
- **Live refresh, as a hub's team page.** Its `wayai.refresh` rises when a base its Base Toolset connections reach changes ([Live Refresh](#live-refresh)). An app's MCP Server tools raise nothing: read again after the page's own writes, and when the viewer asks.

### Publishing an App

`wayai app publish` first prints what production would change, and which pages let the production teams' members edit records or use an external system's tools: those this publish opens to them (`NEW`), those whose tools it changes, and those open already. It can open the organization's data to a whole team, so **the person decides, never you**:

1. Run `wayai app publish <folder>`. With no terminal it publishes nothing: it prints the list and the exact command to run once a person agrees.
2. Tell the person, in their words, what changes, which external sites its pages gain ([Opening an External Link](#opening-an-external-link)), which pages the teams will be able to edit or use an external system through, which teams those are, and which of it is new. Ask for their OK.
3. Once they give it, run the printed command. The digest stands for that list: if the app changed meanwhile, nothing is published and the new list is printed. Go back to step 2 with it; never publish a list they have not seen.

A line starting with `!` is something a publish would be refused for now: fix it, or hand it over when it is a connection, a team or a hub.

### Connecting an App to a Postgres Base

Name the connection and the preview base in `app.yaml`, and use that name as `connection:` in each page:

```yaml
connections:
  - name: Clinic            # the name that page.yaml uses
    base: clinic--dev       # the preview base's id
```

Then push twice, and it works:

1. **The app first:** `wayai app push`. It makes the organization's connection, binds it to the preview base, gives it to the app and reads the base's tools. A page whose tool the base does not have yet is kept, with a warning.
2. **Then the base:** `wayai push bases/<base>`, whose `access.yaml` names the page, as `app/page`. Nobody reaches a record before that. Its push gives the app the new tools.

If you push the base first, it is refused, because it names a page that is not there yet. Push the app, then the base again.

- **Production** is connected by `wayai app publish` (or **Promote** in the web app), to the production base that the preview came from. Publish the base first. The list says `+ connects "Clinic" to production base "clinic"`, and how many other apps use that connection.
- **Who:** an owner or admin of the organization, signed in themselves. An API token or publishing from GitHub connects nothing, and its push refuses the pages that need the connection, until such a person has pushed the app once. After that a token pushes pages as before.
- **Only what is empty is filled.** A push never moves a connection that is bound to another base, and takes none that a hub uses: give it another name. Somebody who revokes a binding ends it: no push makes it again, the push says so, and an owner or admin binds it again in Settings → Organization → Connections. A connection you take out of `app.yaml` stays until it is taken off the app in Settings › Apps; do both, or the next push gives it back.
- **Later changes of the base.** Each `wayai push` of the preview base reads the connection's tools again, for every app that uses it. While a production app uses the connection, a tool that was removed, or that takes other arguments now, stays as it was, and the push names it. To take such a change for every app, publish the base, run the `wayai sync-mcp --org-connection <id>` that the push prints, then publish the app.

### An App's Connections

An app holds no connection of its own: it references connections the organization holds (Settings → Organization → Connections), and gets the organization's copy of each.

- **Who adds one, and where.** An owner or admin of the organization, in the web app, with two-step verification where the organization asks for it: `https://app.wayai.pro/settings/organizations/<org_id>/apps/<app_id>`, **Connections**. It shows what the preview and production each use, adds and removes on the preview only, and says what a connection still needs before a page can call it. Removing one names the preview's pages that call it, whose calls then stop. `wayai app status` names an app's connections; the CLI adds only one to a [Postgres base](#connecting-an-app-to-a-postgres-base).
- **What is refused.** A connection whose environment, or whose credential's, does not match the side's: a `production` one is refused on the preview. Tags are not checked: an app has none.
- **Promotion carries the references.** Production takes the preview's, and each Base Toolset connection reaches the base bound for production there. A promotion is refused, changing no page, while a reference it would add is for preview only, its copy has not reached production (promote again) or does not fit beside those production holds, or a page names a connection the preview no longer references. A reference the preview no longer has leaves production once the pages are promoted.
- **Before a page can call one.** An owner or admin binds the Base Toolset connection to a base for each environment and syncs its tools (Settings → Organization → Connections); the app's push and publish do both for a Postgres base. An MCP Server connection has its credential set, or its sign-in made, and its tools synced there. Until a connection's tools are synced, a push refuses a page that names one. On a Postgres base it keeps the page instead, with a warning, and each call is refused until the connection has the tool.
- **An MCP Server connection's sign-in renews when an app's page uses it**, and after its server refuses it, never on a schedule. One that only apps reference, and no page calls for longer than its server keeps it alive, can lapse: an owner or admin then [signs the connection in again](connections.md#referencing-an-organization-connection). When the server refuses a call, the page shows the error, and the connection's page in Settings → Organization → Connections shows an alert saying what to do, to the organization's owners and admins; no email is sent. The alert goes once the connection is signed in to again or its credential is rotated, and otherwise a day after the last refused call, even when the sign-in renewed itself after that call. A hub's Status & Notices lists it too only when the hub's own connection links the same organization credential.

### Moving a Hub's Page to an App

Nothing moves a page by itself: you copy its files into an app's folder, change what an app does differently, and delete the hub's page last. Go in this order, and check each step before the next: a person gives the app its teams and connections in the web app, and decides when it is published. Replace `<org_id>` with the organization's id, and `<app_id>` with the preview id `wayai app list` prints.

1. **Decide whether the page fits an app** (you). Read its `page.yaml` and `index.html`. Keep it in the hub when it:
   - is a user page (`audience: users`);
   - needs the conversation: `allow_messages`, `notify: summary`, a page card (`open_page` on an agent), or a tool that registers the conversation's end user ([A Page Over a Postgres Base](#a-page-over-a-postgres-base));
   - must open a page that stays in the hub: an app's page opens only pages of its own app ([Linking to Another Page](#linking-to-another-page)).

   A page that uses `wayai.refresh` fits as it is: an app's page hears it too. *Check:* tell the person who loses what: the hub's own admins and team users open the app only through an organization team, and then change data, or use an MCP Server tool, only when the page sets `team_writes: true`.
2. **Have the organization hold the connection** (an owner or admin; you hand over the link). Skip this for a Postgres base: the push of step 7 [connects it](#connecting-an-app-to-a-postgres-base), from a connection name of its own in `app.yaml`. For each `connection:` in `page.yaml`: if its entry in `hub.yaml` has an `org_connection_id`, the organization already holds it. Otherwise they create it at `https://app.wayai.pro/settings/organizations/<org_id>/connections`: a Base Toolset bound to the base's toolset for preview and for production, or an MCP Server with its credential or sign-in; then **Sync tools** (a Base Toolset's, also `wayai sync-mcp --org-connection <id>`, by the same admin). After a base push changes the toolset, sync it again: `wayai push` of the base names each one behind it. Its environment, and its credential's, must be both, or the app cannot use it on both sides. *Check:* its page shows both bindings (or the sign-in) and lists every tool `page.yaml` names, turned on.
3. **Find or create the organization team** (an owner or admin). The CLI cannot read organization teams: ask them to open `https://app.wayai.pro/settings/organizations/<org_id>/teams` and say whether one holds the right people. If none does, they create it there and add each person by email. When the base has access dimensions, they also set each person's **Access values** on the team: without them, someone who is not a member of the organization sees none of the records those dimensions scope, and with **read** values alone changes none, and values on a hub's own team do not carry over. An organization member's own values apply instead. A team is for production hubs only unless they choose **Production and preview hubs**, and only such a team can open an app's preview. *Check:* they read you the team's name and members. One marked **Invited** has not accepted the invitation WayAI emailed them: no app or hub admits them until they sign up or sign in with that address, which lets them in wherever the team already is. An invitation lasts 30 days: past that, remove the address from the team and add it again.
4. **Create the app** (you): `wayai app create "<name>"`, which prints its page's link. An app may already exist: one holds up to 20 pages. **Then have it filled in** (an owner or admin), on that page: under **Connections**, add each connection of step 2 to the preview; under **Who opens it**, add the team to the preview and to production, each on its own; under **Hubs it reads**, choose the hubs if the page shows conversation or agent figures; and set **Access values** when the base has access dimensions. *Check:* `wayai app status "<name>"` names the connections, the teams on both sides and the hubs, and they say **Connections** shows nothing missing beside any of them.
5. **Pull it** (you): `wayai app pull "<app name>"`. *Check:* `org/apps/<app-folder>/app.yaml` exists.
6. **Copy the page and adjust it** (you). Copy `hubs/<hub-folder>/pages/<slug>/` to `org/apps/<app-folder>/pages/<slug>/`, leaving the hub's in place.
   - In `page.yaml`: delete `teams`, `show_in_conversation` and `allow_messages`; keep `team_writes: true` only if everyone on the teams that open the app is to change data through the page, or use its MCP Server tools ([what it opens](#apps)); and set each `connection:` to the organization connection's name.
   - In `index.html`: take out links to pages outside the app and text put in the message box; and hide write controls when `wayai.viewerLevel` is `read`, which the team's members get unless the page sets `team_writes: true`.

   *Check:* `wayai app diff <app-folder>` lists `+ page <slug>` and no `!` line. A `!` line about a connection or a tool sends you back to step 2 or 4.
7. **Push and run it** (you): `wayai app push <app-folder>`, then `wayai page check <slug> --app <app-folder>` (add `--images` to look at it). *Check:* the report passes. It runs as you, so also have someone from the team open the preview: they see the records they should, **View only** unless the page sets `team_writes: true`; when it does, have them save a change and try one outside their values. Records missing for them and not for you are their access values (step 3); missing for everyone, the app's (step 4). Preview reads the base bound for preview.
8. **Publish** (you, with an owner's or admin's OK on the list): `wayai app publish <app-folder>`, as [Publishing an App](#publishing-an-app) says. It carries the pages, the hubs it reads and the connections, never the teams. *Check:* someone from the team opens `https://app.wayai.pro/pages/org/<org_id>/<production_app_id>/<slug>` and confirms the production records (`wayai app list` prints the production id). Until then, go no further.
9. **Retire the hub's page** (you), once that person has confirmed. Look first for what still points at it: an agent's `open_page`, another page's `wayai/open-page`, saved links, which do not follow the page. Delete `hubs/<hub-folder>/pages/<slug>/`, keeping the `pages/` folder even when it is now empty (a hub folder without one deletes no page), then `wayai diff`, `wayai push` and `wayai publish`. *Check:* `wayai diff` lists `- <slug>` under **Pages:** and nothing else you did not mean, and the publish summary lists the page as removed. Remove the hub's own connection only when nothing else in the hub uses it.

## Writing a Page as an MCP Apps View

A page talks to its host by JSON-RPC 2.0 messages posted to its parent window, as any MCP Apps view does. Inlining the MCP Apps SDK is the easiest way: it speaks the protocol for you. You can also post the messages yourself, as the example below does.

**What a page may send:**

| Message | Kind | What it does |
|---------|------|--------------|
| `ui/initialize` | request | The first message. Its answer carries the host context: the page's params among it |
| `ui/notifications/initialized` | notification | Sent once the page has its answer to `ui/initialize` |
| `tools/call` | request | `{ name, arguments }`: calls one of the manifest's tools by the name the page calls it: its `alias` when the entry states one, else its tool name. The answer is the tool's result: `content`, and `isError` when the tool refused |
| `tools/list` | request | Answered with `{ tools: [{ name, inputSchema }] }`, the input schema of the manifest's tools, on a user page its read tools only ([Reading a Tool's Input Schema](#reading-a-tools-input-schema)) |
| `ui/message` | request | `{ role: "user", content: [{ type: "text", text }] }`: puts the text in the person's own message box, never sends it, on a page whose manifest sets `allow_messages: true` opened from a conversation ([Putting Text in the Person's Message Box](#putting-text-in-the-persons-message-box)). Answered empty |
| `wayai/open-page` | request | `{ page, params, hub }`: opens another page of the same hub or app, on web and in the mobile app, or with `hub`, from a hub's team page, a team page of another hub of the organization, on web ([Linking to Another Page](#linking-to-another-page)). Answered empty, then the page closes |
| `wayai/replace-params` | request | `{ params }`: keeps the page's own params (on web, in the URL), the page still running, on web and in the mobile app ([Linking to Another Page](#linking-to-another-page)). Answered empty |
| `wayai/push-params` | request | `{ params }`: gives the page new params as one step that Back undoes, the page still running, on web and in the mobile app, on the person's click ([Adding a Step to Back](#adding-a-step-to-back)). Answered empty |
| `ui/download-file` | request | `{ contents: [{ type: "resource", resource: { uri, mimeType, text \| blob } }] }`: hands the person one CSV, plain-text, PDF, xlsx or docx file the page holds, once they confirm it, on web and in the mobile app ([Saving a File for the Person](#saving-a-file-for-the-person)). Answered empty |
| `wayai/print` | request | `{ html }`: prints a copy of the page's view, on web ([Printing the Page's View](#printing-the-pages-view)). Answered empty |
| `wayai/get-state` | request | `{}`: reads the page's own state for the person on this device, on web and in the mobile app ([Keeping the Page's State for the Person](#keeping-the-pages-state-for-the-person)). Answered `{ value }`, a string or `null` |
| `wayai/set-state` | request | `{ value }`: keeps a string as the page's state for the person on this device, `null` removing it ([Keeping the Page's State for the Person](#keeping-the-pages-state-for-the-person)). Answered empty |
| `wayai/save-file` | request | `{ tool, path, name? }`: hands the person a PDF or an image a base holds, read through a file `get` tool the manifest declares, once they confirm it, on web and in the mobile app ([Saving a Base's File for the Person](#saving-a-bases-file-for-the-person)). Answered empty |
| `wayai/read-image` | request | `{ tool, path }`: reads an image a base holds, up to 5 MiB, through a file `get` tool the manifest declares, on web and in the mobile app ([Showing an Image From a File](#showing-an-image-from-a-file)). Answered `{ url, mimeType, size }`, `url` a `data:` URL |
| `wayai/open-file` | request | `{ tool, path }`: shows the person a PDF a base holds, in WayAI's own viewer or, on Android, in another app once they agree, read through a file `get` tool the manifest declares, on web and in the mobile app, on their click ([Opening a Base's PDF](#opening-a-bases-pdf)). Answered empty once it opens |
| The same three | request | `{ tool, file }`: the same of a file on a record of a Postgres base, by the short name that a call of the page was given; saving takes every type. On web ([Showing and Saving a File on a Record](#showing-and-saving-a-file-on-a-record)) |
| `wayai/pick-person` | request | `{ hint? }`: asks the person to choose one contact or end user in WayAI's own dialog, on web and in the mobile app, on a team page whose manifest sets `pickers: [persons]` ([Asking the Person to Choose Someone](#asking-the-person-to-choose-someone)). Answered `{ id, kind, displayName }` |
| `wayai/open-approval` | request | `{ approvalRequestId }`: shows the person an approval request's card, WayAI's own, over the page, on web, from a hub's team page, on their click ([When a Call Waits for Approval](#when-a-call-waits-for-approval)). Answered empty once it closes |
| `ui/open-link` | request | `{ url }`: asks the person, in WayAI's own dialog, to open an address on a site the manifest's `link_hosts` names, on web and in the mobile app, from a team page ([Opening an External Link](#opening-an-external-link)). Answered empty once they opened it |
| `ping` | request | Answered empty |
| `notifications/message` | notification | A log line |

**What the host refuses**, each with a JSON-RPC error: `ui/update-model-context` and `resources/read`, `ui/open-link` where it is not available ([Opening an External Link](#opening-an-external-link)), `ui/message` where it is not available ([Putting Text in the Person's Message Box](#putting-text-in-the-persons-message-box)), and `ui/download-file` where it is not available ([Saving a File for the Person](#saving-a-file-for-the-person)).

**What the host does not support:** display-mode requests, and the tool-input and tool-result notifications. No tool call opens the page: people open it from the hub, so a page never waits for a tool's input or result to start.

**Deletes are confirmed by the host.** On web and in the mobile app, when a page calls a tool the toolset classifies as a delete, or an [MCP Server tool](#mcp-server-tools) declared `kind: delete`, the host asks the viewer first, in a confirmation of its own drawn outside the page that names the page's title and the name the page called. The page cannot draw over it, restyle it or answer it. **A Postgres base's tool that deletes is not among them:** to WayAI it is a tool that writes, and it runs at once. So the page asks first, in a [dialog of its own](#controls-dialogs-and-icons).

- **Run** sends the call, and the page gets the tool's result as usual.
- **Cancel** (or dismissing the confirmation, or closing the page) sends nothing. The call is answered with a JSON-RPC error, code `-32000`, whose `data.code` is `TOOL_CALL_DECLINED`.
- **Close page** on the confirmation closes the page without running the call, since the confirmation covers the bar's own close or back.
- **No asking again at once.** For 3 seconds after the viewer cancels, every call of the page's that needs a confirmation is answered `TOOL_CALL_DECLINED` without asking. So never re-send a declined call: the viewer said no.
- **One confirmation at a time per page, of either kind.** Another call that needs one while it is open, or while the host asks the person to save a file ([Saving a File for the Person](#saving-a-file-for-the-person); in the mobile app, until that file's share sheet or folder picker closes) or shows them a PDF ([Opening a Base's PDF](#opening-a-bases-pdf)), is answered at once with the same error, `data.code` `CONFIRMATION_PENDING`, and nothing is asked or sent. Calls that need no confirmation go through meanwhile.
- **It is a guard for the person, not a permission.** Who may write is the platform's rule ([Who Sees a Team Page](#who-sees-a-team-page)), checked on every call. When the platform could not read the tools' kinds as the page opened, the host does not know which tools delete, so it confirms nothing and sends the call.

For a delete that the host confirms, a page may still confirm in its own UI, naming what will change ("Delete Ana's result?"); the viewer then confirms twice.

**Params** arrive in the host context as `wayai.params`. Read them from the `ui/initialize` answer, and ignore anything the schema in `params:` would not accept: links are written by people and agents. The host already drops from a page card's params what the page's current schema does not accept ([Page Cards](#page-cards)). A page keeps its view in the URL with `wayai/replace-params` ([Linking to Another Page](#linking-to-another-page)), and adds one Back returns from with `wayai/push-params` ([Adding a Step to Back](#adding-a-step-to-back)).

**A tool call can fail for reasons a page should show, not swallow:** the tool refused (`isError`), the viewer may no longer use the page, too many calls, or the page was updated since it opened (reload it).

On web and in the mobile app, a refusal of the call itself comes back as a tool result with `isError: true`, a text written for the viewer, and a `structuredContent.code`: `PAGE_REVISION_STALE` when the page was updated (the host also offers the viewer a reload), `RATE_LIMIT_EXCEEDED` with `retry_after_seconds` when the page called too often (the host answers every call inside that wait the same way, without sending it), `PAGE_USER_UNAVAILABLE` on a user page the hub does not open for the viewer's account (*Blocked people* in [User Pages](#user-pages); the host then shows that in place of the page), `APPROVAL_HELD` when the call waits for a person ([When a Call Waits for Approval](#when-a-call-waits-for-approval)), or the refusal's own code otherwise: for example `VALIDATION_ERROR` for arguments the tool's schema refuses, and `AUTHORIZATION_ERROR` or `NOT_FOUND`, whose causes, and what to show for each, are in [the refusal table](#loading-empty-and-error-states). A refusal by the tool itself, or by a connection that no longer reaches it, is `isError: true` with its text and no `structuredContent`. A call that fails on the network or with a server error gets a JSON-RPC error.

A minimal page, with no SDK:

```html
<!doctype html>
<html>
<head><meta charset="utf-8"><title>Results</title></head>
<body>
  <ul id="athletes"><li>Loading…</li></ul>
  <script>
    let nextId = 1;
    const pending = new Map();
    window.addEventListener('message', (event) => {
      if (event.source !== window.parent) return;
      const msg = event.data;
      if (msg && msg.jsonrpc === '2.0' && pending.has(msg.id)) {
        const { resolve, reject } = pending.get(msg.id);
        pending.delete(msg.id);
        msg.error ? reject(msg.error) : resolve(msg.result);
      }
    });
    function request(method, params) {
      const id = nextId++;
      return new Promise((resolve, reject) => {
        pending.set(id, { resolve, reject });
        window.parent.postMessage({ jsonrpc: '2.0', id, method, params }, '*');
      });
    }
    function notify(method, params) {
      window.parent.postMessage({ jsonrpc: '2.0', method, params }, '*');
    }

    // The MCP Apps protocol version WayAI's host speaks (the SDK fills it in for you).
    const PROTOCOL_VERSION = '2026-01-26';

    async function main() {
      const { hostContext } = await request('ui/initialize', {
        protocolVersion: PROTOCOL_VERSION,
        appInfo: { name: 'results', version: '1.0.0' },
        appCapabilities: {},
      });
      // The viewer's theme (Designing a Page has the rest: theme switches, language, states).
      document.documentElement.setAttribute('data-theme', hostContext.theme);
      notify('ui/notifications/initialized', {});
      const list = document.getElementById('athletes');
      try {
        const result = await request('tools/call', { name: 'list_athletes', arguments: {} });
        if (result.isError) throw new Error(result.content?.[0]?.text ?? 'The tool refused');
        // The tool's answer, under `data`; a tool with `-- pages` answers { rows, more, next }.
        const text = result.content?.find((c) => c.type === 'text')?.text ?? '{}';
        const athletes = JSON.parse(text).data?.rows ?? [];
        list.replaceChildren(...athletes.map((a) => Object.assign(document.createElement('li'), { textContent: a.name })));
        if (athletes.length === 0) list.innerHTML = '<li>No athletes yet</li>';
      } catch (err) {
        list.innerHTML = '<li>Could not load the athletes. Try again.</li>';
      }
    }
    main();
  </script>
</body>
</html>
```

Build each list from text nodes (`textContent`), never by pasting record values into `innerHTML`: a page shows data its viewers and agents wrote, and push warns when a script writes anything but a fixed string there ([The Design Warnings](#the-design-warnings)).

### Putting Text in the Person's Message Box

A page whose manifest sets `allow_messages: true` may put text in the message box of the person using it with `ui/message`, the MCP Apps request (the SDK's `sendMessage`), on web and in the mobile app. **It never sends.** The person sees the text in their own message box and sends it themselves, edited or not, or never: as themselves, in their own role, to whoever their messages in that conversation already reach. So a page cannot speak for anyone, start the agent, or post to an end user's WhatsApp. Use it for a reply the person would otherwise type: a coach's page drafting "Your 100m time: 1:02.3" for the athlete's conversation.

- **Where it goes:** the message box of the conversation the page was opened from. The page covers that box, so the page closes and the box takes the focus, the text in it.
- **What is kept:** an empty box takes the text; a box already holding a draft keeps it, the text after it and a blank line. A draft is never replaced.
- **What it takes:** `role: "user"` and one or more text blocks, joined by a blank line, at most 4,000 characters in all. No other field, no image or file, no recipient or channel, and nothing that sends.
- **How to tell it is available:** the `ui/initialize` answer's `hostCapabilities.message` is present (`{ "text": {} }`) only where a `ui/message` would be taken when the page starts. Offer the action only then, and still handle a refusal: the message box can stop taking text while the page is open (the conversation ends, its window closes).

Refused with a JSON-RPC error, with nothing put anywhere:

| Error | `data.code` | When |
|-------|-------------|------|
| `-32000` | `MESSAGES_NOT_ALLOWED` | The page's manifest does not set `allow_messages: true`, as the platform reads it when the page opens; what the page says has no part in it |
| `-32000` | `NO_COMPOSER` | The page was opened outside a conversation (from the **Apps** entry on web, or the mobile app's **Apps** tab); the person cannot write in that conversation's message box just then, where the box is greyed out (for example an ended support conversation, one they have not claimed or another person claimed, a blocked contact, a closed WhatsApp or Instagram window); or its text is already in the message box: one `ui/message` per opening, since the page then closes |
| `-32602` | `MESSAGE_TOO_LONG` | The text is over 4,000 characters; it is refused whole, never cut |
| `-32602` | (none) | Anything but `role: "user"` and text blocks, a field other than `role` and `content`, or text that is only whitespace |

### Linking to Another Page

On web and in the mobile app, a page of either audience may open another page of the same hub, an [app's page](#apps) another page of the same app, and each may keep the view it shows (on web, in the URL). On web, a hub's team page may also open a team page of another hub of the same organization (below). Neither request is an MCP Apps request: they are WayAI's own, and the host draws every transition. Neither takes a URL: a site outside WayAI is [another request](#opening-an-external-link).

- **Open another page:** `wayai/open-page` with `{ page: "<slug>", params: { … } }` (`params` optional). The host opens it only when it is a page of the same hub and audience that the person is offered (from an app's page: of the same app, on the same side, preview or production), and its `params:` schema accepts every param. It opens where the page was open (over the conversation, or beside the **Apps** entry's list) as a new entry in the browser's history: Back returns to the page before, which starts again with the params its URL carries. The bar's close, or on a narrow screen its arrow back to the **Apps** list, leaves every page opened this way. In the mobile app it opens over the page in the same sheet, and the bar's back, or Android's back, returns to the page before, which starts again with the params it kept; the close, or dragging the bar down, leaves every page opened this way. The request is answered empty, then the page closes. Open a page only when the person asks (a click), never as the page starts: Back would open it again.
- **A page of another hub:** add `hub: "<hub_id>"`, the `hub_id` from that hub's `hub.yaml`, to `wayai/open-page`. Only on web, only from a hub's team page, and only to a team page of a hub of the same organization: the platform checks the organization itself, never from what the page says. The link admits nobody: it opens only when the person may open team pages on both hubs and is offered that page there, as if they had opened it from that hub's own list. It opens beside the **Apps** entry's list, as a new entry in the browser's history (from a page open over a conversation, Back returns to the conversation). The id names one hub: a page published from a preview to production still opens that hub's page, so name the hub whose page the person should see, usually a production hub. A `hub` naming the page's own hub is a link within it. In the mobile app, from a user page or from an app's page, it is refused with `OTHER_HUB_UNSUPPORTED`; a mobile app version older than this refuses the field itself as invalid params (`-32602`). Either way nothing opens, so keep another way to reach the page.
- **Keep the view in the URL:** `wayai/replace-params` with `{ params: { … } }` puts those params in the URL in place of the page's own. The page keeps running; a reload, or a teammate opening the link, starts it with them. In the mobile app there is no URL: Back to the page starts it with them. They must be the page's whole view (`{}` clears them) and fit its own `params:` schema. Send it when the view settles (a filter chosen, a tab opened), never on each keystroke: a browser limits how often a page's URL may change. `wayai.params` keeps the values the page opened with.
- **How to tell they are available:** the host context's `wayai.methods` names both. A mobile app version older than this answers both `-32601` (method not found), and one that has them for a hub's pages alone answers so from an app's page, so a page must work without them: show a link only where `wayai.methods` names it. `wayai page check` answers both not found too, and lists them under **Refused**.
- **Params** take at most 4,096 characters of JSON, the most a page card carries.

Refused with a JSON-RPC error, with nothing opened and, but for a `-32603`, the URL unchanged:

| Error | `data.code` | When |
|-------|-------------|------|
| `-32000` | `PAGE_NOT_AVAILABLE` | `page` names no page of the hub or app that the person is offered in this page's audience: deleted, of the other audience, of another app or its other side, or not theirs to open. With `hub`: no team page of that hub is open to the person, they may not open this hub's team pages, or the hub is not of this page's organization (one answer for all) |
| `-32000` | `OTHER_HUB_UNSUPPORTED` | `hub` names another hub where the host opens no page of another hub: the mobile app, a user page, or an app's page |
| `-32000` | `PAGE_ALREADY_OPEN` | `page` and `params` are the page and params open now |
| `-32000` | `PAGE_OPENING` | Another `wayai/open-page` is being checked, or has opened its page: one at a time |
| `-32000` | `STEP_LEFT` | The person went Back or Forward to another [step](#adding-a-step-to-back) of the page before the link was checked |
| `-32602` | `PARAMS_NOT_ACCEPTED` | The schema of the page they would open with does not accept some params; `data.dropped` names them. They are never dropped quietly |
| `-32602` | `PARAMS_TOO_LONG` | The params are over 4,096 characters of JSON |
| `-32602` | (none) | `page` is not a slug, `hub` is not a hub id, a field other than `page`, `params` and `hub` (`params` alone for `wayai/replace-params`), or `params` is not an object |
| `-32603` | (none) | The host could not read the hub's or app's pages, or the browser refused to change the URL just then, which it may still change: send the same request again later |

```js
// wayai.methods from the ui/initialize answer
const canLink = (hostContext.wayai.methods ?? []).includes('wayai/open-page');
if (canLink) row.onclick = () => request('wayai/open-page', { page: 'order', params: { id: order.id } });

// after the person picks a filter
if ((hostContext.wayai.methods ?? []).includes('wayai/replace-params')) {
  request('wayai/replace-params', { params: { status } }).catch(() => {});
}
```

### Adding a Step to Back

On web and in the mobile app, a page of either audience, a hub's or an [app](#apps)'s, may add a step to the person's Back with WayAI's own request `wayai/push-params`, with `{ params: { … } }`: a list that opens a record in place gets list, record, Back to the list, and the page never restarts.

- **What it does:** the params become the page's own, as `wayai/replace-params` makes them, but above the ones it had, which Back returns to. On web it is a new entry in the browser's history, so Forward works too. In the mobile app the bar's back, or Android's back, undoes it before it leaves the page.
- **Back and Forward between the page's steps do not restart it.** The page hears the params it is now on as `wayai.currentParams`, in `ui/notifications/host-context-changed`, and draws them. `wayai.params` still holds what it opened with. Its own `wayai/push-params` and `wayai/replace-params` send no such message: their answer says they are done, so draw the new view yourself.
- **When the page is no longer running** (a reload on web, a return from a page it opened), it starts with the params of the step the person is on. Each step under it starts the page the same way. A shared link carries the one view it names, with no step under it.
- **Which request:** `wayai/push-params` when the person opens something they will come back from (a record, a sub-view). `wayai/replace-params` when the same view changes (a filter, a tab, the next record beside the list), so that Back does not undo each choice; on a step it changes that step alone. `wayai/open-page` when the thing has a page of its own.
- **At most 10 at once** in a page. The next is refused with `STEP_LIMIT` and the page goes on; a step the person undoes frees its place. The params the page is already on add no step, and are answered empty.
- **On the person's click, tap or key press.** Send it from the control they pressed, never as the page loads. In the iOS app, a control activated without touching the screen (a keyboard, a screen reader) within 6 seconds of WayAI's last message to the page is refused.
- **The close leaves the page** with all its steps, and every page opened from it, in one press; on web, so does the arrow back to **Apps** that takes its place on a narrow screen.
- **Back closes WayAI's own dialogs** open over the step, as a cancel, a PDF's viewer included. On Android the phone's back closes such a dialog first and undoes no step, and a PDF already open in another app stays open there. A base's file still being read then, to save or to show, and a page still being checked to open, are refused with `STEP_LEFT`.
- **The page keeps its own scroll position:** save it before you hide the list and restore it when you show it again.
- **How to tell it is available:** `wayai.methods` lists `"wayai/push-params"`, and `wayai.currentParams` is then always there. A mobile app version older than this, a browser that does not report clicks and `wayai page check` do not list it and answer it `-32601`.

A refused step changes nothing. Show the record all the same, and keep it with `wayai/replace-params`. Besides `PAGE_OPENING`, `PARAMS_NOT_ACCEPTED`, `PARAMS_TOO_LONG` and a `-32603` ([Linking to Another Page](#linking-to-another-page)):

| Error | `data.code` | When |
|-------|-------------|------|
| `-32000` | `STEP_NO_CLICK` | The person did not just click, tap or press a key in the page, or less than 6 seconds ago another of WayAI's dialogs closed or, on Android, they came back from the app that opened a PDF. In the iOS app, also a control activated without touching the screen, as above |
| `-32000` | `STEP_LIMIT` | The page already has 10 steps |
| `-32000` | `CONFIRMATION_PENDING` | One of WayAI's dialogs is open, or on Android a base's PDF is, in another app, until the person is back in WayAI |
| `-32602` | (none) | Not `{ params }`, or another field |

A list and its record in a [`wayai-split`](#business-screens), whose `params:` schema has an `id`:

```js
const wayai = hostContext.wayai;                // from the ui/initialize answer
const methods = wayai.methods ?? [];
let view = {}, listScroll = 0;

function show(next) {
  if (!view.id) listScroll = window.scrollY;    // leaving the list
  view = next;
  split.classList.toggle('wayai-split--detail-open', Boolean(view.id));
  if (view.id) drawRecord(view.id);
  else window.scrollTo(0, listScroll);          // the list where it was
}

function go(params) {                           // the person's click: a row, or the page's own back control
  const keep = () => methods.includes('wayai/replace-params') && request('wayai/replace-params', { params }).catch(() => {});
  if (params.id && !view.id && methods.includes('wayai/push-params')) {   // a record, from the list
    request('wayai/push-params', { params }).catch(keep);
  } else keep();                                // another record, or the list again: the same step
  show(params);
}

show(wayai.currentParams ?? wayai.params);
row.onclick = () => go({ id: row.dataset.id });
back.onclick = () => go({});

// in the handler of ui/notifications/host-context-changed: Back, or Forward
const now = message.params.wayai?.currentParams;
if (now && now.id !== view.id) show(now);
```

The page cannot press Back itself: its own back control replaces the step's params with the list's, so each record they leave that way adds one Back that stays on the list.

### Opening an External Link

On web and in the mobile app, a team page, a hub's or an [app](#apps)'s, may ask WayAI to open a page of an external site, with `ui/open-link`, the MCP Apps request (the SDK's `openLink`), on a site its manifest names in `link_hosts`:

```yaml
link_hosts:
  - www.pncp.gov.br                                    # https://www.pncp.gov.br/app/editais/…
  - { host: busca.example.com, allow_query: true }     # its links carry ?q=… or #…
```

The page never opens anything itself. WayAI shows the person a dialog of its own, outside the page, with the site and what the address carries, and only their click on **Open** there opens it. The path, each `?` value under its name and the text after a `#` show decoded, with **Show the full address** for the exact address; an address that is only a plain path shows as it is. A value and the text after a `#` keep their line breaks; the path and a name stay on one line. Characters that draw nothing (a zero-width one, the variation selector in some emoji), and a line break in the path or a name, show as their code, e.g. `[U+200B]`, and a `+` shows as a `+`. WayAI asks **every time**, for the same site too: an address can carry the page's data, so each one is the person's to read. The site opened gets no access to the WayAI tab and is not told where the person came from. On web it opens in a new tab, in the desktop app in the computer's browser, and in the mobile app in the phone's browser (or in the site's own app, where the phone is set to open its links there).

- **Send it on the person's click or tap** on the link, never as the page starts or from a timer: with no click, tap or key press in the last few seconds, the request is refused and nothing is asked. So it is for 6 seconds after another of WayAI's dialogs over the page closes (a tool's, a file's, a person's). In the iOS app, so is a link activated without touching the screen (a keyboard, a screen reader) within 6 seconds of WayAI's last message to the page, a tool's answer and this refusal included: tell the person to wait a few seconds before trying again.
- **The address:** `https`, on a declared host exactly (`pncp.gov.br` is not `www.pncp.gov.br`), with no user name, password or port, up to 2,048 characters.
- **No `?` and no `#`** unless the host is declared with `allow_query: true`. Those parts of an address exist to carry values, so leave them off a site whose links need only a path, and set `allow_query` on that one site when its links do not work without them. Never build an address from more of a record than it needs: the site receives everything in it, its path included.
- **One at a time.** It is one of the host's confirmations, with a tool's, a file's and a person's: one open at a time. For 6 seconds after a cancel the page's links are declined without asking.
- **How to tell it is available:** the `ui/initialize` answer's `hostCapabilities.openLinks` is present (`{}`). It is absent on a page that declares no `link_hosts`, on a user page, in an older web or mobile app version and in a browser that does not report clicks; there the request is answered `-32000`. Offer the link only where it is present, and otherwise show the address with a **Copy** button.

**Which sites to declare.** The declaration is what limits where the page's data can go, so it holds only as well as the site it names:

- **Declare the one site the links are for**, one you would trust with what their addresses hold.
- **Avoid a site where anyone can publish, collect what they are sent, or redirect elsewhere:** link shorteners, paste sites, form services, free hosting (`github.io`, `vercel.app`), file sharing, and a search engine's redirects. A declaration of one is a declaration of anyone's page there. Push **refuses** the link shorteners, paste sites and request collectors it knows, and **warns** about the form services, open hosting, tunnels and redirectors it knows, which have ordinary uses. Neither list is complete: a site push says nothing about is still yours to judge.
- **Treat an address a record holds as untrusted.** Text an end user or another system wrote can name any page of a declared site. WayAI checks the site and shows the address; it does not judge the page behind it.

Refused with a JSON-RPC error, with nothing opened:

| Error | `data.code` | When |
|-------|-------------|------|
| `-32000` | `LINK_HOST_NOT_DECLARED` | The address is on a host `link_hosts` does not name |
| `-32000` | `LINK_QUERY_NOT_ALLOWED` | It carries a `?` or a `#`, and its host is declared without `allow_query: true` |
| `-32000` | `LINK_NO_CLICK` | The person did not just click, tap or press a key, or another of WayAI's dialogs closed less than 6 seconds ago. In the iOS app, also a link activated without touching the screen within 6 seconds of WayAI's last message to the page, this refusal included |
| `-32000` | `LINK_DECLINED` | The person cancelled, or the page asked again within 6 seconds of a cancel |
| `-32000` | `CONFIRMATION_PENDING` | Another of the host's dialogs is open |
| `-32000` | (none) | Not available here ([above](#opening-an-external-link)) |
| `-32602` | `LINK_INVALID` | Not an `https` address, over 2,048 characters, or one with a user name, a password or a port |
| `-32602` | (none) | Not `{ url }` |

```js
// page.yaml: link_hosts: [www.pncp.gov.br]; hostCapabilities from the ui/initialize answer
if (hostCapabilities.openLinks) {
  openButton.hidden = false;
  openButton.onclick = () => request('ui/open-link', { url: notice.url }).catch(() => { /* cancelled or refused */ });
} else {
  copyButton.hidden = false;
}
```

### Knowing Who Uses the Page

The host context tells a page who is using it and the hub's time zone, so it can greet the person, default a filter to their own work, and show dates the way the hub reads them. WayAI fills both from the person's own sign-in and the hub's settings, never from anything the page sends.

- **`wayai.viewer.displayName`:** the name of the person's WayAI account, on either audience.
- **`wayai.viewer.personId`:** on a team page only, the person's person id in the organization (`prs_…`), the id that `sor.me()` gives in a tool and that an `owner` column of a Postgres base holds. Use it to default a list to the person's own records (`assignee` equal to it). It is a person id and only that: other ids WayAI gives the same person elsewhere (a community member's id, say) are not this one.
- **`wayai.hub.timeZone`:** the hub's time zone, an IANA name (`America/Sao_Paulo`). Format dates with it (`new Intl.DateTimeFormat(document.documentElement.lang || undefined, { timeZone })`), so every teammate sees the same day the hub's agents and reports use.
- **A user page** hears the name and the time zone, never a person id: its calls already reach only the person's own records ([User Pages](#user-pages)).
- **Never** the person's email, their access values, or the id of their WayAI account.
- **It grants nothing.** Every call is still decided from the person's sign-in and the toolset: a page that sends another person's id in a filter or a field reaches only what this person may read and write.
- **Each field may be absent:** a mobile app version older than this, an account with no name, a hub with no time zone, or a person id that cannot be worked out just then. A page must still work: greet without a name, start a list unfiltered, and fall back to the browser's own zone. The fields hold while the page runs; a rename reaches it the next time it opens, which on the web [may start from a copy](#reading-a-tools-input-schema).
- **`wayai page check`** runs the page with them as the page read tells them to you.

```js
// from the ui/initialize answer
const { viewer = {}, hub = {} } = hostContext.wayai;
title.textContent = viewer.displayName ? t('hello', { name: viewer.displayName }) : t('helloAnonymous');
const mine = viewer.personId ? { assignee: viewer.personId } : {};
const when = new Intl.DateTimeFormat(document.documentElement.lang || undefined, { dateStyle: 'medium', timeStyle: 'short', ...(hub.timeZone ? { timeZone: hub.timeZone } : {}) });
```

### Asking the Person to Choose Someone

A team page, a hub's or an [app](#apps)'s, may ask the person using it to choose one person: the reception desk booking an appointment for a patient who phoned. It is WayAI's own request, `wayai/pick-person`, on a page whose manifest sets `pickers: [persons]`. The host opens its own dialog, outside the page, where the person searches, contacts by name, phone or email and end users by name or email, and chooses one, or cancels. The page never searches and never sees a list: it is answered only the one chosen.

- **Who may use it:** a person who opens the page at its write level (a grant on the hub that includes `conversation:write`, or a team user on a page that sets `team_writes: true`; on an app's page, its organization's owners and admins, or its teams' members under `team_writes: true`) **and** who holds [`$person`](bases/access.md#every-persons-records-person), every person's records, on the page's hub (on an app's page, the app's). WayAI checks both on every search; the page's own say has no part in it.
- **Whom it finds:** the [contacts](automations.md#the-contact-book) the hub sees (their scope tags and environment) and the hub's end users, anyone who has had a conversation with it, evals aside. On an app's page, those of every hub the app declares together. At most 20 at a time; each shows a name and a masked phone or email (`•••• 7777`, `a•••@mail.com`), only to tell two people of one name apart.
- **What the page gets:** `{ id, kind, displayName }`. `id` is the id to write into a record: a contact's id for a contact; for an end user, the contact they are [linked](bases/access.md#person-links-and-the-deny-list) to when they are linked to exactly one contact the hub sees, otherwise their person id (`prs_…`). `kind` is `contact` or `person`, naming which. Never their phone, email or anything else.
- **The host writes nothing, and the id opens nothing.** Pass it as an argument of the tool, for a note of whom the record is about. A record becomes a person's own only by the base's links ([people outside your staff](bases/people-outside.md)).
- **One at a time.** It is one of the host's confirmations, with a tool's and a file's: one open at a time, and for 3 seconds after a cancel the page's asks are declined without opening it.
- **`hint`** is the text the dialog opens searching for, up to 100 characters.
- **How to tell it is available:** `wayai.methods` lists `"wayai/pick-person"` only where the person may use it: on web and in the mobile app, a page that sets `pickers: [persons]`, opened at its write level. A mobile app version or a web version older than this, and `wayai page check`, list it not and answer `-32601`, so offer the button only when it is listed. A person listed it who does not hold `$person` sees the dialog refuse their search. Whether the dialog offers **New person** is the host's, never the page's to ask.
- **How often:** 30 searches a minute per person across a hub's pages (an app's), the dialog searching as they type.
- **Adding someone new.** When no one found is the person meant (a patient phoning for the first time), a person who may search and also holds [**Create contacts**](bases/access.md#creating-contacts-contact_create), or manages the [contact book](automations.md#the-contact-book), sees **New person** in the dialog after a search. They enter a name, a phone with its country code, and optionally an email, and the dialog adds a contact to the organization's contact book and chooses it. The page is answered as for any other choice, `{ id, kind: "contact", displayName }`, and cannot tell a new contact from one found. The contact is placed where the page's hub sees it (on an app's page, where every hub the app declares sees it): their environment, and every scope tag those hubs carry, or none when one of them carries none. If a contact the page's hub sees already holds that phone or email, that contact is chosen instead and nothing is added; one the hub does not see is refused, naming no one. A person may add up to 10 people a minute. **A new contact has no WayAI account linked:** its records reach that person's own conversations and user pages only once an admin [links](automations.md#the-contact-book) their account to it.

Refused with a JSON-RPC error:

| Error | `data.code` | When |
|-------|-------------|------|
| `-32000` | `PERSON_PICK_DECLINED` | The person cancelled, or the page asked again within 3 seconds of a cancel |
| `-32000` | `CONFIRMATION_PENDING` | Another of the host's dialogs is open (a tool's or a file's confirmation, or this one) |
| `-32000` | `PERSON_PICK_UNAVAILABLE` | The dialog could not be opened just then |
| `-32602` | (none) | Not `{ hint? }`, or a `hint` over 100 characters |
| `-32601` | (none) | Not available here ([above](#asking-the-person-to-choose-someone)) |

```js
// page.yaml: pickers: [persons]
if ((hostContext.wayai.methods || []).includes('wayai/pick-person')) {
  chooseButton.hidden = false;
  chooseButton.onclick = async () => {
    try {
      const patient = await request('wayai/pick-person', { hint: nameInput.value });
      patientLabel.textContent = patient.displayName;
      await callTool('create_appointment', { patient: patient.id, owner: [patient.id], starts_at: slot });
    } catch { /* cancelled or refused: nothing changes */ }
  };
}
```

### When a Call Waits for Approval

An [approval rule](approvals.md) can hold a tool a hub's page calls. The call then waits for a person of the rule's team and nothing is sent. The page is answered a tool result with `isError: true`, a text written for the person, and:

```json
{ "code": "APPROVAL_HELD", "approval_request_id": "…", "status": "waiting", "run_outcome": null, "created_at": "…", "deadline_at": "…" }
```

in `structuredContent`. It is an error because nothing was done: a page that knows nothing of approvals shows the text, never "saved".

- **Say it waits, and do not send it again.** Show "Waiting for approval", leave the form as the person filled it, and turn the button off. The same call made again while one waits is the same request: it never asks twice. The arguments are the ones the page sent: changing the form later changes nothing in the request.
- **Hear what became of it:** the host context's `wayai.heldCalls` lists the person's own held calls on this page since they opened WayAI, oldest first, each with the fields above but `code`. WayAI sends the page a change as it happens (`ui/notifications/host-context-changed`), so never poll. The page is told nothing of who decided or what they wrote.

| `status` | `run_outcome` | What to show |
|----------|---------------|--------------|
| `waiting` | `null` | Waiting for approval, until `deadline_at` |
| `approved` | `null` | Approved; WayAI is sending it, which can take up to about 10 minutes while a Postgres base is busy |
| `approved` | `done` | Done: read the records again and show them |
| `approved` | `refused` | Approved, but the tool refused it, or its base stayed busy. The person looks at the page, and asks again there if it is still needed |
| `approved` | `stopped` | Approved, but not sent: the person, the page or the setup changed first |
| `approved` | `unknown` | Whether it was done is not known: ask someone to check, never send it again by itself |
| `declined`, `expired`, `closed`, `withdrawn` | `null` | Not approved, and nothing was sent: the person may ask again. With `sent_before`, see below |

- **`"sent_before": true` beside them,** in the answer and in `wayai.heldCalls`: the call was made again after `CHANGE_UNKNOWN` or a lost answer, on a [Postgres base](#a-page-over-a-postgres-base), and the first try may have been made. Say so too. If it is then not approved, do not say that nothing was sent: read the records. Once it is `done`, the next same call is answered that it was made, and only the one after is a new one.
- **Its answer is not kept.** WayAI sends the call after the page was answered, so the page never gets the tool's result, only `run_outcome`: read the record again. Nor is its `notify` note written: the agent is told nothing of a call sent after an approval. A rule should hold tools that change something, never one a page reads with as it opens.
- **Show WayAI's own card:** `wayai/open-approval` with `{ approvalRequestId }` opens the request over a **team page**, on web: the call as it was held, and **Approve** and **Decline** for a person who may decide it. A viewer on the rule's team may approve their own call there, without leaving the page. WayAI draws the card outside the page and takes the decision itself: the page cannot draw it, read it, cover it or answer it, and is answered empty when it closes. The card takes no decision for a moment after it opens or changes.
  - Send it on the person's click, tap or key press in the page, never as the page loads: refused otherwise with `APPROVAL_NO_CLICK`. For 6 seconds after a card closes the next is refused (`APPROVAL_COOLDOWN`), and while another of WayAI's dialogs is open (`CONFIRMATION_PENDING`).
  - It opens any request of the page's hub, a team's question too, whose id the page holds. A person who may not read it is shown only that it is not available to them.
- **How to tell it is available:** `wayai.heldCalls` is present, though empty, only where the hub's page calls can wait; `wayai.methods` lists `"wayai/open-approval"` only where the card can open. The mobile app, an older web version, `wayai page check` and an [app](#apps)'s page send neither. The error above is answered in the mobile app too: show its text.

```js
const waiting = new Map(); // approval_request_id -> the row that shows it
const result = await request('tools/call', { name: 'refund_order', arguments: { order: order.id } });
const answer = result.structuredContent || {};
if (result.isError && answer.code === 'APPROVAL_HELD') {
  waiting.set(answer.approval_request_id, showWaiting(order, answer.deadline_at));
  if ((hostContext.wayai.methods || []).includes('wayai/open-approval')) {
    reviewButton.hidden = false;
    reviewButton.onclick = () => request('wayai/open-approval', { approvalRequestId: answer.approval_request_id }).catch(() => {});
  }
}
// In the ui/notifications/host-context-changed handler:
for (const call of params.wayai?.heldCalls ?? []) waiting.get(call.approval_request_id)?.show(call.status, call.run_outcome);
```

### Running a Program

A team page may run a [program](functions.md#a-program) of its hub: a button that makes a PDF, a spreadsheet or a plan, for the person who presses it. The manifest names it, by its slug, and the page calls it as it calls a tool:

```yaml
# page.yaml
functions: [quote_pdf]        # programs of this hub, at most 20; no name may be a tool's too
tools:
  - { connection: orders-base, tool: list_orders }   # what the program's reads use, if it has any
```

```js
const run = await request('tools/call', { name: 'quote_pdf', arguments: { customer: 'Ana', total: 120 } });
if (run.isError) {
  showMessage(run.content[0].text);            // WayAI's words, or the program's own wayai.stop sentence
} else {
  const { answer, rows, files } = run.structuredContent;
  // rows.lines is an array. files.document is { name, mimeType, size, base64 }; a csv, txt, json or xml file has `text` in place of `base64`.
  const { name, mimeType, base64 } = files.document;
  await request('ui/download-file', { contents: [{ type: 'resource', resource: { uri: `file:///${name}`, mimeType, blob: base64 } }] });
}
```

- **Who may run it:** everyone the page is offered to, a read-only viewer included: a program changes nothing.
- **What it reads:** each of its `reads` must name a tool the page's `tools` hold too, of a Base Toolset connection, by the name the page calls it. WayAI makes the read as the person who pressed, with their access and never more, and only through a tool that only reads. A read that is refused, or that would wait for an approval, means nothing runs. Each page of a read counts toward the call limits below.
- **What it gives back goes in the answer, to that person alone.** WayAI keeps no copy and makes no link: a page that is closed has lost it, and the person runs it again. All of it together is at most 5 MiB. Treat it as data, never as HTML: put it in the page with `textContent`.
- **Saving a file:** the person saves a csv, txt, pdf, xlsx or docx with `ui/download-file` ([Saving a File for the Person](#saving-a-file-for-the-person)). A page can show an image as a `data:` address; it has no way to save another type, unless it is [a file on a record](#showing-and-saving-a-file-on-a-record).
- **It takes time:** often 5 to 20 seconds, and up to a few minutes. Disable the button and show that it is working. The MCP Apps SDK gives up on a request after 60 seconds, so with it pass `callServerTool` a longer `timeout` (`{ timeout: 300000 }`).
- **One at a time:** a second press while the first is running starts nothing and answers `PROGRAM_RUNNING`.
- **What it costs:** `wayai page check` runs it as the app does, so a page that runs one as it starts is billed there too. Each run is 1 operation, and 1 more for each extra 10 seconds of the program's own time. A press that ran nothing costs nothing.
- **Not from a page:** a program that takes `files`, any other kind of function, a user page, and an app's page. `wayai push` refuses each. A push that changes a program so that a page can no longer run it warns, and the press is refused.

An answer with `isError: true` has its reason in `structuredContent.code`:

| Code | When |
|------|------|
| `PROGRAM_RUNNING` | This person's earlier run on this hub is still going |
| `PROGRAM_BUSY` | 5 programs are running in the organization, or the person ran 10 in the last minute |
| `PROGRAM_STOPPED` | The program ended itself with `wayai.stop`; the text is its sentence |
| `PROGRAM_FAILED` | It ran and gave nothing fit to use: an error in its code, over its time, an output that is not what it declares, or more than 5 MiB. `wayai function test` shows why |
| `PROGRAM_NOT_RUN` | Nothing ran, or the run was lost: a read refused, programs not turned on for the hub, the organization's operations used up |

### Reading a Tool's Input Schema

A page can ask the host for its tools' input schemas with `tools/list`, the standard MCP request, and check a form against them before it calls, instead of copying `required`, `enum`, `maxLength` or `pattern` by hand. The schema is the one the platform checks each call's arguments against, read from the tool's connection with the page.

- **Which tools:** on a team page, each tool in `page.yaml` whose connection's tools are synced. **On a user page, only the tools the toolset classifies as reads.** A write's schema is left out.
- **What it holds:** each tool's `name` and `inputSchema`, the JSON Schema of its arguments: field names, types, enums, limits and each field's description. On a user page that is new to the person's browser: anyone using the page can read the read tools' field names and rules.
- **It grants nothing.** Every call is still checked on the server. A toolset changed after the page opened is caught there: the call is refused with `VALIDATION_ERROR` ([the refusal table](#loading-empty-and-error-states)). Show that refusal as you would any other.
- **It may be empty or absent.** A tool is left out when its schema could not be read as the page opened (its connection not synced, too many calls that minute) or once the list passes 1 MiB of JSON, in `page.yaml`'s order. A mobile app version older than this answers `-32601` (method not found). So a page must still work without it: keep a fallback for a missing schema, and rely on the server's refusal.
- **One answer:** every tool at once, with no `nextCursor`. The list holds while the page runs; a pushed change reaches it the next time it opens. On the web, a page read in the last ten minutes opens from that copy. One read over a minute ago is read again at once, and the person is offered a reload if the answer differs.
- **`wayai page check`** answers it with the schemas the page read gives you.

```js
// after ui/initialize
const listed = await request('tools/list', {}).catch(() => ({ tools: [] })); // an older mobile app: method not found
const schemaOf = Object.fromEntries(listed.tools.map((tool) => [tool.name, tool.inputSchema]));
const status = schemaOf.update_result?.properties?.status;
if (status?.enum) statusSelect.replaceChildren(...status.enum.map((value) => new Option(value, value)));
```

### Saving a Form to a Record

A form that shows only some of a record's fields saves through a tool that changes only those: in the tool, take the record's id and
the fields, and leave a field that did not come as it is. Let the tool take the `updated_at` that the form was drawn from, and refuse when the record
is newer, so that nobody's change is lost without a word. A new record and its lines go in one call, which is saved
whole or not at all.

### Loading a Whole Catalogue

A page that needs a whole list before it can draw (the options of a picker, a price table) reads it in one call, never page after page. Each call is a round trip of its own, and one call against the [Limits](#limits).

- **Give it a tool of its own without `-- pages`**, that answers every row with only the fields the page shows, such as `jsonb_agg(p order by p.name)`. Call it once, as the page starts.
- **Ask for the page's main data at the same time**, not after the lists: start every read that does not need another's answer together, and draw what the person came for as soon as its own reads answer. A base answers few calls at the same moment, so one tool that brings what the first view needs is better than five.
- **An answer over about 1 MB is refused**, whole. `wayai page check` reports each call's time and size.
- **A list that can grow past that, or one the person scrolls**, is a long list: read it a page at a time ([Showing a Long List](#showing-a-long-list)).

### Showing a Long List

A page that shows a long list (stock, orders) reads it a page at a time, sorted and filtered by the base, through a tool with [`-- pages`](bases/postgres-bases.md#writing-tools), such as `find_deals` of the [complete example](bases/postgres-bases.md#a-complete-example). Never read a whole base into the page.

- **The first page:** call the tool with its filters and a `limit`, at most 200. Under `data` the answer holds `rows`, and `more`: whether more follow. With more, it holds `next`.
- **The next page:** the same arguments plus `next`, unchanged, when the person scrolls near the end of what is shown: one call at a time, never on a timer, never every page up front. Stop when `more` is false.
- **A new filter** starts from the first page again, without `next`; drop the answers of calls sent before it.
- **The list moves while the person scrolls.** Drop a row whose `id` the page already shows. After the page's own write, and when `wayai.refresh` rises ([Live Refresh](#live-refresh)), read from the first page again, in place of every page already shown.
- **Each page is one call** against the [Limits](#limits). A person scrolling a team page a page every 2 seconds spends 30 of their 60 a minute. The hub's 500 a minute, which a call spends 1 of at the write level and 2 of at the read level, is then about 16 people scrolling at once at the write level, 8 at the read level. On a user page, a page every 2 seconds spends all of a person's 30 a minute.
- **`wayai page check`** sends the page's calls as it sends any read, and reports each one's time and size. It never scrolls: it calls a later page only while the list's end is inside its frame (916×660; with `--images`, also at each later size, the phone's being the tallest).

```js
// find_orders: a tool with `-- pages`
let rows = [], seen = new Set(), next = null, loading = false, query = 0, current = {};
const end = document.getElementById('list-end');   // an empty element after the list
const observer = new IntersectionObserver(([entry]) => {
  if (entry.isIntersecting && next && !loading) load(current, next);
});

async function load(filters, from) {   // from: null for the first page, with new filters
  const mine = from === null ? ++query : query;
  if (from === null) { current = filters; rows = []; seen = new Set(); next = null; }
  loading = true;
  try {
    const result = await request('tools/call', {
      name: 'find_orders',
      arguments: { ...filters, limit: 50, ...(from ? { next: from } : {}) },
    });
    if (mine !== query) return;   // a newer filter took over
    if (result.isError) throw new Error(result.content?.[0]?.text ?? 'The tool refused');
    const page = result.structuredContent.data;
    for (const row of page.rows) if (!seen.has(row.id)) { seen.add(row.id); rows.push(row); }
    next = page.more ? page.next : null;
    render(rows);
    observer.unobserve(end); observer.observe(end);   // asks again if the end is still in view
  } catch (err) {
    if (mine === query) showError(err.message);   // a refusal, or a JSON-RPC error
  } finally {
    if (mine === query) loading = false;
  }
}

load({ status: 'open' }, null);   // as the page starts, and again on each new filter
```

### Showing an Image From a File

A picture on a record of a Postgres base is asked for by its short name: [Showing and Saving a File on a Record](#showing-and-saving-a-file-on-a-record). The rest of this section is for an organization that has a knowledge base already: no new one can be made.

A page shows an image that a [knowledge base](bases/files.md) holds (a product photo, a map) by reading it whole through the toolset's file `get` tool and drawing it from the answer. Nothing else reaches the file: a page has no network but its libraries' files, and a tool that answers a signed file URL (`get_url`) is never a page's ([The Manifest](#the-manifest)).

- **Set it up:** give the toolset a file `get` tool over the image's folder ([File tools](bases/files.md#file-tools)), sync the connection's tools, and name the tool in `page.yaml`. It is a read, so every viewer may call it. Store each image with its media type: `wayai files put` takes it as `--content-type`, a file tool `put` as `content_type`, and a folder push from the file's extension when it creates the file (it keeps an existing file's type). An image stored without one (`application/octet-stream`, or `text/plain` for an SVG put as text) is no image to the page: put it again with `wayai files put --content-type`. A file type's `--allowed-content-types` and `--max-size` (1048576) keep every file it holds an image a page can read ([files.md](bases/files.md#file-types)).
- **The call:** `{ path }`, the file's full path, from a file `list` tool or a record's field. One image per call, each counted against the page's [Limits](#limits): read an image when it is shown, keep it once read, and never read one per row of a long list as the page opens.
- **What it costs:** each image the page loads is 1 data operation of the organization's plan, whether the page reads it as it opens or on a click, and again each time it is read. An image read with `wayai/read-image` (below) costs the same.
- **The answer:** `structuredContent.data` (and its text, the same JSON) holds the file's `path`, `version`, `content_type` and `content`. An image comes as base64, `encoding: "base64"`; an SVG, whose type ends in `+xml`, as UTF-8 text, `encoding: "utf-8"`.
- **Drawing it:** set an `<img>`'s `src` to a `data:` URL: `data:<content_type>;base64,<content>`, or for an SVG's text `data:image/svg+xml,` and the text through `encodeURIComponent`. The sandbox admits `data:` and `blob:` images only. Prefer `data:`: it needs no decoding, and a [print](#printing-the-pages-view) keeps it (counting it toward the copy's 5 MiB), where it drops a `blob:` one. Never put a file's text into the page as markup: an SVG can carry script, which would run as the page, with its tools.
- **Up to 1 MiB.** A file `get` carries a file of at most 1 MiB (1,048,576 bytes) as stored, before base64; its base64 is a third larger, and the answer carries it twice, so one image of 1 MiB is about 2.8 MB of answer. A larger file is refused with nothing read: `isError: true`, whose text gives the file's size and the limit.
- **What to show instead:** a text line in the image's place (the file's name, and that it cannot be shown) when the call is refused, when `content_type` is not an `image/` type, or when the `<img>` fires `error` (its bytes are no image the browser draws). On a user page a file is read only from a file type marked `shared: true` ([files.md](bases/files.md#file-types)); any other answers `isError: true`, as not found.
- **Over 1 MiB, ask the host:** `wayai/read-image` with `{ tool, path }`, the same file `get` tool and path, reads the image in the host, up to 5 MiB as stored, and answers `{ url, mimeType, size }`: `url` is a `data:` URL to set as the `<img>`'s `src`, `mimeType` one of `image/png`, `image/jpeg`, `image/webp` and `image/gif`, never SVG. The host checks the file's type and its first bytes; each read counts toward the file reads' own limit and the page's call [Limits](#limits). Use it when `wayai.methods` lists it; its refusals are [Saving a Base's File for the Person](#saving-a-bases-file-for-the-person)'s.
- **`wayai page check`** sends the call as any read and reports the answer's size; with `--images`, its images show the drawn image.

```js
// Every starter page's fileImageSrc: a file get answer as an <img> src, or null
function fileImageSrc(result) {
  const file = !result.isError && result.structuredContent && result.structuredContent.data;
  const type = file && String(file.content_type || '').split(';')[0].trim();
  if (!file || typeof file.content !== 'string' || !/^image\/[\w.+-]+$/.test(type)) return null;
  return file.encoding === 'base64' ? 'data:' + type + ';base64,' + file.content
    : 'data:' + type + ',' + encodeURIComponent(file.content);
}

// get_photos: a file get tool over the photos' folder
async function showPhoto(img, path) {
  const src = fileImageSrc(await request('tools/call', { name: 'get_photos', arguments: { path } }));
  if (!src) return showNoImage(img, path);
  img.onerror = () => showNoImage(img, path);
  img.alt = path;
  img.src = src;
}
```

### Saving a File for the Person

On web (the browser and the desktop app) and in the mobile app, a page of either audience may hand the person a file it built from data it already read: a list as CSV, a summary as plain text, a PDF or an Excel workbook it built (with a library, for example), or what [a program](#running-a-program) made. It asks with `ui/download-file`, the MCP Apps request (the SDK's `downloadFile`). The host asks the person first, in a dialog of its own drawn outside the page that names the page, the file's name and its size; only **Save** hands the file over: on web as a download from the app (the desktop app shows its save dialog); in the mobile app through the phone's share sheet on iPhone (Save to Files, or another app) and a folder the person picks on Android. The page itself never reaches the person's disk, nor any network but its libraries' files, and learns nothing of where the file went, nor whether the person kept it once the share sheet or folder picker opened: the answer is the same.

- **What it takes:** one file, as an embedded resource with its content inline. CSV or text as `text`: `{ contents: [{ type: "resource", resource: { uri: "file:///orders.csv", mimeType: "text/csv", text } }] }`, `mimeType` exactly `text/csv` or `text/plain`. A PDF (`application/pdf`), an xlsx workbook (`application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`) or a Word document (`application/vnd.openxmlformats-officedocument.wordprocessingml.document`) as `blob`, the file's bytes in standard padded base64 (no line breaks): `{ uri: "file:///invoice.pdf", mimeType: "application/pdf", blob }`. Its first bytes must be its type's (a PDF starts `%PDF-`, an xlsx or a docx is a ZIP). No other type: never HTML, SVG or an image. Never a `resource_link`: the host fetches nothing.
- **Its name:** the last part of `uri` (`orders.csv`), with characters a file system refuses taken out, at most 120 characters, and always ending `.csv`, `.txt`, `.pdf`, `.xlsx` or `.docx` as its type says (`report.html` sent as text is saved as `report.html.txt`). The mobile app also turns `% # [ ] ;` into `_`, takes out characters that draw nothing or reverse the text, makes a run of blanks one space, and cuts a name past 200 bytes (counted with each accent apart from its letter, so `é` takes three), keeping its extension (`Pedidos de março.csv` keeps its name), and its confirmation names the file that way.
- **Its size:** at most 5 MiB (5,242,880 bytes): of UTF-8 for text, of bytes for a blob (its base64 is a third longer). A larger file is refused whole, never cut: export fewer rows.
- **How often:** the person is asked at most 10 times in any 10 minutes, across every page they have open in that app window (in the mobile app, in the app until it restarts), whatever they answer. For 3 seconds after they cancel, every request of the page's is declined without asking. The host asks one thing at a time: a file, or a delete's confirmation; in the mobile app a file's ask lasts until its share sheet or folder picker closes.
- **Spreadsheets:** Excel reads a CSV as UTF-8 only when it starts with a byte-order mark: start the text with it (in JavaScript, `\uFEFF`) when it holds accents (`João`). Quote a value holding the separator, a quote or a line break (`"Silva, Ana"`, a quote doubled), and start a value beginning with `=`, `+`, `-`, `@`, a tab or a carriage return with a `'`, so a spreadsheet does not run it as a formula.
- **How to tell it is available:** the `ui/initialize` answer's `hostCapabilities.downloadFile` is present (`{}`). Offer an export only then. A mobile app version older than this answers it `-32000` (not available), as older web versions do, so a page must work without it. Offer a PDF, xlsx or docx only when the host context's `wayai.downloadTypes` lists its type: a host that names none saves CSV and text only, and answers a `blob` `-32602`.
- **Send it when the person asks** (an **Export** button), never as the page starts.

Refused with a JSON-RPC error, with nothing saved:

| Error | `data.code` | When |
|-------|-------------|------|
| `-32000` | `FILE_DECLINED` | The person cancelled, or the page asked again within 3 seconds of a cancel |
| `-32000` | `FILE_PENDING` | Another file, or a delete's confirmation, is waiting for the person to answer (in the mobile app, also while a file's share sheet or folder picker is open), or a base's PDF is open, in WayAI's viewer or on Android in another app |
| `-32000` | `FILE_BUDGET_EXCEEDED` | The person was asked 10 times in the last 10 minutes |
| `-32000` | (none) | Not available here: an older mobile or web app version |
| `-32602` | `FILE_TYPE_NOT_ALLOWED` | `mimeType` is not exactly one of the five types |
| `-32602` | `FILE_TYPE_MISMATCH` | A blob's first bytes are not its type's |
| `-32602` | `FILE_TOO_LARGE` | The text is over 5 MiB of UTF-8, or the blob over 5 MiB of bytes |
| `-32602` | (none) | Not one embedded resource with `uri` and the content its type takes (`text` for CSV or text, base64 `blob` for a PDF, xlsx or docx): a `resource_link`, two files, both or neither, a blob that is not base64, another field; or a `blob` to a host older than this |
| `-32603` | (none) | The browser or the phone would not take the file just then |

```js
// hostCapabilities from the ui/initialize answer
if (hostCapabilities.downloadFile) {
  exportButton.hidden = false;
  exportButton.onclick = () => {
    const cell = (value) => {
      let text = String(value ?? '');
      if (/^[=+\-@\t\r]/.test(text)) text = `'${text}`;
      return /[",\n\r]/.test(text) ? `"${text.replaceAll('"', '""')}"` : text;
    };
    const csv = '\uFEFF' + [['Name', 'Time'], ...rows.map((r) => [r.name, r.time])].map((r) => r.map(cell).join(',')).join('\r\n');
    request('ui/download-file', { contents: [{ type: 'resource', resource: { uri: 'file:///results.csv', mimeType: 'text/csv', text: csv } }] })
      .catch(() => {}); // cancelled, or not available just then: nothing to do
  };
}
```

### Saving a Base's File for the Person

On web and in the mobile app, a page of either audience may hand the person a PDF or an image a knowledge base holds as a [file](bases/files.md) (a manual, a price list): WayAI's own request `wayai/save-file`, with `{ tool, path }`, a file `get` tool the manifest declares and the file's full path, and optionally `name`. The host reads the file itself, through the same checks as a call of that tool (who may read it, on a user page only what the base shows that person), then asks the person in the same dialog as a page's own file, naming the file's real name and size, and saves it the same way. The page never receives the file's bytes or a link to it, and is answered empty.

- **What it saves:** a PDF, PNG, JPEG, WebP or GIF of at most 5 MiB (5,242,880 bytes) as stored. The host checks the type the file was stored with and its first bytes; never HTML, SVG or any other type.
- **Its name:** `name` if the page gives one, else the path's last part, as written, never read as a link (`Invoice #42` keeps its `#`, `100%` its `%`), with characters a file system refuses taken out (`\ / : * ? " < > |` and control characters: `Invoice #42?` is saved as `Invoice #42.pdf`), at most 120 characters, always ending with its type's extension (`.pdf`, `.png`, `.jpg`, `.webp`, `.gif`; a JPEG's `.jpeg` becomes `.jpg`): `report.html` for a PDF is saved as `report.html.pdf`. The mobile app also turns `% # [ ] ;` into `_`, takes out characters that draw nothing or reverse the text, makes a run of blanks one space, and cuts a name past 200 bytes (counted with each accent apart from its letter, so `é` takes three), keeping its extension (`Invoice #42` is saved as `Invoice _42.pdf`), and its confirmation names the file that way.
- **How often:** it shares a page's own files' asks (10 in any 10 minutes, one at a time). Each read also counts toward the file reads' limit, 10 a minute per person across the hub's pages, and the page's call [Limits](#limits), whether or not the person saves.
- **How to tell it is available:** `wayai.methods` lists `"wayai/save-file"` (and `"wayai/read-image"`, [Showing an Image From a File](#showing-an-image-from-a-file)). A web or mobile app version older than this lists neither and answers both `-32601`, so a page must work without them: offer the download only when it is listed.

Refused with a JSON-RPC error, with nothing saved or shown:

| Error | `data.code` | When |
|-------|-------------|------|
| `-32000` | `FILE_NOT_GET_TOOL` | `tool` is not one of its toolset's file `get` tools (an MCP Server tool, a file `list`, a record tool) |
| `-32000` | `FILE_TYPE_NOT_ALLOWED` | The file is stored as another type: not one of the five to save, not an image to show |
| `-32000` | `FILE_TYPE_MISMATCH` | The file's first bytes are not its type's |
| `-32000` | `FILE_TOO_LARGE` | The file is over 5 MiB |
| `-32000` | `FILE_READ_REFUSED` | The read was refused, with its reason: no such file, one this person may not read (on a user page, a file not shown to them reads as not found), or a `tool` the manifest does not declare |
| `-32000` | `FILE_READ_BUDGET_EXCEEDED` | 10 files read by this person in the last minute, or the page's or the hub's call [Limits](#limits) reached (a read counts toward both); `retry_after_seconds` says how long to wait |
| `-32000` | `FILE_READ_UNAVAILABLE` | The file could not be read just then: offline, or a fault on WayAI's side |
| `-32000` | `PAGE_REVISION_STALE`, `PAGE_USER_UNAVAILABLE` | As for a tool call ([the refusal table](#loading-empty-and-error-states)) |
| `-32000` | `FILE_DECLINED`, `FILE_PENDING`, `FILE_BUDGET_EXCEEDED` | `wayai/save-file` only: as for a page's own file ([Saving a File for the Person](#saving-a-file-for-the-person)); `FILE_PENDING` also while another `wayai/save-file` is being read |
| `-32000` | `STEP_LEFT` | `wayai/save-file` only: the person went Back or Forward to another [step](#adding-a-step-to-back) of the page before the file was read |
| `-32602` | (none) | Not `{ tool, path }` (with `name` on a save only), or another field |
| `-32601` | (none) | Not available here: an older web or mobile app version |

```js
// get_invoices: a file get tool over the invoices' folder
if ((hostContext.wayai.methods || []).includes('wayai/save-file')) {
  downloadButton.hidden = false;
  downloadButton.onclick = () => request('wayai/save-file', { tool: 'get_invoices', path: invoice.file })
    .catch(() => {}); // cancelled, refused or not available just then: the page goes on
}
```

### Showing and Saving a File on a Record

A [tool of a Postgres base](bases/postgres-bases.md#files-of-a-conversation) that answers with a column of the type `file` gives the page a short name there, `base-file/…`, and under `files.open` of the same answer each such file's `name` (the short name), `file_name`, `content_type` and `size`. A file that this person may not see has words in place of the name. On web, a page of either audience asks the host for the file by it: `wayai/read-image`, `wayai/open-file` or `wayai/save-file`, with `{ tool, file }`, the tool that answered and the short name, and nothing else. It works where files on records are open for the base.

| Request | Which file | What happens |
|---------|-----------|--------------|
| `wayai/read-image` | A PNG, JPEG, WebP or GIF by its first bytes, up to 5 MiB | The page gets `{ url, mimeType, size }`, `url` a `data:` URL. The host keeps it while the page is open, so asking again costs nothing |
| `wayai/open-file` | A PDF by its first bytes, up to 25 MiB | The host draws it in its own viewer, on the person's click in the page ([Opening a Base's PDF](#opening-a-bases-pdf)) |
| `wayai/save-file` | **Every type**, up to 25 MiB | The host asks the person first, by the file's name and size, and only then reads it and saves it as a download. WayAI never opens it, and doesn't check what is in it |

- **The name lives 15 minutes**, for this person, in this page, and ends sooner when the page's or the base's access changes. Then the request is refused with `FILE_READ_REFUSED`: call the tool again and use the name in its answer. Never keep one in the page's state or in a link. An agent's short name opens nothing in a page, nor a page's in an agent.
- **The name of the saved file** is the one it was brought with, and the page can't choose another. Its real ending always shows: characters that hide it or reverse the text are taken out, and a name too long is cut in its middle.
- **How often:** 120 pictures a minute for each person, and 10 files a minute to open or save, counted with the files of [Saving a Base's File for the Person](#saving-a-bases-file-for-the-person). Load a list's pictures as they come into view.
- **How to tell it is available:** the host context's `wayai.recordFiles` is `true`. The mobile app doesn't have it yet, and it and an older web app answer `-32602`: show the file's name alone there.

The refusals are those of [Saving a Base's File for the Person](#saving-a-bases-file-for-the-person), with the sizes of this table. A file that is no such picture or PDF by its first bytes is refused with `FILE_TYPE_MISMATCH`, whatever type it was stored as, and `FILE_TYPE_NOT_ALLOWED` is never answered here.

```js
// order.photo: the column of the type file; answer: the structuredContent of the list_orders call it came with
const photo = (answer.files?.open || []).find((file) => file.name === order.photo);
if (hostContext.wayai.recordFiles && photo) {
  const image = await request('wayai/read-image', { tool: 'list_orders', file: photo.name }).catch(() => null);
  if (image) img.src = image.url;
  saveButton.textContent = `Save ${photo.file_name}`;
  saveButton.onclick = () => request('wayai/save-file', { tool: 'list_orders', file: photo.name }).catch(() => {});
}
```

### Opening a Base's PDF

On web (the browser and the desktop app) and in the mobile app, a page of either audience may show the person a PDF a base holds as a [file](bases/files.md) (a tender's notice, a signed contract) without saving it: WayAI's own request `wayai/open-file`, with `{ tool, path }`, a file `get` tool the manifest declares and the file's full path. The host reads the file itself, through the same checks as [`wayai/save-file`](#saving-a-bases-file-for-the-person), and on web and iOS draws it in its own viewer over the page, which names the file and carries **Close**; on web it names the page too and carries **Save**. The page never receives the file's bytes or a link to it, is answered empty once the file opens, and is not told when it closes.

- **What it opens:** a PDF of at most 5 MiB (5,242,880 bytes) as stored, its first bytes checked. Any other type is refused, images included: show those in the page ([Showing an Image From a File](#showing-an-image-from-a-file)).
- **On the person's click, tap or key press.** Send it from the control they pressed, never as the page loads. The host reads the click before it reads the file, so a slow read does not lose it; a call the page awaits first may. In the iOS app, a control activated without touching the screen (a keyboard, a screen reader) within 6 seconds of WayAI's last message to the page, a tool's answer and this refusal included, is refused: tell the person to wait a few seconds before trying again.
- **On Android, another app opens it.** WayAI asks first, every time, in its own dialog, which names the page and the file and says that another app opens it and may keep a copy: **Cancel** opens nothing (`FILE_DECLINED`), and **Open** opens it in the app the phone has for PDFs. The page may hear the empty answer only when the person is back in WayAI. On a phone with no such app, the person is asked to save the file instead, as with [`wayai/save-file`](#saving-a-bases-file-for-the-person): that counts toward the files they are asked to save, and is answered as a save is.
- **One at a time.** It counts with the host's other dialogs: one open at a time, on Android until the person is back in WayAI. For 6 seconds after the person closes the viewer, cancels or is back, the page's next `wayai/open-file` is refused.
- **On a narrow window** on web (under 1,024 pixels), and in a browser that shows no PDFs itself, the host's dialog offers **Open PDF**, which opens the file in a tab of its own, and **Save**, in place of the framed file.
- **Links inside the PDF** do nothing on iOS, and on Android do what the app that opened it does. On web they are the browser's: they follow neither the page's `link_hosts` nor WayAI's link dialog. In Chrome a link clicked in the viewer takes the whole WayAI tab to its address, and the browser asks the person first: staying keeps the page and what they typed, leaving loses what the page has not saved. While the viewer shows a framed file, reloading or closing the tab asks too. In the desktop app the link opens in the system's browser and nothing asks. Open only files whose source the hub trusts.
- **How often:** opening one does not count toward the 10 files a person is asked to save. Each read counts toward the file reads' limit, 10 a minute per person across the hub's pages, and the page's call [Limits](#limits).
- **How to tell it is available:** `wayai.methods` lists `"wayai/open-file"`. An older web or mobile app version and a browser that does not report clicks do not list it and answer it `-32601`: offer `wayai/save-file` there.

Refused with a JSON-RPC error, with nothing shown: the codes of [Saving a Base's File for the Person](#saving-a-bases-file-for-the-person) that a read answers, `FILE_TYPE_NOT_ALLOWED` for anything but a PDF, and:

| Error | `data.code` | When |
|-------|-------------|------|
| `-32000` | `FILE_OPEN_NO_CLICK` | The person did not just click, tap or press a key in the page, or another of WayAI's dialogs closed less than 6 seconds ago. In the iOS app, also a control activated without touching the screen within 6 seconds of WayAI's last message to the page, this refusal included |
| `-32000` | `FILE_OPEN_COOLDOWN` | Less than 6 seconds ago, the person closed the viewer or, on Android, cancelled, came back from the app that opened the file, or answered the request to save it |
| `-32000` | `FILE_DECLINED` | Android only: the person cancelled |
| `-32000` | `FILE_BUDGET_EXCEEDED` | Android only, on a phone with no app for PDFs: the person was asked to save 10 files in the last 10 minutes |
| `-32000` | `FILE_PENDING` | Another file is being read or shown, on Android until the person is back in WayAI, or another of WayAI's dialogs is open |
| `-32000` | `STEP_LEFT` | The person went Back or Forward to another [step](#adding-a-step-to-back) of the page before the file opened |
| `-32602` | (none) | Not `{ tool, path }`, or another field |
| `-32601` | (none) | Not available here |

```js
// get_notices: a file get tool over the notices' folder
const methods = hostContext.wayai.methods || [];
const method = ['wayai/open-file', 'wayai/save-file'].find((m) => methods.includes(m));
if (method) {
  viewButton.hidden = false;
  viewButton.textContent = method === 'wayai/open-file' ? 'View' : 'Download';
  viewButton.onclick = () => request(method, { tool: 'get_notices', path: notice.file })
    .catch((error) => showNotice(error)); // e.g. closed a moment ago: ask them to try again
}
```

### Printing the Page's View

On web (the browser and the desktop app), a page of either audience may print what it shows: an order, a day's list. It is WayAI's own request, `wayai/print`, since MCP Apps has none. The page sends a copy of its view as HTML, and the host prints that copy in a frame of its own that runs no script, under the page's own policy, so nothing in it reaches the network but a library's files; the browser's print dialog, where the person may still cancel, is the only dialog. The page itself cannot print or open a browser dialog (`window.print()`, `alert()` do nothing; its own `<dialog>` works), and learns nothing of whether the person printed: the answer is the same.

- **What it takes:** `{ html }`, the page's view as a string: `document.documentElement.outerHTML` prints the page as it is now, its own styles, `@media print` rules included. Or send a document made for paper (an order laid out for A4); it gets WayAI's base stylesheet and font as the page does.
- **What the copy keeps:** its markup only. No script runs in it, so what a script drew lives only in the page: write a field's typed value into its `value` attribute (a checkbox's `checked`, a `<textarea>`'s text, a `<select>`'s `selected` option) before copying, and a `<canvas>` as an `<img>` of its `toDataURL()`. Images print only as `data:` URLs.
- **How it looks:** always in the light theme (the host sets `data-theme="light"` on the copy, whatever theme the person uses), and titled as the page when the copy has no `<title>` of its own.
- **Its size:** at most 5 MiB (5,242,880 bytes) of UTF-8, `data:` images included. A larger copy is refused whole, never cut.
- **How often:** at most 10 prints in any 10 minutes, across every page open in that app window. Never while another of the host's dialogs (a delete's confirmation, a file to save, a base's PDF) is open.
- **How to tell it is available:** the host context's `wayai.methods` names `wayai/print`. The mobile app, older web versions and `wayai page check` answer it `-32601` (method not found), and `wayai page check` lists it under **Refused**, so a page must work without it: show a print button only where `wayai.methods` names it.
- **Send it when the person asks** (a **Print** button), never as the page starts.

Refused with a JSON-RPC error, with nothing printed:

| Error | `data.code` | When |
|-------|-------------|------|
| `-32000` | `CONFIRMATION_PENDING` | A delete's confirmation, or a file to save, is waiting for the person to answer, or a base's PDF is open in WayAI's viewer |
| `-32000` | `PRINT_BUDGET_EXCEEDED` | The pages in that app window started 10 prints in the last 10 minutes |
| `-32601` | (none) | Not available here: the mobile app, an older web version, `wayai page check` |
| `-32602` | `PRINT_TOO_LARGE` | The copy is over 5 MiB of UTF-8 |
| `-32602` | (none) | No `html`, `html` empty or not a string, or a field other than `html` |

```js
// wayai.methods from the ui/initialize answer
if ((hostContext.wayai.methods ?? []).includes('wayai/print')) {
  printButton.hidden = false;
  printButton.onclick = () => {
    // The copy runs no script: put what the person typed into the markup.
    for (const field of document.querySelectorAll('input')) {
      if (field.type === 'checkbox' || field.type === 'radio') field.toggleAttribute('checked', field.checked);
      else field.setAttribute('value', field.value);
    }
    for (const area of document.querySelectorAll('textarea')) area.textContent = area.value;
    for (const option of document.querySelectorAll('option')) option.toggleAttribute('selected', option.selected);
    request('wayai/print', { html: document.documentElement.outerHTML })
      .catch(() => {}); // not available just then: nothing to do
  };
}
```

### Keeping the Page's State for the Person

A page may keep one small value of its own for the person using it, so a reload, the next visit or a new version of the page finds it again: the tab or filter they chose, a draft they were typing. The page's frame has no storage of its own ([The Sandbox](#the-sandbox-what-a-page-cannot-do)), so it asks the host, which keeps the value in the app's own storage on that device. Both are WayAI's own requests, on web and in the mobile app.

- **What it keeps:** one string per page, the page's whole state: `JSON.stringify` an object to keep several things. `wayai/set-state` with `{ value }` replaces it, and `{ value: null }` removes it. `wayai/get-state` answers `{ value }`, `null` when nothing is kept or the device cannot read it just now (the browser blocks storage, or the mobile app's storage is not open): a page cannot tell the two apart.
- **Whose and where:** the person signed in, on this device only: it never reaches another device, another person, the agent or WayAI's servers. Kept per hub and per page (`slug`) and per audience, so a preview and its production hub keep separate state. A new version of the page reads what an older one kept: write a version into your value and drop what you no longer read. A page renamed to another slug starts empty; a page removed and pushed again under the same slug reads what the same person kept.
- **Lossy:** signing out clears it, on web and in the mobile app, and so does another person signing in on that browser or phone. Past the person's limits the page written longest ago loses its state first. The mobile app may not have its storage open (offline at launch). Always start from a sensible default when it reads `null`.
- **Not a place for secrets or shared data.** It grants nothing, the page's own code reads it, and it sits on the person's device. Data other people need, or that must not be lost, belongs in the base through the page's tools.
- **Its size:** at most 16 KiB (16,384 bytes) of UTF-8 per page, refused whole, never cut. A person keeps state for at most 64 pages on one device, 1 MiB in all as stored, where a quote or a control character takes more room than it does in the value.
- **When to write:** when the state changes, not on every keystroke: wait until typing pauses. Read it once, as the page starts.
- **How to tell it is available:** the host context's `wayai.methods` names both. Older web and mobile app versions answer both `-32601` (method not found), so a page must work without them. `wayai page check` answers both from its run's memory, empty as each run starts.

Refused with a JSON-RPC error, the state kept before left as it was (`wayai/get-state` is refused only for its params):

| Error | `data.code` | When |
|-------|-------------|------|
| `-32000` | `STATE_UNAVAILABLE` | `wayai/set-state` only: the device could not keep it just now (the browser blocks storage or it is full, or the mobile app's storage is not open) |
| `-32601` | (none) | Not available here: an older web or mobile app version |
| `-32602` | `STATE_TOO_LARGE` | `value` is over 16 KiB of UTF-8 |
| `-32602` | (none) | `value` neither a string nor `null`, a field other than `value`, or any field on `wayai/get-state` |

```js
// wayai.methods from the ui/initialize answer
const keepsState = (hostContext.wayai.methods ?? []).includes('wayai/set-state');
let view = { v: 1, tab: 'open', note: '' };
if (keepsState) {
  const kept = await request('wayai/get-state', {}).catch(() => null);
  try {
    const read = JSON.parse(kept?.value ?? 'null');
    if (read?.v === 1) view = { ...view, ...read };
  } catch { /* not ours to read: keep the default */ }
}
let pending;
function keep() {
  if (!keepsState) return;
  clearTimeout(pending);
  pending = setTimeout(() => request('wayai/set-state', { value: JSON.stringify(view) }).catch(() => {}), 500);
}
```

## Live Refresh

On web and in the mobile app, an open team page, a hub's or an app's, hears when the data its tools reach may have changed, and a user page hears when the person comes back to it. The host context carries a number, `wayai.refresh`, and `host-context-changed` carries a new one each time WayAI raises it. Keep the value from `ui/initialize`, and read again when a later one differs:

```js
let refresh;   // hostContext.wayai.refresh from the ui/initialize answer

function onContextChanged(changed) {   // each host-context-changed's params
  // `wayai` arrives whole whenever any of its fields changes (a theme switch too), so compare.
  if (changed.wayai && changed.wayai.refresh !== refresh) {
    refresh = changed.wayai.refresh;
    loadAthletes();   // the reads behind what is on screen
  }
}

let reading = false;
let again = false;
async function loadAthletes() {
  if (reading) { again = true; return; }   // a raise during a read: read once more after it, never several at once
  reading = true;
  try {
    do { again = false; await readAndDraw(); } while (again);
  } finally { reading = false; }
}
```

- **What raises it on a team page:** a change in a base that one of the page's Base Toolset connections reaches, in that connection's environment, and the app's live connection coming back after a drop. Changes made while the connection was down are not replayed; the raise on its return stands for them.
- **It is a hint, and it can be wrong both ways.** It says that something in those bases may have changed, never what. It rises for changes your page does not show. It can also miss one: when a base changes several times within about 5 seconds, only the first change may raise it (on a [Postgres base](#a-page-over-a-postgres-base) the last one does too). So do not wait for it after your page's own writes: draw what they answered, which is the truth, or read again.
- **Your page's own change on a [Postgres base](#a-page-over-a-postgres-base) raises nothing once the page has read again.** What counts is a read through the same connection, sent after the change was answered, that answers without an error: WayAI cannot tell which list it was, so a read after a save is of everything on the screen that the save can change. With no such read begun, as when the page drew the answer, it rises, about a second after the signal of the change arrives. Another person's change, and a change whose answer was lost, raise it as always. So can your own, now and then.
- **It rises at most once until your page reads.** After a raise, WayAI raises it again only once a tool call your page makes has been answered, then once for every change since. While the page is hidden (another browser tab is in front, or the mobile app is in the background), it does not rise; it rises once when the page is shown again.
- **Every read counts toward the call limits** ([Limits](#limits)). Read again only what the page shows, start those reads together, and keep what is drawn on screen until they answer.
- **On a user page it rises only when the person comes back.** A change signal does not say whose record changed, so a user page never hears of changes in the base, which would tell a user of other users' activity. Its `wayai.refresh` rises when the person comes back to it, at most once until the page reads, as above: on web, when the app's browser tab is shown again after it was hidden; in the mobile app, when the app comes back from the background, or the conversation's screen is shown again with the page open. Read again then, when the viewer asks, and after a write of the page whose answer does not hold all that it changed.
- **Where it does not exist:** on a team page in a mobile app not yet updated to it, which never raises `wayai.refresh`, so a page still works without it.

## Designing a Page

How a page looks, its layout, type, components and words, is yours: design it with your own design guidance, inside what this section says a page must do. The rest of the section is what that guidance cannot know: what the host draws around a page, and what it hands every page to build with, WayAI's tokens, base classes and kit, which give a page the app's look. Nothing here is enforced: push warns about a few of these rules ([The Design Warnings](#the-design-warnings)) and never refuses a page for its design.

### What a Page Must Do

Whatever its look:

- **Both themes.** Follow the viewer's light or dark theme ([Light and Dark Mode](#light-and-dark-mode)). A page with colors of its own gives each a value for each theme, as custom properties under `:root[data-theme="light"]` and `:root[data-theme="dark"]`.
- **Contrast.** Body text reaches 4.5:1 on what it sits on, in both themes ([Accessibility](#accessibility)).
- **Keyboard.** Real controls, a visible focus ring, labels ([Accessibility](#accessibility)).
- **Loading, empty and error states** for everything it reads from a tool, the host's refusals among the errors ([Loading, Empty and Error States](#loading-empty-and-error-states)).
- **Its people's language.** Its text is in the language its people read, and `<html lang>` names it ([Language](#language)).
- **Nothing the host already draws** ([What the Host Draws](#what-the-host-draws)).

### What the Host Draws

The host draws these outside the page's frame, in WayAI's look and the viewer's app language, and the page cannot cover or restyle them:

- **A bar above the page:** the page's title, the hub's name under it, **View only** when the viewer may run only the page's Base Toolset read tools, and a close, or a back to the **Apps** list where the page takes the list's place (a narrow screen, the mobile app's **Apps** tab). In the mobile app the page fills a full-screen sheet, which dragging the bar down, or Android's back, closes too; on a page opened from another, or on a step, the bar's back and Android's back return to the page or step before instead, and the bar shows the close.
- **On web, the list of pages beside it** in the **Apps** entry, which the person may hide, and show again from the bar. A page opened from another is a new entry in the browser's history, so Back returns to the page before.
- **Its confirmations and notices:** it asks the person before [some deletes](#writing-a-page-as-an-mcp-apps-view) run and before a file is saved, and says when the page is not available, or was updated since it opened (offering a reload). On the web it offers the reload too when what the person may do on the page, a tool's schema, the person's name or the hub's time zone changed.

So a page:

- starts with its content, never with its own title or its hub's name;
- draws no close, no back and no list of the hub's pages: it opens another page with a link ([Linking to Another Page](#linking-to-another-page));
- with several sections, shows them as a strip of tabs at its top, right under the host's bar (`wayai-tabs`, [Controls, Dialogs and Icons](#controls-dialogs-and-icons)).

### WayAI's Look or the Page's Own

`design:` in `page.yaml` says which look a page takes, on a team page or a user page alike:

- **`app`**, the default when it is unset: the page looks like the WayAI app, built the way the rest of this section says.
- **`free`**: the page has a look of its own, its colors, type and layout chosen by you. It sets aside this section's advice on WayAI's look: styling with the tokens rather than fixed colors ([Styling With the Tokens](#styling-with-the-tokens)), and the app's base classes, type scale and radii. Push no longer warns about hard-coded colors on it; every other design warning still applies.

The field changes push's warnings and nothing else. Under either value the page gets the same base stylesheet and app font ([What Every Page Gets](#what-every-page-gets)), so the tokens and base classes stay available to a `free` page, which may use as many of them as it likes, and any rule it writes wins over them. The host's bar around the page and its confirmations keep WayAI's look under both, and [What a Page Must Do](#what-a-page-must-do) holds under both.

### Start From the Scaffold

```bash
wayai page new results                          # pages/results/page.yaml and pages/results/index.html
wayai page new review-queue --title "Review queue" --hub support
wayai page new my-results --audience users  # a user page
wayai page new intake --starter form-steps      # a form in steps
```

`wayai page new <slug>` writes a starter page into a hub folder, found by `wayai push`'s hub steps: the one `--hub` names, else the hub folder you are in, else the workspace's `default_hub`, else its only preview or new hub folder. Base folders and `default_base` play no part. `--title` sets what menus show (the slug in words by default), and `--audience` is `team`, the default, or `users`. A user page starts with `show_in_conversation: true`, no tools and no `user_writes`, so it only reads; add its tool from a Base Toolset connection ([User Pages](#user-pages)): what the comments in its `page.yaml` say of record types is for a base of the [earlier form](bases/README.md#a-base-of-the-earlier-form). It never overwrites a file. Before writing anything, it refuses a slug that is not a folder name and any other audience in the words push refuses them in, and it refuses a production mirror's folder and a hub folder already holding 20 pages.

`--starter` picks what the page starts as:

| Starter | What it shows | What you fill in |
|---------|---------------|------------------|
| `list` (the default) | Its records as one card per row on a narrow frame, and as a table once its container is 560px wide | `LIST_TOOL`; `nameOf` and `updatedOf` |
| `dashboard` | Stat tiles, a bar chart of the records per value of one field, and the latest updated; a notice when the list was cut | `LIST_TOOL`, a list read whole ([Loading a Whole Catalogue](#loading-a-whole-catalogue)); `GROUP_FIELD` |
| `list-detail` | A list beside the picked record's fields, stacked on a phone, where picking a record moves the focus to them | `LIST_TOOL`; `nameOf` and `factsOf` |
| `form-steps` | A form in steps, the last a review, saved through one write tool; Save is disabled for a viewer at `read` | `SAVE_TOOL`, the fields of `STEPS`, and `argumentsOf` ([Saving a Form to a Record](#saving-a-form-to-a-record)) |

Each starter passes push as written, with no design warning. Each already does what the rest of this section asks:

- it is styled only with the tokens, the base classes and the kit;
- it speaks the MCP Apps messages by hand: no SDK to inline;
- it follows the viewer's theme, and pads itself by the safe-area insets;
- it shows loading, empty and error states, the host's refusal codes among the errors. Its loading state is a plain "Loading…": once you have shaped its rows, draw it as [Loading, Empty and Error States](#loading-empty-and-error-states) asks;
- it leaves its title to the host's bar;
- its text is English, in one `STRINGS` table, and `<html lang="en">` says so: rewrite the strings in the language the page's people read and set `lang` to match ([Language](#language));
- it reads its list again when `wayai.refresh` rises ([Live Refresh](#live-refresh)); `form-steps` reads nothing.

To make it work on your records, add its tool to `page.yaml`'s `tools` and put its name at the top of the page's script, as `wayai page new` prints, then shape the functions the table names to your records' fields. **The starters read the rows as a list under `data`, and a record's fields under `row.data`:** for a tool of a Postgres base with `-- pages`, take the rows from `body.data.rows` and the fields from the row itself. `form-steps` saves through a write tool, which a team page's team users without a grant run only under `team_writes: true`, and a user page's users only under `user_writes: true`. To show an image a base holds as a file, pass a file `get` tool's answer to its `fileImageSrc` ([Showing an Image From a File](#showing-an-image-from-a-file)).

### What Every Page Gets

- **WayAI's base stylesheet**, placed before anything the page writes: every token for both themes, `body` defaults (the app font, 14px text, the theme's text and background colors, no margin), and the base classes. All of it sits in the `wayai-base` cascade layer, so any rule your page writes outside a layer wins over it, whatever its specificity. So does a rule in a layer of your own: `wayai-base` is declared first. One exception: a dropdown `<select class="wayai-input">`, one with neither `multiple` nor `size`. WayAI draws its arrow in place of the browser's, so the select is as tall as the fields beside it in every browser, and holds that arrow against your own rules: your `background` changes the select's fill and never the arrow, and your `padding` its top, its bottom and, where the text runs left to right, its left side. For an arrow of your own, leave `wayai-input` off the select.
- **The app font**, Plus Jakarta Sans, as `--font-sans`, already loaded.
- **Neither counts toward the page's 512 KiB.** Do not inline them.
- **The host context** in the answer to `ui/initialize`:

| Field | What it holds |
|-------|---------------|
| `theme` | `light` or `dark`: the appearance the viewer chose in WayAI |
| `locale` | `en`, `pt` or `es`: the viewer's app language, which WayAI's own text around the page is in ([Language](#language)) |
| `styles.variables` | Every MCP Apps standard style variable, at the current theme's values |
| `wayai.styles.variables` | WayAI's own tokens ([Styling With the Tokens](#styling-with-the-tokens)), at the current theme's values |
| `wayai.page` | The page's `slug` and `title` |
| `wayai.params` | The values the page was opened with ([`params`](#the-manifest)). A `wayai/replace-params` or `wayai/push-params` does not change it |
| `wayai.currentParams` | The page's params now: what it opened with, last sent itself, or returned to with Back or Forward ([Adding a Step to Back](#adding-a-step-to-back)). Present only where the page may add steps; elsewhere read `wayai.params` |
| `wayai.methods` | The WayAI requests the host answers: `"wayai/open-page"` and `"wayai/replace-params"` ([Linking to Another Page](#linking-to-another-page)), then `"wayai/push-params"` ([Adding a Step to Back](#adding-a-step-to-back)), then, on web only, `"wayai/print"` where the host prints ([Printing the Page's View](#printing-the-pages-view)), then `"wayai/get-state"` and `"wayai/set-state"` ([Keeping the Page's State for the Person](#keeping-the-pages-state-for-the-person)), then `"wayai/save-file"` and `"wayai/read-image"` ([Saving a Base's File for the Person](#saving-a-bases-file-for-the-person)), then `"wayai/open-file"` ([Opening a Base's PDF](#opening-a-bases-pdf)), then `"wayai/pick-person"` where the person may choose someone ([Asking the Person to Choose Someone](#asking-the-person-to-choose-someone)), then `"wayai/open-approval"` where an approval's card can open over the page ([When a Call Waits for Approval](#when-a-call-waits-for-approval)). Check for the one you need, never the whole list. Absent in a mobile app version older than this |
| `wayai.downloadTypes` | The types `ui/download-file` saves: `"text/csv"`, `"text/plain"`, `"application/pdf"`, the xlsx type and the docx type, only where `hostCapabilities.downloadFile` is present ([Saving a File for the Person](#saving-a-file-for-the-person)). Absent in a web or mobile app version older than this, which answers a `blob` `-32602` |
| `wayai.recordFiles` | `true` where `wayai/save-file`, `wayai/read-image` and `wayai/open-file` take a file on a record, `{ tool, file }` ([Showing and Saving a File on a Record](#showing-and-saving-a-file-on-a-record)). Absent in the mobile app and in an older web app |
| `wayai.viewer` | Who is using the page, from their sign-in: `displayName`, and on a team page `personId` ([Knowing Who Uses the Page](#knowing-who-uses-the-page)). Each field may be absent |
| `wayai.hub` | `timeZone`: the hub's time zone, an IANA name. Absent when the hub states none ([Knowing Who Uses the Page](#knowing-who-uses-the-page)) |
| `wayai.connections` | Each [MCP Server connection](#mcp-server-tools) the page declares, in `page.yaml`'s order: `connection` (its name) and `credential` (`hub`). Absent when it declares none, and in a mobile app version older than this |
| `wayai.heldCalls` | The person's own calls on this page that wait, or waited, for approval, each with its `status` ([When a Call Waits for Approval](#when-a-call-waits-for-approval)). Absent where the page's calls never wait |
| `wayai.viewerLevel` | `write` when the viewer may run every tool the page declares, `read` when only its Base Toolset read tools, never an MCP Server tool ([Who Sees a Team Page](#who-sees-a-team-page)); on a user page, `write` when it sets `user_writes: true` ([User Pages](#user-pages)). Hide or disable write controls at `read`; the platform refuses those calls anyway |
| `wayai.refresh` | A number WayAI raises when the person comes back to a user page, or when a team page's data may have changed, on web and in the mobile app ([Live Refresh](#live-refresh)) |
| `platform` | `web` in the web app, `mobile` in the mobile app |
| `containerDimensions` | The page's frame: `width` and `height` in CSS pixels |
| `safeAreaInsets` | How far the device's safe area reaches into the frame, per side, in CSS pixels |

Once the page sends `ui/notifications/initialized`, a change reaches it as `ui/notifications/host-context-changed`, carrying only the fields that changed: a theme switch, a language switch, a resize of its frame, a change of its safe-area insets, a rise of `wayai.refresh`, a change in `wayai.heldCalls`, or a Back or Forward between its own steps. A change under `wayai` carries the whole of `wayai`, so compare `wayai.currentParams` with the view you show. A change made before `initialized` arrives right after it.

### Styling With the Tokens

Style with the tokens, never with fixed colors: a token holds each theme's value, so a page written with them follows the viewer's theme. Every token is a CSS custom property the base stylesheet sets on `:root`.

**The MCP Apps standard style variables.** A page written for another MCP Apps host reads these too.

| Family | Names |
|--------|-------|
| Backgrounds | `--color-background-{primary,secondary,tertiary,inverse,ghost,info,danger,success,warning,disabled}` |
| Text | `--color-text-{primary,secondary,tertiary,inverse,ghost,info,danger,success,warning,disabled}` |
| Borders | `--color-border-{primary,secondary,tertiary,inverse,ghost,info,danger,success,warning,disabled}` |
| Focus rings | `--color-ring-{primary,secondary,inverse,info,danger,success,warning}` |
| Fonts | `--font-{sans,mono}`, `--font-weight-{normal,medium,semibold,bold}` |
| Text sizes | `--font-text-{xs,sm,md,lg}-{size,line-height}`: 12, 14, 16 and 18px |
| Heading sizes | `--font-heading-{xs,sm,md,lg,xl,2xl,3xl}-{size,line-height}`: 16, 18, 22, 24, 32, 36 and 48px |
| Radii | `--border-radius-{xs,sm,md,lg,xl,full}`: 2, 4, 6, 8 and 12px, and a pill |
| Borders and shadows | `--border-width-regular`, `--shadow-{hairline,sm,md,lg}` |

**WayAI's own tokens**, for what the standard has no name for:

| Token | What it is for |
|-------|----------------|
| `--wayai-color-accent` | The brand accent: primary buttons, links, selection |
| `--wayai-color-on-accent` | Text and icons on the accent or on the danger fill |
| `--wayai-color-danger-fill` | A destructive action's fill, as `wayai-button--danger` uses it |
| `--wayai-color-card` | A card, list or table surface |
| `--wayai-color-input` | A form field's fill |
| `--wayai-color-input-border` | A form field's border |
| `--wayai-space-1` … `--wayai-space-6`, `--wayai-space-8`, `--wayai-space-10`, `--wayai-space-12` | Spacing: 4px times its number (`--wayai-space-3` is 12px) |
| `--wayai-control-height` | The least height of a button, field or list row: 40px, 44px under `pointer: coarse` |

```css
.summary { padding: var(--wayai-space-4); background: var(--wayai-color-card); border-radius: var(--border-radius-lg); }
.summary h2 { font-size: var(--font-heading-sm-size); color: var(--color-text-primary); }
.summary .delta { padding: 0 var(--wayai-space-1); border-radius: var(--border-radius-sm); background: var(--color-background-success); color: var(--color-text-primary); }
```

- **A color no token names**, such as a chart's series, goes in a custom property of your own (`--series-1`), with a value for each theme under `:root[data-theme="light"]` and `:root[data-theme="dark"]`.
- **A `var()` fallback is fine** (`var(--color-text-primary, #151619)`): the token is always set, so the fallback never shows.

### Light and Dark Mode

The base stylesheet opens in the viewer's theme. To follow a switch while the page is open, set `data-theme` on `<html>` from the host context's `theme`, at `ui/initialize` and on every `host-context-changed` that carries one; the base stylesheet's `:root[data-theme="light"]` and `:root[data-theme="dark"]` rules do the rest. The MCP Apps SDK's `applyDocumentTheme` does the same. A page that never sets it keeps the theme it opened in until it is reopened.

```js
function applyContext(changed) {   // the ui/initialize answer's hostContext, then each change
  if (changed.theme) document.documentElement.setAttribute('data-theme', changed.theme);
}
```

- Take the theme from the host context, never from `prefers-color-scheme`: the host context's is the appearance the viewer chose in WayAI.
- Each theme sets `color-scheme`, so form controls and scrollbars follow it.

### Layout and Spacing

- **Wrap the page in `wayai-page`**: full width on a phone, at most 960px wide and centered, padded 16px (24px from 640px wide). Add `wayai-page--wide` for a screen of tables and panels, at most 1440px wide ([Business Screens](#business-screens)).
- **Stack with `wayai-stack`** (12px apart) and lay out a row with `wayai-row` (wraps, 8px apart). Space everything else with the spacing tokens.
- **Type scale:** text is 14px (`--font-text-sm-size`). A section title is `wayai-title` (22px, semibold). Use `--font-text-xs-size` for captions and metadata, and `wayai-muted` for secondary text.
- **Radii:** cards, lists and tables use `--border-radius-lg`; buttons and fields `--border-radius-md`.

### The Base Classes

The host's stylesheet defines these. A modifier goes beside its block's class: `class="wayai-button wayai-button--primary"`.

| Class | What it is |
|-------|------------|
| `wayai-page` | The page's content column |
| `wayai-stack` | A vertical stack |
| `wayai-row` | A horizontal row that wraps, its items centered |
| `wayai-title` | A section title |
| `wayai-muted` | Secondary text: hints, captions, metadata |
| `wayai-card` | A raised surface with a border, for a group of content |
| `wayai-button` | A button, or a link styled as one: outlined, at least `--wayai-control-height` tall |
| `wayai-button--primary` | The main action, filled with the accent |
| `wayai-button--danger` | A destructive action, filled with `--wayai-color-danger-fill` |
| `wayai-button--ghost` | A quiet action with no border or fill |
| `wayai-field` | A form field: its label, its control and a hint, stacked |
| `wayai-label` | A form label |
| `wayai-input` | A text input, select or textarea, full width |
| `wayai-list` | A list (`ul`/`ol`) on a card surface, rows divided |
| `wayai-list-item` | One row of a `wayai-list` |
| `wayai-table-wrap` | Wraps a `wayai-table`, so a wide table scrolls sideways instead of widening the page |
| `wayai-table` | A data table |
| `wayai-badge` | A small status label, with `wayai-badge--info`, `wayai-badge--success`, `wayai-badge--warning` and `wayai-badge--danger` |
| `wayai-alert` | A message block, informational by default, with `wayai-alert--success`, `wayai-alert--warning` and `wayai-alert--danger` |
| `wayai-empty` | An empty, loading or unavailable state: centered, muted |

```html
<main class="wayai-page">
  <form class="wayai-card wayai-stack" id="entry">
    <h2 class="wayai-title">New result</h2>
    <div class="wayai-field">
      <label class="wayai-label" for="time">Time</label>
      <input class="wayai-input" id="time" name="time" inputmode="decimal" required>
      <span class="wayai-muted">Seconds, e.g. 58.21</span>
    </div>
    <div class="wayai-row">
      <button class="wayai-button wayai-button--primary" type="submit">Save result</button>
      <button class="wayai-button wayai-button--ghost" type="reset">Clear</button>
    </div>
  </form>
  <div class="wayai-table-wrap">
    <table class="wayai-table">…</table>
  </div>
</main>
```

**`hidden` and the base classes.** A base class that sets `display`, such as `wayai-empty` or `wayai-stack`, wins over the browser's own rule for the `hidden` attribute, so a hidden element keeps showing. Add `[hidden] { display: none !important; }` to your styles, as the scaffold does.

### Controls, Dialogs and Icons

The host's stylesheet also styles the WayAI app's own controls. Each class goes on a native element, so it needs no script of WayAI's; your page's script opens a dialog, switches a tab or fills a progress bar as it would any element. They look the same in every browser and in the mobile app, follow the theme, and pass the contrast rules below in both themes.

| Class | Put it on | What it is |
|-------|-----------|------------|
| `wayai-tabs` | The element holding the tabs (`role="tablist"`) | A strip of tabs on a muted track; it scrolls sideways when the tabs do not fit. Holding radios, a segmented control ([Business Screens](#business-screens)) |
| `wayai-tab` | Each `<button role="tab">`, or `<a>` | One tab. Mark the open one `aria-selected="true"` (a link: `aria-current="page"`); show its panel and hide the others with `hidden` |
| `wayai-switch` | `<input type="checkbox" role="switch">` | An on/off switch |
| `wayai-checkbox` | `<input type="checkbox">` | A checkbox, with its checked and `indeterminate` states |
| `wayai-radio` | `<input type="radio">` | A radio button |
| `wayai-progress` | `<progress value max>`, or `<meter>` | A progress bar. With no `value` it shows an empty track: use `wayai-spinner` for a wait of unknown length. On a `<meter>`, a meter ([Business Screens](#business-screens)) |
| `wayai-avatar` | A `<span>` holding initials or an `<img>` | A round 40px picture of a person or thing |
| `wayai-accordion` | `<details>`, its `<summary>` the heading | A section that opens and closes; several stack as divided rows |
| `wayai-dialog` | `<dialog>` | A dialog box, opened by your script with `showModal()`. For a confirmation, add `role="alertdialog"` |
| `wayai-dialog--sheet` | Beside `wayai-dialog` | The dialog as a side sheet: full height, along the end edge |
| `wayai-dialog-actions` | The dialog's button row, such as its `<form method="dialog">` | Its buttons: stacked on a phone with the first one at the bottom, at the end from 640px |
| `wayai-tooltip` | A `<span>` around a focusable control and its tooltip | Shows the tooltip while the control is hovered or focused |
| `wayai-tooltip-content` | The tooltip's text: `role="tooltip"`, named by the control's `aria-describedby` | A short note above the control |
| `wayai-field-error` | The error's text, under a field's control | A field's error. Mark the control `aria-invalid="true"` too, which colors its border |
| `wayai-spinner` | An empty `<span role="status" aria-label="…">` | A small turning ring in the text color. It stops turning when the viewer asks for less motion, so give it a label or words beside it |
| `wayai-skeleton` | An empty block, sized by your styles | A still placeholder where content will load |
| `wayai-icon` | An empty `<span aria-hidden="true">`, beside one `wayai-icon--…` class | An icon, 16px, in the text color around it; set its `width` and `height` to resize it |

```html
<label class="wayai-row"><input type="checkbox" class="wayai-switch" role="switch" checked> Email me</label>

<button class="wayai-button wayai-button--danger" id="ask"><span class="wayai-icon wayai-icon--trash-2" aria-hidden="true"></span>Delete</button>
<dialog class="wayai-dialog" id="confirm" role="alertdialog" aria-labelledby="confirm-title">
  <h2 class="wayai-title" id="confirm-title">Delete Ana's result?</h2>
  <p>This cannot be undone.</p>
  <form method="dialog" class="wayai-dialog-actions">
    <button class="wayai-button" value="cancel">Cancel</button>
    <button class="wayai-button wayai-button--danger" value="delete">Delete</button>
  </form>
</dialog>
<script>
  const confirmBox = document.getElementById('confirm');
  document.getElementById('ask').addEventListener('click', () => confirmBox.showModal());
  confirmBox.addEventListener('close', () => { if (confirmBox.returnValue === 'delete') remove(); });
</script>
```

**Icons.** `wayai-icon` with one of: `wayai-icon--{check,x,plus,pencil,trash-2,search,filter,chevron-down,chevron-up,chevron-left,chevron-right,arrow-left,ellipsis-vertical,external-link,download,upload,copy,refresh-cw,calendar,clock,user,users,mail,phone,info,triangle-alert,circle-alert,circle-check,eye,lock,settings,file-text,send}`. They are the app's own icons, from Lucide (ISC licence), so they need no copy in your page and do not count toward its 512 KiB. Draw any other icon as inline `<svg>` in your HTML. An icon alone carries no meaning for a screen reader: give its button an `aria-label`.

- **No menu or popover.** They rest on the `popover` attribute, which the oldest browsers and phones WayAI supports lack. Show a short list of actions as buttons, or in a `wayai-dialog--sheet`.
- **Tooltips** appear on hover and on focus, so their control must be focusable, and a touch screen shows one only when that control takes focus. Keep what a tooltip says inessential, and keep it out of a `wayai-list`, a `wayai-table-wrap` or the list of a `wayai-split--sticky-list`, whose edges cut it off.
- **Dialogs.** `confirm()` and `alert()` do nothing in a page: ask in a `wayai-dialog` instead. A `<form method="dialog">` closes its dialog and sets `returnValue` to the button's `value`; Escape closes it too.

### Business Screens

The host's stylesheet also lays out the screens of an ERP or a CRM: toolbars, a list beside its detail, stat tiles, dense tables, forms in steps and charts drawn in CSS. Like the controls above, each class styles plain markup and needs no script of WayAI's: your page's script marks the state (`aria-current`, `aria-selected`, `aria-pressed`, `hidden`). The layout classes answer the frame's width, so each is right beside the list of pages, with that list hidden, and on a phone.

**Layout**

| Class | Put it on | What it is |
|-------|-----------|------------|
| `wayai-page--wide` | Beside `wayai-page` | A wider content column, at most 1440px, for a screen of tables and panels |
| `wayai-toolbar` | A `<div role="search">` or `<div role="toolbar">` | Search, filters and actions in a row that wraps. A `wayai-input-group` or text `wayai-input` in it grows to fill the line, which keeps the actions after it at the end; a `<select class="wayai-input">` keeps its own width, or the line's where its longest option is wider |
| `wayai-split` | A wrapper of two children | A list beside its detail: the first child a third of the width, the second the rest, from 720px wide; stacked below, the list first |
| `wayai-split--sticky-list` | Beside `wayai-split` | From 720px the list stays in view while a long detail scrolls, and scrolls on its own when it is taller than the frame. Its edges cut off a tooltip inside it |
| `wayai-split--detail-open` | Beside `wayai-split`, while a record is open | Below 720px the list is hidden and the record takes the frame; from 720px nothing changes |
| `wayai-split-back` | A `wayai-button` in the detail, the split's second child | The way back to the list: shown only below 720px while the split is `wayai-split--detail-open`. Set no `display` on it |
| `wayai-grid` | A `<div>` or `<ul>` of cards | As many columns of at least 240px as fit; one on a phone |
| `wayai-grid--compact` | Beside `wayai-grid` | Columns of at least 150px that share the row: stat tiles, two to a row on a phone |
| `wayai-section-header` | A `<div>` holding an `<h2>` or `<h3>` and its actions | The section's heading at the start and its actions at the end, wrapping on a phone |
| `wayai-action-bar` | A `<div>` of buttons, the last child of its form or section | Stays at the foot of the frame while the page scrolls, until its section ends |

On a phone a list and its open record do not fit together, so your script marks the split while a record is open and clears the mark when the viewer goes back. Move focus too: to the record's heading when it opens, since the row they tapped is hidden, and back to that row when they return. The back control's text comes from your page's strings, like the rest of its text ([Language](#language)). To make the person's own Back return to the list too, add a step ([Adding a Step to Back](#adding-a-step-to-back)):

```html
<div class="wayai-split wayai-split--sticky-list" id="split">
  <ul class="wayai-list" id="list"><!-- one row per record --></ul>
  <section class="wayai-card">
    <button class="wayai-button wayai-button--ghost wayai-split-back" id="back"></button>
    <h2 id="title" tabindex="-1"></h2>
  </section>
</div>
<script>
  document.getElementById('back').textContent = t('back');  // your page's string for "Back"
  function openRecord(row) {
    document.getElementById('split').classList.add('wayai-split--detail-open');
    document.getElementById('title').focus();
  }
  document.getElementById('back').addEventListener('click', () => {
    document.getElementById('split').classList.remove('wayai-split--detail-open');
    document.querySelector('#list [aria-current="true"]')?.focus();
  });
</script>
```

**Data**

| Class | Put it on | What it is |
|-------|-----------|------------|
| `wayai-stat` | A `wayai-card` | A stat tile: a `wayai-muted` label, then a `wayai-stat-value`, then a `wayai-badge` for its change |
| `wayai-stat-value` | The figure's `<span>` | Large, with digits of one width so figures line up |
| `wayai-facts` | `<dl>` | Each `<dt>` label, muted, beside its `<dd>` value |
| `wayai-table--dense` | Beside `wayai-table` | Tighter cells, for many rows |
| `wayai-table-number` | Each numeric `<th>` and `<td>` | Aligned to the end, with digits of one width |
| `wayai-table-wrap--sticky` | Beside `wayai-table-wrap` | The table scrolls inside a box at most 640px tall (70% of the frame on a short one), its `<thead>` row pinned at the top |
| `wayai-table--cards` | Beside `wayai-table` | Below 640px wide, each row is a card and each cell a line, labelled by its `data-label`; the header row is read only by screen readers |
| `wayai-badge--dot` | Beside `wayai-badge` and its color (`wayai-badge--success` …) | A status: a colored dot before the text, with no fill. The text says the status; the dot only repeats it |
| `wayai-timeline` | `<ol>`, its `<li>` the events, newest first | Events joined by a line, each with a dot |

A selected row of a table, or of a list beside its detail, is marked by the page: `aria-current="true"` on the `<tr>` or the row (or `aria-selected="true"`, in a `role="grid"` or `role="listbox"`). It takes the accent's tint and a bar along its start edge. A row of a `wayai-list` that opens something is a link or a button: put `wayai-list-item` on each `<a>` or `<button>`, directly inside a `<nav class="wayai-list">` or `<div class="wayai-list">`, and it takes the whole row, a hover and a focus ring.

**Controls and feedback**

| Class | Put it on | What it is |
|-------|-----------|------------|
| `wayai-chip` | A `<button aria-pressed="false">`, or a `<span>` | A filter chip, filled while the page sets `aria-pressed="true"`; or, as a `<span>`, a value with its remove button |
| `wayai-chip-remove` | A `<button aria-label="Remove …">` inside a `<span class="wayai-chip">`, holding a `wayai-icon--x` | Removes the chip's value |
| `wayai-input-group` | A `<div>` around a `wayai-input` and its addons | A field with a prefix or a suffix: the group draws the field and its focus ring. An input marked `aria-invalid="true"` turns the group's border the danger color, and a disabled one fills it as disabled, except on Firefox before 121, where the `wayai-field-error` text alone shows the error |
| `wayai-input-addon` | A `<span>` before or after the input | A unit, a currency or a `wayai-icon` |
| `wayai-pagination` | A `<nav aria-label="…">` of `wayai-button`s | Previous, page numbers and next; mark the current page `aria-current="page"`. On a phone, show previous, next and "Page 2 of 9" |
| `wayai-steps` | `<ol>`, one `<li>` per step | The steps of a form in steps. Mark the current step `aria-current="step"`; every step before it shows as done, every step after it as to come. Keep the labels to a word or two |
| `wayai-toast` | A `<div role="status">`, shown and hidden by your script with `hidden` | A short notice at the top of the frame (at the top end from 640px wide), above the page and clear of a `wayai-action-bar` at the foot; put a `wayai-icon` first. Hide it after a few seconds, and never put the only way to undo something in it |
| `wayai-bar-row` | A `<div>` of a label, a `wayai-progress` bar and its value | One row of a bar chart; rows stacked in a `wayai-stack` line up, and a long label wraps |

- **A segmented control** is a `wayai-tabs` holding radio inputs, each followed by its label: `<div class="wayai-tabs" role="radiogroup" aria-label="Delivery">`, then `<input type="radio" name="speed" id="s1" checked><label class="wayai-tab" for="s1">Standard</label>` for each choice. The radios are out of sight, and the arrow keys move between them.
- **A meter** is a `wayai-progress` on `<meter min max value>`. Give it `low`, `high` and `optimum`, and its bar takes the warning color, then the danger color, as the value moves away from the best range. With none of them it stays the accent, as a bar chart's bars do.
- **No progress ring.** It has no native element to carry its value, so it would need a custom property of the page's own for the stylesheet to read; draw a ring as inline `<svg>` instead.
- **A table that is both** `wayai-table--cards` and in a `wayai-table-wrap--sticky` scrolls as cards inside its box on a phone.

```html
<div class="wayai-toolbar" role="search">
  <div class="wayai-input-group">
    <span class="wayai-input-addon"><span class="wayai-icon wayai-icon--search" aria-hidden="true"></span></span>
    <input class="wayai-input" type="search" aria-label="Search orders" placeholder="Search orders">
  </div>
  <button class="wayai-chip" type="button" aria-pressed="true">Late</button>
  <span class="wayai-chip">Since Dec 1<button class="wayai-chip-remove" type="button" aria-label="Remove Since Dec 1"><span class="wayai-icon wayai-icon--x" aria-hidden="true"></span></button></span>
</div>
<div class="wayai-grid wayai-grid--compact">
  <div class="wayai-card wayai-stat"><span class="wayai-muted">Revenue</span><span class="wayai-stat-value">R$ 128.400</span><span class="wayai-badge wayai-badge--success">↑ 12%</span></div>
</div>
<div class="wayai-table-wrap">
  <table class="wayai-table wayai-table--dense wayai-table--cards">
    <thead><tr><th>Order</th><th>Status</th><th class="wayai-table-number">Total</th></tr></thead>
    <tbody>
      <tr aria-current="true"><td data-label="Order">#4522</td><td data-label="Status"><span class="wayai-badge wayai-badge--warning wayai-badge--dot">Late</span></td><td data-label="Total" class="wayai-table-number">R$ 896,50</td></tr>
    </tbody>
  </table>
</div>
<div class="wayai-bar-row"><span>Beverages</span><meter class="wayai-progress" min="0" max="100" value="82"></meter><span>R$ 41.200</span></div>
```

### Responsive Layout

- **The frame is the page's screen.** It fills the area the page opens in. Media queries and container queries measure the frame, not the device, and resizing it re-lays the page out as it happens. A `<meta name="viewport">` does nothing inside the frame.
- **Write mobile first.** Make the narrow layout the default, and widen it inside `@media (min-width: …)` or a container query; 640px is where `wayai-page` widens its padding. Give nothing a fixed width wider than a phone outside such a query.
- **Prefer container queries for a component**: `container-type: inline-size` on its wrapper, then `@container (min-width: 560px) { … }`. It then fits whatever area it lands in.
- **Tables scroll or become cards.** Wrap a table in `wayai-table-wrap`, so it scrolls sideways on a narrow frame, or show the rows as cards until the container is wide enough for columns (the scaffold does both; `wayai-table--cards` does it below 640px).
- **Touch.** Under `@media (pointer: coarse)`, the base stylesheet raises `--wayai-control-height` to 44px and sets `wayai-input`'s text to 16px, so a phone does not zoom into a focused field. Make your own tap targets at least `--wayai-control-height` tall, and do not hide an action behind hover alone.
- **Safe area.** Pad the page by `safeAreaInsets` when they are not 0, so content clears a notch or a home indicator. They are 0 on every side the app already keeps clear.

### Accessibility

- **Contrast.** Every text the base classes color, except a disabled control's, reaches 4.5:1 on the page and on a card in both themes, hover included: white on `wayai-button--danger`'s `--wayai-color-danger-fill` is 4.83:1, and a colored badge or alert writes `--color-text-primary` on its tint. The status text tokens on their own do not. `--color-text-danger` is 3.06:1 on the light page background: enough for large text and for a control's outline, not for body text. `--color-text-info` and `--color-text-success` are 2.6:1 on a dark card: below even that, so on a card let a tint carry them, as the colored badges do. Write a sentence in `--color-text-primary`, as `wayai-alert--danger` does, and give a danger button a clear label.
- **Focus.** `wayai-button` and `wayai-input` show a 2px `--color-ring-primary` ring on `:focus-visible`. Never remove an outline without a ring of your own, and give a control you build yourself the same ring.
- **Real controls.** Use `<button>` for actions and `<a>` only for links; a clickable `<div>` is unreachable by keyboard.
- **Labels.** Give every field a `<label for>` (`wayai-label`), or an `aria-label` when there is no room for one, and every icon-only button an `aria-label`. Put hints in text, not only in a placeholder.
- **Announce changes.** Mark the region a load or a save updates with `aria-live="polite"` (and `aria-busy="true"` while it loads), and an error with `role="alert"`.

### Loading, Empty and Error States

Every list or value a page reads from a tool has three states besides its data:

- **Loading:** draw the page's final layout in its first draw, before `ui/initialize` answers: its tabs, filters and headings in place, and a few `wayai-skeleton` rows, sized like the real ones, where the data goes. Then only the rows change when the data arrives, and nothing moves. Keep the region `aria-busy`, with "Loading…" as its `aria-label`, and disable the buttons that would start the same call again. Use a `wayai-empty` reading "Loading…" only where the shape of what comes is not known. When you read again what is already on screen, leave it there until the answer comes.
- **Empty:** a `wayai-empty` saying what is missing and, when the viewer can fix it, how: "No results for this meet yet. Add the first one above."
- **Error:** a `wayai-alert wayai-alert--danger` with `role="alert"`, a sentence saying what failed, and a "Try again" button. Never leave a spinner running or a list silently empty.

Write each refusal of [a tool call](#writing-a-page-as-an-mcp-apps-view) for the viewer:

| What came back | What to show |
|----------------|--------------|
| `isError` with `structuredContent.code` `PAGE_REVISION_STALE` | The page was updated: ask the viewer to reload it (the host also offers a reload). No call succeeds until then, so offer no retry |
| `isError` with `RATE_LIMIT_EXCEEDED` | Too many requests: try again after `retry_after_seconds`, the buttons disabled until then (one timer, not a poll) |
| `isError` with `AUTHORIZATION_ERROR` | The page is no longer available to this viewer |
| `isError` with `PAGE_USER_UNAVAILABLE` | A user page: it is not available to this viewer's account ([User Pages](#user-pages)). On web and in the mobile app the host replaces the page with that message, so the page needs no state of its own for it |
| `isError` with `NOT_FOUND` | In your words, that the page or what it shows is not available. The result's text says which: `Page not found` (no longer offered to this viewer) or `Page tool not found` (the page called a tool its `page.yaml` does not list) |
| `isError` with `VALIDATION_ERROR` | The tool refused the arguments: point at the field, with the result's text |
| `isError` with `CHANGE_UNKNOWN` or `WHICH_ROLE` | A [Postgres base](#a-page-over-a-postgres-base)'s: not known whether the change was made, or which role is meant |
| `isError` with no `structuredContent` | The tool's own refusal: show its text |
| A JSON-RPC error with `data.code` `TOOL_CALL_DECLINED` | The viewer cancelled [the host's confirmation](#writing-a-page-as-an-mcp-apps-view): nothing was sent. Leave the page as it was, with no error, and never re-send the call |
| A JSON-RPC error with `data.code` `CONFIRMATION_PENDING` | Another call, or a file the page asked to save, is waiting for the viewer's confirmation (in the mobile app, a file until its share sheet or folder picker closes), or a base's PDF is open, in WayAI's viewer or on Android in another app: nothing was sent. Disable the action while a call or an export runs |
| Any other JSON-RPC error | The call did not get through: "Could not reach WayAI." with a "Try again" button the viewer presses. Never retry a call by itself: a call that writes may run twice, and a declined one would ask the viewer again |

### Language

Write a page's text in the language its people read; one is enough. `<html lang>` names that language, whatever the viewer's app language: `<html lang="pt">` for a page in Portuguese, so a screen reader reads it right. Format numbers and dates in it too: `new Intl.NumberFormat(document.documentElement.lang || undefined).format(58.21)` (an empty `lang` is no locale to `Intl`, which throws). A record's own values stay as written. WayAI's own text around the page, its bar and its confirmations, follows the viewer's app language, `en`, `pt` or `es`.

A page whose people read several languages keeps one table of strings per language, picks the table from the host context's `locale`, which `host-context-changed` carries anew when the viewer switches, sets `<html lang>` to the table it picked, and redraws:

```js
const STRINGS = {
  pt: { save: 'Salvar resultado', empty: 'Nenhum resultado ainda.' },
  es: { save: 'Guardar resultado', empty: 'Todavía no hay resultados.' },
};
const FALLBACK = 'pt';   // the language the page falls back to
let lang = FALLBACK;
const t = (key) => STRINGS[lang][key];

function applyContext(changed) {   // the ui/initialize answer's hostContext, then each change
  if (changed.locale) {
    lang = STRINGS[changed.locale] ? changed.locale : FALLBACK;
    document.documentElement.lang = lang;
    render();   // redraw every string from STRINGS
  }
}
```

### The Design Warnings

`wayai push` and `wayai diff` read every page in the `pages/` folder, changed or not, and print a warning for each rule below a page breaks, in the same block as the platform's warnings: `page "<slug>" (design): …`. A warning never stops a push. A page whose `page.yaml` sets `design: free` gets every warning but Hard-coded colors ([WayAI's Look or the Page's Own](#wayais-look-or-the-pages-own)). Each rule but Long description and Open sites reads the page's HTML as text, so each has limits. **Values written into markup** and **Nested frames and WebRTC** are about what the page's script can reach ([The Sandbox](#the-sandbox-what-a-page-cannot-do)), and [`wayai page check`](#checking-a-page) prints them too:

| Warning | When | Not read |
|---------|------|----------|
| Hard-coded colors | A hex color, or `rgb()`, `hsl()` and the other color functions, in a color property (`color`, `background`, `border`, `outline`, `fill`, `stroke`, …) of a `<style>` or a `style` attribute | A `var()` fallback, a `color-mix()` from a token, your own custom property's value, shadows, named colors (`white`), colors set from script or in SVG attributes |
| No dark mode | The HTML never names `data-theme` (or `applyDocumentTheme`) | Whether it is actually set |
| Fixed widths | A `width` or `inline-size` over 430px, outside every media and container query | `min-width`, `width` attributes |
| Tables that overflow | A table with nothing in the page that lets it fit a phone: no `wayai-table-wrap` or `wayai-table--cards`, no `overflow` of `auto` or `scroll`, and no table rule inside a media or container query | Which table is handled: one handled table passes them all |
| Loads the sandbox refuses | A `<script src>`, a stylesheet, preload or modulepreload `<link>` and a CSS `@import`, each unless it names a listed library's file as `https://cdnjs.cloudflare.com/ajax/libs/<name>/<version>/<file>` (a preload only `as="script"` or `as="style"`); an image loading anything but a `data:` or `blob:` URL, any frame, video or audio source (a `data:` one too), a CSS `url()` of a file, and `fetch`, `WebSocket` or `EventSource` called with a literal URL | Markup inside script strings, URLs built at run time |
| No empty state / no error state | A page that declares tools and builds a list, with no `wayai-empty` and no check for zero rows (`.length === 0`, `!rows.length`), or no `isError` and no `wayai-alert` | Whether the check guards that list: an inlined library holding those words passes too |
| Long description | The manifest's `description` is over 100 characters, about 2 lines on a phone, where the lists cut it | How wide the characters are |
| Values written into markup | An inline script writes anything but one string literal into `innerHTML` or `outerHTML` (`=` or `+=`), or as `insertAdjacentHTML`'s markup: a record's text there runs as the page's own script. `list.innerHTML = '<li>No athletes yet</li>'` passes, a comment after it too | Whether the value is escaped, or the write is code at all: a value the page escaped itself is warned too, and so are an inlined library's own code and a write inside a comment. Writes from `on…` attributes or through `el['innerHTML']` |
| Nested frames and WebRTC | The HTML names `RTCPeerConnection` (or `webkitRTCPeerConnection`), the markup has an `<iframe>`, `<frame>` or `<fencedframe>`, or a script creates one or writes one as markup (`'<iframe srcdoc=…>'`). A nested frame's own script still finds WebRTC | What the code does with them: an inlined library or a comment that only names them is warned too |
| Open sites in `link_hosts` | `link_hosts` names a form service, open hosting, a tunnel or a redirector push knows, where anyone can publish, collect what they are sent or redirect elsewhere ([Opening an External Link](#opening-an-external-link)). `wayai app push` and `wayai app diff` warn about this one too | Any site not on its list, which is never complete |

## Libraries

A page may load these libraries from cdnjs, written exactly so (case counts): `tabulator-tables`, `Chart.js`, `fullcalendar`, `dayjs`, `flatpickr`, `PapaParse`, `dompurify`, `marked`, `Sortable`, `preact`, `quill`, `jspdf`, `exceljs`. Use each as its own documentation says.

- **The address.** `https://cdnjs.cloudflare.com/ajax/libs/<name>/<version>/<file>`, with one exact release as `<version>` (`MAJOR.MINOR.PATCH`, such as `4.6.3`: no range, `latest` or prerelease), and the file's path as cdnjs lists it. No query, fragment, `%`-encoding, `.` or `..` segment, and nothing but `https`.
- **How the code arrives.** By a tag or an import the page writes itself: `<script src>`, a stylesheet `<link>`, `<script type="module">` with `import`, or an inline import map. Nothing is added to the page for it, and none of it counts toward the 512 KiB.
- **What `wayai page push` checks.** Push refuses a page whose text names `cdnjs.cloudflare.com` anywhere other than in such an address of a listed library, written out plainly (prose naming the host is refused too). It reads only addresses written in the page; what loads is the sandbox's decision ([The Sandbox](#the-sandbox-what-a-page-cannot-do)).
- **`integrity` is optional.** When a tag carries one, it must be a `sha256`, `sha384` or `sha512` hash in base64, as cdnjs gives it. A classic `<script>` or a stylesheet `<link>` with one must also say `crossorigin="anonymous"`, without which the browser refuses the file (a module script and a `modulepreload` fetch that way already); push refuses either problem. Push never checks the hash against the file.
- **What a library still may not do here.** The sandbox's rules ([The Sandbox](#the-sandbox-what-a-page-cannot-do)) hold for a library's code too, and a worker loads neither from cdnjs nor from a `blob:` URL. Choose options that keep a library inside the page: SVG or canvas drawing, the page's own fonts, no map tiles.
- **When it does not load.** A blocked or offline network, or cdnjs being down, leaves the library missing, and the page should say so rather than go blank. What survives depends on the form: after a failed `<script src>` or stylesheet `<link>` the rest of the page still runs (check the library's global, such as `typeof Chart !== 'undefined'`, or the tag's `onerror`); a dynamic `await import(…)` inside `try`/`catch` throws where the page can catch it; a static `import` declaration that fails stops the whole module that holds it, so a page that must survive uses dynamic `import()` there, or keeps its fallback in another script. [`wayai page check`](#checking-a-page) reports a library that did not load by name.
- **What it costs the viewer.** Each view that loads a library sends the viewer's IP address and browser to cdnjs (Cloudflare), with the file's address, and the mobile app, on iPhone and Android, downloads the file again on every open. The largest, compressed as cdnjs sends them (at the releases of late 2026): `exceljs` about 200 KB, `jspdf` 110 KB, `tabulator-tables` 85 KB, `fullcalendar` 70 KB, `Chart.js` 65 KB, `quill` 50 KB; the others 16 KB or less. Load a library only on the page that uses it.
- **Licences.** Each library comes under its own licence, which is yours to check for how you use it.
- **Another library.** Ask WayAI to list it; a name is added to the sandbox first, then to push and this list. A listed name is never removed, unless it becomes a security risk; then pages that load it lose it.

## The Sandbox: What a Page Cannot Do

The sandbox keeps page code from ever running with the WayAI app's origin or sign-in. It does not keep data inside the page: whoever builds a page is trusted with whatever its viewers can read. Write pages to these rules:

- **An opaque origin.** The page runs in a sandboxed frame of its own. Inline `<script>` and `<style>`, and `eval` / `new Function`, work.
- **No network requests but [listed libraries](#libraries).** `fetch`, XHR, WebSockets, remote images and fonts, and every remote script and stylesheet outside a listed library's cdnjs directory (`https://cdnjs.cloudflare.com/ajax/libs/<name>/`) are all refused, and the page's script finds no WebRTC (`RTCPeerConnection` and the other `RTC…` interfaces). Images and fonts work only as `data:` (or `blob:`) URLs. The browser admits any file under such a directory, at any version; `wayai page push` holds only an address written plainly in the page to an exact version, so a page's script can still request other files and versions there, and can put text in such a request that only cdnjs sees. **Inline every other library, the MCP Apps SDK included, inside the 512 KiB cap.** Read and write data through `tools/call`. These rules do not close every way data could leave a page, so inline only code you trust with what the page's viewers can read.
- **No storage.** No cookies, `localStorage`, `sessionStorage` or IndexedDB. Keep state in memory, a small value for the person through the host ([Keeping the Page's State for the Person](#keeping-the-pages-state-for-the-person)), and data in the base through the page's tools.
- **No popups, browser dialogs, printing or downloads.** `window.open` does nothing. `alert()`, `prompt()` and `print()` do nothing, and `confirm()` returns `false`; a `<dialog>` of the page's own works ([Controls, Dialogs and Icons](#controls-dialogs-and-icons)). The host confirms some deletes itself, never a Postgres base's ([Writing a Page as an MCP Apps View](#writing-a-page-as-an-mcp-apps-view)); to name what will change, confirm in the page's own UI (a `wayai-dialog` with `role="alertdialog"`). A page cannot download a file itself: to hand the person a CSV, text, PDF, xlsx or docx file, ask the host, on web and in the mobile app ([Saving a File for the Person](#saving-a-file-for-the-person)), and to hand over a base's PDF or image, ask the host to read and save it ([Saving a Base's File for the Person](#saving-a-bases-file-for-the-person)), a file of any type on a record the same way ([Showing and Saving a File on a Record](#showing-and-saving-a-file-on-a-record)), or to show a PDF, in WayAI's own viewer or, on Android, in another app ([Opening a Base's PDF](#opening-a-bases-pdf)): the page never holds a link to a file; to print its view, ask the host too, on web ([Printing the Page's View](#printing-the-pages-view)).
- **No navigation.** Links and `location` changes do not leave the page. To open another page of the same hub or app, or an external site a team page declares, ask the host ([Linking to Another Page](#linking-to-another-page), [Opening an External Link](#opening-an-external-link)).
- **Forms work, but a submit never navigates.** `<form onsubmit>` and Enter-to-save fire your handler. Call `event.preventDefault()` and save through `tools/call`.

## Limits

| Limit | Value |
|-------|-------|
| Pages per hub | 20 |
| HTML per page | 512 KiB (UTF-8), one file |
| Tools per page | 50 |
| [Programs](#running-a-program) per page | 20 |
| Runs of a program from a page | 10 a minute per person across a hub's pages, one at a time per person on a hub, 5 at once in the organization; what one gives back, 5 MiB together |
| `tools/list` answer | The input schemas of at most 50 tools, 1 MiB of JSON |
| One page of a list a person scrolls | `limit` rows, at most 100, and 256 KiB of them ([Showing a Long List](#showing-a-long-list)) |
| A whole catalogue in one call | `default_limit` rows, at most 1000 ([Loading a Whole Catalogue](#loading-a-whole-catalogue)) |
| An image read from a file | 1 MiB (1,048,576 bytes) of the file as stored, before base64 ([Showing an Image From a File](#showing-an-image-from-a-file)) |
| An [MCP Server tool](#mcp-server-tools)'s answer | 1 MiB as the system sends it; a larger one is not read, and the tool may already have run |
| A file saved for the person (`ui/download-file`) | One CSV, plain-text, PDF, xlsx or docx file, 5 MiB (of UTF-8, or of a blob's bytes), a 120-character name |
| A base's file saved for the person (`wayai/save-file`) | One PDF, PNG, JPEG, WebP or GIF file, 5 MiB as stored |
| A base's image read by the host (`wayai/read-image`) | One PNG, JPEG, WebP or GIF file, 5 MiB as stored |
| A base's PDF shown by the host (`wayai/open-file`) | One PDF, 5 MiB as stored |
| A file on a record saved or, a PDF, shown by the host | 25 MiB; a picture of one shown in the page, 5 MiB |
| Pictures on records read by one person | 120 a minute across all of a hub's or an app's pages |
| Files a person is asked to save | 10 in any 10 minutes, across the pages open in one app window, `ui/download-file` and `wayai/save-file` together, and `wayai/open-file` on an Android phone with no app for PDFs |
| Files read by one person (`wayai/save-file`, `wayai/read-image`, `wayai/open-file`) | 10 a minute across all of a hub's pages, each also a call toward the call limits below |
| People a person may search for in the picker (`wayai/pick-person`) | 30 searches a minute across a hub's pages (an app's), 20 people per search |
| People a person may add from the picker (**New person**) | 10 a minute across a hub's pages (an app's) |
| A copy of the view to print (`wayai/print`) | 5 MiB of UTF-8, `data:` images included |
| External sites a page may open links to (`link_hosts`) | 10 exact hosts; an address up to 2,048 characters |
| Prints | 10 in any 10 minutes, across the pages open in one app window |
| The page's state for a person (`wayai/set-state`) | 16 KiB of UTF-8 per page; 64 pages and 1 MiB as stored per person on one device, the page written longest ago dropped first |
| Libraries a page may load from cdnjs | The names in [Libraries](#libraries), each at one exact version |
| Library problems push reports for one page | 10 at a time |
| `params` schema | 16 KiB of JSON |
| `title` / `description` | 120 / 500 characters |
| Audiences | `team`, `users` |
| Calls by one person through one team page | 60 a minute |
| Calls by one person through one user page | 30 a minute |
| Calls by one person through all of a hub's pages | 150 a minute |
| Calls through all of a hub's user pages, everyone together | 200 a minute |
| Calls through all of a hub's pages, everyone together | 500 a minute |

A call by a person who may only read counts once toward its page's limit and twice toward each of the others: the platform checks the tool's kind with the base before calling it. On a user page, that is every call on a page without `user_writes: true`. Opening a page counts once toward each limit for each Base Toolset connection its tools use, while the platform reads their kinds. On the web, resting the pointer on a page in the list reads it ahead and counts the same, so a page pointed at and then opened may count twice. A call past a limit is refused with `RATE_LIMIT_EXCEEDED` ([the refusal table](#loading-empty-and-error-states)). Opening a page past a limit still opens it.
