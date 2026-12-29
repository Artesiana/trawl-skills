# Trawl skills

The skills and the Claude Code plugin for [Trawl](https://trawlmcp.com): an MCP server that reads public
LinkedIn, X, Instagram, Reddit, YouTube, TikTok, and Google Maps data for AI agents.

| Skill | For |
|---|---|
| `trawl` | any single read: the cheapest call for each question, and the call rules |
| `voice-of-customer` | what people think of a product, a topic, a launch or a kind of place |
| `competitor-watch` | what a company or a person is doing, also as a brief before a call |
| `content-research` | why a post did well, what does well in a niche, and three post ideas from it |

Since version 1.1.0, `account-brief` is part of `competitor-watch`, and `launch-monitor` and `review-mining` are part of
`voice-of-customer`.

## Install

The easiest way: paste this into your agent.

```
Fetch https://trawlmcp.com/setup.md and follow it to set me up with Trawl. Install its skills too.
```

By hand, in Claude Code (skills and the MCP server in one plugin):

```
claude plugin marketplace add Artesiana/trawl-skills
claude plugin install trawl@trawlmcp
```

In a session that is already running, type `/reload-plugins` to load it. Then sign in: type `/mcp`, pick
`plugin:trawl:trawl` and choose Authenticate.

In other agents (Codex, Cursor, VS Code, Windsurf, OpenCode and more), the skills:

```
npx -y skills add Artesiana/trawl-skills --skill '*' --yes --global
```

and the server in the client's MCP settings: name `trawl`, URL `https://mcp.trawlmcp.com` (Streamable HTTP).
Sign-in happens in the browser the first time the client connects.
