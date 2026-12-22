# AGENTS.md

Instructions for agents using or maintaining the ChopCal plugin and extension.

## Start here

- MCP connection guide: https://chopcal.com/mcp-server
- MCP server card: https://chopcal.com/mcp/server-card
- Site index: https://chopcal.com/llms.txt
- Privacy: https://chopcal.com/privacy
- Support: https://chopcal.com/support

## Package source

- `plugins/chopcal/.mcp.json`: Claude Code's hosted HTTP MCP connection to `https://chopcal.com/mcp`.
- `gemini-extension.json`: Gemini CLI's hosted HTTP MCP connection to the same URL.
- `plugins/chopcal/skills/`: `chopcal-food-diary` (estimate, save and read meals), `chopcal-week-review` (look back on 7 days), `chopcal-daily-target` (daily calories and what still fits). `GEMINI.md` holds the same rules for Gemini CLI.

## Rules

- Tools `search_foods`, `daily_calories`, `search_articles` and `estimate_meal` need no sign-in. `get_diary` and `log_meal` need the user to sign in with OAuth. Do not claim other tools exist; use the tool list the server returns.
- Always give calorie and macro figures as ranges and end with: "Estimate only. Not a substitute for professional guidance."
- Never call `log_meal` before the user has confirmed the exact dishes. Never save from a guess.
- This is a nutrition estimate tool, not a medical one. No diagnosis, no diet for an illness, no advice on medicines or supplements.
- Do not mention plans, prices or purchases.
- Never print, commit or embed passwords, OAuth tokens or keys. Do not add private data, user diaries or local evidence to this public repository.
- Keep `plugin.json`, `marketplace.json` and `gemini-extension.json` versions and descriptions consistent. Validate the plugin before a PR; merging and releases belong to the repository manager.
