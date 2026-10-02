# Progress

Update this file at the end of every working session. Newest entries at the top of the log.

Last updated: 2026-10-02

## Where things stand

Milestone 1 is built and tested in the running app: new design, home page, sign-in, a briefing dashboard, scheduling, sampling, budget cap, cost ledger, AI analysis, like-for-like trend and exports. The dashboard now carries the reference report's sections (score, engine board, prompt grid, opportunities, plan, competitors, sentiment, citation ledger), all from stored answers and tested on the sample project only. **No real answer has been collected yet**, because no provider key has been added. Everything that calls a provider has only been tested up to the point where the key is missing or rejected.

## Done

- [x] Diagnosed the original tool: it had no automated collection at all; nothing was being blocked.
- [x] Removed the manual Python toolkit (`scripts/`, moved to Trash).
- [x] Built the collection layer for Apify, DataForSEO and the official OpenAI, Anthropic, Google and Perplexity APIs.
- [x] Per-engine data source switch on Settings → Platforms.
- [x] API key entry in the tool, stored encrypted.
- [x] "Run automated checks" runner with progress, failure handling and early stop.
- [x] Fixed a button that would have crashed the check session screen, and form redirects.
- [x] Research: commercial tools, the benchmark report, provider prices.
- [x] Written plans: `docs/final-blueprint.md` and the four supporting documents.
- [x] Project files: `CLAUDE.md`, `instructions.md`, `memory.md`, `progress.md`.

### Milestone 1 (2026-10-02)
- [x] New visual identity: ink background, ivory text, champagne accent, Fraunces / Inter / JetBrains Mono; dark default, light theme toggle; works on small screens.
- [x] Home page rewritten: honest "available now" vs "in development" lists, example briefing clearly labelled as example.
- [x] Sign-in and sign-up pages rebuilt on a shared layout; sign-in returns to the page that sent you.
- [x] Briefing dashboard: rule-written briefing, "Needs you" list, four headline figures with counts and confidence labels, like-for-like trend chart, per-engine bars with data source and collection type, activity feed, monthly spend meter, most-cited sites, businesses AI names. Prints as a clean PDF report.
- [x] Scheduling: manual / daily / weekly / monthly / custom, start hour, in-process scheduler (`src/instrumentation.ts`, `src/lib/scheduler.ts`).
- [x] Repeat sampling: samples per prompt and extra samples for core prompts.
- [x] Monthly budget cap per project; collection stops at the cap.
- [x] Cost ledger (`ApiCallLog`) at provider list prices, with how complete each figure is.
- [x] AI analysis of every answer with Claude Haiku 4.5 when an Anthropic key is present; falls back to text matching and says so.
- [x] Redirect-wrapped citation links resolved before storing.
- [x] Prompts with unfilled slots such as `[service]` are skipped and flagged.
- [x] Fixed: recommended/negative detection (whole words only), metrics now treat "no AI Overview" as no-answer, MetricSnapshot written after every run.
- [x] Exports: answers, citations, mentions (CSV) and full data (JSON), each with evidence keys. Fake report rows removed from the Reports page.

### Reference-style dashboard and clean-up (2026-10-02)
- [x] Removed the red "Issue" badge (caused by a browser extension, not the tool) and two real warnings (scroll setting, `middleware` renamed to `proxy`).
- [x] Removed dead code: three unused components (moved to Trash), `skipCheckEntry`, unused variables. Lint and type check are clean.
- [x] Briefing dashboard: AI Visibility Score, engine board with high-intent counts, prompt × engine grid, top actions, 90-day plan with ceiling, competitor table, sentiment split, citation ledger with first/last seen, "Not measured yet" strip.
- [x] Pages & Opportunities rebuilt: classes A, B, D scored with the stated formula; every row opens its answers. Covers the Phase 4 pass check on sample data.
- [x] AI Answers rebuilt: working engine and status filters (the old dropdown did nothing), evidence filters, evidence key on every answer.
- [x] Fixed: runs that collected answers no longer show a red cross for a few failed checks; the demo project no longer says "key missing"; unmeasured figures show a dash; small-screen header.

