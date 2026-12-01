# Web Search API - Google, Bing, Yahoo, DuckDuckGo & Brave

Search Google, Bing, Yahoo, DuckDuckGo and Brave in one call, plus ChatGPT, Perplexity, Claude and Gemini answers. Real URLs, engine consensus, AI Overview, People Also Ask, ads, page text, leads and link prospecting. Pay only for engines that answered: $0.0025 each.

**[Run it on Apify](https://apify.com/pomlabs/multi-engine-web-search?utm_source=github&utm_medium=readme&utm_campaign=multi-engine-web-search)**: no install, free credit on a new Apify account.

Ask several search engines at once and get **one clean list**: results merged without duplicates, the **real URL** of every link, **how many engines agree** on each result, **Google's AI Overview**, People Also Ask, related searches, ads, and, if you want, **Google AI Mode, Microsoft Copilot, ChatGPT, Perplexity, Claude and Gemini answers** to the same query, the **pages as Markdown**, **leads** for each site and **link prospecting** for your brand.

Built for AI agents, RAG pipelines, SEO and GEO checks, and lead generation.

## Why this one

- **Several engines, one call.** Google and Bing by default; add Yahoo, DuckDuckGo and Brave. Up to 5 result pages per engine.
- **Pay only for engines that answered.** Each engine has its own status: `ok`, `empty` or `blocked`. Blocked or empty pages are not charged.
- **Real URLs.** Redirect links (`google.com/goto`, `google.com/url`, `bing.com/ck/a`, Bing ad links, Yahoo) are turned into the destination URL; a link not resolved in time is flagged `urlResolved: false` with the URL Google displayed.
- **Everything on the results page, included:** AI Overview (expanded, with its sources), People Also Ask, related searches, "did you mean", ads (`paidResults`) and product ads (`paidProducts`), sitelinks, dates, bold keywords, ratings and prices (`productInfo`). No add-on fee for any of them.
- **AI answers next to the results (new):** Google AI Mode, Microsoft Copilot, ChatGPT, Perplexity, Claude and Gemini, each with its own live web search, with the answer and the sources it cited. See which pages the AIs trust for your query, next to Google and Bing.
- **Read the pages too.** `fetchContent` 1-10 returns each top page's main text as Markdown, plain text or HTML, with the e-mails written on it. Pages built by JavaScript open in a real browser. Put a page address in `queries` to read just that page.
- **Leads.** For each site in the top results: people who work there (public LinkedIn results) with role, department, seniority and the e-mail by the domain's pattern. E-mails can be verified (syntax, mail server, disposable, role address).
- **Link prospecting.** Give your brand: every page cited by the engines and the AIs is read and marked `isBrandMentionedInSource`; the ones that do not mention you get leads for outreach.
- **Every Google filter:** country, interface language, results language, pages from a country, city (`location`), date range, time range, exact match, words in title, text or URL, file type, related sites, unfiltered results, mobile results, raw `tbs`, start page.
- **Consensus score.** Results are ranked by reciprocal rank fusion: a page found by 3 engines near the top beats a page found by one.

## Input

| Field | What it does |
|---|---|
| `queries` | One search per line, up to 20 per run. A full address (`https://...`) is read directly instead |
| `engines` | `google`, `bing`, `yahoo`, `duckduckgo`, `brave` (default: Google and Bing) |
| `maxResultsPerEngine` | Results taken from each page, 1 to 10 |
| `maxPagesPerQuery` / `startPage` | Result pages per engine (1-5) and the page to start at |
| `mobileResults` | Search as a phone |
| `country` / `language` | Where the search is made (`US`, `BR`...) and the interface language (`en`, `pt`...) |
| `searchLanguage` / `resultsCountry` | Only pages in this language / from this country (Google) |
| `location` | City for Google, e.g. `Austin,Texas,United States` |
| `timeRange` / `dateFrom` / `dateTo` | Period, or an exact date range |
| `includeDomains` / `excludeDomains` | Keep only, or drop, these sites (checked by us on the real URL) |
| `forceExactMatch`, `wordsInTitle`, `wordsInText`, `wordsInUrl`, `fileTypes`, `relatedToSite` | Search operators, also checked by us where the engine ignores them |
| `includeUnfilteredResults`, `tbs` | Google's hidden near-duplicates; Google's own `tbs` value |
| `aiOverview` | Return Google's AI Overview (default on) |
| `aiAnswers` | `aimode` (Google AI Mode), `copilot` (Microsoft Copilot), `chatgpt`, `perplexity`, `claude`, `gemini` |
| `fetchContent`, `maxContentChars`, `outputFormats` | Read the top N pages; characters kept; `markdown`, `text`, `html` |
| `scrapingTool`, `requestTimeoutSecs`, `dynamicContentWaitSecs`, `removeElementsCssSelector`, `removeCookieWarnings` | How pages are read |
| `maximumLeadsEnrichmentRecords`, `leadsEnrichmentDepartments`, `leadsMaxDomains` | Leads per site, departments, how many sites |
| `verifyLeadsEnrichmentEmails` | Verify the e-mails found on the pages read |
| `brandName`, `ownDomains`, `ignoredDomains`, `prospectMaxPages` | Link prospecting |
| `includeHtml`, `includeIcons` | Raw HTML of the first results page; site icons |
| `resolveSeconds` | Time per query spent turning Google redirect links into real URLs (default 10) |
| `maxSecondsPerQuery` | Answer within this time: what is not back is left out and not charged (0 = no limit) |

## Output

One row per query:

```json
{
  "query": "best crm for small business",
  "status": "ok",
  "totalResults": 37,
  "enginesAnswered": ["google", "bing", "duckduckgo"],
  "results": [
    {"position": 1, "url": "https://www.forbes.com/advisor/business/software/best-crm-small-business/", "title": "Best CRM For Small Business Of 2026",
     "snippet": "...", "domain": "forbes.com", "date": "Nov 3, 2026", "displayedUrl": "https://www.forbes.com › advisor › business",
     "engines": ["google", "bing", "duckduckgo"], "engineCount": 3, "ranks": {"google": 1, "bing": 2, "duckduckgo": 1}, "score": 49.2,
     "sitelinks": [], "emphasizedKeywords": ["CRM"], "productInfo": {"rating": 4.7, "reviewBy": "Ally Arcuri"},
     "content": {"status": "ok", "markdown": "# Best CRM...", "chars": 16733, "emails": ["feedback@forbes.com"]}}
  ],
  "engines": {"google": {"status": "ok", "pages": 2, "results": 18, "searchUrl": "https://www.google.com/search?q=..."}},
  "aiOverview": {"text": "The best CRM for a small business depends on...", "sources": [{"url": "https://www.reddit.com/r/CRM/...", "title": "Reddit"}]},
  "peopleAlsoAsk": [{"text": "What is the best CRM for a small business?", "engines": ["google", "bing"]}],
  "relatedQueries": [{"text": "best free crm for small business", "engines": ["google"]}],
  "paidResults": [{"engine": "bing", "position": "top", "title": "...", "url": "https://..."}],
  "aiAnswers": [{"engine": "chatgpt", "status": "ok", "answer": "For most small businesses...", "sources": [{"url": "https://www.g2.com/...", "title": "G2"}],
                 "tables": [{"headers": ["CRM", "Free plan"], "rows": [["HubSpot", "Yes"]]}]},
                {"engine": "copilot", "status": "ok", "answer": "...", "sources": [...], "inlineCitations": [{"text": "HubSpot has a free plan.", "sources": [{"url": "https://www.hubspot.com/...", "title": "HubSpot"}]}]}],
  "linkProspects": [{"url": "https://www.crm.org/...", "citedBy": ["search_results"], "isBrandMentionedInSource": false}]
}
```

## Pricing

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `engine-result`: one results page from one engine | $0.0025 | $0.00225 | $0.002 | $0.00175 |
| `page-content`: one page read | $0.002 | $0.0018 | $0.0015 | $0.0012 |
| `ai-mode`: one Google AI Mode answer | $0.18 | $0.019 | $0.019 | $0.019 |
| `ai-copilot`: one Microsoft Copilot answer | $0.18 | $0.0045 | $0.0036 | $0.0027 |
| `ai-chatgpt`: one ChatGPT answer | $0.18 | $0.016 | $0.016 | $0.016 |
| `ai-perplexity`: one Perplexity answer | $0.18 | $0.0117 | $0.009 | $0.0085 |
| `ai-claude`: one Claude answer | $0.18 | $0.016 | $0.016 | $0.016 |
| `ai-gemini`: one Gemini answer | $0.18 | $0.095 | $0.095 | $0.095 |
| `lead`: one person found | $0.09 | $0.0045 | $0.0045 | $0.0036 |
| `email-verified`: one conclusive e-mail check | $0.09 | $0.0036 | $0.0027 | $0.0018 |

AI Overview, People Also Ask, related searches, ads, product ads, sitelinks and ratings are included in `engine-result`. Blocked or empty engines, failed AI answers, pages refused by the site and unknown e-mail checks are free. No monthly fee.

## Notes

- Brave sometimes shows a short bot check; we pass it once, and if it still asks, Brave shows as `blocked` and is not charged.
- Google may ignore `site:` and other operators for some sessions; the domain, title, URL and file type filters are applied by us anyway.
- When our own Google session is rate-limited, Google results come through a backup route (`"via": "backup"` in the engine status), with real URLs, at the same price.
- Lead e-mails are the likely address by the company's pattern (`emailCandidates`); a mailbox check, when available, marks the one that exists.
- Google AI Mode and Microsoft Copilot answers have a capacity (Copilot: a daily one); when it is reached, they come back with `status: error` and are not charged. A Copilot answer takes 15 to 40 s: give `maxSecondsPerQuery` 60 or more (or 0) when you ask for it.
- Not available: Perplexity's related questions and images.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~multi-engine-web-search/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"queries": ["best running shoes 2026"], "engines": ["google", "bing"], "fetchContent": 0}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/multi-engine-web-search").call(run_input={"queries": ["best running shoes 2026"], "engines": ["google", "bing"], "fetchContent": 0})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add multi-engine-web-search "https://mcp.apify.com?tools=pomlabs/multi-engine-web-search" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=multi-engine-web-search)
