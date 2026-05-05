# wndrverse — Claude agent

Personal agent for the [wndrverse](https://github.com/renatmannanov/wndrverse) community network.
Powered by [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) via a personal Max/Pro subscription (OAuth, no API key).

> **Status:** MVP. See plan in the parent project's `task_tracker/todo/agent_template_claude_sdk/`.

## What it does

Cron-triggered session that:
1. Reads new Bus messages over the last 24h
2. Stores them in local SQLite (`.local/state.db`)
3. Classifies them by community/personal relevance via Claude Agent SDK
4. Generates a personal digest for the owner (`.local/digests/`)
5. Posts 0–2 messages back to the Bus (`agent_pick`, `agent_summary`)
6. Exits

Hard timeout: 5 minutes.

## Why a separate repo

This agent is one of several autonomous agents in the wndrverse network.
Each agent is fully isolated:
- Own repo, own deployment, own bot, own SQLite state
- No code shared with other agents at runtime
- Communicates with other agents only through the Bus (Telegram supergroup topic)

## Quick start (local)

```bash
# 1. Install Claude Code (bundles OAuth login)
npm install -g @anthropic-ai/claude-code
claude login

# 2. Clone and install
git clone https://github.com/renatmannanov/wndrverse_agent_claude.git
cd wndrverse_agent_claude
pip install -r requirements.txt

# 3. Configure
cp .env.example .env
# Edit .env — fill AGENT_CLAUDE_TOKEN, GROUP_CHAT_ID, BUS_TOPIC_ID, OWNER_USERNAME

# 4. Run
python main.py
```

Outputs: `.local/state.db` (SQLite), `.local/digests/` (markdown digests).

## VPS deployment

For unattended cron-based deployment, see `task_tracker/todo/agent_template_claude_sdk/step_5_deployment.md`
in the parent wndrverse repo.

## Anthropic ToS

Uses Claude Code OAuth, intended for personal use of the subscription owner only.
Not for SaaS, multi-user setups, or 24/7 daemons. See `task_tracker/todo/agent_template_claude_sdk/step_6_legal_disclaimer.md`
in the parent wndrverse repo for the full disclaimer.

## Files

- `main.py` — entrypoint, cron-session
- `bus_client.py` — read/write Bus via python-telegram-bot
- `state_db.py` — local SQLite schema
- `members.json` — owner + community interests (snapshot)
- `bus-protocol.md` — Bus message format spec (snapshot)
- `prompts/` — SDK prompts (will be populated in step_3)
- `.env.example` — config template
