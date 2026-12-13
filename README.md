# Subino for Claude

Plugins that connect [Claude](https://claude.com) to [Subino](https://subino.com.au), job management and estimating software for subcontractors.

| Plugin | What it does | Where |
|---|---|---|
| [`subino`](./subino) | Jobs, budgets, estimates, schedules and client updates in Subino, from Claude. Connects to `https://app.subino.com.au/mcp` (sign in with Subino). | claude.ai, Claude Desktop, Cowork, Claude Code |
| [`subino-drawings`](./subino-drawings) | Price a finish code and mark up drawings in the Subino Drawings desktop app. | Windows, beta |

## Install

**Claude (web, Desktop, Cowork):** Customize › Plugins › Add marketplace → `rezanasehi91-design/subino-claude-plugin`, install **Subino**, then connect it and sign in with your Subino account.

**Claude Code:**

```
/plugin marketplace add rezanasehi91-design/subino-claude-plugin
/plugin install subino@subino-plugins
```

Then run `/mcp` to sign in.

Docs: https://subino.com.au/claude · Privacy: https://subino.com.au/privacy · Support: support@subino.com.au

This repository holds only the plugin files (skills and connector settings). The Subino app is separate.

Licence: MIT.
