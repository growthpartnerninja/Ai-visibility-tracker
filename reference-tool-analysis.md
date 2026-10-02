# Reference tool analysis: the "AI Visibility Tracker" live report

Date: 2 October 2026. Tool examined: the live report at `ai-visibility-89u.pages.dev` (access key omitted here). Both links you sent open the same tool.

**How this was established:** I opened the report, read the data file it loads, its built-in change log, and its screens. Everything below comes from those, with the field name or screen text quoted. Where I infer something the tool does not state outright, it is marked **(inferred)**.

## 1. What it is

A client-facing AI visibility report for one local business (a water damage restoration franchise in Nassau County, NY), headed "Live Report … auto-updated weekly". It is a custom-built tool, not Profound, Peec or Otterly.

It combines three things the commercial tools keep separate:

1. AI visibility tracking across six engines.
2. Local SEO data: Google map pack position, business listing details, reviews, link strength of rival sites.
3. A ranked list of actions with evidence, plus AI "agents" that draft the work.

## 2. How it is built

| Part | What I found | Evidence |
|---|---|---|
| Front end | One web page (about 1.7 MB) with all code inline, charts drawn with Chart.js | Page source: one external script, 20 inline scripts |
| Hosting | Cloudflare Pages | `pages.dev` address, `server: cloudflare` |
| Data | One JSON file per account (about 4.9 MB) fetched from `/api/data`; a `/api/save` route also exists | Network log and page source |
| Sharing | A read-only client view opened by a key in the link | `_clientView: true` |
| Back-end processing | Python scripts compute the derived tables | `opportunity_enrich.py --jobs/--merge` named in the data |
| Database | None visible; the whole account is one JSON document | Data file shape |

There is no conventional database or login system behind the client view. It is a static page plus one data file, which is why it is cheap to host.

## 3. Where its data comes from

The tool labels every figure "measured" or "estimate", and records the source on every answer. Counts from its answer log (813 answers):

| Engine | Source | Answers |
|---|---|---|
| Google AI Mode | DataForSEO | 340 |
| Google AI Overviews | DataForSEO | 340 |
| Google AI Overviews | Real browser capture | 44 |
| Google AI Mode | Real browser capture | 18 |
| ChatGPT | DataForSEO LLM API | 24 |
| Claude | DataForSEO LLM API | 23 |
| Gemini | DataForSEO LLM API | 23 |
| Perplexity | DataForSEO LLM API | 1 |

- **Google engines** are measured for all 100 prompts, through DataForSEO's search results API. The latest scan note reads: "100 prompts x 2 surface(s) = 200 Google events. Nothing carried forward, nothing estimated."
- **Browser capture** was done with Claude in Chrome (`capturedVia: "claude-in-chrome"`), for a smaller set.
- **ChatGPT, Claude and Gemini** are measured on only 10 prompts each, through DataForSEO's LLM API. The models that answered were `gpt-4o-mini`, `claude-haiku-4-5`, `gemini-2.0-flash`, `gemini-2.5-flash-lite` and `sonar`. These are API answers, not the consumer apps.
- **Frequency:** the change log says measurement "runs through a paid data provider twice a month". Measured scans are dated 11 Jul, 12 Jul, 19 Aug, 1 Sep, 15 Sep and 1 Oct.
- **History:** its first weekly scans were estimates (`enginesOk: 0`). On 19 August it "switched to a paid search data source", because of "blocked-request failures that were losing days of data".

### Supporting data it buys

| Data | Fields in the file | Likely source |
|---|---|---|
| Search volume and cost per click per prompt | `searchVol`, `cpc`, `competition`, city/state/national scope; "measured by Google Ads" | DataForSEO keyword data **(inferred)** |
| AI search volume | `aiVol` | DataForSEO AI keyword data **(inferred)** |
| Map pack position | `yourRank`, `packSize`, rating, reviews per search term | DataForSEO Google Maps results **(inferred)** |
| Business listing | title, address, phone, rating, votes, hours | DataForSEO business data **(inferred)** |
| Rival link strength | `rank`, `referringDomains`, `backlinks` for 152 domains | DataForSEO backlinks **(inferred)** |
| Page comparison | "deterministic page diff (on_page/instant_pages)" | DataForSEO On-Page API (named in the data) |

## 4. Its prompt library

100 prompts per client. Source counts from the data:

| Source tag | Prompts |
|---|---|
| `dfs_discovery` (DataForSEO keyword and "People also ask" discovery) | 60 |
| `auto` | 23 |
| `PAA` | 12 |
| `Quora` | 3 |
| `Reddit` | 2 |

The change log explains the move: "Tracking 100 real searches per client, not 40 invented ones … pulled from Google's own keyword data, the 'People also ask' questions on live results pages, and the searches your competitors already rank for."

Each prompt carries: category (Emergency, Local Discovery, General, Insurance, Pricing and others), a commercial score from 1 to 10, the keyword behind it, monthly searches, cost per click, an intent label with a probability, and a quadrant (Defend, Harvest, Prune). An "Intent Scorer" agent "drops the bottom 20%".

## 5. Its metrics

- **Visibility by engine:** mentions ÷ prompts measured, shown with the counts (for example "41 / 44"). The headline board uses only high-intent prompts (`commercialScore >= 9`, 44 prompts) and defines visible as "named in the answer OR own domain cited".
- **AI Visibility Score:** 39, from the measured Google answers.
- **Trend line:** drawn only on the prompt × engine slots measured in every capture (32 slots), "so the curve shows visibility change, not sampling change".
- **Citations:** a ledger of 716 cited domains with first seen, last seen, engines, and the exact pages.
- **Sentiment:** scored by a word list, not an AI model. The data says: "Lexicon-scored, not an LLM judgement."
- **Forecast:** no predicted score. It shows a "ceiling": today's visibility recomputed as if specific open slots were won.

