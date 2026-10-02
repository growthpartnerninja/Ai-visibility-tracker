# Build plan: taking the AI Visibility Tracker to pro level

Status: **plan only — nothing in the tool has been changed.** Work starts after you confirm the decisions in section 6.

Background research is in [pro-tool-research.md](pro-tool-research.md).

## 1. Goal

A tool a business owner can trust and use without help: it collects AI answers on a schedule, reports visibility as reliable percentages, shows which sources drive the answers, and tells the owner what to do next.

## 2. Phases

Each phase ends with a check you can see in the app. A phase does not start until the one before it passes.

### Phase 1 — Trustworthy data

| # | Work | Done when |
|---|---|---|
| 1.1 | Live test of every platform with your Apify token | One real answer with cited URLs is recorded per platform |
| 1.2 | Move Gemini and Perplexity to interface-scraping Actors; label Claude "API-based" in reports | Platforms page shows the collection type for each platform |
| 1.3 | Repeat sampling: each prompt runs N times per platform | A session shows N answers per prompt and platform |
| 1.4 | AI analysis of each answer: every brand named, sentiment per brand, recommended or not | Answers page shows detected brands, including competitors you did not list |
| 1.5 | Sample-size labels: any figure built on fewer than 20 answers is marked "low confidence" | Overview shows the label |
| 1.6 | Remove ranking position from the plan; keep visibility, share of voice, citation rate | — |

### Phase 2 — Prompt discovery (your new request)

Prompts are collected from real questions people ask, then cleaned up and approved by you.

| Source | How it is collected | Listed price (Apify free plan) |
|---|---|---|
| Google "People Also Ask" | `apify/google-search-scraper`, or `fetch_cat/google-people-also-ask-scraper` | $0.0045 per results page, or $0.00115 per question |
| Google related searches ("People also search for") | Same Actors as above | Included |
| Reddit | `fatihtahta/reddit-scraper-search-fast` | $0.00149 per post |
| Quora | `fatihtahta/quora-scraper` | $0.00099 per question |
| Google Search Console | The CSV import the tool already has | Free |
| DataForSEO (later) | SERP API returns `people_also_ask`, `related_searches` and `people_also_search` | $0.00015 extra per expanded question |

How it will work in the tool:

1. You enter seed topics for the business, for example "mortgage broker Brisbane" and "home loan refinance".
2. The tool collects questions from every source you tick.
3. An AI model removes duplicates and off-topic items, rewrites keyword-style lines into natural questions, and tags each with a topic, an intent and branded/unbranded.
4. You see the list with its source beside each prompt, and approve, edit or reject.
5. Approved prompts join the scheduled runs. The mix is balanced toward Peec's published default: 20% branded, and 25/50/25 informational/commercial/transactional.

Done when: for one seed topic the tool shows at least 30 candidate prompts with their sources, and approved ones appear in the prompt library.

### Phase 3 — Runs by itself

| # | Work | Done when |
|---|---|---|
| 3.1 | Scheduler and background queue (daily or weekly) | A run starts without anyone pressing a button |
| 3.2 | Automatic retries; failed checks stay out of the metrics | A forced failure is retried and excluded |
| 3.3 | Monthly spend cap per project | A run stops when the cap is reached and says so |
| 3.4 | Daily metric snapshots and a real trend chart | Chart shows a line after two runs |
| 3.5 | Hosted database and server (PostgreSQL) | The app runs with your computer off |

### Phase 4 — Useful to a business owner

| # | Work | Done when |
|---|---|---|
| 4.1 | Source report: sources read vs sources cited, classified by type | Citations page shows both, per domain and per URL |
| 4.2 | Gap report: sites that cite competitors but not you | List is ranked by how often each site is used |
| 4.3 | Action list in three groups: site fixes, owned content, earned placements | Pages & Opportunities shows ranked actions with evidence |
| 4.4 | Site audit: AI crawler access (GPTBot, ClaudeBot, PerplexityBot), llms.txt, schema on key pages | Audit page shows pass/fail per check |
| 4.5 | Working CSV export, monthly PDF report, email alert on a visibility drop | Buttons on the Reports page produce files |
| 4.6 | Guided setup for a new business | A new project reaches its first run in under ten minutes |

### Phase 5 — International and sellable (only if you plan to sell it)

- Several countries and languages per project.
- Separate workspaces per client, user roles, white-label reports.
- Plans with prompt limits, and billing.
- Crawler-log integration (WordPress, Cloudflare) and GA4 AI traffic.

## 3. Not included

- **Prompt-volume data.** The pro tools buy it from consumer panels; it cannot be built.
- **Ranking position.** Research shows it is close to random.

## 4. Running costs

- **Tracking:** about $1.20 per run for 25 prompts × 3 platforms × 3 samples at Apify free-plan list prices. Weekly ≈ $5.20 a month; daily ≈ $36 a month.
- **Prompt discovery:** a one-off of roughly $1–3 per business, depending on how many Reddit and Quora posts are pulled.
- **AI analysis:** one model call per answer. It needs an AI model API key. I will measure the real cost on the first run rather than estimate it.
- **Hosting (Phase 3.5):** a small server and database, typically a monthly fee; exact cost depends on the provider you choose.

All Actor prices are list prices. None has been confirmed by a live run yet, and the output format of the community Actors is unverified until Phase 1.1.

## 5. What I need from you

1. Your Apify token, saved on the Platforms page.
2. One real client to build against: brand name, website, real competitors, and 3–5 seed topics.
3. An AI model API key for the analysis step (Phase 1.4 and Phase 2).

## 6. Decisions to confirm

| # | Decision | My recommendation |
|---|---|---|
| 1 | Is the tool for your own clients, or a product to sell? | Build Phases 1–4 either way; decide on Phase 5 after |
| 2 | Run frequency and samples | Weekly, 3 samples per prompt, to stay near the free Apify credit |
| 3 | Which AI model key for analysis | Anthropic or OpenAI — whichever you already pay for |
| 4 | Monthly spend cap | Set one from day one, for example $10 |
| 5 | Hosting now or later | Later: finish Phases 1, 2 and 4 on your computer first, then host |
