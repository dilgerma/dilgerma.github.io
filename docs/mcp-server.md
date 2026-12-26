---
layout: docs
title: MCP Server for Event Modeling - Connect Claude to EM-Studio
description: "EM-Studio has an MCP server for Event Modeling. Connect Claude Code, Claude Desktop or a CI bot, and let AI agents read and write your event models."
keywords: event modeling mcp, mcp server, event modeling tool, claude code, claude desktop, ai coding agents, vertical slices
---

# MCP Server for Event Modeling

EM-Studio has an MCP (Model Context Protocol) server. AI agents use it to read and write your event models directly on the board.

```
https://api.eventmodelers.ai/mcp
```

## Connect Claude Code

```bash
claude mcp add eventmodelers --transport http https://api.eventmodelers.ai/mcp
```

Start Claude Code, run `/mcp` and authenticate. Your browser opens and you sign in with your EM-Studio account. No token is needed.

## Connect Claude Desktop

1. Open **Plugins**, click **Add** and choose **Add custom connector**.
2. Name it `EM-Studio` and enter `https://api.eventmodelers.ai/mcp`.
3. Keep **Sign in now** and **Register automatically**, continue, and sign in in the browser.

## Connect a bot or CI pipeline

Create an API token under **Account → API Tokens** in EM-Studio and send it as the `x-token` header. No browser is needed.

```json
{
  "eventmodelers": {
    "type": "http",
    "url": "https://api.eventmodelers.ai/mcp",
    "headers": { "x-token": "<your-api-token>" }
  }
}
```

The token is scoped to one organization. Keep it in a secrets manager and never commit it.

## What an agent can do

- **Find its way around:** `list_boards` lists your boards, `get_board_outline` returns the structure of a chapter with the status of each slice.
- **Read the model:** `get_nodes` and `get_node` return elements and their fields, `get_connected_nodes` shows what feeds an element and what it feeds.
- **Check the model:** `validate_model` runs the structural Event Modeling checks on a chapter and returns a list of findings.
- **Change the model:** write tools place elements, connect them and create screens. Each change can carry a short reason, which is kept in the history.

The full list of tools is in the [MCP reference](https://app.eventmodelers.ai/documentation#mcp).

## MCP server or CLI?

Use the MCP server to work on a model in a conversation. Use the [CLI](/docs/setup/#with-the-cli) when an agent should build planned slices in your code base, one after the other.
