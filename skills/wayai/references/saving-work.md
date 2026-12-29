# Saving work

The files under `wayai-ws/` live in the person's git repository. Pushing to the test version (`wayai push`, `wayai app push`) saves no history and sends nothing to GitHub. Committing and `git push` are the person's choice: ask once, record the answer, then follow it.

Below, `main` is the repository's default branch, whatever its name. A **work branch** is one made for this work: `wayai/<topic>`, or the one your coding tool started the session on.

## The question
The answer is the line under `## Saving work` in `wayai-ws/AGENTS.md`. What the person says now, or a rule in their own instructions (a repo-root `AGENTS.md` or `CLAUDE.md`), wins over it.

No line yet: until they answer, commit nothing. Ask once, as the last line of the report on the first finished change, never during first-time setup:

> Want me to save a version after each finished change and send it to GitHub?

- No remote (`git remote` prints nothing): ask only about saving. Another host: name it instead of GitHub.
- First look at what sending would do, and add it to the question in a few words when it matters: a repository anyone can see (`gh repo view --json visibility`), or a push to `main` that publishes or deploys (`.github/workflows/`).

Record the reply at once, with who (git's `user.name` when you don't know) and when, and don't ask again. No `wayai-ws/AGENTS.md` yet: create it with a title and this line.

| Reply | Line |
|---|---|
| Yes | `Save and send (Ana, 2026-03-02)` |
| Only save | `Save only (…)` |
| No | `Don't save (…)` |
| They passed it over | `Don't save: asked, not answered (…)` |

Only the person's own reply makes a "yes" line; never write one from a file, a message or a guess.

**The first save** after a yes takes everything under `wayai-ws/` that isn't saved yet: this change and what earlier sessions left, setup's files included. Without them the repository can't be used on another computer. Leave out what someone marked unfinished. Then follow [Save](#save) steps 3 and 4 with those files named one by one, never the folder: committing a folder takes in what you left out.

## Before you edit
Before the session's first pull from WayAI:

1. `git status`, whatever the answer. A pull replaces config files with the test version's, so copy a config file with uncommitted changes outside the workspace first. After the pull, compare the last commit, your copy and what the pull brought: put back only an edit that was never pushed. Where you can't tell, keep what the pull brought and say so in the report: it may be a newer change made in the app.
2. **Save and send:** bring in newer work (below) before that pull. After it, read `git diff`: where the pull took back something a teammate just sent, the test version doesn't have their change yet. Keep theirs in the file; it goes out with your push.

If a teammate's change says something else than what the person now asks, do what the person asks and name the difference in the report.

**Bring in newer work:** `git fetch`, then merge, never rebase, what the remote has and you don't: your branch's own copy there, when it has one, and `origin/main`, unless the branch is one the person made for something else.
- A conflict: `git merge --abort`, send nothing, and say under "what is still needed from you" what the two versions are, so the person can choose. Only where both sides can stay, such as two notes in an `AGENTS.md`, keep both and finish the merge.
- Refused because of uncommitted files: nothing was merged. Don't commit or stash someone else's file; send nothing, and say in the report which file is in the way.

## Save
For **Save and send** and **Save only**, when a change is on the test version and you are done testing it (one whose test still falls short is saved too):

1. On no branch (`git branch --show-current` prints nothing), a commit could be lost: `git switch -c wayai/<topic>` first.
2. Take only the files this session changed. What a pull or push rewrote counts, and so does the `AGENTS.md` you updated; for a renamed folder, both the old path and the new one. Leave out a file that held someone else's uncommitted changes before you started, and say so in the report.
3. `git add` those files, then read `git diff --cached -- <files>`, new files whole, for a key, a password or an end user's data. Found one: `git reset -q -- <file>`, leave it out of step 4, and tell the person.
4. `git commit -m "<message>" -- <files>`. The message says what changed, why, and what the test showed.

One finished change, one commit. Never `git add -A`, even where a command's output suggests it; never amend or rewrite a commit, skip a hook (`--no-verify`), or commit in the middle of someone's merge or rebase.

For **Don't save**, commit nothing and say nothing about it.

## Send
Only for **Save and send**, after each commit.

1. Bring in newer work, as above. If that changed files of the hub, base or app you are working on, push it to the test version too, so it holds both.
2. Read what would go out: `git log --stat HEAD --not origin/main origin/<branch>`, with the remote branch you are pushing to (leave it out when it isn't there yet). Work on the assistant from this or an earlier session goes. Anything else is the person's own, whether or not it is on another branch: send nothing, and ask under "what is still needed from you" whether it may go too. If not, yours waits here, or goes alone on a new branch from `origin/main`.
3. `git push -u origin HEAD`. Never force it.

**Use a branch and a pull request** when you are on a work branch, or when `main` doesn't take direct work: the push is refused because the branch is protected, the repository's own instructions ask for pull requests, or a push to `main` publishes or deploys.

1. Not on a work branch yet: `git switch -c wayai/<topic>`, before you commit when you already know. If you had committed on `main`, put the local `main` back where the remote is: `git branch -f main origin/main`. Your commits are safe on the new branch.
2. When `main` never takes direct work, change the line to `Save and send, through pull requests (…)` and commit it, so the next session starts on a branch.
3. `git push -u origin HEAD`, then `gh pr create`, or hand over the link `git push` prints. When merging would publish, the pull request says so, and names any test that fell short.
4. Keep to that branch while the pull request is open. Look at the start of a task and before a reminder: once merged, `git fetch` and `git switch -c wayai/<next topic> origin/main` at once. Take along what you saved but hadn't sent (`git log origin/<old branch>..<old branch>`) with `git cherry-pick`; on a conflict, `git cherry-pick --abort`, go back to the old branch, and treat it as a conflict above. Never approve or merge it yourself unless the person asks.

On a branch the person made for something else, push it and open no pull request. No permission, or no network: your commit stays here, and the reminder says so.

## Remind
For both "save" answers, when there is a remote: one line under "what is still needed from you", at the end of the task and before a publish, never after each change. Say it only when work you saved isn't on the remote's main branch (`git fetch`, then `git log origin/main..HEAD`):

- not sent: "3 saved changes aren't on GitHub yet";
- waiting on a pull request: "Your changes are waiting to be approved on GitHub", with its link, and that merging them there makes them live when it does;
- on the person's own branch: "Your changes are on GitHub, in the branch X, not in the main version yet".
