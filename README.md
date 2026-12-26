# Langbot for Claude Code

Replay a prediction market against recorded order books. Compare which orders would have filled at two different reaction times and what fees would have cost.

This repository contains the [Claude Code skill](plugins/langbot/skills/langbot/SKILL.md) and [MCP configuration](plugins/langbot/.mcp.json). Langbot hosts the market data and simulator.

## Install

Run these commands in Claude Code.

```text
/plugin marketplace add langbot-ai/claude-plugins
/plugin install langbot@langbot
```

The first tool call opens a browser to sign in. For Codex, Cursor, or another MCP client, follow the [MCP setup guide](https://langbot.ai/docs/mcp).

## Try a replay

> Pick a settled Kalshi market with enough trades to replay. Test the same rule with two reaction times. Show the fills that changed, the fees, and the timestamps. Keep this in simulation.

A historical fill is an estimate. A live order can meet a different queue or different liquidity.

[Plugin setup](https://langbot.ai/docs/claude-plugin) · [How Langbot handles an order timeout](https://langbot.ai/docs/risk/#idempotent-sends)