### Dashboard visuals from the user's reference screenshots (2026-10-02)
- [x] Score ring in the briefing: score in the middle, one arc per engine filled to that engine's visibility, slow sweep.
- [x] Engine cards: percentage, bar, named / high-intent / citation counts, change since the previous run, data source; citation distribution bar beneath.
- [x] "Each engine over time": one line per engine, like-for-like, with hover details and click-to-hide.
- [x] AI Pulse radar for the latest run, and "Where visibility is heading" with a labelled projection.
- [x] Counts strip (answers read, citations, prompts tracked, prompts where named, sites cited, runs compared).
- [x] "AI visibility over time": you against tracked competitors, run by run, with All / 90 days / 30 days.
- [x] "Visibility by category": animated bars per prompt category, each opening its answers (Answers page gained a `category` filter).

### Realistic actions from the user's playbooks (2026-10-02)
- [x] "What to do next" rebuilt: one action per situation, evidence-aware (strengthen a profile where AI already names the client; claim only where it never does), with steps from the user's playbooks and the playbook named on each step.
- [x] New coverage actions: weak topic, weak engine, own site not cited, negative tone.
- [x] Business type per project (local service, online store, online or national) chooses the steps; saved on Pages & Opportunities. Database backed up first to `app/prisma/dev.db.pre-business-type`.
- [x] Finer source types (review site, directory, marketplace, forum, video, government and so on).

## Next up

- [ ] Confirm the business type for MC Mortgage Solutions (guessed "online or national" from "financial"; a mortgage broker is probably local).
- [ ] Add a client's unrecognised cited sites to `src/lib/sources.ts` after its first real run.

- [ ] Give MC Mortgage Solutions' prompts a category (all 10 are uncategorised), so "Visibility by category" shows its services.

Needs keys and a client (see "Blocked on the user"):
- [ ] Live test: one real check per engine through Apify; confirm each Actor's output is parsed correctly.
- [ ] Live test through DataForSEO; confirm model names and the AI Mode price.
- [ ] Live test of AI analysis; measure real cost per answer.
- [ ] Fix the MC Mortgage Solutions data: real prompts, real aliases, real competitors.

Can be built without keys:
- [ ] Phase 2: prompt discovery (People Also Ask, related searches, Reddit, Quora, competitor FAQs) with approval queue; prompt fields `source`, `category`, `commercialScore`, `searchVolume`, `isCore` already exist.
- [ ] Phase 4 remainder: full citation ledger page (domains and pages), opportunity status (open / planned / done), class E once listing data exists.
- [ ] Switch scheduled DataForSEO calls to queued mode ($0.0006 instead of $0.002); currently live mode.
- [ ] Batch the AI analysis for the 50% discount; currently one call per answer.
- [ ] Move Gemini and Perplexity to interface-scraping Actors once their output is confirmed.
- [ ] Restyle the remaining inner pages (prompts, citations, competitors, traffic) to the new layout; they work but use the older card style.

## Later phases

- [ ] Phase 2: research-based prompt library.
- [ ] Phase 3: scheduling, snapshots, trend chart.
- [ ] Phase 4: citation ledger, competitor table, opportunity engine.
- [ ] Phase 5: local SEO layer.
- [ ] Phase 6: agents and action inbox.
- [ ] Phase 7: share link, exports, alerts, change log.
- [ ] Phase 8: GA4, Search Console, crawler logs, estimated prompt volume.
- [ ] Design: mock-ups, then apply the new look.

Details and pass checks for each phase are in `instructions.md`.

## Blocked on the user

| # | Needed | Blocks |
|---|---|---|
| 1 | Apify token saved on the Platforms page | Phase 1 live test |
| 2 | DataForSEO login and password | DataForSEO test, prompt discovery |
| 3 | One AI model key (Anthropic or OpenAI) | AI analysis, prompt clean-up, agents |
| 4 | A real client: brand, website, competitors, 3–5 seed topics | Phases 1 and 2 |
| 5 | Go-ahead to start Phase 1 | All building |

## Open decisions