## 6. Its opportunity engine

This is its strongest part. 185 opportunities, each scored by a stated formula:

`100 × Reach × Winnability × Gap × Confidence ÷ EffortDays`

| Class | Meaning | Action | Count |
|---|---|---|---|
| A — Claimable | A directory holds the citation | Get listed on it | 8 |
| B — Displaceable | A rival's page holds it | Out-content that page | 149 |
| D — Owned | Your page is cited but you are not named | Make the page quotable | 26 |
| E — Entity | Listing problems | Fix phone/address, optimise map pack | 2 |

Every opportunity links back to the exact answers that produced it ("evidence keys"), and carries monthly searches and the advertising value of that demand. They are then sequenced into 0–30, 30–60 and 60–90 day bands.

## 7. Its agents

The "Agent Operations Center" lists "20 agents across 4 tiers". The screen states: "Each 'Run' button generates a Claude prompt you paste into Cowork chat to actually execute it." So the agents are prepared prompts run by a person in Claude, not an automated back end.

- **Measurement:** Prompt Miner (People Also Ask, Reddit, Quora), Intent Scorer, and one scanner per engine driven through Claude in Chrome.
- **Diagnostic:** Citation Forensics, Absence Analyst, Competitor Watcher, Position & Sentiment, Engine Bias Mapper, Confidence Auditor, Algorithm Sentinel, Entity Graph Analyst.
- **Action:** Content Brief Generator, Schema Synthesizer, llms.txt Maintainer, Internal Linker, Outreach Drafter, GBP Optimizer.
- **Strategy:** Trend Forecaster, Score Forecaster, What-If Simulator, Narrative Briefer.

Their output lands in an "Action Inbox": a content brief, schema markup, an llms.txt file, a robots.txt change, and a listings task.

## 8. Weaknesses I found in it

These are visible in its own data.

1. **Thin samples outside Google.** ChatGPT, Claude and Gemini rest on 10 prompts and one run each, so "80%" means 8 of 10 answers.
2. **API answers for the chat engines.** They come from small API models, not the consumer apps. The Surfer study found API and interface answers share only 21–32% of brands.
3. **Gemini citations cannot be read.** 99% arrive as Google redirect links, so the tool cannot tell whether the client's site was cited.
4. **Brand extraction is noisy.** Its competitor list includes "ny call directions websiteservices" and headings such as "Mold Growth Timeline". It dropped 281 generic mentions and flagged one whole capture as a "presumed blind extractor".
5. **Sentiment panel contradicts itself.** One line reads "69% positive · 30% neutral · 0% negative"; the chart beneath reads "Negative 80%".
6. **No tracked competitors in share of voice.** The panel says "No competitors tracked yet" and shows the brand at #1 of 1.
7. **Runs are not comparable.** Scan visibility swings from 15.5% to 73.3% because each scan measured a different set of slots; the tool flags this itself.
8. **Reddit is treated as a directory to "get listed" on**, and the example page is an unrelated thread from another city.
9. **Twice-monthly measurement**, against daily for the commercial tools.

## 9. Your tool compared with it

| Capability | Reference tool | Your tool today |
|---|---|---|
| Collection proven with real data | 813 real answers | None yet |
| Google AI Overviews and AI Mode | DataForSEO, all prompts | Built for Apify and DataForSEO; untested |
| Chat engines | DataForSEO LLM API, 10 prompts | Built; untested |
| Schedule | Twice a month | Manual button |
| Prompt library | 100, research-based, with demand data | 10 generic templates |
| Measured vs estimate labels | Everywhere | None |
| Citation ledger with pages | Yes | Citations stored, basic report |
| Opportunity scoring with evidence | Yes, stated formula | Empty page |
| Local SEO data (map pack, listing, reviews, links) | Yes | None |
| Agents that draft content, schema, llms.txt | Yes, run by hand in Claude | None |
| Sentiment | Word list | Word list (faulty) |
| Database | One JSON file | Proper relational database |
| Logins, multiple users, encrypted keys | Key in a link | Yes |
| Client share link | Yes | No |

Your tool's foundation is sounder: a real database, logins and encrypted keys. Its gap is everything built on top of the data.

## 10. What you need to build a tool like this

**Accounts and data**
1. A DataForSEO account. It is the single paid source behind almost everything in the reference tool: AI Overviews, AI Mode, the LLM answers, search volume, map pack, listing data, link strength and page comparison. Your tool already has a DataForSEO connection for the answer collection, not yet tested.
2. An AI model key for analysis and for the agent drafts.
3. Hosting, if clients are to open a live link.

**Features, in build order**
1. Live-tested collection with a "measured / estimate" label on every figure.
2. Research-based prompt library of 100 prompts with category, commercial score, search volume and intent.
3. An append-only answer log where every answer keeps its source, time, engine and prompt, so every later number can point back to evidence.
4. Citation ledger: domains and exact pages, first and last seen, per engine.
5. Opportunity engine with the four classes and a stated scoring formula.
6. Local SEO layer: map pack position, listing accuracy check, reviews.
7. Like-for-like trend line, drawn only on slots measured in every scan.
8. Action inbox with drafted outputs: content brief, schema, llms.txt, robots.txt.
9. Client share link and a change log.

**Where to do better than it**
- Collect the chat engines from the real interface, on all prompts, with repeat samples.
- Score sentiment and detect brands with an AI model.
- Run on a real schedule, not by hand.
- Track named competitors so share of voice means something.
