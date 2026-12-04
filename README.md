# Google News Scraper

Extract structured data from [news.google.com](https://news.google.com) — news.google.com — headlines for any keyword in any country edition, with publisher, domain, publish time and related coverage. Optionally add the full article text, author, lead image and the people and companies named. Incremental mode returns only new articles.

**[Google News Scraper on Apify →](https://apify.com/blackfalcondata/news-google-com-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 📝 text format, and more.

**Incremental mode** — Only get new or changed articles since your last run. Content hash per article — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run duplicate detection across runs. Build audit trails of how articles evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Result cap** — Stop after N articles (up to 1.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every article returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured articles from news.google.com on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor articles, track trends, and analyze market dynamics with structured, deduplicated data from news.google.com.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired ${NOUNS}. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per article is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "bitcoin",
  "location": "US:en",
  "maxResults": 100,
  "compact": false,
  "excludeEmptyFields": false,
  "incrementalMode": false,
  "skipReposts": false,
  "emitUnchanged": false,
  "emitExpired": false,
  "notifyOnlyChanges": false,
  "notificationLimit": 5,
  "descriptionFormat": "all"
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | What to search Google News for. Supports Google News operators (for example bitcoin when:7d). Use a JSON array for several keywords in one run, for example ["bitcoin","ethereum"]. Leave empty when using Start URLs, topics or websites. |
| `location` | string | — | Google News edition as COUNTRY:language, for example US:en, GB:en, DE:de, FR:fr, TW:zh-Hant or BR:pt-BR. Defaults to US:en. Use a JSON array to scrape several editions in one run, for example ["US:en","DE:de"]. Google has no edition for some countries (for example Denmark); the run stops with a clear message instead of returning another country. |
| `maxResults` | integer | `100` | Maximum total articles across all keywords/editions (0 = unlimited). Google News returns up to ~100 articles per keyword and edition — raise the ceiling by adding more keywords, editions or `when:` operators, not by raising this number. |
| `startUrls` | array | `[]` | Paste Google News links: searches (news.google.com/search?q=...), RSS searches, edition front pages (top stories), topic pages (news.google.com/topics/...), topic sections and full-coverage story pages (news.google.com/stories/...). Each link becomes its own search and results are merged and deduped. The edition comes from the link (ceid, or gl and hl); a link without one uses the Edition field. When provided, Start URLs replace the keyword field (unsupported links are skipped; if none works the run stops with an input error). |
| `topics` | array | `[]` | Pull the current headlines of Google News sections, for example Business or Sports. Each topic is fetched for every edition you set. Topics can be used with or without keywords. |
| `sites` | array | `[]` | Only return articles published on these websites, for example reuters.com. Combined with each keyword or pasted search link; without a keyword you get the latest articles from the site. On a pasted topic, story or front page, articles from other websites are left out. |
| `excludeTerms` | array | `[]` | Skip articles that mention any of these words or phrases, for example etf or price prediction. Applies to keyword searches, pasted links and topic pages. |
| `dateFrom` | string | — | First day to include, as YYYY-MM-DD, for example 2026-11-24. Leave empty for no start date. Applies to keyword searches, pasted links and topic pages (on a topic page only articles published in the range are kept). |
| `dateTo` | string | — | Last day to include, as YYYY-MM-DD. Leave empty to run up to today. Applies to keyword searches, pasted links and topic pages. |
| `splitDateRange` | boolean | `true` | Google News returns at most about 100 articles per search. With this on, a date range is searched one day at a time (one week at a time for ranges over 31 days), so a single keyword can return far more than 100 articles. Turn it off to run one search over the whole range. |
| `maxResultsPerSearch` | integer | `0` | Cap the articles kept from each keyword, topic, website, URL or date window (0 = no cap). Max Results still limits the whole run. |
| `resolveUrls` | boolean | `false` | Decode each Google News link to the publisher's own article URL (articleUrl). Adds about a second per article. |
| `includeBody` | boolean | `false` | Open each article on the publisher's site and add the full text, headline, description, lead image, author, section, keywords and word count. Turns on URL resolving. Paywalled or bot-protected publishers return bodyStatus 'blocked' and keep the feed fields. |
| `extractEntities` | boolean | `false` | List the people, organizations, stock tickers and locations each article names. Reads the article body when 'Include article body' is on, otherwise the headline and snippet. No extra requests. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against previous run state. stateKey is optional — defaults to a value derived from search inputs (queries, locations, startUrls, country) so different filter sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe. Leave empty to auto-generate from search inputs. |
| `skipReposts` | boolean | `false` | When incremental, skip listings whose content matches an expired listing from a prior run (cross-run duplicate detection). |
| `emitUnchanged` | boolean | `false` | When incremental mode is on, also emit listings whose content has not changed since the last run. |
| `emitExpired` | boolean | `false` | When incremental mode is on, also emit listings that were seen before but are no longer found. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED listings. Has no effect outside incremental mode. |
| `notificationLimit` | integer | `5` | Maximum number of listings included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |
| `descriptionFormat` | enum | `"all"` | How the article text is delivered: the story summary (`snippet`) and, when article pages are on, the full article text (`articleBody`). `text` gives plain text, `html` and `markdown` give the story's linked headlines and the article paragraphs in that format, `all` gives all three. |

---

## Output fields

Every article returns the same 41-field schema. Missing values are `null` — never omitted.

- `rank`
- `position`
- `title`
- `googleNewsUrl`
- `domain`
- `source`
- `publishedAt`
- `favicon`
- `keyword`
- `query`
- `gl`
- `hl`
- `titleRaw`
- `sourceUrl`
- `publishedAtRaw`
- `publishedTimestamp`
- `relatedArticles`
- `edition`
- `sourceRssUrl`
- `snippet`
- `guid`
- `url`
- `portalUrl`
- `articleUrl`
- `articleHeadline`
- `articleBody`
- `articleDescription`
- `imageUrl`
- `author`
- `section`
- `articleKeywords`
- `wordCount`
- `bodyStatus`
- `entities`
- `listingId`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `contentHash`
- `changeType`

---

## Sample output

One object per article. Here is a real example from a production run:

```json
{
  "rank": 1,
  "position": 1,
  "title": "Binance serves North Korean hackers a court order via 23,444 tiny bitcoin payments",
  "googleNewsUrl": "https://news.google.com/rss/articles/CBMixAFBVV95cUxOc05DMWl4ZjBPYURUcWUxS3ZRRkt2Q0RIZ3U3cW1LWXZHY2ZNZ0JETWhyQU5TRk1la2UxeFZ0QXpEX0lZLWJfdUpMZl81dDhoOWZDWlY2OEs1b015OFJHTjhUVmx4Q2I…",
  "domain": "coindesk.com",
  "source": "CoinDesk",
  "publishedAt": "2026-12-02T07:16:49.000Z",
  "favicon": "https://www.google.com/s2/favicons?domain=coindesk.com&sz=64",
  "keyword": "bitcoin",
  "query": "bitcoin",
  "gl": "US",
  "hl": "en-US"
}
```

*Truncated — full records contain 41 fields. See Output fields for the complete schema.*

**[Try Google News Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/news-google-com-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.0009 |
| Result | $0.000891 |

See the [actor on Apify](https://apify.com/blackfalcondata/news-google-com-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape news.google.com?**
Use this actor on Apify to extract structured data from news.google.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get news.google.com data as JSON, CSV, or Excel?**
The actor writes each article to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape news.google.com?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check news.google.com's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for ${NOUNS} extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each article gets a content hash. On subsequent runs, only new or changed articles are emitted — saving time, compute, and storage. Expired articles can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Google News Scraper](https://apify.com/blackfalcondata/news-google-com-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 12*
