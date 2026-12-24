# `AGENTS.md` memory files

What goes in which file: [Workspace Memory](../SKILL.md#workspace-memory). This page has the shape, decisions, cleanup and copies.

## Shape
```markdown
# <name>
<one or two sentences: what it is for, who it serves>
Shared facts: `../../AGENTS.md` · Base: `../../bases/<base>/AGENTS.md`

## Before you change anything
- <the few rules that cause harm if missed; dated deadlines; a temporary dangerous state and what ends it>

## Rules
- <rule>, <why in a few words> ([more](decisions/<topic>.md))

## Open
- [ ] <item> (<who it waits for>)

## Read when
- `references/<topic>.md`: <when it matters>
```
From an app's folder those two paths start with `../../../`. Keep the lines the CLI seeds under the title, and drop the headings you don't need. An older `CLAUDE.md` holding `@AGENTS.md` beside a file stays.

## Decisions
Most reasons fit in the rule's own line. When one needs more, `decisions/<topic>.md`, one page at most: the choice in force as the title, the date and who decided (or "not recorded"), why, what was rejected and why, when to revisit. To reverse it, edit the same file: the new choice on top, the old one and why it fell in one line. In the same change, update the rule's line in `AGENTS.md` and correct or delete what any other memory or reference file still says of the old choice: a later session may open that file first. A new decision by the person replaces a recorded rule.

## Someone else's document
A copy of a vendor's or client's document in `references/` keeps their words. What you found out goes beside it, marked as yours.

## Cleaning up a long file
Its own task, offered once, as an outcome ("My notes on this assistant are long and partly outdated; want me to tidy them?"). Make sure git holds the file as it is, or copy it, first. Go section by section. Delete change log, test results and superseded text without asking; ask, in the person's words, only when a business rule or an approval would go. Check that every rule you shorten still says the same thing and that no open item is lost. Before moving a reference file, search for its path and fix what cites it.

## Copies and other folders
- After `wayai replicate`, replace the new folder's seeded text with the source preview's `AGENTS.md`, and link to that folder's `references/` and `decisions/`; don't copy them. When a preview is finished, merge what still holds into the one that stays.
- Never create a folder only to hold memory: in a repo still on the old `workspace/` layout, a new `wayai-ws/hubs/` or `wayai-ws/org/` hides its hubs.
- In a hub, base or app folder, memory is only `AGENTS.md`, `decisions/` and `references/`. Never put it in a folder the CLI syncs (`agents/`, `functions/`, `attachments/`, `pages/` and the rest): the CLI may delete, upload or refuse it.
- Case types and communities: use `wayai-ws/AGENTS.md`.
