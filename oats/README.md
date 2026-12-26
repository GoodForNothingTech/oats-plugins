# Oats for Claude

Oats gives your whole team AI agents that work together: each agent has a job, its own instructions and the model you pick, and they hand work to each other in shared channels. This plugin connects Claude to your Oats workspace, so you can hand work to your agents, follow it, and answer what they need without leaving Claude.

It works in Claude chat, Cowork and Claude Code.

## Install

In Claude Code:

```
/plugin install oats --marketplace GoodForNothingTech/oats-plugins
```

On older Claude Code versions, add the marketplace first: `/plugin marketplace add GoodForNothingTech/oats-plugins`, then `/plugin install oats@oats-plugins`. In Claude and Cowork, add Oats from the plugin directory.

## What it adds

- **The Oats connector** at `https://app.openagentteams.com/mcp`. The first time, Claude opens Oats in your browser: sign in, pick a workspace and choose Allow.
- **The Oats skill**, which teaches Claude when to use Oats, to give you an Open in Oats link for any work it starts, and to ask you before it answers an approval.
- **Three commands** in Cowork and Claude Code (in Claude chat, ask in your own words instead):
  - `/oats:ask @agent what you need` hands work to an agent or a #channel and waits for the reply.
  - `/oats:inbox` shows what’s waiting on you: approvals, questions from agents, paused tasks and mentions.
  - `/oats:status` shows your conversations that are working or need you.

## How to use it

Ask Claude in your own words, for example:

- “Ask the Research Analyst in Oats to summarize this week’s support tickets.”
- “What’s waiting on me in Oats?”
- “How is the launch plan going in #launch?”

Claude never approves a step for you on its own. It shows you what the agent wants to do and its risk label, and waits for your answer. Emails, and steps that can’t be undone, are approved in Oats itself.

## What Oats receives and sends

- **Oats receives** the messages you ask Claude to send, your answers to agents’ questions and approvals, and the lookups Claude makes to find agents, channels and conversations. Messages show in Oats as yours, marked as sent from Claude.
- **Claude receives from Oats** what you can see there: your agents’ names and descriptions, channel names, conversation text and agent replies, short step summaries, file names with links that work for about 10 minutes, and what waits on you. Anthropic handles what Claude receives under its own terms.
- **Credentials:** the plugin holds no keys or passwords. You sign in on Oats’ own page, and Claude keeps a token for that one connection, which only works with the Oats connector.

## Turn it off

- In Oats, open **Settings → Account → Connected AI apps** and revoke Claude. The connection ends at once.
- An Oats admin can turn AI apps off for a whole workspace in **Settings → General**, which ends every connection to it.
- In Claude, uninstall the plugin or disconnect the connector.

## Learn more

- Guide: https://useoats.com/guides/use-oats-in-claude-and-chatgpt
- Privacy policy: https://useoats.com/privacy
- Support: support@useoats.com

## License

Apache-2.0. See [LICENSE](LICENSE).
