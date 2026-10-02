# AI visibility trackers: how the pro tools work, and what this tool needs

Researched 2 October 2026 from the vendors' own documentation and pricing pages, plus two independent studies. Each claim is marked with its source. Items I could only confirm through third-party reviews are marked **(third-party)**.

## 1. What the pro tools actually do

### Collection method

| Tool | How answers are collected | Refresh | Source |
|---|---|---|---|
| Ahrefs Brand Radar | "free, publicly available web interfaces" of each platform, not APIs | Monthly for ChatGPT, Perplexity, Gemini, Copilot; 90-day reporting window | [Ahrefs methodology](https://ahrefs.com/blog/brand-radar-methodology/) |
| Semrush AI Visibility | "captured from real requests and not via any APIs of LLMs" | Tracked prompts daily; brand reports weekly | [Semrush KB 1607](https://www.semrush.com/kb/1607-ai-visibility-toolkit-data-source) |
| Profound | Front-end browser capture, not model APIs | Daily | [Profound](https://www.tryprofound.com/articles/profound-vs-scrunch) |
| Otterly | Real AI search interfaces | Daily on every plan | [Otterly pricing](https://otterly.ai/pricing) |
| Peec AI | Mix of UI and API "channels" (e.g. "ChatGPT UI, Perplexity API") | Daily, "regular 24-hour cycle" | [Peec docs](https://docs.peec.ai/setting-up-your-prompts.md) |

Every major tool collects from the consumer interface. The reason is measurable: a Surfer study of 1,000 prompts and 13,779 answers found that API answers and interface answers name the same brands only 21–32% of the time, and cite the same pages only 5–20% of the time. ChatGPT's API named 13.8 brands per answer against 7.9 in the real interface. ([Surfer study](https://surferseo.com/blog/llm-scraped-ai-answers-vs-api-results))

### Where prompts come from

- **Ahrefs:** Google "People Also Ask" plus its keyword database; about 14.5 million prompts a month per chatbot.
- **Semrush:** "AI search clickstream data and Google's keyword dataset"; over 317 million prompts.
- **Profound:** 130 million+ real conversations licensed from opt-in consumer panels, used to estimate prompt volume.
- **Peec:** a guided builder. Defaults are 20% branded / 80% unbranded prompts and a 25/50/25 informational/commercial/transactional split, grouped into 3–5 topics.

### Metrics and their formulas

| Metric | Formula | Source |
|---|---|---|
| Visibility / brand coverage | responses mentioning the brand ÷ total responses × 100 | [Peec](https://docs.peec.ai/metrics/brand-metrics/visibility.md), [Otterly](https://help.otterly.ai/brand-report-kpi-definition) |
| Share of voice | your brand mentions ÷ all tracked brand mentions × 100 | [Peec](https://docs.peec.ai/metrics/brand-metrics/share-of-voice.md), Otterly |
| Domain coverage | prompts citing your domain ÷ all prompts | Otterly |
| Sentiment | Otterly: (positive − negative) ÷ total mentions × 100, from −100 to +100. Peec: 0–100, typical range 65–85 | Otterly, [Peec](https://docs.peec.ai/metrics/brand-metrics/sentiment.md) |
| Average position | sum of mention positions ÷ prompts where the brand appeared | Otterly |

Position is offered by Peec, Otterly and Ahrefs, but the SparkToro study (2,961 runs of 12 prompts) found list order close to random and calls position tracking unreliable. Visibility percentage over many runs is the metric it endorses. ([SparkToro](https://sparktoro.com/blog/new-research-ais-are-highly-inconsistent-when-recommending-brands-or-products-marketers-should-take-care-when-tracking-ai-visibility/))

### Features beyond the basic metrics

- **Sources vs citations (Peec).** Sources are "the URLs AI models access while generating a response"; citations are those "explicitly referenced in the final answer". Both are tracked per domain and per URL.
- **Source types (Peec).** Each source is classed as editorial, corporate, UGC, reference, or your own site; YouTube, Reddit and LinkedIn are tracked separately.
- **Gap analysis (Peec).** "Sources where your competitors appear, but your brand does not", ranked by a gap score.
- **Query fan-out (Peec).** The searches the model ran to build the answer are stored per chat.
- **Actions (Peec).** A ranked to-do list in three groups — site audit, owned content, earned placements — each with competitor evidence.
- **Objections (Peec).** Asks each model "why someone might not choose your brand, repeatedly, then groups the answers by meaning".
- **Crawler logs (Peec, Profound, Otterly).** Integrations with Cloudflare, CloudFront, Vercel, WordPress and others show which AI bots visit which pages and their error rate. Profound also attributes human visits arriving from AI.
- **GEO audit (Otterly).** Checks whether your pages are crawlable and citable; 1,000–10,000 URL audits a month by plan.
- **Reporting.** Looker Studio connector, exports, API and MCP access (Otterly Standard and up; Peec).

### What they charge

| Tool | Entry plan | What you get |
|---|---|---|
| Otterly Lite | $29/month | 15 prompts, 4 platforms, daily |
| Otterly Standard | $189/month | 100 prompts, daily, API, Looker Studio |
| Peec Starter **(third-party)** | €85/month | 50 prompts, 3 platforms, daily |
| Profound | Custom | Custom prompt count, up to 9 platforms, daily |

## 2. This tool compared

| Capability | Pro standard | This tool today |
|---|---|---|
| Collection from the real interface | All five tools | ChatGPT, AI Overviews, AI Mode via Apify scrapers. **Claude, Gemini and Perplexity default to an API-based Actor**, which the Surfer study shows gives different brands and sources |
| Live collection proven | — | Not yet; no real key has been used |
| Schedule | Daily | Manual button only |
| Samples per prompt | Daily repeats build up the sample | One |
| Prompt set | 15–100+, mixed intent, grouped by topic | 10 templates with `[service]` unfilled; one "Default" group |
| Visibility, share of voice, citation rate | Yes | Formulas match Peec and Otterly; no data yet |
| Sentiment | Scored per mention | Keyword list that mislabels mentions |
| Brand detection | Entity detection of all brands | Exact text match of names you typed in |
| Sources vs citations, fan-out queries | Peec | Citations only |
| Source type classification | Peec: 5 types | 5 types from a short hard-coded domain list |
| Gap analysis, Actions | Peec, Otterly | Empty placeholder pages |
| Trends over time | Yes | Placeholder chart; snapshot table never written |
| Countries | 50+ (Otterly), 117 databases (Semrush) | One country per project |
| Crawler logs, AI referral traffic | Peec, Profound, Otterly | None |
| Site audit for AI crawlability | Otterly, Peec, Semrush | None |
| Prompt volume data | Profound, Semrush, Ahrefs | None; needs licensed panel data |
| Exports, API, client reports | Yes | Reports page has CSV and PDF buttons, but they are not connected to anything |

## 3. What to build, in order

1. **Prove live collection and switch every platform to interface scraping.** Run one real check per platform, then move Gemini and Perplexity to interface-scraping Actors. Claude has no such Actor on Apify, so it stays API-based and should be labelled that way in reports.
2. **Scheduling and sampling.** A daily or weekly job that runs every active prompt N times per platform and writes a metric snapshot per day. This is what makes the trend chart and every percentage meaningful.
3. **AI-model analysis of each answer.** One model call per answer returning: all brands named, order, sentiment per brand, whether it was recommended. Replaces text matching and the keyword sentiment list, and discovers competitors you did not list.
4. **Prompt builder.** Topics, intent mix and branded/unbranded split following Peec's defaults; prompts generated from Search Console queries and "People Also Ask".
5. **Source intelligence.** Store sources and citations separately, classify source types, and build the gap report (domains citing competitors but not you).
6. **Actions page.** Turn the gap report into a ranked list: site fixes, owned content, earned placements.
7. **Site audit.** Check robots.txt rules for GPTBot, ClaudeBot and PerplexityBot, llms.txt, and schema on your key pages.
8. **Crawler logs and AI referral traffic.** A WordPress or Cloudflare log integration and GA4's AI channel.
9. **Client reporting.** PDF/CSV export and a scheduled email.

Prompt-volume data is the one pro feature that cannot be built without buying panel or clickstream data.

## 4. Cost check for step 2

At Apify free-plan list prices (AI Overviews $0.003, AI Mode $0.005, ChatGPT $0.008 per check), 25 prompts × 3 platforms × 3 samples costs about $1.20 per run. Weekly runs come to about $5.20 a month, right at the free plan's $5 credit. Daily runs would be about $36 a month. These are list prices; no live run has confirmed them.

## 5. Lower-confidence items

- Peec's prices and Otterly sending each prompt "twice each for statistical reliability" come from third-party reviews, not vendor pages.
- Claims that Reddit, Wikipedia and YouTube dominate AI citations come from PR-agency studies I did not verify; treat them as directional.
- Peec does not publish which model scores sentiment or how brands are detected.
