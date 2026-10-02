# AI Visibility Tracker — requirements and findings

Date: 2 October 2026. Status: **specification only; none of this is built yet.**

This file records the requirements you gave, and for each one: what the tool does today, what the pro tools do, how it will be built, and anything that limits it. Background research is in [pro-tool-research.md](pro-tool-research.md); the phased plan is in [build-plan.md](build-plan.md).

## Summary

| # | Requirement | Tool today | Can be built? |
|---|---|---|---|
| 1 | Scheduled automated collection | Manual button only | Yes |
| 2 | Research-based prompt library | 10 generic templates | Yes |
| 3 | Local database first, API second | Answers are stored, never reused | Yes, with one rule (see §3) |
| 4 | Sentiment scored by an AI model | Faulty keyword list | Yes; needs an AI model key |
| 5 | Trends over time | Placeholder chart | Yes |
| 6 | Citation / source analysis | Partly built | Yes |
| 7 | Competitor share of voice | Built; depends on brand detection | Yes |
| 8 | AI referral traffic: GA4 and Search Console | Search Console CSV import only | Yes; needs a Google connection |
| 9 | AI crawler logs | None | Yes; needs access to site logs |
| 10 | Prompt volume data | None | Only by buying data (see §10) |
| 11 | Collect from the real consumer interface | 3 of 6 platforms | 5 of 6; Claude is the exception |
| 12 | Gap analysis and actions | Empty pages | Yes |
| 13 | Export: PDF, CSV and others | Buttons exist, not connected | Yes |

---

## 1. Automated collection, scheduled

**Requirement:** schedule buttons for daily, weekly, monthly and custom.

**Today:** collection runs only when someone presses "Run automated checks". The project has a "check frequency" setting that nothing reads.

**Pro tools:** Otterly, Peec, Profound and Semrush prompt tracking run daily. Ahrefs refreshes monthly.

**How it will work:**
- A schedule control per project: Daily, Weekly, Monthly, Custom (every N days, with a time of day), plus Pause.
- A background runner starts the session, collects every active prompt on every selected platform, and retries failures.
- A monthly spend cap per project; the run stops and says so when the cap is reached.
- A "next run" and "last run" line on the Run Checks page, and a run history.

**Limit:** on your own computer, scheduled runs only happen while the app is running. Running with the computer off needs the app hosted on a server.

## 2. Prompt library from real sources

**Requirement:** no generic templates. Prompts come from research: search results, competitor FAQs, People Also Ask, Reddit. 15–100+ prompts, including competitor prompts.

**Today:** 10 templates that still contain the literal text `[service]`, in one group.

**Pro tools:** Ahrefs builds prompts from Google "People Also Ask" and its keyword database. Semrush uses clickstream and keyword data. Peec's builder defaults to 20% branded prompts and a 25/50/25 informational/commercial/transactional mix, in 3–5 topics.

**Sources and how each is collected:**

| Source | Method | Listed price |
|---|---|---|
| Google results, People Also Ask, related searches ("People also search for") | Apify `apify/google-search-scraper` | $0.0045 per results page |
| People Also Ask, expanded | Apify `fetch_cat/google-people-also-ask-scraper` | $0.00115 per question |
| Reddit threads | Apify `fatihtahta/reddit-scraper-search-fast` | $0.00149 per post |
| Quora questions | Apify `fatihtahta/quora-scraper` | $0.00099 per question |
| Competitor FAQs | Read each competitor's pages for FAQ markup and question headings | Free, or a small crawl fee |
| Search Console queries | The CSV import the tool already has | Free |
| Same Google data via DataForSEO (later) | SERP API items `people_also_ask`, `related_searches`, `people_also_search` | $0.00015 extra per expanded question |

**How it will work:**
1. You enter seed topics and competitor websites.
2. The tool collects questions from the sources you tick.
3. An AI model removes duplicates and off-topic items, rewrites keyword-style lines as natural questions, and tags each with topic, intent, and branded / unbranded / competitor.
4. Each candidate is shown with its source. You approve, edit or reject.
5. Approved prompts go into the library, organised by topic, with a target of 15–100+ per business.

**Competitor prompts** are a separate tag: comparison questions ("X vs Y", "alternatives to X") and questions taken from competitor FAQs.

**Limit:** prices are Apify free-plan list prices. The output of these community Actors has not been tested live.

## 3. Local database first

**Requirement:** keep a local database, and use recent local data when it exists instead of calling the API again.

**Today:** every answer is saved to the local database, but nothing checks it before calling an API.

**How it will work:**
- Every API result is stored with its source, time, country and language.
- Before any API call, the tool looks for a stored result for the same request that is still fresh. If one exists, it is used and no credit is spent.
- Freshness windows, adjustable in settings:

| Data | Reused if younger than |
|---|---|
| Prompt research (search results, People Also Ask, Reddit, Quora, competitor FAQs) | 30 days |
| Site audit results | 7 days |
| An AI answer for the same prompt, platform and country | The schedule interval (1 day for daily, 7 for weekly) |
| AI analysis of a stored answer (brands, sentiment) | Never recalculated unless the brand list changes |

