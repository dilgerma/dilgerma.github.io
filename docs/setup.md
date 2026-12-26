---
layout: docs
title: EM-Studio Setup - Get Started with Event Modeling and AI Agents
description: "Set up EM-Studio, the Event Modeling web app: create an account, open a board and connect your AI coding agent with the CLI or the MCP server."
---

# Set up EM-Studio

EM-Studio is a web app for Event Modeling. You model on a board in the browser, and your own AI agents read that model and build it slice by slice. There is nothing to install for modeling, and you do not need Miro.

<div class="info-box">
  Looking for the older Miro plugin? See <a href="/docs/miro-toolkit-setup/">Event Modeling Toolkit for Miro (Legacy)</a>.
</div>

## 1. Open EM-Studio

Go to [app.eventmodelers.ai](https://app.eventmodelers.ai), and create a board. The local version is free, runs entirely in your browser and needs no account. To work with your team or with AI agents, sign in and use a cloud board. You can [try that free for 7 days](/docs/how_to_get_a_license/). The [step-by-step tutorials](https://app.eventmodelers.ai/step-by-step) show how to add a chapter, slices and elements.

## 2. Connect your AI agent

Agents need a cloud board, so sign in first. There are two ways to connect them, and you can use both.

### With the MCP server

Best if you want to work on a board from Claude Code or Claude Desktop. In Claude Code:

```bash
claude mcp add eventmodelers --transport http https://api.eventmodelers.ai/mcp
```

Then run `/mcp` in Claude Code and sign in in the browser. The [MCP server guide](/docs/mcp-server/) covers Claude Desktop and API tokens too.

### With the CLI

Best if an agent should build finished slices in your project. You need Node.js 22 or later. Run this in your project folder:

```bash
npx @eventmodelers/cli init              # pick a stack from a menu
npx @eventmodelers/cli init --modeling   # modeling only, no backend scaffold
npx @eventmodelers/cli status            # check the installation
```

The installer asks for an API token, an Organization ID and a Board ID. You find them on your [account page](https://app.eventmodelers.ai/account). Never commit `.eventmodelers/config.json`, it contains your token.

## 3. Let the agent work

```bash
npx @eventmodelers/cli run               # build the slices marked Planned
npx @eventmodelers/cli run --modeling    # answer modeling prompts from the board
```

A build agent picks up a slice with the status `Planned`, implements it, runs the tests, commits and sets the slice to `Done`.

## Next steps

- [EM-Studio documentation](https://app.eventmodelers.ai/documentation)
- [MCP server for Event Modeling](/docs/mcp-server/)
- [Event Modeling tutorial](/docs/event-modeling-tutorial/)
- [Event Modeling cheatsheet](/cheatsheet/)
