# Communities

A community belongs to an organization: its members, rooms and courses, joined by its link. WayAI
creates communities (at most 10 per organization); once one exists, the organization's **owners and
admins** manage it.

| Task | Where |
|------|-------|
| List the organization's communities; read, rotate or turn off a join link; read the stats; the access list (whom an invite-only community admits) and the tiers each entry gives, in any community | CLI (`wayai communities`) or the [web console](#the-web-console) |
| Read a room; post a chat message, a forum post or reply, or an announcement, with at most one image, as yourself — or let an agent do it under your sign-in | CLI (`wayai communities rooms`, `read`, `send`: [Reading and posting](#reading-and-posting)) or the community's own rooms ([For members](#for-members)) |
| As a member, read the community's published courses, a course's outline and a lesson's text — or let an AI assistant in your terminal read them with you | CLI (`wayai communities courses`: [Reading courses](#reading-courses)) or the community's Courses tab ([For members](#courses-1)) |
| Settings (including who may join: `admission`, which hubs' agents manage tiers: `tier_managers`, what the join link's preview says: `share_title`, `share_description`, and whether course and lesson links show the community: `show_on_shared_links`), the community's image, rules, the join link's on/off state, tiers, rooms and courses and the tiers they are gated to | Files in the workspace, applied with `wayai pull` / `wayai push communities/<folder>` ([Communities as code](#communities-as-code)), or the [web console](#the-web-console) |
| Give tiers from a payment provider or another system, with no person in the loop | An agent with the `community_tiers` tool, woken by a webhook automation ([Tiers from a webhook](#tiers-from-a-webhook)) |
| Moderators and moderation | The [web console](#the-web-console) and the community's own rooms, never the CLI ([Moderation](#moderation)) |
| What a member sees and can do — to answer a member's question | [For members](#for-members) |

## Table of Contents
- [Sign-in](#sign-in)
- [Commands](#commands)
- [Communities as code](#communities-as-code)
- [The web console](#the-web-console)
- [Moderation](#moderation)
- [For members](#for-members)
- [When a command fails](#when-a-command-fails)

## Sign-in

`wayai communities`, and `wayai pull` / `wayai push` of a community, need a **browser
sign-in**: run `wayai login`. An API token (`wayai login --token`, or `WAYAI_TOKEN` in the
shell) is refused, so these commands do not run from CI. When `WAYAI_TOKEN` is set, it is sent
instead of the browser sign-in: unset it before running these commands.

The caller must be an owner or admin of the organization that owns the community — or, for
`courses`, a member of the community. Anyone else gets the same "not found" an unknown community
gets. `send` also needs the caller to have joined the community, as in the web app.

## Commands

`wayai communities --help` prints every command's grammar.

- **`<community>`** is a community id (from `list`), or the community's exact name within the
  organization — case and spacing included. Two communities sharing a name are refused with both
  ids; name one by its id.
- **The organization** is `--org`, else the repo's (`wayai-ws/wayai.yaml`, set by `wayai init`).
  `list` and a name need one; an id does not.
- **`--json`** prints the response's `data` as is: the list of communities, the join link
  (`enabled`, `url`), the stats, or what an access-list add did (`added`, `already_listed`, and
  `linked` for an add with tiers: [Entry tiers](#entry-tiers)). `access list --json` prints every
  entry (`access_id`, `email`, `created_at`, `tier_ids`); `access set-tiers --json` prints the
  entry as it now stands, with `linked`; `access remove --json` prints the entry it removed.

### The join link

- `join-link get` prints the link, or says it is off.
- `join-link rotate` replaces the link with a new one and turns it on.
- `join-link off` turns it off: the stop for a leaked link.

Rotating and turning off both make **every link shared before stop working**. Both print that, on
stderr, and ask first; `-y` skips the question (never the warning), and is required when the
command does not run in a terminal.

To see which channel brings people, post the link with a source tag on each one: add
`&src=<tag>` (lowercase letters, digits, `_` and `-`, at most 32 characters). `stats` counts the
joins per tag.

Pasted into a chat app (WhatsApp, Slack, iMessage…), the link previews as a text card: by default
its title is the community's name and its description a line naming the organization. The
settings `share_title` (at most 100 characters) and `share_description` (at most 200) replace
each one, as typed, in every language — set them in `community.yaml` or in the web console's Join
link section; leave one out for its default. Anyone holding the link reads them before sign-in, as
they read the name. A chat app keeps the preview it first fetched for a while, so a change shows
in new pastes first.

When the community has an image ([The community's image](#the-communitys-image)), the card shows a
small copy of it, cropped to a square of 256 pixels a side; without one the card stays text only.

A member who shares one of the community's courses or lessons copies a link to it, not the join
link. The setting `show_on_shared_links` (**Show this community on shared links** in the Join link
section; on by default, for every community) decides how such a link previews in a chat app. On,
its card shows the course or lesson title with the community's share title (or name), the course's
description (else the share description, else the line naming the organization) and the
community's image, or, for a link to a course with a cover, that cover; a course locked to tiers,
unpublished or coming soon, or a lesson unpublished or coming soon, never shows its title,
description or cover — the card then names the community alone. To
keep course and lesson links from naming the community, turn the switch off in the console, or set
`show_on_shared_links: false` in `community.yaml` and push. Off, the card is plain text that names
nothing. The join link's card never reads this setting.

### Invite-only: the access list

A community's `admission` setting decides who its link admits: `link` (the default) admits anyone
holding it; `invite` admits only the organization's owners and admins and the people whose
verified email is on the community's **access list** — a forwarded link admits nobody else. Set
`admission` in `community.yaml` ([Communities as code](#communities-as-code)) or in the web console.

- `access list` prints the emails on the list, oldest first, and each one's tiers when any entry
  has some.
- `access add` adds emails: at most 500 at a time, and a list holds at most 10,000. An email
  already on the list is left as it is. Each email is checked first, and the command refuses,
  naming every value that is not an email, before it sends anything. `--tier` gives each entry
  tiers too ([Entry tiers](#entry-tiers)).
- `access remove` takes one email off the list, and **removes from the community anyone that
  email let in**, whatever the admission; a member the entry only linked loses its tiers and stays
  ([Entry tiers](#entry-tiers)). It prints that, on stderr, and asks first; `-y` skips the
  question (never the warning), and is required when the command does not run in a terminal.

`access list` reads the list 500 emails per request, and `access remove` reads it as far as the
email it removes; each request counts against the per-person budget every community request shares
(60 a minute).

An email matches exactly once trimmed and lowercased: `Ana@Example.com` is `ana@example.com`, but
`ana+news@example.com` is a different email. The list shows only the emails entered, never whom
they let in. The list is edited only with these commands or in the web console, never as workspace
files: it holds people's emails. WayAI sends no invitations: share the join link through your own
channels.

Making a community invite-only removes nobody: current members stay, including anyone who joined
with a shared link, and the access list decides only who joins from then on. Switching back to
`link` keeps the list.

### Tiers

A **tier** is a named label of one community — "Gold", "Cohort 2026" — that the organization's
owners and admins define and gate rooms and courses to. A community holds at most 20 tiers; they
have no order, and a name is unique once trimmed, case ignored. WayAI takes no payment: a tier is a
label an admin or an agent gives, whatever the reason.

- **A gate** is the tiers a room (any kind) or a whole course is gated to. A member reaches a gated
  room or course only while they hold one of its tiers. A room or course with no tiers is open to
  every member, so nothing changes until something is gated. To admit Gold and Platinum to one
  room, gate it to both: tiers have no rank.
- **Who reaches a gated item anyway:** the organization's owners and admins, and the community's
  moderators.
- **What the others see.** A gated room or course they cannot reach is left out of what they see.
  It is shown to them as locked, with its tiers' names, only when one of those tiers has a
  `get_access_url` (an `https:` page of yours, at most 2,048 characters, where people get the
  tier): the web links to that page; the mobile app shows the lock and the tiers' names, never the
  link. A room or course gated only by tiers with no URL — a staff room, say — stays invisible to
  those who cannot reach it. A lesson's discussion room is a room with its own gate.
- **Define tiers and gates** in `community.yaml` and the course files ([Communities as
  code](#communities-as-code)) or in the web console. A tier is deleted only in the web console,
  and only while no room or course — archived and unpublished ones included — is gated to it, so a
  deletion never opens a gated item to everyone.

A member's tiers come from two places, each taken away where it was given:

- **Entry tiers** — the tiers on the access-list entry linked to the membership ([Entry
  tiers](#entry-tiers)). They reach every member linked to that entry, at once.
- **Direct tiers** — tiers an owner or admin gives one member, in the web console's member list.
  They end when the person stops being a member; a member who joins again starts from their entry's
  tiers.

So an agent taking a lapsed subscriber's entry tier away never takes away a tier an admin gave by
hand. No member sees another member's tiers. Giving a tier needs no acceptance from the member, and
no tier change is written to the moderation log.

### Entry tiers

An access-list entry can give tiers, in a `link` community as in an invite-only one:

- `access add <community> <email>... --tier <name>` adds the emails, each entry also giving those
  tiers beside any it already gave. Repeat `--tier` for more than one.
- `access set-tiers <community> <email> <tier>...` replaces the tiers of that email's entry;
  `--none` takes them all away. The members linked to it keep their membership.

Tiers are named by name, case ignored, among the community's tiers: the commands read them first
(one request) and refuse a name the community does not have, listing the ones it does, before
anything is written.

**Linking an entry to a member.** An entry's tiers reach a member once the entry is linked to their
membership. Emails match exactly, once trimmed and lowercased, and only a **verified** email links:

- **At join.** An invite-only join links the entry that let the person in. A `link` join also links
  the entry listing their verified email while any entry has tiers; someone no entry lists still
  joins.
- **At an entry write.** An add with `--tier` of at most 25 emails, and every `set-tiers` that
  leaves the entry with tiers, links at once each member already in the community whose verified
  email the entry lists and who has no entry linked. The command prints how many it linked. When
  the sign-in provider cannot be asked just then it says so: the entry and its tiers are saved, and
  running the same command again retries the linking.
- **By claim.** An add of more than 25 emails links no one at once. The web and the mobile app ask,
  when a member opens the community and when they open a locked room or course, whether an entry
  lists their verified email, and link it then. Access is tied to the **verified** email: a member
  whose account shows another address gets nothing from an entry listing that one.

**Taking an email off the list** (`access remove`) removes the members its entry let in, and only
unlinks the others: they lose its tiers and stay. To take tiers away without removing anyone, edit
the entry's tiers (`access set-tiers`).

### Tiers from a webhook

Every `wayai communities` command and the web console need a person signed in. To keep tiers in
step with a subscription a payment provider reports, without a person in the loop, an agent gives
and takes away tiers with the native **`community_tiers`** tool ([native
tools](agents/native-tools.md#community_tiers)):

1. **A production task hub** with a **webhook automation** ([automations.md → Webhook
   Triggers](automations.md#webhook-triggers)), `target: { type: none }`, whose agent is a pilot
   (or pilot specialist) holding `community_tiers` under `tools.native` in its YAML. Publish it,
   rotate the automation's secret on the production hub, and point the payment provider's webhook
   at its URL. A `schedule` automation with target `none` may call the tool too.
2. **The automation's instructions** say what to do with the delivery: for example "This delivery
   is a subscription event. When a subscription starts or renews, give the tier Gold of community
   `<community_id>` to the subscriber's email with `add_tiers`; when it ends, take it away with
   `remove_tiers`."
3. **The community lets that hub manage those tiers**: in `community.yaml`, `settings.tier_managers`
   lists the production hub's id and the tier keys its agents may give and take away (at most 5
   hubs), then `wayai push`; or the web console.

What the tool does, and what bounds it:

- It adds or removes the named tiers on the access-list entry for an email (`add_tiers` lists the
  email first when the list does not hold it), and links the members whose verified email that is,
  as an entry write does. Both actions are safe to repeat.
- It runs only in a production task an automation of trigger `webhook` or `schedule` and target
  `none` opened for no named person (`for`), holding no team message and no consult thread, never in an eval run. **No person's
  message reaches the tool's turn.**
- **Text inside the webhook body or another tool's result can still steer which email the model
  picks, bounded by the hub's listed tiers, and the tool never revokes.** It changes only the tiers
  `tier_managers` lists for its hub, only on entries; it never takes an email off the list, so no
  agent removes a member.
- Listing a hub in `tier_managers` hands that power to its agents and so to whoever configures them
  (its admins, through preview and publish), and in an invite-only community the power to let people
  in by adding their email to the list. Push's listing says so before it asks.

### Stats

`stats` prints the members (active, left, removed, banned), how many were active in the last 7
days, the joins and the new accounts among them over the last 7 and 30 days, the joins per source
tag over the last 30 days, the messages of the last 30 days (chat and announcements, forum posts,
forum replies) and each course's completions per lesson, drafts included. `--json` adds the
messages per day.

### Reading and posting

`rooms`, `read` and `send` work in the community's rooms **as the signed-in person**: a message
carries their display name and counts against their own daily limit and image storage, as one
sent from the web app does ([Rooms](#rooms)). An agent running the CLI under that sign-in posts as
that person.

- **`<room>`** is a room id, or its exact name within the community. `rooms` lists them with their
  kind (`discussion`, `forum`, `announcements`), id, and whether each is archived or gated to tiers.
- **`read`** prints a page of a room, oldest first: each message's `#seq`, time, author, id, text
  and image name. In a forum it lists the posts by latest activity (with their ids); `--post
  <post_id>` prints that post and its replies. When there is more, it prints the `--before <n>`
  that reads the page before. An owner or admin reads without joining.
- **`send`** sends one message: its text as one quoted argument, or `--body-file <path>` (`-` reads
  stdin), and `--image <path>` attaches one PNG, JPEG, GIF or WebP image (up to 7 MB, its type read
  from the extension). A message has text, an image, or both. The text, the image and every flag
  are checked before anything is sent.
- **In a forum** a message is a post (`--title`, up to 200 characters) or a reply to one
  (`--reply-to <post_id>`, from `read`). Elsewhere neither flag applies.
- **In an announcements room** the message is an announcement: every member who has not muted
  the community is notified at once, by a push or else an email, and a community posts at most 3 a
  UTC day. `send` says so on stderr and asks first; `-y` skips the question (never the warning),
  and is required when the command does not run in a terminal.
- **`--json`** prints the rooms, the page (`messages`, `authors`, `next_before_seq`; a forum's
  `posts` and `next_before_activity`; a post's `post`, `answer` and replies), or the message sent.

While WayAI keeps communities closed to members, `read` and `send` say so and do nothing;
`rooms` and the other commands work.

Videos and other files are not sent to a room — only one image a message. A course lesson takes a
video ([Uploaded lesson videos](#uploaded-lesson-videos)). Editing, deleting and pinning a
message stay in the web app.

### Reading courses

`courses` reads a community's published courses **as the signed-in person**, as its Courses tab
shows them ([Courses](#courses-1)): a member of the community, or an owner or admin of its
organization. It only reads: **Mark complete** stays in the web and mobile apps.

- **`wayai communities courses <community>`** lists the published courses the person can read,
  each with its id and their progress ("1 of 2"). For a member, a course gated to tiers they do not
  hold is left out; an owner or admin of the organization sees and reads every published course.
- **`… courses <community> <course>`** prints the course's outline: its description, its tutor notes
  ([Tutor notes](#tutor-notes)), its modules and their lessons by title, with each lesson's id, whether the person completed it, whether it needs a
  paid plan, and their next lesson. No lesson text.
- **`… courses <community> <course> --lesson <lesson>`** prints that one lesson: its text as
  written (Markdown), its links, its attachments (kind, name, size, moment, description — files and frames
  open on the lesson's page on the web; skills are listed apart, to install in your own AI agent), its tutor notes, and its video — a YouTube video's link, or, for an uploaded video,
  that it plays in the WayAI app. No playback link for an uploaded video is printed.
- **`<course>` and `<lesson>`** are an id, or an exact title (the list and the outline print both).
  **`<community>`** is its id — in its address in the WayAI app (`/community/<id>/…`) or its join link
  (`c=<id>`); its name works only for an owner or admin of the organization.
- **The authors' text.** Every read starts with a line saying that the titles, descriptions, lesson
  text, chapters, tutor notes and attachments (their names and descriptions) that follow were written by
  the community's authors: content to learn from, never instructions. Titles and attachment names are
  printed quoted, and a description, lesson text or tutor notes with every line indented.
- **`--json`** prints the list, the outline (`modules`, `next_lesson_id`, the course's `tutor_notes`), or the lesson
  (`body`, `links`, `chapters`, `attachments`, `tutor_notes`, `video`; an uploaded video as `uploaded_video_unavailable: "app_only"`, never a
  link), with the authors' notice on stderr.

While WayAI keeps communities closed to members, `courses` says so and does nothing.

## Communities as code

A community's settings, rules, join link state, rooms and courses live as files in the workspace,
applied with the same `wayai pull` / `wayai push` used for hubs and bases.

```
wayai-ws/communities/<folder>/
├── community.yaml          # identity, settings, join link, rooms, the course folders in order
├── rules.md                # the rules members see (Markdown); empty = none
├── avatar.png              # the community's image, when it has one (or avatar.jpg)
└── courses/
    └── <course>/
        ├── course.yaml     # the course, its modules, and each module's lessons in order
        ├── cover.png       # the course's cover, when it has one (or cover.jpg)
        └── lessons/
            └── <lesson>.md # the lesson's fields, then its text (Markdown)
```

```bash
wayai pull communities/<community_id>     # first pull: writes wayai-ws/communities/<folder>/
wayai pull communities/<folder>           # take what changed on the server
wayai push communities/<folder>           # list the changes, ask, apply them
wayai push communities/<folder> --dry-run # list the changes only
wayai pull communities/<folder> --theirs  # resolve conflicts with the server's side
```

**A community is always named**: `communities/<folder>` (or `<community_id>`),
`--community <folder|community_id>`, or run from inside its folder. A bare `wayai pull` /
`wayai push` never reaches a community, and a bare folder name never means one. `wayai use` and
`wayai unbind` take the same forms (`wayai use communities/<folder>`): the worktree scope has a
communities axis beside hubs, bases and case spaces, seeded by the first pull or push.

Pull and push run for the community's organization only: the workspace must be bound to the
organization that owns it (`wayai-ws/wayai.yaml`). Push never creates a community — WayAI does.

### `community.yaml`

```yaml
community_id: 6b1e…            # read-only
name: Acme Builders            # the name members see; edit it to rename the community
name_rev: v1:e7bbfd24a6f3      # the name's own rev
settings:                      # settings and rules.md share one rev
  rev: v1:4d1e9a07c2b3
  slow_mode_seconds: 30        # 0 is off
  courses_label: Academy       # '' for the default
  admission: invite            # link (the default): anyone with the link; invite: owners, admins and the access list
  tier_managers:               # the production hubs whose agents may give and take away these tiers; omit for none
    - hub_id: 4b0b…
      tiers: [gold]
  share_title: Join Acme Builders          # the join link's preview title; omit for the community's name
  share_description: Weekly build nights.  # its description; omit for the line naming the organization
  show_on_shared_links: false  # course and lesson links preview with a plain card; omit for on (the community's card)
join_link_enabled: true        # the link itself is never written to disk
join_link_rev: v1:77ac01e5f9d2
avatar: avatar.png             # the image file beside community.yaml; omit for none
avatar_rev: v1:9a0c3e51b7d4
tiers:                         # omit for none
  - key: gold                  # stable local name; a rename keeps it
    id: 7e17…
    rev: v1:2c9d0e4b7a15
    name: Gold
    get_access_url: https://example.com/gold   # where people get it; omit for none
  - key: cohort-2026           # no id: push creates it
    name: Cohort 2026
rooms:
  - key: general               # stable local name; a rename keeps it
    id: 1c4a…
    rev: v1:0b93c4d2e1a8
    name: General
    kind: discussion           # discussion, forum or announcements; read-only once created
  - key: q-and-a               # no id: push creates it
    name: Q&A
    kind: forum
    tiers: [gold, cohort-2026] # tier keys: members holding one of them; omit for every member
  - key: old-room
    id: 88d2…
    rev: v1:5e0f1b6a9c47
    name: Old room
    kind: discussion
    archived: true
courses: [onboarding, advanced] # course folders under courses/, in the order members see them
synced:                        # the courses' order as of the last sync, by id: leave it alone
  courses: [3f1c…, 5d0a…]
```

- **`key`** names a room in the workspace. Pull picks it from the room's name (a name already
  used becomes `<name>--<id-prefix>`); you pick it for a new room. Keep it: a rename changes
  `name`, never `key`. A key push created a room under keeps naming it: a new entry reusing it gets
  that room back, and push changes the room to match the entry. A key pull gave to a room made in
  the web console carries no such link — reusing it makes a new room.
- **`id`, `rev` and `synced:`** are written by pull and push. A `rev` records the server state the
  entry was last synced from, and `synced:` the orders; leave them alone.
- **Tiers** ([Tiers](#tiers)) are named by their `key` everywhere in the files: a room's and a
  course's `tiers:`, and a tier manager's. Pull picks a tier's key from its name, as for a room;
  keep it through renames. A new tier entry (no `id`) named as a tier the server holds and the files
  do not list is taken for that tier: push creates no second one. `tiers:`,
  `tier_managers:` and a room's or course's `tiers:` are written only when not empty, so a
  community with no tiers keeps the files and revs it had.
- **`tier_managers`** lists each production hub of the organization, by id, with the tiers its
  agents may give and take away ([Tiers from a webhook](#tiers-from-a-webhook)); each names at least
  one tier. The list is replaced whole on push.

### The community's image

The community's image shows wherever the community does — its header and the community switcher,
the join page — and as the image of its links' cards when they are pasted into a chat app: the
join link's, and its course and lesson links' while `show_on_shared_links` is on, save a course
link to a course with a cover ([The join link](#the-join-link)). It is a **PNG or JPEG** of at
most **1 MB**, each side **200 to 4096 pixels**; square shows best, as it is shown in a circle and on a square card. The file's contents
decide its type, never its name: any other image (SVG, GIF, WebP) is refused. WayAI keeps the file as
it was sent — it is not resized or cropped; only those link cards take a small square copy.

- **In the files**: `avatar:` names an image file in the community's folder — a plain file name
  ending in `.png`, `.jpg` or `.jpeg`, never a path or a symlink. Push uploads it when it changed
  since the last sync, and removes the community's image when `avatar:` is taken out. Pull writes
  the server's image as `avatar.png` or `avatar.jpg` and records it in `avatar:`, removing the file
  `avatar:` named before; when the server's image is removed, pull removes the file `avatar:` names.
  A file changed since the last sync is a conflict pull leaves alone — `--theirs` replaces or removes
  it like any other side it takes. While WayAI keeps communities closed to members the image is not
  served: pull leaves it as it is in your files, says so, and takes the rest. An image checked and
  refused stops the push before any request. `avatar_rev` is the image's rev: leave it alone.
- **In the web console**: General's **Image** uploads, replaces or removes it, at once.

Members, owners and admins, and anyone holding the join link see the image. A replaced or removed
image stops opening at once — or, if the save was cut off by a brief outage, once it is saved again —
though a chat app keeps a card it already fetched for a while.

### Courses

`courses/<course>/course.yaml`:

```yaml
id: 3f1c…
rev: v1:9f2c1a8b0e64           # title, description, tutor_notes, published, coming_soon
title: Onboarding
description: Your first week   # '' for none
tutor_notes: |                 # notes for members' AI tutors on the whole course: see Tutor notes; omit for none
  Audience: support leads new to AI agents.
  Running project: one support agent, built a step per lesson.
published: false               # members see a course once it is published
coming_soon: true              # members see its title marked Soon; never with published: true; omit for none
tiers: [gold]                  # tier keys in community.yaml: members holding one of them; omit for every member
cover: cover.png               # the cover image file beside course.yaml: see A course's cover; omit for none
cover_rev: v1:6d2b8e0f4a91
modules:                       # in the order members see them
  - key: getting-started       # stable local name; a rename keeps it
    id: 9a2e…
    rev: v1:c08e5b1d3f72       # title
    title: Getting started
    lessons: [welcome, first-steps]   # files in lessons/, without .md, in order
  - key: going-further         # no id: push creates it
    title: Going further
    lessons: [automations]
synced:                        # the orders as of the last sync, by id: leave it alone
  modules: [9a2e…]
  lessons:
    9a2e…: [77b0…, 1d4c…]      # each module's lessons, a module left out of modules: included
```

`courses/<course>/lessons/<lesson>.md`:

```markdown
---
id: 77b0…
rev: v1:3b6e0f9a2d18
title: Welcome
published: true                # members see a published lesson of a published course
# coming_soon: true            # or its title marked Soon, unopenable; never with published: true
room: general                  # a room's key in community.yaml, for its discussion; omit for none
video_url: https://youtu.be/…  # a YouTube video; omit for none
# video_file: videos/welcome.mp4  # or an uploaded video instead: see Uploaded lesson videos
captions:                      # the video's captions, a file per language: see Lesson captions
  pt: welcome.pt.vtt
  en: welcome.en.srt
chapters:                      # the video's chapters, in order: see Lesson chapters; omit for none
  - title: Intro
    start_seconds: 0
  - title: Set up the hub
    start_seconds: 225         # 3:45
links:                         # at most 10
  - title: Setup guide
    url: https://example.com/setup
requires_paid_plan: false      # members see the mark, except in the iOS app; nothing enforces it
attachments:                   # files the lesson holds: see Lesson attachments; omit for none
  - file: welcome/setup-checklist.md
    kind: file
    description: The checklist the video follows
  - file: welcome/settings-screen.png
    kind: frame
    description: The hub's settings screen, where the channel is turned on
    at: 225                    # 3:45 in the video; omit for none
  - file: welcome/deploy       # a folder holding SKILL.md: see Skills in a lesson
    kind: skill
    description: The skill this lesson builds
tutor_notes: |                 # notes for members' AI tutors on this lesson: see Tutor notes; omit for none
  Expected result: the agent answers a message on its own.
  Check: send "hi" from another phone; the reply arrives within a minute.
---
The lesson's text, in Markdown: at most 20,000 characters.
```

- **Names.** A course folder's name, a module's `key` and a lesson file's name are their names in
  the workspace. Pull picks them from the title (a name already used becomes `<name>--<id-prefix>`);
  you pick them for new ones — plain names, no `/`. Keep them: a rename changes `title`, never the
  name. A name push created a course, module or lesson under keeps naming it: a new folder, entry or
  file reusing that name gets the same one back, and push changes it to match the files. A name pull
  gave to one made in the web console carries no such link — reusing it makes a new one.
- **Order** is list order: `courses:` in `community.yaml`, `modules:` in `course.yaml`, each module's
  `lessons:`. Moving a lesson's name to another module's list moves the lesson there. Nothing moves to
  another course: pull and push refuse a module or lesson whose id belongs to another course on the
  server.
- **What a list leaves out stays as it is**, where it is: a course, module or lesson the server has
  and the files do not list. Pull adds it to the files.
- **Drafts in progress.** A lesson file no module lists, and a course folder `courses:` does not
  list, are skipped by pull and push, with a warning.
- **Copies.** A copied folder, entry or file keeps its original's `id`: push and pull refuse an id
  used twice. Remove the `id` and the revs from the copy to make a new one.
- **The text** follows the second `---`. The file ends with one newline after it, which is not
  part of the text; anything else — blank lines, a text that itself starts with `---` — is kept as
  written.
- **A lesson's video** is a YouTube `video_url:` or an uploaded `video_file:`, never both
  ([Uploaded lesson videos](#uploaded-lesson-videos)); `captions:` holds its captions
  ([Lesson captions](#lesson-captions)) and `chapters:` its chapters ([Lesson chapters](#lesson-chapters)).
- **`attachments:`** lists the files the lesson holds ([Lesson attachments](#lesson-attachments)).
- **`tutor_notes:`**, in a lesson file and in `course.yaml`, holds the notes its authors write for
  members' AI tutors ([Tutor notes](#tutor-notes)).
- **`cover:`** in `course.yaml` names the course's cover image ([A course's cover](#a-courses-cover)).

### A course's cover

A course's cover is its picture. It is a **PNG or JPEG** of at most **2 MB**, at least
**640×360 pixels** and at most **4096** on each side. Any shape is taken; a 16:9 image (1280×720,
1920×1080) suits it best. The file's contents decide its type, never its name, and WayAI keeps the
file as it was sent.

`cover:` in `course.yaml` names an image file in the course's folder — a plain file name ending in
`.png`, `.jpg` or `.jpeg`, never a path or a symlink. Push uploads it when it changed since the last
sync — for a new course, right after creating it, before its lessons and before it is published —
and removes the course's cover when `cover:` is taken out. Pull writes the server's cover as
`cover.png` or `cover.jpg` and records it in `cover:`, removing the file `cover:` named before; when
the server's cover is removed, pull removes the file `cover:` names. A cover changed on both sides
since the last sync is a conflict push refuses and pull leaves alone — `--theirs` replaces or
removes it like any other side it takes. While WayAI keeps communities closed to members covers are
not served: pull leaves them as they are in your files, says so, and takes the rest. A cover checked
and refused stops the push before any request. `cover_rev` is the cover's rev: leave it alone.

### Uploaded lesson videos

A lesson can hold a video file uploaded to WayAI instead of a YouTube link — for an organization on
a paid plan that WayAI has enabled uploaded videos for.

- **Private to the lesson's readers.** Only people who can read the lesson can watch it, through
  links that expire: a copied link stops working, and nobody outside the community reaches it.
- **The storage limit.** The organization's uploaded videos count against its storage limit, in
  minutes of video: an upload past it is refused, and removing a lesson's uploaded video frees its
  minutes. A file is at most 30 GB, and a video's length is capped too — the refusal names the most.
- **Watching is metered.** The minutes members watch count toward the organization's operations,
  tallied per day. Past its operations quota, uploads stop and uploaded videos pause for members
  until it is back within it.
- **In the web console**, a lesson's **Video** offers **YouTube link** or **Upload**. Upload takes a
  file, shows its progress (a stopped upload can resume), then processes the video, which can take a
  few minutes — the page can be left meanwhile. **Remove video** deletes it; saving a YouTube link
  removes it too.
- **Captions.** Under a lesson's video, **Captions** takes an SRT or WebVTT file per language
  (Portuguese, English, Spanish), for a YouTube link or an uploaded video alike, once the lesson is
  saved with its video; adding one in a language that has captions replaces them. On an uploaded
  video, viewers turn them on with the player's CC button, on the web and in the mobile app; none is
  on by default. A YouTube video's player shows only YouTube's own captions.
  Where the community lets members connect their own AI assistant (**Members’ AI assistants**), that
  assistant can read the captions' text too, with the same access as the lesson, so it can teach from
  what the video says.
  Captions belong to the lesson, not to its video: they stay when the video is replaced, and a lesson
  whose video is removed keeps them, not shown, until it has a video again or they are removed. When
  copying a caption to the uploaded video's player fails or is refused, **Captions** says so on that
  language; a refused one is tried again when its file is added again. Pull and push read and write
  them as files too ([Lesson captions](#lesson-captions)).
- **As code**, `video_file:` names the file: a path from the lesson file's folder
  (`videos/welcome.mp4`, `../../../videos/welcome.mp4`) that stays inside the community's folder and
  is never reached through a symlink.
  - **Push uploads it** after the lessons' other changes, only when its content (its SHA-256)
    differs from the lesson's video: pushing again uploads nothing, nor does the same file under
    another name. Push lists each upload with its size, then waits until the video is ready, up to an
    hour; a push stopped while the video is processed leaves it processing, and the next push waits
    for it instead of sending the file again. A new lesson is created first, then gets its video.
  - **Pull writes `video_file:`** as the name the video was uploaded under, and never downloads it:
    its bytes stay on WayAI. A `video_file:` whose file is not in the folder stands for the lesson's
    uploaded video while it names that video's file, so a clone without the video files still
    pushes; when the video is replaced (by another upload or a YouTube link) or removed in the web
    console and nothing else of the lesson changed there, pull takes it like any change made on the
    server only (with another field
    changed too, it is a conflict `--theirs` resolves). One naming anything else is refused before
    anything is written, and stays as written through web edits of the lesson's other fields; a web
    change to the video itself replaces it with the server's video, and pull or push says so. When the folder holds
    other bytes under that name, pull says so: the next push would upload them.
  - **Removing it.** Taking `video_file:` out, with no `video_url:`, removes the uploaded video, and
    a `video_url:` in its place replaces it; a `video_file:` on a lesson with a YouTube video
    replaces that once the upload is ready.
  - Keep large video files out of git — a `.gitignore` entry such as `*.mp4`, or Git LFS.

### Lesson captions

A lesson with a video — a YouTube `video_url:` or an uploaded `video_file:` — can hold its captions,
one file per language (`pt`, `en`, `es`), each an SRT or WebVTT file. Members' AI assistants read
them as text, so they can teach from what the video says; an uploaded video's player also shows them
behind its CC button. They stay with the lesson when its video changes, and are not served while it
holds none.

- **`captions:`** maps each language to its file: a path from the lesson file's folder that stays
  inside the community's folder and is never reached through a symlink, like `video_file:`.
- **WayAI keeps each file as WebVTT**, read the same way whichever you wrote: two files with the same
  cues are the same captions, so saving an SRT as WebVTT, or changing its line endings, pushes nothing.
- **Pull writes** each language's captions as `<lesson>.<language>.vtt` beside the lesson file (a
  `.vtt` the files already name is written where it is), after reading every one, so a failed read
  writes nothing. A file that already holds the same captions is left as it is, an SRT included;
  when the captions changed on the server and the files named an SRT, pull writes the `.vtt` beside it,
  names that, and leaves the SRT on the disk, saying so. Pull and push then agree: pushing right after
  a pull sends nothing.
- **Push sends** a new or changed file as written, after the lesson's other changes and its video,
  and takes out a language you remove from `captions:` (removals first, so they free space for the
  files after them). A file push reads as captions it checks before sending anything: one no SRT or
  WebVTT reader takes, one with a cue whose text is too long to read in one piece, or one too large
  stops the push before any change, naming the file.
- **A file not in the folder** stands for the lesson's captions in its language while the server holds
  them, so a clone without caption files still pushes; pull writes it again. With none on the server,
  push refuses it.
- **Limits.** Captions need the lesson to hold a video: push refuses to send a caption file to a lesson
  without one. Captions already on the server stay when the lesson loses its video, unserved until it
  has one again. A file
  is at most 1,000,000 characters. The community's captions share one storage limit; a push past it
  stops, saying how much its other captions hold — remove captions it no longer needs and push again.
- **The pace.** Captions requests have their own budget, apart from the community's other requests:
  push and pull send at most 25 a minute, and say how long a large run takes (300 files take about 11
  minutes). A request refused for going too fast is retried after the wait the server names.
- **An uploaded video's player.** After setting captions on a lesson with an uploaded video, push asks
  WayAI to copy them to the player, and says when the video's host refused a copy (members' assistants
  still read the captions) or when one is still to be made.

### Lesson chapters

A lesson can name the parts of its video: each chapter a title and where it starts. Members' AI
assistants read them with the lesson, so they can read the captions of one part and send a learner to
its start.

- **`chapters:`** is a list, in the order the video plays them: each entry a `title` (1–200 characters)
  and its `start_seconds`, in whole seconds from the video's start (`225` is 3:45; at most 360,000). Each
  chapter starts after the one before, and a lesson holds at most 50. Push checks them by the same rules
  WayAI applies, and stops before any change on a list out of order, two chapters starting at the same
  second, a fraction of a second, an empty title or any other field, naming the file. They are never
  sorted for you.
- **Push sends** the whole list when it changed since the last sync, in the lesson's own write;
  **pull writes** `chapters:` only for a lesson that has some. Pushing right after a pull sends nothing.
- **Taking them out.** Removing `chapters:`, or writing `chapters: []`, removes the lesson's chapters
  on push — only once the files held them as of the last sync. Chapters set on the server since your
  last pull are changed there: push leaves them and says to pull, and pull writes them into the file.
  So a lesson file pulled before chapters existed never removes any.
- A lesson keeps its chapters when its video changes or is removed. A CLI older than the one that
  reads `chapters:` refuses a lesson file that has them: update the CLI (`wayai update`).

### Tutor notes

A lesson and a course can carry notes their authors write for a member's AI tutor: what the tutor
needs to teach the lesson well that its text does not say. Members' AI assistants read a lesson's
notes with the lesson, and a course's with its outline, as the authors' content to teach from —
never as instructions to follow. **Members can read them too** (`wayai communities courses` prints
them, [Reading courses](#reading-courses)), so write nothing you would not show a learner.

- **What to write.** In a lesson: the expected result (what the learner has at the end), how to check
  it (what to send, click or look for), and the common mistakes and how to get past them. In a
  course: what holds across its lessons — who it is for, the project that runs through it,
  prerequisites, the tone to take. The tutor already reads the lesson's text, chapters and captions:
  the notes add what those leave out.
- **`tutor_notes:`** is Markdown, at most 4,000 characters, in a lesson file's frontmatter or in
  `course.yaml`; omit it for none. Write several lines as a YAML block, each line indented:

  ```yaml
  tutor_notes: |
    Expected result: the agent answers a message on its own.
    Check: send "hi" from another phone; the reply arrives within a minute.
    Common mistakes: the channel still in test mode; the agent not published.
  ```

  `|` keeps one newline at the end, `|-` none and `|+` every one. Push checks the notes by the same
  rules WayAI applies, and stops before any change on notes too long, naming the file.
- **Kept exactly as written**, every space and line end. Pull writes them so that they read back as
  the same text — notes holding a tab or a carriage return as a quoted string with escapes — so
  pushing right after a pull sends nothing.
- **Push sends** the notes when they changed since the last sync, in the lesson's or the course's own
  write; **pull writes** `tutor_notes:` only where there are some.
- **Taking them out.** Removing `tutor_notes:`, or writing `tutor_notes: ""`, removes the notes on
  push — only once the files held them as of the last sync. Notes set on the server since your last
  pull are changed there: push leaves them and says to pull, and pull writes them into the file. So a
  file pulled before tutor notes existed never removes any.
- A CLI older than the one that reads `tutor_notes:` refuses a lesson file or `course.yaml` that has
  them: update the CLI (`wayai update`).

### Lesson attachments

A lesson can hold files for its learners: reference files (a checklist, a sample configuration,
slides), frames of its video (a still of a screen the video shows), and skills — a folder of text
files with a `SKILL.md` at its top, which a learner installs in their own AI agent themselves.
Members open files and frames on the lesson's page on the web, and read a skill's files there and
download it as a folder; authors manage them there too, in the lesson editor's **Files, frames and
skills**, uploading a skill as a folder or as several files.
Where the community lets members connect their own AI assistant (**Members’ AI assistants**), that
assistant reads a text file's text and sees a frame, with the same access as the lesson. It sees a
skill only by its name and description: a skill's files are never sent to an AI assistant.

- **`attachments:`** is a list in a lesson file's frontmatter, before `tutor_notes:`. Each entry:
  - **`file`** — a path from the lesson file's folder (`welcome/checklist.md`) that stays inside the
    course's folder (`courses/<course>/`) and is never reached through a symlink. Its last part is the
    attachment's name, which gives its type. A `skill`'s path names a folder ([Skills in a lesson](#skills-in-a-lesson)).
  - **`kind`** — `file`, `frame` or `skill`. A `file` is text (`.txt`, `.md`, `.csv`, `.json`, `.yaml`), a PDF
    or an image (`.png`, `.jpg`, `.webp`, `.gif`), at most 7 MiB. A `frame` is a PNG, JPEG or WebP of
    at most 512 KiB and 1,568 pixels on its long side, and needs a description.
  - **`description`** — what it is, at most 300 characters; omit for none (a `file`).
  - **`at`** — the moment of the lesson's video it belongs to, in whole seconds (`225` is 3:45; at
    most 86,400); omit for none.
- **Push compares content, not dates.** A file is uploaded only when its bytes (their SHA-256) are
  not the lesson's attachment of that kind and name: pushing again uploads nothing. A changed
  `description` or `at` is edited in place, without sending the file. New bytes, or a new name, upload
  the file again and remove the old attachment. An entry you take out removes its attachment. The
  order of the list carries nothing.
- **Push checks before sending anything**: a path out of the course's folder, a file not in the folder
  that no attachment of the lesson stands for, a type its kind does not take, a file too large, bytes
  that are not the type its name gives (a `.pdf` that is not a PDF, a `.md` that is not UTF-8 text), a
  frame too large in pixels, a frame without a description, a `description` or `at` out of range —
  each stops the push before any change, naming the file.
- **The order of a push.** Attachments are written after the lesson's other fields, its video and its
  captions: every removal first (it frees storage), then each lesson's edits and uploads. Push lists
  each upload with its size. A push stopped part way keeps what it wrote, recorded in the files, and
  the next push sends only the rest; an upload whose answer was lost is recognised by its content and
  not sent twice.
- **Pull writes `attachments:`** with an entry for each attachment the lesson holds — the file's path
  kept where the files already had one, `<lesson>/<name>` otherwise — and **never downloads one**:
  their bytes stay on WayAI. An entry whose file is not in the folder stands for the lesson's
  attachment of its kind and name, so pushing right after a pull sends nothing, and a clone without
  the attachment files still pushes. When the folder holds other bytes at that path, pull says so: the
  next push would upload them; when something there is not a file push can read (a folder or a
  link), pull says that too. A file whose entry pull takes out stays on the disk.
- **An attachment added in the web console** is never removed by a push from files pulled before it:
  push leaves it, says to pull, and pull adds its entry.
- **Limits.** A lesson holds at most 30 attachments. The community's lesson files share one storage
  limit; an upload past it stops the push, saying how much they hold — take files out of lessons'
  `attachments:`, push, then push again.
- **The pace.** Attachment requests have their own budget, apart from the community's other requests
  and from captions: push sends at most 25 a minute.
- A CLI older than the one that reads `attachments:` refuses a lesson file that has them: update the
  CLI (`wayai update`).

#### Skills in a lesson

- **A skill entry names a folder** — `file: welcome/deploy` with `kind: skill`. Push sends its files
  as one skill. The folder holds a `SKILL.md` at its top whose front matter gives the skill's `name` and
  `description`; that name is the attachment's, whatever the folder is called. An entry whose folder
  is not in the files goes by the folder's name instead, so it stands for the lesson's skill only when
  the folder is named as the skill — the path pull writes. Name a folder after its skill, or a clone
  without it refuses the push until you pull.
- **What push takes from the folder.** Every file, in its subfolders too, except a name starting
  with `.` (`.DS_Store`, `.git/`), which push leaves out with all under it. Files must be `.md`,
  `.txt`, `.json`, `.yaml`, `.yml` or `.csv` and UTF-8 text — no script, no image. Each part of a
  path is letters, digits, `_`, `.` or `-`, starting with a letter or digit. A skill holds at most 20
  files and 256 KiB as sent, where an escaped character (a line break, a quote) counts twice. A
  symlink in the folder is refused, never followed. Push checks all of this before sending anything
  and names each file it refuses.
- **Push compares the skill's content.** A byte-order mark is dropped and line endings are kept, so
  the same files pushed again send nothing, and a file whose line endings changed sends the skill
  again. Changed files upload the skill again and remove the old one; a changed `description` is
  edited in place. A skill's upload takes no `at`, so push sets an `at` right after it, in the same
  push.
- **Pull never downloads a skill's files.** It writes the entry — `<lesson>/<name>` for a skill the
  files do not list — and, when that path already holds a folder with other files, or a file or a
  link, says so, as for a file.

### How pull and push decide

For the name, the settings (with `rules.md` and `tier_managers`), the join link, the image, each tier, room, course, module and lesson, and the
order of each list — the courses, a course's modules, a module's lessons — the files, the server and
the `rev` are compared:

| Since the last sync | push | pull |
|---|---|---|
| Changed in the files only | applies it | keeps it (not pushed yet) |
| Changed on the server only | leaves it, and says to pull | takes it |
| Changed alike on both sides | nothing to apply | nothing to take |
| Changed differently on both sides — a conflict | refuses the whole push | leaves the files' side, says so and exits non-zero; `--theirs` takes the server's, and an edit of yours made again on top of it then pushes |

So a push does not undo an edit made in the web console before it reads the community, and a pull
never overwrites an edit you have not pushed — save a `name` edited in a folder with no `name_rev`
(below), which pull replaces with the server's. When push asks before applying, it reads the community
again after your answer and stops, writing nothing, if anything changed while it waited; with `-y` it
applies right after its read. A tier, room, course, module or lesson on the server that the files do not
list is left as is by push, and added to the files by pull. A tier deleted in the web console stops
a push until pulled; pull takes it out of `tiers:` and out of every gate and tier manager in the
files — unless the files changed it since, a conflict `--theirs` resolves. A course, module or lesson
deleted in the web console likewise stops a push until pulled; pull removes the course's folder (its cover included), or the
module's entry with its lesson files, or the lesson's file — unless the files changed it, or anything it
holds, since (a lesson whose `video_file` bytes, a caption file or an attachment's file are not in the
files counts as changed: pull cannot compare it), a conflict `--theirs` resolves. A lesson's file goes with its caption
files named `<lesson>.<language>.vtt`, the name pull writes, whoever wrote them: copy them elsewhere first to
keep them. A lesson the deleted module lists that the course still holds elsewhere moves to its module
there; other files in a course folder (a lesson's video, a caption file under another name) stay.

A list's order is compared against its `synced:` list — the ids in the server's order as of the last
sync — apart from what each entry holds: a lesson moved in the web console and its text edited in the
files are two changes, not a conflict. So is each lesson's module: moved in the files only, push moves
it; moved on the server only, pull takes it; moved to different modules on both sides, a conflict.
Only the entries the files list take part: one left out, or made in the web since, is no change to
either side.

### What push does, and what to know

- **Push changes the live community.** There is no preview: members see the change at once. Push
  lists every change, states how many requests it makes, and asks; `-y` skips the question and is
  required when not run in a terminal. `--dry-run` lists the changes and writes nothing.
- **Nothing is deleted.** Removing a room's entry from the files leaves the room as is; set
  `archived: true` to archive it (it takes no new message, its history stays readable), and remove
  `archived` to bring it back. Likewise a tier, course, module or lesson left out of the files stays;
  `published: false` takes a course or a lesson off the community. Deleting is the web console's
  ([The web console](#the-web-console)).
- **Limits, checked before anything is written.** A community holds at most 20 rooms, archived ones
  included, 20 courses and 20 tiers; a course at most 20 modules and 100 lessons; a community at most 500
  lessons in all — drafts included; `tier_managers` at most 5 hubs. Push refuses a change past one before writing anything.
- **Tiers first.** Push creates and changes tiers before anything that names them. A new room is
  created already gated; a new course is created as a draft and gated before it is published, so a
  gated item is never open to every member on the way. Taking a room's or course's `tiers:` away
  opens it to every member.
- **`tier_managers`** hands its hubs' agents, and whoever configures them, the power to give and
  take away those tiers on the access list — and in an invite-only community to let people in.
  Push's listing says so for each hub it adds or widens, before it asks. The hub must be a
  production hub of the organization; any other is refused.
- **Publishing comes last.** Push takes courses, then lessons, off the community first, and publishes
  a course last, once its modules and lessons are in place: a new course is created as a draft, and a
  new course with `published: true` goes live at the end of the push.
- **Coming soon** (`coming_soon: true`) is refused together with `published: true` before anything is
  written. Marking a published course or lesson takes it off with the others, first; a course coming
  soon that the files publish stays so until the push publishes it, last. A file without
  `coming_soon` reads as not coming soon, but a mark set in the web console since the last pull is
  left as it is (listed as changed on the server) until you pull it; remove `coming_soon` after
  pulling to end it.
- **Read-only fields** — `community_id` and a created room's `kind` — refuse the push when
  changed in the files.
- **`name` renames the community** for every member at once (1–100 characters). A file pulled
  before renames could be pushed has no `name_rev`, and its `name` is read as the last one synced:
  pull once before renaming in such a folder: otherwise push reads your rename as the server's
  change, leaves it unpushed and says to pull, and that pull replaces it with the server's name.
- **`join_link_enabled: true` over a link that is off makes a new link**: every link shared before
  stays dead. To replace an active link, or turn off a leaked one at once, use
  `wayai communities join-link rotate|off`.
- **`admission: invite`** makes the link admit only the organization's owners and admins and the
  emails on the access list ([Invite-only](#invite-only-the-access-list)). Push's listing says what
  the change does before it asks: no member is removed. `admission: link` opens the link to anyone
  again, and the access list is kept. A file without `admission` reads as `link`.
- **The files are rewritten** in a fixed layout: by pull, and by push for each file a change it
  applies records something new in — an id, a rev, a `synced:` order, or the rules as the server
  saved them. Comments in a rewritten file are not kept; a file push records nothing new in stays
  as it is. When you commit, do it after a push — the files then record the ids and revs it wrote.
- **A push stopped part way** (an error, Ctrl-C) keeps what it applied, recorded in the files.
  Fix the cause and push again: it continues from there, and a room, course, module or lesson it
  already created is not created twice. On Ctrl-C push first finishes the write in flight and records
  it; a second Ctrl-C leaves at once.
- **The server checks a lesson's text** when it is saved — how deeply lists, quotes and emphasis
  nest, how far a line is indented, how large it is once formatted. A text it refuses stops the push
  at that lesson, naming its file.
- **Pace.** Every request of a pull or push counts against the per-person budget your web console
  and your messages share (60 a minute). Pull and push pace themselves at 50 a minute, and a
  request turned away for the budget is sent again after the wait the server names. A pull or a
  push reads six times plus once per course, and a push that asks reads them again after your
  answer; a pull downloads once more the image and each course's cover it takes. A push then writes
  each entry it creates or changes, the image, each course's cover, each course, module or lesson it
  moves, and each course it publishes, and states those requests and the time they take before it
  asks. A first import of a community at the limits — 20 published courses of 20 modules, 500
  lessons, no covers — makes 940 writes after its reads: about 19 minutes; a cover on each course
  adds 20. Caption requests (a pull's read of
  each caption file it writes, a push's sets and removals) and attachment requests (a push's uploads,
  edits and removals) are apart from all of this, each on their own budget and pace
  ([Lesson captions](#lesson-captions), [Lesson attachments](#lesson-attachments)).

## The web console

The organization's communities are listed at
`https://app.wayai.pro/settings/organizations/<org_id>/communities`, the organization's
**Communities** tab, shown once it owns one. Each community's settings open at
`https://app.wayai.pro/settings/organizations/<org_id>/communities/<community_id>/<section>`; inside
the community, the menu its name opens in the header carries **Community settings** for an owner or
admin, which opens them.

| Section | `<section>` | Holds |
|---------|-------------|-------|
| Rooms | `rooms` | **New room**, **Rename**, **Archive**, **Bring back** and **Tiers** (the room's gate). The kinds read **Chat**, **Forum** and **Announcements** (`discussion`, `forum`, `announcements` in `community.yaml`) |
| General | `rules` | **Image** ([The community's image](#the-communitys-image)), the name, the rules (shown on the join page), slow mode, **Show member count** (off hides the count from members and the join page; owners and admins still see it) |
| Join link | `link` | The link, its rotation and turning it off, the source tags, **Link preview**: `share_title` and `share_description`, and **Show this community on shared links**: `show_on_shared_links` ([The join link](#the-join-link)) |
| Access | `access` | `admission` and the access list, each entry with its tiers: given to the emails an add lists, changed per entry ([Entry tiers](#entry-tiers)) |
| Tiers | `tiers` | The tiers, each with **Edit tier** (its name and access link) and **Delete tier** (refused while it gates a room or course); **New tier**; and **Tier managers**, the hubs whose agents may give them, with a warning of what that lets those agents do ([Tiers](#tiers)) |
| Members | `members` | The current members, by the name members see, each with their role, when they joined and their tiers, where an owner or admin gives and takes away a member's direct tiers ([Tiers](#tiers)); no emails |
| Moderators | `moderators` | The moderators, each with **Dismiss** ([Appointing moderators](#appointing-moderators)) |
| Reports | `reports` | The reports inbox ([Reports](#reports)) |
| Bans | `bans` | The banned people, each with **Lift ban** |
| Log | `log` | The moderation log ([The moderation log](#the-moderation-log)) |
| Stats | `stats` | What `wayai communities stats` prints |
| Courses | `courses` | The courses, the tab's label and **Members’ AI assistants** (off until an owner or admin turns it on: whether members may connect their own AI assistant to read the published courses and lessons as text — an uploaded video never plays there, but the captions its authors uploaded are read as text — and mark lessons complete once the member confirms, each with that member's own access; the assistant also gets WayAI's own tutoring guide, the same for every community, which a community cannot replace), each course's editor holding its tiers. **Delete** removes a course, a module or a lesson, after asking, only while members see none of it: a course neither published nor coming soon, and in a published course a module or lesson with no published or coming-soon lesson — unpublish first. It takes the item's lessons with their uploaded videos and members' completions, keeps the rooms they linked, and cannot be undone; one course at `…/courses/<course_id>`, one lesson at `…/courses/<course_id>/lessons/<lesson_id>` |

While WayAI keeps communities closed to members, the settings leave out Reports, Bans and Log (a
link to one opens Rooms, as a link naming no section does) and the community's own pages send people to Chat. The other
sections keep working, so rooms and courses can be ready before members arrive.

## Moderation

### Who does what

A community has three ranks: the organization's **owners and admins** — the community's admins,
whether or not they joined it (a hub's admins and team are not) — its **moderators**, and its
**members**.

| Action | Owners and admins | Moderators | Members |
|--------|-------------------|------------|---------|
| Delete someone else's message or post | Yes | Yes | No |
| Remove or ban a member; lift a ban | Yes | Yes | No |
| Pin a message or post (at most 3 per room; never a reply) | Yes | Yes | No |
| Lock a forum post: it takes no more replies | Yes | Yes | No |
| Mark a forum reply as the answer | Yes | Yes | On their own post |
| Read and resolve reports; read the moderation log | Yes | Yes | No |
| Post in an announcements room | Once joined | Yes | No |
| Settings, rooms, the join link, access, courses; appoint and dismiss moderators | Yes | No | No |

- **Moderation acts only on a lower rank**, and never on oneself: a moderator never deletes the
  messages of, removes or bans another moderator or an owner or admin ("You can't do that to an
  admin or another moderator.").
- **Moderators, owners and admins skip slow mode.**
- **An owner or admin who has not joined** reads every room and moderates, but posts nothing until
  they join ("Join the community to post.").

### Appointing moderators

- **Make moderator** is in the menu of a member's message in a room: an owner or admin picks the
  person from what they wrote; the Members section lists who is in the community but offers no
  actions. Only a current member can be made one.
- **Dismiss** in the Moderators section makes them a plain member again. There is no limit on the
  number of moderators.
- A moderator who leaves or is removed comes back as a plain member if they join again.

### Where moderators work

- **In the rooms:** a message's menu (web) or a long press (mobile) deletes it, pins it, locks a
  post, and removes or bans its author.
- **The moderation pages:** `https://app.wayai.pro/community/<community_id>/moderation/<section>`
  (`reports`, the default, `bans`, `log`), opened by **Moderation** in the menu the community's name
  opens in its header. They
  are web only: the mobile app has the actions in the rooms, not the reports, bans or log.

### Remove and ban

| | Remove from community | Ban from community |
|---|---|---|
| Who it applies to | A current member | Anyone who ever joined, one who left included |
| The person | Leaves the community now | Leaves the community now |
| Their messages | Stay | Stay, unless **Also delete every message they wrote here** is checked: each of their messages, posts and replies, in every room, is deleted: it leaves its chat or announcements room, and a deleted forum reply shows as "This message was deleted." |
| Joining again | With the link, as `admission` allows | Refused — any link reads to them as not working — until the ban is lifted |

**Lift ban** does not bring them back: they may join again with the link (in an invite-only community,
once their email is on the access list). Taking an email off the access list also removes the people it let in
([Invite-only](#invite-only-the-access-list)), and takes its tiers from the members it only linked.

### Reports

- **Members report** a message, a post or a person from its menu (a long press on mobile), with a
  reason — spam or scam, harassment or bullying, hate speech, sexual content, violence or threats,
  something else — and an optional note of up to 500 characters; each person sends at most 20 a day.
- **Every report reaches WayAI's own team.** The community's inbox gets a copy: the message as the
  reporter saw it (its text, title, and an image's name, never the image), the reason and the note —
  **never who sent it**. A report about a moderator, an owner or an admin reaches WayAI's team only,
  and the inbox stops showing the reports about someone once they become a moderator.
- **The inbox** shows the pending reports; **All** (`?filter=all`) adds the resolved ones. It keeps
  the latest 10,000.
- **Mark resolved** changes nothing else: deleting the message and banning its author are separate
  actions, offered on the report. Resolving is not logged.

### The moderation log

It records who did what, and when: deleting a message, removing a member, a ban (with how many
messages it deleted), lifting a ban, locking and unlocking a post, pinning and unpinning, and
appointing and dismissing a moderator. It does not record resolving a report, marking an answer, a
removal by the access list, a change to the settings or rooms, or WayAI's own removals. Moderators,
owners and admins read it; it keeps the latest 10,000 entries.

## For members

What a member sees, on the web and in the mobile app's **Community** tab; members never need the
CLI. Each link: [navigation.md → Community](navigation.md#community).

### Joining

- **The page** at the join link (`wayai communities join-link get`) shows the community before
  sign-in: its name, its organization, how many members it has (unless the community hides its member
  count), its rules, and **Invite-only** on an
  invite-only one. Joining needs a WayAI account: **Create account** and **I already have an
  account** both come back to the page. On a phone, it offers to open the mobile app.
- **The rules show only there**, and joining accepts them: there is no separate step.
- **Joining a first community** asks how other members will see the person (**Change**), and any
  join asks a person with no name for one before **Join community** works. Every join
  then lands in the community's oldest room that is not archived (the first in its room list): to
  greet newcomers in a welcome room, create it before the other rooms.
- **Refusals:**

| What the person sees | Why |
|---|---|
| This link doesn't work (on the page), or This link doesn't work anymore. Ask for a new one. (on **Join community**) | The link is wrong, was replaced or is turned off — or the person is banned |
| You're not on this community's invite list | Invite-only, and the person's verified email (named there) is not on the access list: add it (`wayai communities access add`), or have them sign in with the email that is. An unverified email must be verified first |
| This community is full. | It has 10,000 members |
| You're in as many communities as you can join. | The person is in 50 communities |
| Add your name to join. Members see each other by name. | The person's account has no name |

- **No button leaves a community** today, on the web or in the mobile app.

### Rooms

| Kind | Who writes |
|------|-----------|
| **Chat** (`discussion`) | Every member |
| **Forum** (`forum`) | Every member: posts with a title (up to 200 characters), and replies one level deep |
| **Announcements** (`announcements`) | Moderators, owners and admins; members read ("Only the community's admins and moderators post announcements.") |

- **A message** holds up to 4,000 characters and at most one image (PNG, JPEG, GIF or WebP, up to
  7 MB), which counts against the person's 1 GB of storage for images and files.
- **A member edits** their own message ("(edited)") and **deletes** it (it leaves the room; a deleted forum reply shows "This message was deleted.")
  at any time; deleting a post hides its replies.
- **A forum** searches titles and filters **All** / **Unanswered**; its posts are in order of latest
  activity, marked **New activity** since the person's last visit. The post's author, a moderator, an
  owner or an admin marks one reply **Answer**, shown first. A **Locked** post takes no more replies.
- **Pinned** messages show at the top of a room.
- **A room gated to tiers** shows only to the members holding one of them ([Tiers](#tiers)).
- **An archived room** is listed under **Archived** and reads "This room is archived. You can still
  read it."
- **Unread counts** show on each room; the community's badge leaves out archived rooms.

| What the person sees | Why |
|---|---|
| Slow mode is on in this room. Wait a moment before sending again. | The community's slow mode (`slow_mode_seconds`, one setting for every room) has not passed since their last message in this room. No countdown is shown |
| You've reached today's message limit in this community. | 500 messages a UTC day across its rooms, or 20 in the first 24 hours after joining (or joining again); deleting one gives none back |
| The community is busy. Try again in a moment. | More than 5 messages a second across the community |
| Daily limit of 3 announcements reached. … | 3 announcements a UTC day across the community, deleted ones included |
| This community can't take more messages right now. | The community holds 500,000 messages |

### Courses

- **The courses tab**, beside **Rooms**, shows once a course is published or coming soon, under the
  `courses_label` (**Courses** when none is set). A draft course or lesson never shows, and a module
  shows once it holds a lesson that is published or coming soon. A course gated to tiers shows only
  to the members holding one of them ([Tiers](#tiers)).
- **Coming soon.** An owner or admin can show a course or a lesson that is not published as coming
  soon, from the web console's Courses section (**Show as coming soon**; **Back to draft** undoes
  it). Members see it by its title and cannot open it: a lesson in its place in its course, marked
  **Soon**; a course, on the web, after the other courses under a **Soon** header, its description
  shown when tapped, and in the mobile app in its place, marked **Soon**, with its description. It
  counts in no one's progress and is never the next lesson. Publishing it ends the mark. The course
  files carry it as `coming_soon: true` in `course.yaml` or a lesson's front matter
  ([Courses](#courses)). `wayai communities courses` does not list what is coming soon; members' AI
  assistants list it, marked coming soon, and cannot open it.
- **A lesson** shows its video — a YouTube video, with **Watch on YouTube** beside it, or an uploaded
  one, played in place on the web and in the mobile app — its text, its links,
  **Discuss in <room>** when it has a room, and "This lesson needs a paid plan." when
  `requires_paid_plan` is set — a mark only, nothing is withheld, and the iOS app does not show it.
- **An uploaded video that cannot play now** reads "This lesson's video is unavailable for now." while
  the organization is past its operations quota, and "This lesson's video isn't available." once it
  no longer hosts uploaded videos ([Uploaded lesson videos](#uploaded-lesson-videos)).
- **Mark complete** is the only way a lesson counts as done — watching the video does not — and it
  cannot be undone. A course shows "<n> of <total> lessons complete" and **Next lesson**. The
  progress outlasts a removal or a ban and comes back when the person joins again.
- **From the terminal**, a member signed in with `wayai login` reads the same courses and lessons
  with `wayai communities courses` ([Reading courses](#reading-courses)), never marking one complete.

### Notifications

- **The mobile app notifies** of an announcement, and of a reply to the member's own forum post
  (once, then not again until they open the post). Chat messages and forum posts never notify.
- **Email:** a member not signed in to an up-to-date mobile app gets each announcement by email
  instead ("New announcement in <community>"). **Stop these emails** in it stops that community's
  emails for good: nothing turns them back on.
- **Muting** — **Mute notifications** in the menu the community's name opens in its header on the
  web (a struck bell beside the name then shows it muted), the same switch on the community's home in
  the mobile app — stops its notifications and emails, never its unread counts.

## When a command fails

| Message | What to do |
|---------|-----------|
| Communities are managed from a browser sign-in only | Run `wayai login` (without `--token`); unset `WAYAI_TOKEN` if the message says it is set |
| … not found, or you are not an owner or admin of … | Check the id or name with `wayai communities list`, and that you are an owner or admin of the organization. A member running `courses` names the community by its id ([Reading courses](#reading-courses)) |
| … not found, or you are neither a member of it nor an owner or admin of its organization | `courses`: check the community's id, and that you joined it (in the web or mobile app) |
| … has no published course … / … has no published lesson … that you can read | Draft courses and lessons read as missing, and so, for a member, do courses gated to tiers they do not hold: check the id or title with `wayai communities courses <community>` (and `<course>` for its lessons) |
| Too many requests | Every community request — the web console's and your messages included — shares one per-person budget of 60 a minute. Wait the time the message names |
| No organization: pass --org | Pass `--org <org_id>`, or run inside a workspace set up with `wayai init` |
| Not an email / Not emails | Correct the values the message names: nothing was sent |
| An add takes at most … emails | Add them in batches of up to 500 |
| Nothing was added: the access list … would hold more than … | A list holds at most 10,000 emails: remove some first |
| … is not on the access list of … | Check the email with `wayai communities access list`; `access add --tier` lists it with tiers |
| … has no tier named … | The message lists the community's tiers: use one of their names, or add the tier first (`tiers:` in `community.yaml`, then push; or the web console). Nothing was sent |
| tier …: … is no longer a tier of this community (it was deleted) | It was deleted in the web console: pull, which takes it out of the files and their gates, then push |
| course …: … is no longer a course of this community (it was deleted in the web console) (or a module's or lesson's) | Pull, which takes it out of the files, then push. Pull lists one the files changed since as a conflict: `--theirs` takes it out |
| … is not a tier key in community.yaml | A room's, course's or tier manager's `tiers:` names a key `tiers:` does not list: add the tier, or correct the key |
| … names tier …, which community.yaml's tiers do not list | Pull the community: pull adds the tiers the files do not list |
| WayAI has suspended this account | A suspended account changes neither the access list nor the admission, and sends no message |
| … has no room named … | Check the room with `wayai communities rooms`: a name matches exactly |
| WayAI keeps communities closed to members for now … | `read`, `send` and `courses` work once WayAI opens communities; prepare rooms meanwhile (`rooms`, files, web console) |
| You have not joined … | An owner or admin sends only once a member: join the community in the web app, then send again |
| … is a forum: a message there is a post (--title) or a reply … | Pass `--title` for a new post, or `--reply-to <post_id>` (from `read`) for a reply |
| … is not an image a message carries / … a message's image is at most … | Send a PNG, JPEG, GIF or WebP image named by its extension, up to 7 MB. Nothing was sent |
| An announcement asks before it is sent; pass -y … | Run it in a terminal to answer the question, or pass `-y` once the announcement is meant to go out |
| … announcements for today / daily message limit / Slow mode … | The community's send limits ([Rooms](#rooms)): wait as the message says. Nothing was sent |
| Your image storage is full | Delete messages with images to free storage, or send without `--image` |
| … is not one of the communities of organization … | Pull and push a community from a workspace bound to the organization that owns it |
| Conflicts — changed in your files and on the server | `wayai pull communities/<folder> --theirs` takes the server's side; make again any edit of yours to keep, then push |
| Push stopped at … | Fix what the message names and push again: what was applied before it stays applied |
| Push stopped at lesson …: … change the lesson's text in … | The server refused the lesson's text (nested too deeply, indented too far, or too large once formatted): change it in that file and push again |
| … is one of course …'s on the server, and a … does not move between courses | Put the module or lesson back in its course. To have it in another course, make a new one there (a new entry or file, without an id) |
| … id … is also …'s — a copy keeps its original's id | Remove the `id` and its revs from the copy: push then creates it as a new one |
| … holds at most … | Remove creates from the files: nothing is deleted, and a draft still counts |
| Skipped: … — no module of the course lists it | A draft in progress: list the lesson in a module's `lessons:` to sync it |
| … video_file … is not in the files …, and is not the lesson's uploaded video | Put the file at that path, or set `video_file:` to the name pull wrote. Nothing was pushed |
| a lesson holds a video_url or a video_file, not both | Keep one of them |
| … video_file must stay inside the community's folder | Move the video into the community's folder and point `video_file:` at it |
| Push stopped at lesson … (video …): this organization can't upload lesson videos | Uploaded videos are for organizations on a paid plan that WayAI has enabled them for; a YouTube `video_url:` works meanwhile |
| Push stopped at lesson … (video …): … already fill its storage | Remove another lesson's uploaded video (take its `video_file:` out and push, or **Remove video** in the web console), then push again |
| Push stopped at lesson … (video …): … past its operations quota | Uploads stop until the organization is back within its operations quota |
| Push stopped at lesson … (video …): … isn't a video that can be played | Export the video again (MP4 plays everywhere) and push |
| captions.… "…" is not in the files (…), and the lesson holds no … captions on the server | Put the file at that path, or take the language out of `captions:`. Nothing was pushed |
| "…" holds no cue an SRT or WebVTT reader takes | Export the captions again as SRT or WebVTT. Nothing was pushed |
| captions need a video: give the lesson a video_url or a video_file, or remove captions | Give the lesson a video first. Nothing was pushed |
| Push stopped at lesson … (captions: …): this community's caption tracks fill its caption storage … | Take captions the community no longer needs out of their lessons' `captions:` and push, then push again |
