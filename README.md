# SEOforAgent plugin

The official [SEOforAgent](https://seoforagent.com) plugin for Grok Build and Claude Code, by Outrank SAS.

It connects your coding agent to the hosted SEOforAgent MCP server, so the agent can work on your website's SEO with real data:

- **Google Search Console** for every site you own: clicks, impressions, queries, pages, what moved and indexing (free).
- **Keyword research** with volume, difficulty and intent, and **live Google results**.
- **Competitors and backlinks**: domain overview, keyword gap, backlink profile and link gap, with a plan to earn each link.
- **Rank tracking** in the Google top 100, on demand or on a schedule.
- **AI visibility**: whether ChatGPT, Perplexity, Gemini and Claude mention your brand, and a diagnosis of why they leave it out.
- **List articles**: find "best X" articles that rank or that AI answers cite, and draft a pitch to their authors.

## What is in this plugin

| Component | Path | Purpose |
|---|---|---|
| MCP server | `.mcp.json` | The hosted server at `https://seoforagent.com/mcp` |
| Skill | `skills/seoforagent/SKILL.md` | How to use the tools: order of calls, prices, what needs the user's yes |

There are no hooks, commands, scripts or local binaries. Nothing runs on your machine besides the agent's MCP client.

## Install

**Grok Build**

```bash
grok plugin install seoforagent --trust
```

Or type `/marketplace` inside Grok Build and install SEOforAgent.

**Claude Code**

```
/plugin marketplace add Outrank-SAS/seoforagent-plugin
/plugin install seoforagent@seoforagent
```

## Sign in

The first time the agent uses a tool, your browser opens seoforagent.com. Sign in with your API key or an emailed link and click Allow. The agent gets its own key, named "Connected app", which you can revoke at any time on [seoforagent.com/app/keys](https://seoforagent.com/app/keys).

No account yet? Start on [seoforagent.com](https://seoforagent.com). Plans and one-time credit are listed at [seoforagent.com/pricing](https://seoforagent.com/pricing).

## Network endpoints and credentials

- `https://seoforagent.com/mcp`: the MCP server. Every tool call goes there.
- `https://seoforagent.com/oauth/*` and `https://seoforagent.com/.well-known/*`: OAuth 2.1 sign-in (dynamic client registration, PKCE S256).
- Credentials: the OAuth access token issued at sign-in. The plugin reads no files, environment variables or secrets from your machine.

Behind the server, SEOforAgent licenses keyword, search and backlink data from DataForSEO and sends AI visibility prompts to the OpenAI, Perplexity, Google Gemini and Anthropic APIs. These calls happen only when the agent calls a tool.

## Costs

Search Console tools and reading stored results are free. Research tools are paid from your plan's included usage or one-time credit, within the per-call and daily spend limits you set on seoforagent.com. Each response reports what it cost and the balance left. Buying backlinks or listicle placements always needs your explicit yes.

## Links

- Docs: [seoforagent.com/docs](https://seoforagent.com/docs)
- Privacy: [seoforagent.com/privacy](https://seoforagent.com/privacy)
- Terms: [seoforagent.com/terms](https://seoforagent.com/terms)
- Support: support@outrank.so

## License

MIT, see [LICENSE](LICENSE).
