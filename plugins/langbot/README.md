# Langbot for Claude Code

This plugin connects the [Langbot skill](skills/langbot/SKILL.md) to a [hosted MCP server](.mcp.json). The skill guides a backtest on recorded order books and explains how fees and latency affected the fills.

[Installation](../../README.md#install) · [Watch a replay](https://rajthaker.com/langbot/) · [Documentation](https://langbot.ai/docs/claude-plugin)

## First run

Sign in through the browser when the first tool call opens it. Keep exchange keys and tokens out of chat. You can start with a historical simulation without connecting an exchange account.

> Replay a settled market twice with the same rule. Add a second of latency on the second pass. Show which fills changed and how much the fees cost. Keep this in simulation.

For other clients, see [MCP setup](https://langbot.ai/docs/mcp/). For an account-free market search, try the [Python CLI](../../README.md#use-the-api-directly).