- Dashboards, reports and exports always read from the local database, never from an API.
- A "Refresh now" button forces a new call.

**The one rule:** repeat samples are never served from the cache. AI answers change on every run, so three samples of a prompt must be three real calls; reusing one answer three times would make the percentages false.

**Database:** the tool already uses a local SQLite database file, which meets this requirement on one computer. Hosting later means moving to PostgreSQL.

## 4. Sentiment scored by an AI model

**Today:** a keyword list. It matches fragments such as "use" inside "because", so most mentions are labelled "recommended".

**Pro tools:** Otterly uses (positive − negative) ÷ total mentions × 100, from −100 to +100. Peec uses a 0–100 scale, typically 65–85. Neither publishes which model does the scoring.

**How it will work:** one AI model call per stored answer returns every brand named, the sentiment toward each (positive / neutral / negative with a short reason), and whether it was recommended. Brand sentiment is reported with Otterly's published formula.

**Needs:** an AI model API key. The real cost per answer will be measured on the first run.

## 5. Trends over time

**Today:** the chart is a placeholder and the snapshot table is never written.

**How it will work:** after each run the tool saves a snapshot per project, platform and topic: visibility, share of voice, citation rate, sentiment and sample size. The chart shows these over 7, 30 and 90 days, with a line per platform and per competitor. Any point built on fewer than 20 answers is marked "low confidence".

## 6. Citation and source analysis

**Today:** cited URLs are stored and sorted into five types from a short fixed list of domains.

**Pro tools:** Peec separates sources ("the URLs AI models access while generating a response") from citations ("explicitly referenced in the final answer"), reports both by domain and by URL, and classes them as editorial, corporate, UGC, reference, or your own site.

**How it will work:** store sources and citations separately where the platform exposes both; report top cited domains and pages per platform and per topic; classify source type with the AI model instead of a fixed list; show your own pages' citation rate.

## 7. Competitor share of voice

**Today:** the formula is correct and matches Peec and Otterly: your brand mentions ÷ all tracked brand mentions × 100. It depends on exact text matching of names you typed in.

**How it will work:** once the AI analysis (§4) detects all brands, share of voice covers competitors you did not list. Reported per platform, per topic and over time.

**Not included:** ranking position. The SparkToro study of 2,961 runs found list order close to random.

## 8. AI referral traffic: GA4 and Search Console

**Today:** a Search Console CSV import for the Generative AI report. No GA4 connection. The AI Traffic page has no data.

**How it will work:**
- **GA4:** connect a Google account, pick the property, and pull sessions and conversions from AI sources (chatgpt.com, perplexity.ai, gemini.google.com, copilot.microsoft.com, claude.ai) and GA4's AI Assistant channel.
- **Search Console:** connect the same Google account and pull queries, pages, clicks and impressions. The CSV import stays as a fallback.
- Traffic data is shown on its own page and never mixed into visibility percentages.

**Needs:** a Google Cloud project with sign-in credentials, set up once.

**Limits:** published guides report that 35–70% of AI visits arrive with no referrer and show as "direct", so GA4 undercounts. Whether Search Console's API exposes AI-specific data, beyond the CSV report, is not yet verified.

## 9. AI crawler logs

**Today:** none.

**Pro tools:** Peec accepts logs from Cloudflare, AWS CloudFront, Google Cloud CDN, Vercel, WordPress and Akamai, plus file upload. It groups bots as training, search and user-query bots and shows visits, pages and error rate. Profound does the same and verifies bots against spoofing.

**How it will work:**
- Step 1: upload a server log file (CSV or standard access-log format).
- Step 2: automatic feeds from Cloudflare and WordPress.
- The tool recognises GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended and others, and shows visits per bot, pages crawled, and the share of requests that returned errors.

**Needs:** access to each client site's logs or CDN account.

## 10. Prompt volume data

**Requirement:** licensed panels.

**Finding:** real panel data is only available by commercial agreement. Profound licenses 130 million+ conversations from opt-in consumer panels; Semrush uses AI search clickstream data. Neither is sold as a self-serve feed, so this needs a contract and a budget I cannot price for you.

**A buyable alternative:** DataForSEO's AI Keyword Search Volume API returns an AI search volume and a 12-month trend per keyword, for up to 1,000 keywords per request. It is modelled from "People Also Ask" statistics, not from a panel, so it is an estimate. Ahrefs says the same of its own figure: "we don't claim a validated link between Google search volume and how often a query is asked inside an AI tool."

**How it will work:** add a volume column to the prompt library filled from DataForSEO, labelled "estimated". Keep the design open so licensed panel data can replace it if you sign an agreement.

## 11. Collect from the real consumer interface

**Finding:** every major tool collects from the real consumer interface, not the API. Ahrefs, Semrush, Profound and Otterly all state this; Peec uses a mix.

