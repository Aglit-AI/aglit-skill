# Aglit skill

Remote control for your Mac and Windows computers, from your AI agent.

Ask your agent to "set up remote control for this computer" or "let me control
my office Mac from my phone". The skill has it:

1. Install the Aglit CLI: `npm install -g @aglit-ai/cli`
2. Run `aglit`. Guided setup signs you in and, once you approve the system
   prompts, grants browser and desktop control.
3. Control one or many computers from the [Aglit Console](https://console.aglit.ai)
   or the Aglit app for [iPhone](https://apps.apple.com/app/id6754395814) and
   [Android](https://play.google.com/store/apps/details?id=ai.aglit.mobile).

## Install the skill

| Agent | Command |
| --- | --- |
| Claude Code | `/plugin marketplace add Aglit-AI/aglit-skill`, then `/plugin install aglit@aglit-skill` |
| Codex, Cursor and others | `npx skills add Aglit-AI/aglit-skill` |
| Gemini CLI | `gemini extensions install https://github.com/Aglit-AI/aglit-skill` |

Installing Aglit with `aglit` setup also adds this skill for Claude Code and
Codex on that computer.

## What it contains

Instructions only: one `SKILL.md`. No MCP server, hooks, scripts or telemetry.
The skill tells the agent to install the public npm package
[`@aglit-ai/cli`](https://www.npmjs.com/package/@aglit-ai/cli). You sign in to
Aglit and approve operating-system permissions yourself; the agent never does
that for you.

Docs: https://aglit.ai/docs/ · License: MIT (this repository). The Aglit CLI has
its own license.
