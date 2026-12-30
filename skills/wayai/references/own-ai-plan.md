# Your own AI plan

An agent connection (Beta) that answers each hub admin on that person's own Claude plan. The agent runs Claude Code on that person's computer, and their Claude sign-in never reaches WayAI.

## Table of Contents
- [Who it answers](#who-it-answers)
- [Adding it to a hub](#adding-it-to-a-hub)
- [Personal hub](#personal-hub)
- [Connecting your computer](#connecting-your-computer)
- [Linking repos](#linking-repos)
- [Permissions](#permissions)
- [Auto mode](#auto-mode)
- [Stopping, and what stays on the computer](#stopping-and-what-stays-on-the-computer)
- [An always-on machine](#an-always-on-machine)
- [Tools and limits](#tools-and-limits)
- [Billing](#billing)
- [Evals](#evals)

## Who it answers

- Only a hub admin, for a message they wrote themselves in the WayAI app. An organization admin adds themselves to the hub first.
- Only while nobody else has written in the conversation. After that, start a new one.
- Never an end-user channel, a call, an automation, a follow-up or Copilot.

If the computer is off, signed out or at its plan's limit, a card says so. No other model answers and nothing is queued: fix it, then send the message again.

## Adding it to a hub

Only an organization admin can add it. The organization's data, linked code included, then goes to Anthropic, or the provider set in Claude Code, under each person's plan, not an agreement of the organization.

**In the app:** the hub's Connections tab → **Add Connection** → **Your own AI plan**, then choose it as the agent's connection.

**As code:** a push by an organization admin creates it, with no credential.

```yaml
# hub.yaml
connections:
  - name: Own plan
    type: Agent
    service: Your own AI plan
```

```yaml
# agents/<slug>.yaml
role: pilot                    # or pilot_specialist; no other role
connection: Own plan
settings:
  model: claude-sonnet-5       # the default
  max_turn_minutes: 15         # the default; 1 to 60
own_plan_evals:                # see Evals
  connection: anthropic
```

Refused: an end-user channel in the hub, app access for a channel's users (`channel_user_app_access`), an experiment that moves an agent onto or off this connection, and turning an existing connection into this one or back.

## Personal hub

A hub that only its owner can change. Organization admins can read it and its conversations, and delete it. It is chosen when the hub is created, by the person who will own it: **Personal hub** in the app, or `wayai create --personal`. Where WayAI turns personal hubs off, the app does not offer it and the command is refused; one that exists stays personal. An existing hub cannot become one. Its previews and production hub are personal too.

The owner changes it in the app or with `wayai login`, never with an API token.

**It refuses, the owner included:** an organization skill, connection or key; another admin or team member; an organization team; work from other hubs. Add skills, connections and keys to the hub itself. Others can still talk to its agents as its users.

**The organization keeps:** reading the hub, its cost and its conversations; deleting it; pausing an automation; erasing a person's history; and which of its data the hub reaches.

**When the owner leaves,** it stays locked: the organization can read it, pause its automations or delete it. Until it is deleted, its automations and channels go on with the owner's accounts. Before leaving, delete it, open it or revoke that access. An owner added back to the organization still owns it, and adds themselves as its admin again.

**Opening it:** **Open to other admins** on the hub's Overview, or `wayai open-to-admins`. Every organization admin can then change what its agents do, on the owner's computer and with the owner's accounts. It can't be undone. A coding agent runs it only when the owner asks for it.

**It does not cover:** what the agent reads (a base's records, web pages, outside servers, a linked repo others push to); other hubs, which you accept one by one; WayAI's own staff tools and releases; and whoever controls the owner's account.

## Connecting your computer

On macOS or Linux (on Windows, inside WSL), as your own user:

1. Install the `wayai` CLI and Claude Code 2.1.318 or later.
2. Sign in to both with your own accounts. An API token does not work in place of `wayai login`.
3. Run `wayai runner` and leave it running.
4. In [Account › Your AI plan](https://app.wayai.pro/settings/account/ai-plan), confirm the computer.
5. Write to the hub. WayAI asks once whether your computer may answer it.

`wayai runner doctor` says what to fix; `wayai runner --help` lists the flags.

Before you say yes:

- Your plan's terms with Anthropic apply ([consumer terms](https://www.anthropic.com/legal/consumer-terms), [Claude Code terms](https://code.claude.com/docs/en/legal-and-compliance)). Anthropic has not approved this use and can limit your account. Only you may use that account.
- Other hub and organization admins can change what the agent does on your computer, except on a [personal hub](#personal-hub).
- Conversations that run at the same time share your plan's limit.
- For auto mode, or a hub with other admins, use a separate machine, such as a VM.
- Each hub asks on its own, a preview and its production hub too, and one computer answers it. In Account › Your AI plan, stop a hub or move it to another computer.
- Confirm the computer again when its Claude sign-in changes.

A coding agent never does steps 3 to 5 for a person.

**Who can see what:**

| WayAI gets | Who sees it |
|------------|-------------|
| Replies, calls of WayAI tools, notices (which may name the computer, or say when your plan's limit resets) | The hub's admins and team, and organization admins |
| The computer's name, your Claude account's email and organization, linked repos' names and branches, how close your plan's limit is, facts of the setup | You |
| Step labels, and the whole input of each permission request, a file edit's text included | You. Deleted when the reply ends |

**If another provider answers:** a key, token, address or provider set in Claude Code's settings, or a provider variable in the shell, is used in place of your plan, at its own prices. The runner, `doctor` and the account page say so. To go back, remove it and sign in to Claude Code with your Claude account.

## Linking repos

```bash
wayai runner link <hub id> ~/code/shop                 # once per repo; `wayai list` prints the id
wayai runner link <hub id> ~/code/shop --base develop  # not the remote's default branch
wayai runner links
wayai runner unlink <hub id> ~/code/shop               # without a folder: all of the hub's
```

- Each new conversation gets its own worktree and `wayai/…` branch. Your checkout is not touched.
- Uncommitted changes and ignored files (`.env`, installed packages) are not in it.
- A link holds for the hub's production and previews; `--preview-only` limits it to one preview.
- The repo's `CLAUDE.md` or `AGENTS.md`, skills, and `deny` and `ask` rules apply. Its hooks, `allow` rules and `.mcp.json` do not.
- `git` and `gh` use your own sign-in.
- A conversation keeps the repos it began with until it closes or you clear its sessions.
- If a linked repo was moved or deleted, new conversations do not start: link it again, or unlink it.

## Permissions

A card shows what the agent wants to run: **Allow once**, **Don't allow** or **Always allow in this conversation**. After 10 minutes with no answer, the agent goes on without it.

- **Not asked:** reading in the conversation's folder; `git` commands that only look at a linked repo's own branch or base (`git status`, `git log`, `git diff`); a few `gh` and `wayai` commands (`gh pr view`, `wayai pull`).
- **Asked each time:** reading elsewhere, and other `git`, `gh` and `wayai` commands. Looking at another branch, the stash or a subfolder of a repo asks too.
- **"Always" is offered for** test, build and lint commands, edits in the conversation's folder, web pages and web searches. It is asked again when the agent's setup changes, or auto mode is turned on or off.
- **Your own Claude Code `allow` rules apply.** If they allow every Bash command, only `git push`, `gh` and `wayai` commands and a linked repo's `ask` rules still ask.
- **Always refused:** `wayai admin`, and opening the sign-in and settings files of Claude Code and the runner. A wildcard or a script can get around this: do not allow one that reads `~/.wayai/config.json`, which can hold your WayAI sign-in.

## Auto mode

With `wayai runner --auto`, on macOS or Linux, Claude Code decides what to run without asking. Linux needs `bubblewrap` (`sudo apt install bubblewrap`, or `sudo dnf install bubblewrap`); where that is not enough, as on Ubuntu 24.04, `wayai runner --auto` gives the command.

- **It still asks** before `git commit`, `git push`, `gh` and `wayai` commands (except those few), what a linked repo's `ask` rules name, and after repeated blocks. One inside a script may run unasked.
- **Without asking, it can read any other file on your computer**, and change a linked repo's git settings and hooks, which your checkout shares. The system closes to it only your other conversations and `~/.wayai/config.json`, which can hold your WayAI sign-in; on Linux, also your own Claude Code sessions and other programs' processes. That guards against mistakes, not against an agent that means to get out.
- `sudo`, and on Linux snap programs (`gh` may be one), do not start, and `wayai` commands say they are not logged in. A program with its own sandbox (`swift build`, headless Chrome) must be told to go without it.
- It does not start while Claude Code's own sandbox is on (`sandbox.enabled`).
- If the model, the Claude Code version or a setting does not allow auto mode, you are asked in the chat, and "always" lasts one message.

## Stopping, and what stays on the computer

**Stop** in the chat ends an answer. **Ctrl+C** ends the runner and its answers. On a Mac, some programs left in the background go on: end them yourself.

| Under `~/.wayai/runner/` | Kept until |
|------|-------|
| Session, and its transcript in Claude Code's own folder | The conversation closes, you clear or remove, or 30 days without use |
| Files the agent made | 30 days after the conversation closes |
| A worktree with uncommitted work | You delete it |
| `wayai/…` branches, in your repo | Always |

**Clear sessions** and **Remove computer**, in Account › Your AI plan, take effect when the runner next connects. `wayai runner doctor` lists the kept folders. Do not delete `~/.wayai/runner/` by hand: the transcripts would stay.

## An always-on machine

A computer that is asleep answers nothing. To be answered at any hour, use a virtual machine. Set it up from a computer, not a phone.

1. At Hetzner, create a machine with **Ubuntu 26.04**, at least 4 GB of memory and no SSH key, in an account only you use: whoever can open the machine can act as you.
2. Open Terminal (Mac) or PowerShell (Windows) on your computer and run `ssh root@<the machine's address>`, with the password from the email. It has you choose a new password, a long one, and disconnects: run the same line again with the new one.
3. Paste the script below and press Enter. After a few minutes it shows a link for Claude, then one for WayAI: open each on your own computer and paste the code back. If it stops with an error, or names a WayAI account that is not yours, press Ctrl+C and paste it again.
4. When it says "Connected", open its link and confirm the computer (its name is what follows `root@` in the terminal). You can then close the terminal.
5. Write to the hub, and choose this computer when WayAI asks.

```bash
cat > /root/wayai.sh <<'END'
set -eu
export DEBIAN_FRONTEND=noninteractive
cloud-init status --wait || true
systemd-run --wait -qp After='apt-daily.service apt-daily-upgrade.service' true
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key -o /etc/apt/keyrings/nodesource.asc
echo 'deb [signed-by=/etc/apt/keyrings/nodesource.asc] https://deb.nodesource.com/node_24.x nodistro main' > /etc/apt/sources.list.d/nodesource.list
apt-get update
apt-get -o DPkg::Lock::Timeout=600 install -y nodejs git bubblewrap
id wayai >/dev/null 2>&1 || useradd -m -s /bin/bash wayai
sudo -iu wayai sh -c 'npm config set prefix ~/.local && npm install -g @wayai/cli && curl -fsSL https://claude.ai/install.sh -o ~/claude.sh && bash ~/claude.sh'
cat > /etc/systemd/system/wayai-runner.service <<'UNIT'
[Unit]
Description=WayAI runner
Wants=network-online.target
After=network-online.target

[Service]
User=wayai
Environment=PATH=/home/wayai/.local/bin:/usr/local/bin:/usr/bin:/bin RUNNER_FLAGS=
EnvironmentFile=-/etc/default/wayai-runner
ExecStartPre=-/usr/bin/timeout -k 10 300 /bin/sh -c 'wayai update || npm install -g @wayai/cli@latest'
ExecStartPre=-/usr/bin/timeout -k 10 300 claude update
ExecStart=/home/wayai/.local/bin/wayai runner $RUNNER_FLAGS
TimeoutStartSec=15min
Restart=on-failure
RestartSec=60
SuccessExitStatus=143
KillMode=mixed

[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable wayai-runner
cat > /usr/local/sbin/wayai <<'CMD'
#!/bin/bash
case "${0##*/} $*" in
  *' --help'* | *' -h') ;;
  'wayai runner' | 'wayai runner --'*)
    echo "RUNNER_FLAGS=${*:2}" > /etc/default/wayai-runner
    systemctl --no-block restart wayai-runner
    exec journalctl -n 0 -fu wayai-runner ;;
esac
cd /home/wayai
exec sudo -Hu wayai bash -lc 'exec "$0" "$@"' "/home/wayai/.local/bin/${0##*/}" "$@"
CMD
chmod 700 /usr/local/sbin/wayai
ln -sf wayai /usr/local/sbin/claude
claude auth login
wayai login
systemctl --no-block restart wayai-runner
journalctl -n 0 -fu wayai-runner
END
bash /root/wayai.sh
```

- **When the app asks for a `wayai` command on it,** open its terminal again and run it there. To sign in to Claude again, run `claude auth login`. `wayai runner` there also updates both, and goes on after Ctrl+C or closing the terminal.
- **Auto mode:** run `wayai runner --auto`. To turn it off, run `wayai runner`.
- **To link a repo,** run `sudo -iu wayai`, clone and link it there, then `exit`.
- **Never share or copy the machine.** To stop, remove it in the app, then delete it and its snapshots. If someone else got in, also revoke WayAI CLI in Account › Connected access, and [log out of all devices](https://support.claude.com/en/articles/10310342-how-do-i-log-out-of-all-active-sessions) in your Claude account. That signs you out on all your computers.

On a Mac, run it in a window of your own session, not over SSH or as a service.

## Tools and limits

Of WayAI's [own tools](agents/native-tools.md), the agent gets only: hand-over to the team, or to another agent on this connection; closing the conversation; kanban status; states; reading conversations; files; and reading skills.

It gets the custom, [Base Toolset](connections.md#base-toolset) and MCP tools and the [functions](functions.md) you assign, but not a function that [calls tools](functions.md#a-function-that-calls-tools) or a [program](functions.md#a-program), nor a tool that:

- is of a [Postgres base](bases/README.md#postgres-bases);
- deletes (a Base Toolset tool), uses the DELETE method (HTTP) or is marked destructive (MCP; an unmarked one is given);
- is on a connection each person signs in to;
- has `close_conversation` or `update_kanban_status` in its `composed_tools`;
- has `expose_schema_to_llm: false`;
- has a name with anything but letters, digits, `_` and `-`.

One answer has at most 50 calls of WayAI tools, 100 permission requests and 10 attached files (25 MB together).

## Billing

The agent's model runs on your plan; a [function](functions.md)'s model is paid through the function's own connection. WayAI bills 1 operation for each message you send, answered or not, plus the time its own tools take to run.

## Evals

Evals never run on a person's plan. Choose an **eval connection** in the agent's settings, or as `own_plan_evals`: a text-model connection of the same hub, used with the hub's own key. Without one they fail with `no_eval_connection`.

- `own_plan_evals: { connection: <name>, settings: { model: … } }` is replaced whole. Leaving it out keeps what is set; `null` clears it. Only a hub admin sets it.
- They test the instructions and WayAI tools, not Claude Code.
