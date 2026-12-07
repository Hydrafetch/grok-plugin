# Hydrafetch plugin for Grok Build

Give an agent the live web. Send a URL, get back clean Markdown or structured data, with the navigation, banners and boilerplate stripped out.

This plugin bundles the hosted [Hydrafetch](https://hydrafetch.com) MCP server with the skills that teach an agent which operation answers which question, and what each one costs.

## Install

```
/plugin install hydrafetch
```

On first use the agent connects to the Hydrafetch MCP server and opens a browser to sign you in. There is no API key to paste, and new workspaces get free credits without a card.

To connect with a key instead, set `HYDRAFETCH_API_KEY` and send it as `Authorization: Bearer $HYDRAFETCH_API_KEY` against the same endpoint. Use that in CI, where no browser is available.

## Tools

| Tool | For | Cost |
| --- | --- | --- |
| `scrape` | One URL as clean, LLM-ready Markdown and structured data | 1 credit |
| `map` | A site's URLs, without scraping them | 1 credit |
| `crawl` | A site's pages as one background job | 1 credit per page |
| `batch` | A list of URLs you already have, as one background job | 1 credit per URL |
| `search` | Search the web, optionally scraping the results | 1 credit, plus 1 per scraped result |
| `extract` | Typed JSON out of one or more URLs, by schema or prompt | 5 credits per URL |
| `brand` | A company from its domain: logos, real colours, positioning | 5 credits |
| `logo` | A company's logo as an embeddable image URL | 1 credit |
| `styleguide` | A site's design system, read from a real browser | 10 credits |
| `screenshot` | A page rendered and captured as a PNG | 5 credits |
| `images` | A page's images with their metadata | 1 credit |
| `news` | Recent news about a company or topic, with dates | 1 credit, plus 1 per article read; free when nothing is found |
| `jobs_search` | Open jobs by role, skill or location across companies | 1 credit per 10 jobs; free when none match |
| `company_hiring_changes` | The jobs a company opened or closed since a date | 1 credit per company with jobs |
| `company` | One company's record: industry, size, headquarters, founding year | 5 credits; free when not found |
| `company_search` | Companies by industry, country, size or founding year | 1 credit per company returned |
| `company_resolve` | The companies a name most likely refers to | 1 credit when it returns a candidate |
| `investor_search` | Investors by type, stage, country or recent activity | 1 credit per investor returned |
| `investor` | One investor and the companies it backed | 1 credit, plus 1 per 10 portfolio companies |
| `monitor_create` | Pages, a site or a search watched on a schedule | 1 credit per page read or check, plus 1 per change checked against a goal |

A page costs the same whatever it took to fetch, and requests that fail are not billed.

## Skills

| Skill | For |
| --- | --- |
| `hydrafetch` | The entry point: which operation answers which question, what each costs |
| `where-to-use-hydrafetch` | Auditing a codebase for where it fits, and where it does not |
| `scrape-for-context` | One page as clean Markdown for a model to read |
| `show-a-company-logo` | A real logo from a domain, for a browser or a server |
| `research-a-company` | A company profile from its domain |
| `extract-structured-data` | Typed JSON out of pages, by schema |
| `build-a-dataset` | Many pages at volume, as a table |

The same skills are published at [hydrafetch.com/.well-known/agent-skills/index.json](https://hydrafetch.com/.well-known/agent-skills/index.json).

## What this plugin talks to, and with what

- **One endpoint.** The Hydrafetch MCP server at `https://api.hydrafetch.com/mcp`. Nothing else.
- **One credential.** A Hydrafetch API key, obtained through the OAuth flow at `https://api.hydrafetch.com` or read from `HYDRAFETCH_API_KEY` if you set one. It is scoped to `web:scrape` and `web:extract`.
- **No hooks, no lifecycle scripts, no install steps, no binaries.** The plugin reads nothing from your filesystem and sends nothing anywhere else.

## Links

- [Documentation](https://docs.hydrafetch.com)
- [Dashboard](https://app.hydrafetch.com) for signing up and managing API keys
- [Status](https://status.hydrafetch.com)
- [hydrafetch.com](https://hydrafetch.com)

## License

MIT. See [LICENSE](LICENSE).