| # | Question | Recommendation |
|---|---|---|
| 1 | Design base: "AEO GEO Services", "Design System", or a fresh identity? | Built with a fresh identity in Milestone 1; can still switch if the user prefers a saved system |
| 2 | Name for the tool | Propose three once the design base is chosen |
| 3 | For own clients only, or a product to sell? | Build Phases 1–7 either way; decide on billing and multi-country after |
| 4 | Run frequency and samples | Weekly, 3 samples on high-intent prompts |
| 5 | Monthly budget cap per client | Set one from day one, for example $10 |
| 6 | Hosting now or later | Later; finish Phases 1, 2 and 4 on the local machine first |
| 7 | Prompt volume data | Use DataForSEO's estimate, labelled; revisit panel data later |

## Session log

### 2026-10-02 (Realistic actions)
- User pointed out that "claim your listing on Yelp" was wrong when AI already names the business beside Yelp, and asked for actions based on his local SEO, e-commerce and Google ranking factors material, correct for every future client.
- Three read-only agents distilled those sources; built the items under "Realistic actions". Sample project now gives 6 actions instead of 9 near-duplicates.
- Tested: all 11 evidence figures open exactly that many answers; switching the sample to "Online store" swaps the steps to the e-commerce playbook, then switched back to local; the other projects load.
- The dev server stopped during the session; start the "ai-visibility" preview again before viewing.

### 2026-10-02 (Dashboard visuals)
- User sent four screenshots of the reference dashboard's top section and asked for better versions. Built the items under "Dashboard visuals".
- Left out on purpose: the reference's "Competitor share: estimate" tile (share of voice is already measured here) and its "Building" status word (no defined rule behind it).
- Tested on the sample project in dark, light and 390px widths; hover and hide-a-line work; the empty project shows dashes and no animation; no console errors. Printing to PDF still untested.

### 2026-10-02 (Reference-style dashboard)
- User asked to remove "the issue" and give the dashboard the reference report has. Confirmed scope by question: full reference set, in the tool's own look.
- Built the items under "Reference-style dashboard and clean-up". New module `src/lib/insights.ts`; no schema change, no paid call, no data written.
- Tested in a clean browser on the sample project: all 13 project pages return 200 with no console errors; six kinds of evidence link each open exactly the number of answers shown on the figure; dark, light and 390px-wide layouts; the empty MC Mortgage Solutions project shows dashes throughout.
- Not tested: printing to PDF with the new sections; any real (non-sample) data.

### 2026-10-02 (Sample project)
- Added `app/prisma/seed-sample.ts` and `npm run db:sample`: builds "Harbourline Plumbing (sample)", an invented plumbing business in Brisbane with 3 competitors, 18 prompts from mixed sources, 6 weekly runs on all 6 engines, 1,041 analysed answers, citations, no-AI-Overview results, a few failures and a cost ledger. Marked as demo, so the scheduler never runs it. Re-running rebuilds it.
- Dashboard no longer asks a demo project to add API keys.
- Database backed up first to `app/prisma/dev.db.pre-sample`.
- Found an account `1234@example.com` with "Temporary Workspace / Temporary Project", created 14:19 UTC today through sign-up while the user had the browser pane open. Left untouched.

### 2026-10-02 (Milestone 1)
- Built the milestone listed under "Done". Database backed up first to `app/prisma/dev.db.pre-milestone1`.
- Tested in the browser: home, sign-in, workspace, briefing (both projects, dark and light), schedule save, scheduler tick (skipped safely on placeholder prompts, spent nothing), run flow (stops at the missing key), exports, all 13 project pages return without errors.
- Test data removed afterwards: test schedule reverted to manual, test session deleted. No API key stored, no paid call made.
- Design base: went with a fresh identity, as recommended; the user can still ask for one of the saved design systems.

### 2026-10-02
- Analysed the tool and found the cause: no automated collection existed.
- Removed `scripts/`; built multi-provider collection, the Platforms page and encrypted key entry.
- Tested the app flow end to end without real keys; a fake token was correctly rejected by Apify.
- Researched Profound, Peec, Otterly, Ahrefs and Semrush from their own documentation.
- Analysed the benchmark client report and its data.
- Read provider pricing pages and worked out a cost model: about $20 a month per client for 100 prompts weekly.
- Wrote the research, plan and blueprint documents, then these four project files.
- Nothing has been built beyond collection and key storage. No paid API call has been made.
