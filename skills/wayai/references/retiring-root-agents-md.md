# The old root `AGENTS.md`

What to do with a repo-root `AGENTS.md` an older CLI seeded. Hub- and base-folder `AGENTS.md` files are memory: [agents-md-template.md](agents-md-template.md).

## Table of Contents
- [Retiring the old root `AGENTS.md`](#retiring-the-old-root-agentsmd)

## Retiring the old root `AGENTS.md`

Older CLIs seeded a **repo-root** `AGENTS.md` (plus a `CLAUDE.md` holding `@AGENTS.md`) as a session bootstrap: get current, then load this skill. Nothing writes or refreshes it any more, so what it says is frozen at whatever release seeded it while the real procedure keeps moving — a copy that still names an install command or a startup step this skill has since changed will quietly send you down the wrong one. Its content is also entirely redundant now: everything in it is stated in this skill. Offer to retire it the first time you work in a repo that still has one — this is about the **repo root** only; hub- and base-folder `AGENTS.md` are memory and stay.

Identify it: the seeded file is titled `# Working with WayAI`, and its whole body is a "check for updates, then load the WayAI skill" bootstrap plus a few lines on talking to the user — no project-specific content. (A copy from an older release may instead describe **two** skills to install and load; the WayAI and Data surfaces merged into this one skill, so that one is doubly out of date.) Then:

**First, check whether that file is how you got here.** Harnesses differ, and this decides the action to offer:

- **You load skills from your own skills directory** (Claude Code → `.claude/skills/`, OpenCode → `.opencode/skills/`) → the root file is doing nothing for you. **Offer to delete it**, and `CLAUDE.md` too if it is the one-line `@AGENTS.md` shim.
- **You auto-load `AGENTS.md` instead** (Codex, Cursor, Aider) → that root file may be the only thing that pointed you at this skill, and deleting it would leave the next session with no entry point. **Offer to keep the file and replace the stale bootstrap with a pointer**, so nothing is frozen but the hop survives:

  ```text
  # Working with WayAI

  Load the WayAI skill at the start of every session, before anything else:
  `.agents/skills/wayai/SKILL.md`. It holds the real instructions.
  ```

**Ask before you delete or rewrite either file:** name the files and what happens to each, and wait for the person's yes. On a no, or with nobody there to answer, leave them alone and do not ask again this session; where the old file and this skill differ, follow this skill.

If the file also carries **your own notes**, keep those — replace or delete only the seeded bootstrap part. A root `AGENTS.md` that is entirely your own content was never the CLI's; leave it alone.
