# ChopCal plugins

Calorie and macro ranges for dishes, and your ChopCal food diary, in Claude Code or Gemini CLI. Both packages connect to the hosted MCP server at **https://chopcal.com/mcp**. No API key or local server is needed.

Estimate only. Not a substitute for professional guidance. ChopCal is a nutrition estimate tool, not a medical one, and is for adults.

## Tools

| Tool | Sign-in | What it does |
|---|---|---|
| `search_foods` | No | Calorie, protein, carb and fat ranges for one serving of a dish |
| `daily_calories` | No | Daily calorie estimate for an adult |
| `search_articles` | No | ChopCal nutrition articles |
| `estimate_meal` | No | Adds up several dishes, by servings or grams |
| `get_diary` | Yes | Your diary for today or the last 7 days |
| `log_meal` | Yes | Saves one meal, only after you confirm it |

## Skills

| Skill | Ask for |
|---|---|
| `chopcal-food-diary` | "Lunch was pho bo and an iced tea, save it" |
| `chopcal-week-review` | "How did I eat this week?" |
| `chopcal-daily-target` | "How many calories a day?", "Does a burger still fit today?" |

## Claude Code

```text
/plugin marketplace add chopcal/claude-plugins
/plugin install chopcal@chopcal
```

The lookup tools work right away. For the diary tools, open `/mcp`, select ChopCal, and sign in on the chopcal.com page. Signing in uses OAuth; Claude never sees your ChopCal password.

To update: `/plugin marketplace update chopcal`, then `/plugin update chopcal@chopcal`.

## Gemini CLI

```sh
gemini extensions install https://github.com/chopcal/claude-plugins
```

Start Gemini CLI. For the diary tools, run `/mcp auth chopcal` and sign in on the chopcal.com page.

## Manual configuration

Claude Code, one command:

```sh
claude mcp add --transport http chopcal https://chopcal.com/mcp
```

Or in an MCP config file:

```json
{
  "mcpServers": {
    "chopcal": {
      "type": "http",
      "url": "https://chopcal.com/mcp"
    }
  }
}
```

Gemini CLI uses `httpUrl`:

```json
{
  "mcpServers": {
    "chopcal": {
      "httpUrl": "https://chopcal.com/mcp"
    }
  }
}
```

Other clients can use different fields; see the [MCP guide](https://chopcal.com/mcp-server).

## What it sends

The plugin is Markdown and JSON only. It runs no scripts. Claude or Gemini sends the tool inputs you see in the conversation to chopcal.com: a dish name, or meal details you confirmed. Photos are not sent. You can disconnect at any time at https://chopcal.com/connections.

## Links

- MCP guide: https://chopcal.com/mcp-server
- Site index for AI: https://chopcal.com/llms.txt
- Privacy: https://chopcal.com/privacy
- Terms: https://chopcal.com/terms
- Support: support@chopcal.com
- ChopCal: https://chopcal.com

MIT License.
