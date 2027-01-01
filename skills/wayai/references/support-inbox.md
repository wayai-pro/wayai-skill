# Support Inbox

What a hub's support team (**Hub Team Users**) and its **Hub Admins** do in Support: the inbox, the board, and the controls inside one conversation, on the web and in the mobile app. Use it to answer someone who handles conversations, not someone who builds the hub. Every link comes from [navigation.md](navigation.md): hand over one link, never a breadcrumb. What the end user sees on their side is in [using-the-app.md](using-the-app.md).

## Table of Contents
- [Who Is Who](#who-is-who)
- [Who Has Support](#who-has-support)
- [The Inbox](#the-inbox)
- [The Board](#the-board)
- [Claiming a Conversation](#claiming-a-conversation)
- [Transferring](#transferring)
- [Closing](#closing)
- [Replying](#replying)
- [Copilot Suggestions](#copilot-suggestions)
- [Consulting a Consultant](#consulting-a-consultant)
- [Approving Contacts](#approving-contacts)
- [The Contact's Context and History](#the-contacts-context-and-history)
- [Locations](#locations)
- [Flags](#flags)
- [Notifications](#notifications)
- [Support in the Mobile App](#support-in-the-mobile-app)

## Who Is Who

- **End user:** a person an organization serves through WayAI: its own customer, an employee, a supplier or a student. They may have a WayAI account and use the app (chat, tasks, user pages, communities), or have none and only write through an external channel such as WhatsApp, Instagram or email. Never assume an account. A task that an automation or another hub starts may have no end user.
- **Team member:** a person who does the organization's work in WayAI: answers in Support, or uses team pages. The same person can be an end user elsewhere.
- **Admin:** a person who sets up and manages a hub (hub admin) or the organization (organization owner or admin). An admin can also be a team member or an end user.
- **WayAI user:** anyone with a WayAI account: an end user, a team member or an admin, and one person can be several of these.
- **Customer:** on its own, the company that pays WayAI. For the people a company sells to, write "the organization's customers".

Some names keep the older word: a **customer-facing** agent or call is one that serves an end user, and `customer_name` is an end user's name. In a Postgres base, `customer` is a role of its own.

## Who Has Support

- **Access in a hub:** a **Hub User** is an end user, in `/chat` ([using-the-app.md](using-the-app.md)); a **Hub Team User** handles conversations in Support; a **Hub Admin** has full access to the hub's config; an **Org Owner or Admin** works at the organization level (credentials, hubs, reading billing; only the owner changes billing, deletes a production base, or mints a base token that can write bases). Access is per level, not inherited: an org admin is not automatically a hub admin. People are managed in the app, never in YAML.
- **Who sees it:** the **Support** nav shows for a person on one of a hub's teams, or a hub admin. An organization admin who is neither does not get it.
- **Who can act on a conversation:** claiming and replying need a seat on one of the hub's teams. A hub admin on none of them sees every conversation of the hub and can **Approve**, **Block** and **Unblock** contacts, but is refused a claim ("Caller is not a team member on this hub") and a reply until they join a team on the Users tab below.
- **Who sets it up:** hub admins, on the hub's Users tab, `https://app.wayai.pro/settings/organizations/<orgId>/hubs/<hubId>/users?subtab=teams`. It holds:
  - the hub's teams and their members;
  - the **Support Model**: conversation-based, where any conversation can go to any team, optionally with a **Default team** that receives every new conversation first; or account-based, where each end user's conversations are owned by an assigned team;
  - who may approve new contacts (see [Approving Contacts](#approving-contacts)).

## The Inbox

**`https://app.wayai.pro/support`** lists the conversations of every hub the person supports, most recent activity first. A task hub is one row for all its tasks ([Task Hubs](#task-hubs)).

**Tabs.** `?status=agent|team|ended` opens a tab. Agent and Team show a count.

| Tab | Holds |
|-----|-------|
| **Agent** | Conversations the AI is handling. |
| **Team** | Conversations handed to the team, and conversations whose scheduled event is due (**Event due**). |
| **Ended** | Closed conversations, most recently closed first. **See archived conversations** reaches older ones. |

**Which conversations a team member sees:**
- those belonging to their own teams: claimed from there, or handed to that team by a person's transfer or the AI's;
- those not assigned to any team, such as one the AI handed to a team that was deleted or has no members, one left when a team's last member went, a reply a gate held, or one moved to the team after an AI failure. On a hub whose support model is account, a move to the team that names no team (a held reply, a move after an AI failure) keeps the end user's conversation on the list it is on, or puts it on the end user's own team, and goes to no team only when nobody on that team can answer; a hand-back to an AI agent returns it to the end user's own team. On a conversation-based hub with a **Default team**, a new conversation belongs to the default team from its first message, so other teams see it only once it is transferred to them; a move that names no team keeps it on the team it is on (a conversation from before the default was set takes the default), else puts it on the default team, and goes to no team only when nobody on either can answer;
- those they have claimed.

A hub admin who is on none of the hub's teams sees all of the hub's conversations, but must join a team to claim or reply ([Who Has Support](#who-has-support)).

**Each row** shows `hub - contact`, the last message, and:
- a claim badge on Team rows: **Unclaimed**, **Claimed by you** or **Claimed by other**;
- **Pending approval** or **Blocked** for a contact awaiting approval or blocked;
- **Event due**;
- a flag (see [Flags](#flags));
- the unread count. Opening a conversation clears its count only once the person has claimed it.

**Header controls:**
- **Search:** on Agent and Team it matches the hub, the contact, the last message or a task's title, over the conversations already loaded. On Ended it searches recently ended conversations, and **Search archived instead** searches all of them.
- **Environment filter:** a globe icon, shown when the person's hubs include both previews and production.
- **List / board toggle:** see [The Board](#the-board).
- **Pages:** shown when the hub of the conversation in view offers the person a team page. It opens the navigation bar's **Apps** entry filtered to that hub, where **Show all pages** lists every hub's ([pages.md](pages.md#pages)).

**The Support count** on the nav is the number of people waiting on the team. It counts each person once, in conversations that are unclaimed or claimed by you and have unread team messages or a due event.

### Task Hubs

Each tab shows a task hub as one row, however many tasks it has there, on the web and in the mobile app. The row shows the hub's name, its latest task's last message, and:
- on Agent, how many tasks are in progress;
- on Team, how many wait for someone (**2 waiting**) and how many the person holds (**1 yours**), or, with neither, how many are **with others**.

It opens that hub's tasks (on the web, `https://app.wayai.pro/support/hubs/<hubId>`) on the same Agent, Team and Ended tabs (`?tasks=agent|team|ended` in the web's link). Each task shows its title, its end user and its last message; on Team, the tasks nobody holds come first, then the person's own, then the others', and a claimed one names who holds it. An open task's back arrow returns to that list.

A search, or an outcome filter on Ended, lists the matching tasks themselves, each as `task - hub`.

## The Board

**`https://app.wayai.pro/support?view=kanban&hub=<hubId>`** opens the board for one hub. The icon in the inbox's header switches between the list and the board, and the board's hub picker changes the hub. The board groups conversations in one of two ways:

- **By conversation status:** columns Agent, Team and Ended. Each open card carries its kanban status as a badge, with a menu to change it.
- **By kanban status:** one column per status of the hub, with the terminal status last. This is the default on a hub that has kanban statuses. `&lane=<lane slug>` narrows the board to one lane; its statuses show with the initial and terminal statuses.

**Changing a card's kanban status:** drag the card to another column (kanban-status grouping), or pick from its badge's menu (conversation-status grouping). These rules apply:

- **Allowed moves:** a status may allow only certain next statuses. Leaving the terminal status is refused, and ended cards can't be moved.
- **Statuses that ask first** open a form before the move:
  - **The terminal status** closes the conversation. It warns first and asks for an **Outcome** when the hub defines outcomes.
  - **A scheduling status** asks for the event's date and time.
  - **A status with an additional-context form** asks for it.
- **Inside a conversation** its kanban status is shown, not changed. Change it on the board.

**Clicking a card** opens the conversation in a side panel.

What the statuses, transitions, outcomes and lanes are, and how a builder sets them, is in [kanban.md](kanban.md).

## Claiming a Conversation

**`https://app.wayai.pro/support/<conversationId>`** opens one conversation. Its header names the contact and the hub, and shows badges for its status (Agent, Team or Ended), its kanban status, the outcome it was closed with, and who holds it.

**A team member replies only to a conversation they hold**, and claiming needs a seat on one of the hub's teams ([Who Has Support](#who-has-support)).
- **Claim** makes the person responsible for the conversation, and is offered on any open conversation they don't hold, including one the AI is handling. The conversation moves to the team, so the AI stops answering the end user, and the message box opens.
- **Take over** is offered when another team member holds the conversation. It asks to confirm, then moves the conversation to the person.
- **A contact awaiting approval** is the exception: a team member allowed to approve contacts can reply without claiming, and the reply approves them ([Approving Contacts](#approving-contacts)).
- **There is no release button.** A held conversation leaves the person through a transfer or a close.

## Transferring

**Transfer** is offered while the person holds the conversation:

- **Transfer to Agent** hands the conversation back to one of the hub's AI agents, which answers the end user again. It is offered only on a hub whose AI answers end users (AI mode `pilot` or `pilot+copilot`).
- **Transfer to Team** releases the conversation, unclaimed, to the team picked: it waits in that team's queue, where one of its members can claim it ([which conversations a team member sees](#the-inbox)). A team with no enabled member who has joined is refused: the transfer fails with an error, and the conversation stays where it is.

## Closing

**Close** is offered while the person holds the conversation. It asks to confirm.

- **Outcomes:** on a hub whose terminal status declares outcomes ([kanban.md → Outcomes](kanban.md#outcomes)), pick the **Outcome** first. A conversation already in the terminal status can **Keep the outcome already recorded**.
- **No reopening:** an ended conversation is read-only and can't be reopened.
- **What comes next:** on a chat hub, the end user's next message starts a new conversation. On a task hub, the end user starts a new task.

## Replying

- **What it can send:** the message box works as the end user's does, with files, a photo, and voice messages on hubs that transcribe them ([using-the-app.md → Writing a Message](using-the-app.md#writing-a-message)).
- **Every reply goes to the end user.** The only private messages are consults ([Consulting a Consultant](#consulting-a-consultant)).
- **The 24-hour window (WhatsApp and Instagram):** these channels close it 24 hours after the end user's last message, and the box closes with it.
  - **On WhatsApp**, the person holding the conversation can **Send approved template**: one of the WhatsApp connection's Meta-approved message templates, with its variables filled in. Templates are managed on the connection's page, `https://app.wayai.pro/settings/organizations/<orgId>/hubs/<hubId>/connections/<connectionId>` (see [automations.md → Message Templates](automations.md#message-templates)).
  - **On Instagram**, wait for the end user to write again.
- **Voice calls:** what a call looks like to the team is in [calls.md → What the Team Sees](calls.md#what-the-team-sees).

## Copilot Suggestions

On a hub whose AI mode is `copilot` or `pilot+copilot`, with an enabled `copilot` agent, the AI drafts replies for the team while a person handles the conversation:

- **Where they appear:** a suggestion arrives in the thread for the team only, marked with a robot and a headset icon under it. Clicking it copies its text into the message box (and the clipboard) to edit and send.
- **Asking for one:** **Suggest reply** in the message box drafts one now ("Drafting a suggested reply…"). When the AI can't suggest one, it says "The Copilot can't suggest a reply for this conversation right now."
- **When they come on their own:** a Copilot drafts a suggestion for each new end-user message, unless it is set to draft only when asked ([roles-and-settings.md → Copilot suggestion trigger](agents/roles-and-settings.md#copilot-suggestion-trigger-all-llm--harness-connectors)).

## Consulting a Consultant

On a hub with `consultant` agents, the team can ask one a question in private.

- **Asking:**
  - Switch the message box from **Reply** to **Consult**, then type `@` to tag a consultant.
  - The box shows "Internal — not sent to the end user".
  - The consultant's answer appears in the thread inside a consult block, for the team only. The end user never sees a consult.
- **The Consult threads panel** above the messages keeps parallel consults apart:
  - **New thread**, with an optional name and a consultant;
  - **Rename**, **Switch consultant**, and **Reply here** to point the message box at a thread.
  - A thread is **Open**, **Awaiting**, **Resolved** or **Closed**. Closing the conversation closes its threads.
- **Threads an AI agent started** are listed as a record ("Consulted <name>"), without **Reply here**.
- **When a consultant asks another hub** (`delegate_to_hub`), its answer is posted in the thread. With no answer after 60 minutes, a note says so, once; an answer that comes later is still posted.
  - **Open task**, beside the note and the answer, opens the other hub's conversation. It shows only to people who have that hub in their Support.
  - There, the task's title opens its **Process**, which names the hub that asked to people whose access reads that hub's conversations, and says "Asked by another hub" to anyone else. **Open conversation**, back to where it was asked, shows only to those who also have that hub in their Support.
- **Requirements:** consulting needs the person to hold the conversation, and attachments are off in Consult mode.

How a builder adds consultants: [roles-and-settings.md → Role Reference](agents/roles-and-settings.md#role-reference).

## Approving Contacts

A hub that asks permission for new contacts (its `non_app_permission` and `access_approval_role` settings, [hub-and-agent-yaml.md → Hub settings](hub-and-agent-yaml.md#hub-settings)) holds them as **Pending approval** until someone decides. While a contact is pending, the AI stays silent.

- **The controls** sit in the conversation's header: **Approve**, **Block** (asks to confirm) and **Unblock**.
- **Replying to a pending contact** approves them, for a member of one of the hub's teams who may decide.
- **Who may decide:**
  - hub admins always;
  - team members too, when the hub lets the team approve (on the Teams sub-tab above).
  - Anyone else sees only the badge.

## The Contact's Context and History

- **The contact's name** in the conversation header opens **User context**. It shows the contact's identity and the hub's saved state about them and about this conversation. Hub admins can rename the contact and clear a saved value.
- **Conversation History**, in the conversation header's menu (**⋮**), lists the contact's ended conversations with the hub.
- **On a chat hub**, scrolling up also shows earlier conversations.

## Locations

A person sends where they are with **Send location** in the mobile app ([using-the-app.md → The Mobile App](using-the-app.md#the-mobile-app)), or shares a location on WhatsApp. No hub setting turns it on.

- **The card** says who, the time, how close the phone said the position is ("Phone reported: within 12 m"), and **Open map**, which opens the place in Google Maps. No map is drawn, and no map service is asked before that tap. A WhatsApp location shows its name and address when it has them, and no accuracy.
- **Photos with a location:** up to 5, optional, taken with the app's camera and sent in the same message. The card says "Photos taken with the location, according to the app" over them. A photo sent any other way, the composer's camera included, carries no mark. The phone's own position data is taken out of every photo that the app's camera takes.
- **The agent** reads the coordinates, the accuracy and the time on its next turn, told that WayAI did not verify the place. With photos, it reads them in the same message, told that the app reported them as taken with its camera to go with the location and that WayAI did not verify that. It sees them as it sees any photo a person sends, so this needs a model that takes images: one that takes none may refuse the message. An agent on a Claude Agent (Managed) connection is told how many photos came, and is not shown them. To keep a location in a base, let the agent save it with its own tools. Say in its instructions what to do with an approximate one: a phone that shares only its approximate location reports a radius of kilometers. A position from the app with a radius of a kilometer or more can be up to 20 minutes old, which the agent is told too; a closer one is at most a minute old.
- **What it proves:** the person's own signed-in app sent it, at that time, which is WayAI's and not the phone's. Text that a person types, whatever it says, is never marked as a location.
- **What it does not prove:** that the person was there. The phone reports the place, and a fake-GPS app or a modified app can fool it, and a modified app can send any picture as a photo taken there. A WhatsApp location is weaker: the person can pick any place on the map. Where being there matters, ask for photos with the location too, or have a person confirm.
- **Where it lives:** with its message, and it is erased with it. WayAI never puts the coordinates in the message's text, so its line in the conversation lists, its notification and its analytics do not hold them. What an agent writes or saves from them (a reply, a summary, a record) is kept where the agent puts it.
- **Not carried:** a test made from a conversation (`wayai eval capture`) keeps the message's short text and leaves the coordinates and the photos' mark out, and so does a task handed to another hub.
- An app too old to draw the card shows a short text in its place, with no coordinates, and the photos under it, unmarked.

## Flags

A flag on a row or a card means the hub's conversation evaluator, a monitor, or both flagged the conversation for the team to look at: **Flagged by evaluator**, **Flagged by monitor**, or **Flagged by evaluator and monitor**. What makes them flag is the builder's configuration; see [roles-and-settings.md → Flag Conditions](agents/roles-and-settings.md#flag-conditions-conversation_evaluator-only) and [Monitor Configuration](agents/roles-and-settings.md#monitor-configuration-monitor-only).

## Notifications

| Where | What notifies the person |
|-------|--------------------------|
| A browser tab | Nothing, unless the person turned on **Browser notifications** in the Profile tab (`/settings/account/profile`; that browser only, not a phone's browser): then the browser's notifications for the same support work as the desktop app, never showing an end user's name or words, while a WayAI tab is open and in use. They stop once the tab has been in the background for 5 minutes or idle for 30, until the person returns to it. Otherwise the Support count and the unread counts show what is waiting. |
| The desktop app | System notifications for support work: [navigation.md → Desktop app](navigation.md#desktop-app). |
| The mobile app, while the person has WayAI open nowhere (no app, browser tab or desktop app connected) | "Conversation transferred" when a conversation is handed to the team on a hub the person supports, and it is one their Support shows ([which conversations a team member sees](#the-inbox)): a handoff to a named team reaches that team's members and hub admins on no team, as does, on a hub whose support model is account or that has a **Default team**, a move to the team that names no team (a held reply, a move after an AI failure) that keeps the conversation on a team. Tapping it opens the conversation in Support. An end user's new message does not notify. |

## Support in the Mobile App

The mobile app's **Support** tab shows the same conversations as `/support`.

- **The list:**
  - tabs **Agent**, **Team** and **Ended**. The app opens on Team when it has conversations, and on Agent otherwise.
  - a task hub as one row, which opens its tasks ([Task Hubs](#task-hubs)). An older install lists the tasks themselves until it is updated;
  - search;
  - the claim, approval and flag badges, as on the web.
- **The controls in a conversation:**
  - **Claim** and **Take over** (asks to confirm).
  - **Transfer**, to one of the hub's teams or AI agents.
  - **Close**. On a hub with outcomes it asks for the outcome first; otherwise it closes at once, without asking.
  - **Suggest reply**.
  - **Approve**, **Block** and **Unblock**.
- **Not in the app — use the web for these:**
  - the board, and changing a kanban status;
  - starting a consult (consult messages show as "Internal consult");
  - sending a WhatsApp template once the 24-hour window has closed.
