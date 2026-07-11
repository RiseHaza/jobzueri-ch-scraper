[Jobzueri Ch Scraper](https://apify.com/santamaria-automations/jobzueri-ch-scraper?fpr=data)

# Jobzueri.ch Job Scraper

Scrapes job listings from [jobzueri.ch](https://www.jobzueri.ch), the leading job portal for Zurich.

## Features

- **Multi-query support** - Run multiple search keywords in a single actor run, deduplicated across queries
- **Per-query limits** - Control how many results each keyword returns
- **API-based scraping** - Uses the official API for fast, reliable data extraction
- **Smart location filtering** - Enter any canton, district, or city name - auto-resolves via API
- **Sort by date** - Get newest jobs first for job monitoring use cases
- **Workload filter** - Filter by Pensum percentage (e.g., 40-60% for part-time)
- **HR company filtering** - Filter out recruitment agencies to get direct employer postings
- **Still alive checks** - Verify if specific job URLs are still active via Direct URL mode
- **Standardized output** - Returns data in the `JobListing` schema format with `search_query` tracking

## Use with AI Agents (MCP)

Connect this actor to any MCP-compatible AI client — Claude Desktop, Claude.ai, Cursor, VS Code, LangChain, LlamaIndex, or custom agents.

**Apify MCP server URL:**

```
https://mcp.apify.com?tools=santamaria-automations/jobzueri-ch-scraper
```

**Example prompt once connected:**

> "Use `jobzueri-ch-scraper` to scrape job listings from jobzueri ch. Return results as a table."

Clients that support dynamic tool discovery (Claude.ai, VS Code) will receive the full input schema automatically via `add-actor`.

## Input

| Field | Type | Description | Default |
| --- | --- | --- | --- |
| `searchQueries` | string[] | One or more search keywords (multi-query). Each runs as a separate search, deduplicated. | `["Informatiker"]` |
| `searchQuery` | string | Legacy single search query. Use `searchQueries` instead. | `""` |
| `directUrls` | string[] | Job URLs to scrape directly (for still alive checks) | `[]` |
| `location` | string | Canton, district, or city name. Auto-resolves via API. | `""` (all Zurich) |
| `maxResultsPerQuery` | integer | Max results per search keyword | `100` |
| `maxResults` | integer | Total cap across all queries. 0 = unlimited. | `0` |
| `sortOrder` | string | `by_relevance` or `by_date` (newest first) | `by_relevance` |
| `workloadMin` | integer | Minimum workload/Pensum percentage (0-100) | - |
| `workloadMax` | integer | Maximum workload/Pensum percentage (0-100) | - |
| `includeJobDetails` | boolean | Fetch full job descriptions | `true` |
| `companyFilter` | string | `all`, `exclude-hr`, `only-hr` | `all` |
| `proxyConfiguration` | object | Apify proxy settings | Residential |

## Multi-Query Example

```
{
  "searchQueries": ["Informatiker", "Pflege", "Buchhaltung"],
  "location": "Zurich",
  "maxResultsPerQuery": 50,
  "maxResults": 0,
  "sortOrder": "by_date"
}
```

This runs 3 searches, each returning up to 50 results. Jobs appearing in multiple searches are deduplicated. Each result includes a `search_query` field showing which keyword found it.

## Output

```
{
  "id": "12345",
  "title": "Software Entwickler (m/w/d)",
  "company": "Tech Solutions AG",
  "location": "Zurich, 8001, ZH",
  "canton": "BS",
  "employment_type": "full-time",
  "workload_min": 80,
  "workload_max": 100,
  "source_url": "https://www.jobzueri.ch/job/software-entwickler/12345",
  "source_platform": "jobzueri.ch",
  "search_query": "Informatiker",
  "posted_at": "2026-01-15T00:00:00.000Z",
  "scraped_at": "2026-03-17T12:00:00.000Z"
}
```

## Direct URL Mode (Still Alive Checks)

```
{
  "directUrls": [
    "https://www.jobzueri.ch/job/software-entwickler/12345",
    "https://www.jobzueri.ch/job/projekt-manager/67890"
  ]
}
```

Each job will have `job_status`: `"online"` or `"offline"`.

## Performance

- **Speed**: ~100-200 jobs/minute (4-second rate limit between requests)
- **Cost**: ~0.01-0.03 CU per 500 jobs
- **Memory**: 256-512 MB

## Data Source

- **Website**: [jobzueri.ch](https://www.jobzueri.ch)
- **API**: Public vacancy search API
- **Coverage**: Zurich region (ZH)

## Related Actors

Looking for more job data? Check out our other scrapers:

**Switzerland**

- [Jobs.ch Scraper](https://apify.com/santamaria-automations/jobs-ch-scraper)
- [JobScout24 Scraper](https://apify.com/santamaria-automations/jobscout24-ch-scraper)
- [ICTjobs.ch Scraper](https://apify.com/santamaria-automations/ictjobs-ch-scraper)
- [SwissDevJobs Scraper](https://apify.com/santamaria-automations/swissdevjobs-ch-scraper)

**Germany**

- [StepStone.de Scraper](https://apify.com/santamaria-automations/stepstone-de-scraper)
- [Stellenanzeigen.de Scraper](https://apify.com/santamaria-automations/stellenanzeigen-de-scraper)

**Global**

- [LinkedIn Jobs Scraper](https://apify.com/santamaria-automations/linkedin-scraper)
- [Indeed Scraper](https://apify.com/santamaria-automations/indeed-scraper)

**Enrich your job data**

- [Website Job Extractor](https://apify.com/santamaria-automations/website-job-extractor) -- Extract jobs directly from company career pages
- [Website Contact Extractor](https://apify.com/santamaria-automations/website-contact-extractor) -- Get emails and phone numbers from company websites
- [Website Email & Phone Scraper](https://apify.com/santamaria-automations/website-email-scraper) -- Fast email and phone extraction (no AI needed)

---

**Part of the Santamaria Job Scrapers Suite** - Professional-grade job data for the DACH region.