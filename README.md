# Trawl skills

The skills and the Claude Code plugin for [Trawl](https://trawlmcp.com): an MCP server that reads public
LinkedIn, X, Instagram, Reddit, YouTube, TikTok, and Google Maps data for AI agents.

| Skill | For |
|---|---|
| `trawl` | the call rules, and which job to use |
| `voice-of-customer` | what people complain about, praise and ask for |
| `competitor-watch` | a dated digest of what a company posts and hires for |
| `account-brief` | one page on a company or a person before a call |
| `content-research` | what works in a niche, and why |
| `launch-monitor` | reactions to a launch, new since the last check |
| `review-mining` | what customers say in the Google Maps reviews of places like yours |

## Install

The easiest way: paste this into your agent.

```
Fetch https://trawlmcp.com/setup.md and follow it to set me up with Trawl.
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
