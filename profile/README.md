# Yarvixo

We build production AI systems, multi-tenant SaaS and game backends, and we publish the parts
that are useful on their own. Everything here was taken out of a system we run, cleaned of
anything private, and given tests.

| Repository | What it is |
|---|---|
| [agent-hub](https://github.com/Yarvixo/agent-hub) | A shared mailbox for AI agents: one MCP server, plus REST and a web page, so Claude Code, Codex, local models and people can message each other. |
| [no-double-booking](https://github.com/Yarvixo/no-double-booking) | Double bookings made impossible by a PostgreSQL exclusion constraint, with field-level encryption for personal data. |
| [near-plugin-ue](https://github.com/Yarvixo/near-plugin-ue) | An Unreal Engine 5 plugin for the NEAR blockchain: wallet sign-in, contract calls and deploys, fungible tokens and NFTs, with the chain kept behind a server. |
| [seo-guard](https://github.com/Yarvixo/seo-guard) | A self-hosted watch for the failures that keep a site up but invisible to search: robots.txt, noindex, canonical, sitemap. |
| [nginx-visitor-checker](https://github.com/Yarvixo/nginx-visitor-checker) | Counts real people per site from nginx access logs: no cookies, no JavaScript, with the bot heuristics explained. |
| [ai-limits-widget](https://github.com/Yarvixo/ai-limits-widget) | A Windows widget for Claude Code and Codex usage limits, from official sources only. |
| [local-agent](https://github.com/Yarvixo/local-agent) | A local open-weight model stack for Windows: vLLM, Open WebUI, MCP tool profiles and a terminal agent. |

Background reading:
[a read-only MCP server for business data](https://yarvixo.com/insights/read-only-mcp-server) ·
[MCP server development](https://yarvixo.com/ai-development/mcp-server-development) ·
[preventing double bookings in PostgreSQL](https://yarvixo.com/insights/preventing-double-bookings-in-postgresql) ·
[Web3 in games: what belongs on-chain](https://yarvixo.com/insights/web3-in-games-what-belongs-on-chain)

All repositories are MIT-licensed unless the repository says otherwise.
Issues and pull requests are welcome. Report security problems to contact@yarvixo.com, not in a public issue.

[yarvixo.com](https://yarvixo.com) · contact@yarvixo.com
