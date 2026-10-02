# Memory: facts, findings and decisions

Durable knowledge for this project. Add to it when something is learned or decided; correct it when something turns out wrong. Each fact carries the date it was verified.

## 1. The user and the goal

- Business owner and SEO professional running client work (Growth Partner). Not a developer.
- Wants one of the best AI visibility trackers: reliable, smooth, usable by business owners, and cheap to run.
- Wants several data provider options, not one vendor. DataForSEO is the main source; Apify's free plan is the starting point; official APIs are optional.
- Wants research-based work: no guesses, no invented figures.
- First real client in the database: MC Mortgage Solutions (`mcmortgages.com.au`, Australia).

## 2. Decisions made

| Date | Decision |
|---|---|
| 2026-10-02 | Collection is automated through APIs; the manual copy-paste toolkit (`scripts/`) was removed. Manual paste stays as a per-engine option. |
| 2026-10-02 | Data source is selectable per engine: Apify, DataForSEO, official API, or manual. |
| 2026-10-02 | API keys are entered in the tool (Settings → Platforms) and stored encrypted; `.env.local` still works as a fallback. |
| 2026-10-02 | Prompts must come from real sources: search results, People Also Ask, related searches, Reddit, Quora, competitor FAQs. No generic templates. |
| 2026-10-02 | Local database first: reuse recent stored data before calling an API. Repeat samples are the exception. |
| 2026-10-02 | Sentiment and brand detection will be done by an AI model. |
| 2026-10-02 | Scheduling options: daily, weekly, monthly, custom. |
| 2026-10-02 | Exports: PDF, CSV, Excel, JSON. |
| 2026-10-02 | No ranking-position metric. |
| 2026-10-02 | Fresh visual identity (ink, ivory, champagne accent; Fraunces, Inter, JetBrains Mono), not one of the saved design systems. |
| 2026-10-02 | AI analysis uses Claude Haiku 4.5 (small model, per the cost rules); override with `ANALYSIS_MODEL`. |
| 2026-10-02 | Core prompts = `isCore` or commercial score ≥ 9; they get `coreSamples` samples per run. |
| 2026-10-02 | Dashboard follows the reference report's sections in the tool's own look (user's choice). |
| 2026-10-02 | AI Visibility Score = average of the measured engines' visibility (0–100), so one engine with more answers does not dominate. |
| 2026-10-02 | Opportunities are worked out on each page load from stored answers, not saved. They are grouped into 12 "plays" (kinds of action) across classes A, B, C, D; see `instructions.md` section 4. |
| 2026-10-02 | Opportunity score inputs: Reach, Gap, Confidence are measured; Winnability (0.2 to 0.8) and Effort days (2 to 8) are fixed per play in `src/lib/playbooks.ts` and are assumptions, so the score is labelled "estimate". The user's playbooks state no effort figures. Plan bands assume 20 working days per 30 days, taken in score order. |
| 2026-10-02 | A topic or engine is raised as a gap only when it is 10+ points below the project's own average and rests on 20+ answers. A tone action needs 5+ negative answers and 5%+ of mentions. |
| 2026-10-02 | Business type per project (`Project.businessType`: local, ecommerce, online) decides which playbook steps are shown. When unset it is guessed from the industry and marked "Not confirmed". |
| 2026-10-02 | Plan "ceiling" = headline visibility recounted as if every evidence answer behind the actions so far named the brand. A ceiling, not a forecast. |
| 2026-10-02 | Engine colours changed to a set that passes a colour-blind separation check in engine order: ChatGPT green, Claude orange, Gemini blue, Perplexity amber, AI Overviews violet, AI Mode red. Figures stay in text colour; the colour marks the engine. |
| 2026-10-02 | Forecast = straight line fitted through the like-for-like runs, carried four runs ahead; shaded range = one standard deviation of a new run around that line. Shown only from 4 runs, always labelled "estimate". |
| 2026-10-02 | Two kinds of engine figure, never mixed: engine cards and the score ring use answers over the chosen period; AI Pulse, the engine trend lines and the change chips use prompt × engine slots per run (named in any sample of the slot). |
| 2026-10-02 | The Next.js corner badge is switched off (`devIndicators: false`); real compile and runtime errors still show. |

## 3. Research findings (verified 2026-10-02)

**How pro tools collect.** Every major tool collects from the real consumer interface, not the API. Ahrefs: "free, publicly available web interfaces". Semrush: "captured from real requests and not via any APIs of LLMs". Profound: front-end browser capture. Otterly: real AI search interfaces. Peec uses a mix of UI and API channels.

**Why it matters.** Surfer study, 1,000 prompts and 13,779 answers: API and interface answers share only 21–32% of brands and 5–20% of cited pages. ChatGPT's API named 13.8 brands per answer; the interface named 7.9.

**Answers vary run to run.** SparkToro, 2,961 runs of 12 prompts: under a 1-in-100 chance of the same brand list twice. Visibility percentage over many runs is valid; ranking position is close to random.

**Refresh rates.** Otterly, Peec, Profound and Semrush prompt tracking: daily. Ahrefs: monthly, 90-day window.

**Prompt sources.** Ahrefs: People Also Ask plus its keyword database. Semrush: clickstream and keyword data. Profound: 130M+ conversations from opt-in panels. Peec builder defaults: 20% branded, intent split 25/50/25, 3–5 topics.

**Published formulas.** Visibility = mentions ÷ responses. Share of voice = brand mentions ÷ all tracked brand mentions. Otterly sentiment = (positive − negative) ÷ total × 100. Peec sentiment: 0–100, typically 65–85.

**Peec features worth matching.** Sources ("URLs AI models access") vs citations ("explicitly referenced"); source types (editorial, corporate, UGC, reference, own site); gap analysis; actions in three groups (site audit, owned, earned); crawler logs from Cloudflare, CloudFront, Vercel, WordPress, Akamai.

**Competitor pricing.** Otterly: $29 for 15 prompts, $189 for 100, $489 for 400, daily. Peec (third-party source): €85 for 50 prompts, €205 for 150. Profound: custom.

**Prompt volume.** Real panel data needs a commercial contract. DataForSEO's AI Keyword Search Volume is buyable but is modelled from People Also Ask statistics, so it is an estimate.

**AI traffic.** GA4 has an AI Assistant channel (since May 2026). Guides report 35–70% of AI visits arrive with no referrer. Whether the Search Console API exposes AI-specific data is unverified.

## 4. Reference tool (the user's benchmark)

A client report at `ai-visibility-89u.pages.dev`, opened with a private key that must not be written into files. It is the report a tool shares with a client; the operator side was not seen.

- 813 stored answers: 751 from DataForSEO, 62 from real browser capture with Claude in Chrome.
- Google AI Overviews and AI Mode measured on all 100 prompts. ChatGPT, Claude and Gemini on 10 prompts each, via DataForSEO's LLM API with small models.
- Measured about twice a month.
- 100 prompts per client: 60 from DataForSEO discovery, 12 People Also Ask, 3 Quora, 2 Reddit, 23 auto-generated. Each has category, commercial score 1–10, search volume, cost per click, intent.
- 185 opportunities scored `100 × Reach × Winnability × Gap × Confidence ÷ EffortDays`, in classes A, B, D, E, each with evidence keys.
- Local SEO layer: map pack position, listing check, reviews, link strength of 152 rival sites.
- 20 agents in four tiers, run by pasting prepared prompts into Claude by hand.
- Strengths to copy: measured/estimate labels, counts beside percentages, evidence keys, like-for-like trend, in-app change log.
- Weaknesses to beat: thin chat-engine samples; API answers; Gemini citations unreadable (99% Google redirect links); noisy competitor extraction; word-list sentiment that contradicts itself; no tracked competitors; scan visibility swinging 15.5% to 73.3% from changing prompt sets.

## 5. Providers and prices (list prices, read 2026-10-02)

| Item | Provider | Price |
|---|---|---|
| Google results page, queued | DataForSEO | $0.0006 |
| Google results page, live | DataForSEO | $0.002 |
| AI Overview on that page | DataForSEO | adds one base price |
| Expanded People Also Ask question | DataForSEO | $0.00015 |
| LLM answer, live | DataForSEO | $0.0006 + model charge |
| Google AI Overview | `apify/google-ai-overviews-scraper` | $0.003 |
| Google AI Mode | `scrape.badger/google-ai-mode-scraper` | $0.005 |
| ChatGPT interface | `scrape.badger/chatgpt-scraper` | $0.008 |
| ChatGPT, Gemini, Perplexity, AI Mode interface | official `apify/*` scrapers | $0.20 on the free plan, about $0.005 on a paid plan |
| Claude, Gemini, Perplexity (API-based) | `fayoussef/bulk-llm-runner` | $0.002 |
| Google results with People Also Ask | `apify/google-search-scraper` | $0.0045 per page |
| People Also Ask, expanded | `fetch_cat/google-people-also-ask-scraper` | $0.00115 per question |
| Reddit posts | `fatihtahta/reddit-scraper-search-fast` | $0.00149 per post |
| Quora questions | `fatihtahta/quora-scraper` | $0.00099 per question |
| Search with AI data | SerpApi | 250 free a month, then $0.025–$0.010 |
| Gemini with Google Search | Google | 5,000 free a month, then $14 per 1,000 |
| Web search in an answer | OpenAI, Anthropic | $10 per 1,000 searches plus tokens |
| Batch processing | OpenAI, Anthropic | 50% off |

- Apify's free plan gives $5 of credit a month.
- No interface scraper for Claude exists on Apify; Claude stays API-based.
- DataForSEO LLM prompts are limited to 500 characters.
- Perplexity's Sonar chat endpoint was retired on 2026-09-27; the Agent API (`POST https://api.perplexity.ai/v1/agent`) replaces it.
- Estimated running cost for one client, 100 prompts weekly: about $4.76 per run, about $20 a month. Three lines of that are token estimates.

**Unverified:** the output format of every community Actor; DataForSEO's price for AI Mode; the default DataForSEO model names for Claude and Gemini; every token-based cost.

## 6. The codebase

**Works (tested in the running app on 2026-10-02):**
- Home page, sign-in, sign-up, workspace list, briefing dashboard (dark and light), all project pages.
- Platforms page: per-engine data source and encrypted key entry (`ApiCredential`, AES-256-GCM).
- Schedule settings and the in-process scheduler; repeat sampling; monthly budget cap.
- Run Checks: session creation (skips placeholder prompts), "Run automated checks", early stop on missing keys or budget.
- Exports: answers, citations, mentions CSV and full JSON.
- Answer parsing for Apify, DataForSEO and Perplexity, tested against made-up responses only.

**Never tested with a real key:** every collection path and the AI analysis call.

**Key modules:**
- `src/lib/runs.ts`: session creation, `collectEntry`, `runSession`, snapshots, evidence keys, month spend.
- `src/lib/scheduler.ts` + `src/instrumentation.ts`: scheduler (only while the app runs).
- `src/lib/analysis.ts`: AI analysis of answers.
- `src/lib/collection/pricing.ts`: list prices and collection type per route.
- `src/lib/dashboard.ts`: everything the briefing shows, including the rule-written briefing and "Needs you".
- `src/lib/insights.ts`: pure functions for the engine board, score, prompt × engine grid, competitor table, sentiment split, citation ledger, opportunities and plan. Each row carries the Answers-page filter that opens its evidence.
- Answers page filters (query string): `status`, `platform`, `promptId`, `domain`, `url`, `named=yes|no`, `sentiment`, `competitorId`, `since` (days). Every clickable figure links here.
- `src/lib/playbooks.ts`: the steps for each play by business type, each tagged with the playbook it came from. Distilled on 2026-10-02 from the user's Claude Code skills (local-seo, ai-local-seo, local-link-building, local-citation-velocity, review-velocity-monitor, gbp-qa-optimize, gbp-post-scheduler, ecom-seo-sop, geo-citability, llm-citation, ai-overview-optimize, geo-brand-mentions, geo-platform-optimizer, geo-crawlers) and `~/Downloads/Google-ranking-factors/`. Re-read those if the user updates them.
- `src/lib/sources.ts`: refines a cited domain into review site, directory, marketplace, forum, video, social, reference, government, publisher or other, at read time. Add domains here when a client's sources show as "Other site".
- Answers page also filters by `category` and `cited=yes|no`.
- `src/lib/trend.ts`: like-for-like trend overall and per engine, and `buildForecast`.
- "Visibility by category" groups by `Prompt.category`; prompts without one show as "Uncategorised". The reference's "average position" column is deliberately not built (no ranking-position metric).
- Dashboard visuals: `BrandTrendChart` (you against competitors over time), `ScoreOrb` (score with one arc per engine), `PulseRadar` (latest run), `EngineTrendChart`, `TrajectoryChart` in `src/components/`. The orb and radar are plain SVG; only their sweep moves, and it stops for users who ask for reduced motion.

**Known gaps and defects:**
- All 10 prompts for MC Mortgage Solutions contain `[service]`; they are now skipped and flagged, but need replacing.
- Brand aliases "Mortgage Broker" and "home loan broker" are generic; the only competitor is a keyword.
- DataForSEO is called in live mode, not the cheaper queued mode.
- AI analysis is one call per answer, not batched.
- Older inner pages (prompts, citations, competitors, traffic) still use the previous card style.
- AI Traffic has no data source yet. Opportunity status (open / planned / done) is not tracked; the stored `Opportunity` and `Page` tables are unused.
- The user's browser has an extension that adds `bis_skin_checked` attributes to the page; Next.js reported this as a red "Issue" badge. It is not a fault in the tool.
- Provider table still holds legacy rows from an older design; the dashboard groups answers by `platform` so demo answers still count.

**Local data:** two users (the seeded demo account, credentials in `app/prisma/seed.ts`; and `1234@example.com`, the user's own account, created through sign-up on 2026-10-02). Both workspaces hold a copy of the sample project; `npm run db:sample -- <email>` rebuilds it for a given account. Projects: Acme demo (12 answers), Harbourline Plumbing (sample) (1,041 sample answers, rebuilt by `npm run db:sample`), MC Mortgage Solutions (120 queued checks), Temporary Project (empty, in the user's workspace). No stored API keys; the only API calls logged are the sample's invented ones. Backup before Milestone 1: `app/prisma/dev.db.pre-milestone1`; before the business-type field: `app/prisma/dev.db.pre-business-type`.

**Gaps in the user's playbooks (found 2026-10-02):** nothing on getting onto a third-party "best of" list, being cited by a regulator, AI Mode tactics, or which outside sites Claude relies on; the e-commerce playbook covers on-page content only (no marketplaces, reviews or outreach); no playbook states effort. The ranking factors document never mentions AI engines, and only two of its factors are marked "confirmed". Several playbook statistics are unsourced, so the tool shows the steps but not those statistics.

## 7. Long-form documents

| File | Contents |
|---|---|
| `docs/pro-tool-research.md` | How the commercial tools work, with sources |
| `docs/reference-tool-analysis.md` | Analysis of the benchmark report |
| `docs/requirements-and-findings.md` | The 13 requirements, each with findings |
| `docs/build-plan.md` | Earlier phased plan |
| `docs/final-blueprint.md` | Final recommendation, costs and design direction |