- Ahrefs: prompts run through "the free, publicly available web interfaces".
- Semrush: "captured from real requests and not via any APIs of LLMs".
- Profound: front-end browser capture.

**Why it matters:** a Surfer study of 1,000 prompts and 13,779 answers found API and interface answers share only 21–32% of brands and 5–20% of cited pages. ChatGPT's API named 13.8 brands per answer; the real interface named 7.9.

**Plan per platform:**

| Platform | Today | Target |
|---|---|---|
| ChatGPT | Interface scraper | Interface scraper |
| Google AI Overviews | Interface scraper | Interface scraper |
| Google AI Mode | Interface scraper | Interface scraper |
| Gemini | API-based Actor | Interface scraper |
| Perplexity | API-based Actor | Interface scraper |
| Claude | API-based Actor | API-based; no interface scraper exists on Apify |

Every answer and every report will show how it was collected. Official APIs stay available as a fallback, labelled "API".

**Cost note:** Apify's own interface scrapers for Gemini and Perplexity cost $0.20 per check on the free plan and about $0.005 on a paid plan.

## 12. Gap analysis and actions

**Today:** the Pages & Opportunities page exists but nothing ever writes to it.

**Pro tools:** Peec's gap analysis lists "sources where your competitors appear, but your brand does not", ranked by a gap score. Its Actions are grouped as site audit, owned content, and earned placements, each with competitor evidence and one impact scale from "Very low" to "Very high".

**How it will work:**
- **Prompt gaps:** prompts where competitors are named and you are not.
- **Source gaps:** domains and pages that cite competitors but not you, ranked by how often AI uses them.
- **Actions:** a ranked list in the same three groups, each with the evidence behind it and a status (open, planned, done).

## 13. Export

**Today:** the Reports page has CSV and PDF buttons that are not connected to anything.

**How it will work:**

| Format | Contents |
|---|---|
| CSV | Raw answers, citations, mentions, prompts, metric snapshots |
| Excel (.xlsx) | The same data, one sheet per table |
| PDF | Monthly executive report: visibility, share of voice, trends, top sources, actions |
| JSON | Full data export for other tools |

A scheduled email with the PDF can follow once scheduling (§1) exists.

---

## What I need to start

1. Your Apify token, saved on the Platforms page.
2. An AI model API key for sentiment, brand detection and prompt clean-up.
3. One real client: brand, website, competitors' websites, 3–5 seed topics.
4. For §8: access to the client's Google Analytics and Search Console.
5. For §9: access to the client's server logs or CDN.
6. For §10: a DataForSEO account, or a decision to leave volume out for now.

## Suggested build order

1. Live test of collection, then interface scrapers for Gemini and Perplexity (§11).
2. Local-first cache (§3) and AI analysis (§4, §7).
3. Prompt library from real sources (§2).
4. Scheduling and snapshots (§1, §5).
5. Source analysis, gap analysis and actions (§6, §12).
6. Export (§13).
7. GA4 and Search Console (§8), crawler logs (§9), prompt volume (§10).

## Sources

- [Ahrefs Brand Radar methodology](https://ahrefs.com/blog/brand-radar-methodology/)
- [Semrush AI Visibility data source](https://www.semrush.com/kb/1607-ai-visibility-toolkit-data-source)
- [Surfer: scraped AI answers vs API results](https://surferseo.com/blog/llm-scraped-ai-answers-vs-api-results)
- [SparkToro: AI recommendations are inconsistent](https://sparktoro.com/blog/new-research-ais-are-highly-inconsistent-when-recommending-brands-or-products-marketers-should-take-care-when-tracking-ai-visibility/)
- [Otterly pricing](https://otterly.ai/pricing) and [KPI definitions](https://help.otterly.ai/brand-report-kpi-definition)
- [Peec: prompts](https://docs.peec.ai/setting-up-your-prompts.md), [sources](https://docs.peec.ai/understanding-sources.md), [actions](https://docs.peec.ai/actions.md), [sentiment](https://docs.peec.ai/metrics/brand-metrics/sentiment.md), [share of voice](https://docs.peec.ai/metrics/brand-metrics/share-of-voice.md), [crawl insights](https://docs.peec.ai/crawl-insights.md)
- [Profound Agent Analytics](https://www.tryprofound.com/features/agent-analytics), [Prompt Volumes](https://www.tryprofound.com/features/prompt-volumes), [Profound vs Scrunch](https://www.tryprofound.com/articles/profound-vs-scrunch)
- [DataForSEO SERP API](https://docs.dataforseo.com/v3/serp/google/organic/live/advanced/) and [AI Keyword Search Volume](https://docs.dataforseo.com/v3/ai_optimization/ai_keyword_data/keywords_search_volume/live/)
- [Passionfruit: tracking AI traffic in GA4](https://www.getpassionfruit.com/blog/track-ai-search-traffic-in-ga4-setup-guide-and-best-practices)
