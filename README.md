# Geonode Agent Skills

Four skills that teach your AI agent to get web data with Geonode.

[Try Geonode for free](https://app.geonode.com/signup) · [MCP setup guide](https://docs.geonode.com/docs/scraper-api/guides/mcp/00_overview)

| Skill | What it does | Try asking |
| --- | --- | --- |
| [scrape-page](skills/scrape-page/SKILL.md) | Saves a web page as clean Markdown. | “Save this article as Markdown with its source URL.” |
| [extract-dataset](skills/extract-dataset/SKILL.md) | Turns pages into a CSV or JSON dataset. | “Extract names, prices and currencies from these product URLs.” |
| [research-web](skills/research-web/SKILL.md) | Answers a question using web sources. | “Compare these products’ pricing and shipping, with citations.” |
| [geonode-overview](skills/geonode-overview/SKILL.md) | Explains what Geonode does, how access, the free plan and limits work. | “What can Geonode do?” |

## Install

```
npx skills add geonodecom/agent-skills
```

The skills are plain Markdown files. They work in any agent that reads `SKILL.md` skills.

## Connect Geonode

The skills call the tools of the hosted Geonode MCP server at `https://mcp.geonode.com/mcp`. Add it to your agent by following the [Geonode MCP setup guide](https://docs.geonode.com/docs/scraper-api/guides/mcp/00_overview), then sign in with your Geonode account or use a Geonode API key. Without either, only limited single-page extraction works.


## What is sent and where

The skills run no code of their own. Your agent sends the page URLs and search queries you ask for to the Geonode MCP server, which fetches the pages and returns their content. Files such as Markdown, CSV or JSON are written on your machine only when you ask for them.

See the [Geonode privacy policy](https://geonode.com/privacy-policy). Questions: [contact Geonode](https://geonode.com/contact).

[API documentation](https://docs.geonode.com/docs/scraper-api) · [MIT license](LICENSE)
