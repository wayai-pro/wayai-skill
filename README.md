# wayai-skill

The official WayAI skill for filesystem-having AI agents: `wayai`, which drives the canonical onboarding flow at [wayai.pro](https://wayai.pro/) and every setup after it.

---

## Copy one prompt into your AI

Both lines, into Claude Code, Codex, Cursor, OpenCode, Cline, GitHub Copilot, or any of 48 more. The first line says what you want; the second installs the `wayai` skill, which handles the rest — CLI install, login, organization, credentials, OAuth, and your first hub.

```
Set up a WayAI agent for customer support over WhatsApp.
Install the skill first: mkdir -p .claude && npx skills add wayai-pro/wayai-skill --skill wayai -y
```

`mkdir -p .claude` lets Claude Code pick up the skill (harmless on other agents); `--skill wayai` installs that skill alone; `-y` skips prompts so it runs unattended. If your agent is already running, ask it to run the install command — it will pick up the skill on its next turn.

**About the security warning (January 1, 2027).** The install may show a critical warning from Snyk. It comes from [its scan of December 21, 2026](https://skills.sh/wayai-pro/wayai-skill/wayai/security/snyk), and there is no newer one yet. After that scan we changed two things its critical finding names: the skill now asks before updating itself and before deleting an old root `AGENTS.md`. The first install still runs without prompts, and the scan's other findings remain open. You can read [the skill](https://github.com/wayai-pro/wayai-skill/blob/main/skills/wayai/SKILL.md) before using it.

No account yet? The free plan includes 3,000 operations per month, no credit card required — the skill walks you through signup, or [create one first](https://app.wayai.pro/login).
