# FreshStore agent skills

Agent skills for [FreshStore](https://www.freshstore.com/?utm_source=github&utm_medium=listing), the affiliate site builder. They teach coding agents such as Claude Code, Codex and other skill-aware agents to work on a FreshStore site through its Site API, safely.

## Skills

| Skill | What it does |
|---|---|
| [freshstore-site-api](skills/freshstore-site-api/SKILL.md) | Products and offers, articles (write and schedule), redirects and catalog retire, click analytics, product feeds. Read before write, dry runs first, confirmation before bulk or destructive changes. |

## Fresh Connect (MCP server)

[Fresh Connect](plugins/fresh-connect/README.md) links your FreshStore account to your AI assistant. It is a hosted MCP server at `https://my.freshstore.com/mcp` with OAuth sign-in, so there is no key to paste. This repo carries config-only packages for it:

- `gemini-extension.json` at the root, for the Gemini CLI: `gemini extensions install https://github.com/freshlabs/freshstore-skills`
- `plugins/fresh-connect/`, an Agent Plugin (plugin.json and mcp.json) for Hermes, Kiro and Cursor

Hermes, from the next Hermes stable release:

```bash
hermes plugins install fresh-connect
hermes mcp login fresh-connect
```

Guide: https://guides.freshstore.com/article/826-connect-your-ai-app-with-fresh-connect

## Install

With the open skills CLI:

```bash
npx skills add freshlabs/freshstore-skills
```

Or copy `skills/freshstore-site-api` into your agent's skills folder (for Claude Code: `.claude/skills/` in a project, or `~/.claude/skills/`).

## What you need

1. A FreshStore site. No site yet? Start one at https://www.freshstore.com/?utm_source=github&utm_medium=listing
2. A Site API key from that site's admin: **Settings > API Keys > Create API Key**. Tick only the permissions the job needs.
3. Two environment variables in the shell your agent runs in:

```bash
export FRESHSTORE_SITE_URL="https://your-site.com"
export FRESHSTORE_API_KEY="your-key"
```

Keep the key out of your project files and out of git.

## Links

- FreshStore: https://www.freshstore.com/?utm_source=github&utm_medium=listing
- Developers: https://www.freshstore.com/developers
- Site API reference: https://guides.freshstore.com/article/729-freshstore-api
- OpenAPI 3.1 file: https://www.freshstore.com/developers/openapi

## License

MIT No Attribution (MIT-0). See [LICENSE](LICENSE).
