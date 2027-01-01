# Trawl skills

The skills and the Claude Code plugin for [Trawl](https://trawlmcp.com/?utm_source=github&utm_medium=directory&utm_campaign=trawl-skills): an MCP server that reads public
Reddit, LinkedIn, X, YouTube, Instagram, TikTok and Google Maps pages for AI agents.

| Skill | For |
|---|---|
| `trawl` | any single read: the cheapest call for each question, and the call rules |
| `voice-of-customer` | what people think of a product, a topic, a launch or a kind of place |
| `competitor-watch` | what a company or a person is doing, also as a brief before a call |
| `reddit-research` | which subreddits and threads discuss a topic, and what the replies say |
| `content-research` | why a post did well, what does well in a niche, and three post ideas from it |

Since version 1.1.0, `account-brief` is part of `competitor-watch`, and `launch-monitor` and `review-mining` are part of
`voice-of-customer`.

## Install

In Claude Code, skills and the MCP server come in one plugin:

```
claude plugin marketplace add Artesiana/trawl-skills
claude plugin install trawl@trawlmcp
```

In a session that is already running, type `/reload-plugins` to load it. Then sign in: type `/mcp`, pick
`plugin:trawl:trawl` and choose Authenticate.

In another agent (Codex, Cursor, VS Code, Windsurf, OpenCode and more), follow the [setup guide](https://trawlmcp.com/setup?utm_source=github&utm_medium=directory&utm_campaign=trawl-skills), or add the skills by hand:

```
npx -y skills add Artesiana/trawl-skills --skill '*' --yes --global
```

and the server in the client's MCP settings: name `trawl`, URL `https://mcp.trawlmcp.com` (Streamable HTTP).
Sign-in happens in the browser the first time the client connects.

## License

The [MIT license](LICENSE) covers the skills and manifests in this repository. The hosted service is separate.
