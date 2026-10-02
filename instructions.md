# Instructions: how to build this tool

These are the working rules and the build plan. Evidence and prices behind them are in `memory.md`; the long-form reasoning is in `docs/final-blueprint.md`.

## 1. Product principles

1. **Measured, not guessed.** Label every figure "measured" or "estimate". Show the count beside every percentage (for example "41 / 44"). A dash means "not measured"; a zero means "measured, and absent".
2. **Real consumer interface first.** Collect each engine's answer from the interface real users see wherever a scraper exists. API answers are a fallback and must be labelled "API" on the answer and in reports.
3. **Percentages over many answers.** The valid metric is visibility percentage across repeated runs. Do not build or show a "ranking position" metric.
4. **Low-confidence flag.** Any figure built on fewer than 20 answers is marked "low confidence".
5. **Like-for-like trends.** A trend line uses only the prompt × engine slots measured in every run it shows. New prompts enter the trend after two runs.
6. **Evidence keys.** Every stored answer has a key of time, engine and prompt. Opportunities, insights and alerts carry the keys of the answers behind them.
7. **Provider-agnostic.** Each engine's data source is chosen per engine on the Platforms page. Adding a provider must not require changes outside `src/lib/collection/`.
8. **Plain language for owners.** Screens say what changed, why, and what to do next, in words a business owner understands.

## 2. Cost rules

1. Scheduled runs use DataForSEO's queued mode, not live mode.
2. Route each engine to the cheapest configured provider that returns real-interface data; show the estimated cost before a run starts.
3. One sample on every prompt; extra samples only on high-intent prompts.
4. Check the local database before any paid call. Reuse research data, audits and analysis results until they expire.
5. **Never serve repeat samples from the cache.** Each sample must be a real call.
6. Analyse each answer once, with a small model, through batch processing.
7. Enforce a monthly budget cap per project; stop the run at the cap and say so.
8. Record the cost of every paid call in a ledger.

Freshness windows for the local cache: prompt research 30 days; site audit 7 days; an AI answer for the same prompt, engine and country, the schedule interval; AI analysis of a stored answer, kept until the brand list changes.

## 3. Metric formulas

| Metric | Formula |
|---|---|
| Visibility | answers mentioning the brand ÷ successful answers × 100 |
| Citation rate | answers citing an owned domain ÷ successful answers × 100 |
| Share of voice | brand mentions ÷ all tracked brand mentions × 100 |
| Sentiment | (positive − negative) ÷ total mentions × 100, from −100 to +100 |
| Opportunity score | 100 × Reach × Winnability × Gap × Confidence ÷ EffortDays |

Failed checks are excluded from denominators and reported separately. "No AI Overview shown" is its own result, never counted as brand-absent. Search Console and GA4 traffic figures are never mixed into visibility percentages.

## 4. Build plan

Work in this order. Do not start a phase until the previous one passes its check.

| Phase | Build | Passes when |
|---|---|---|
| 1. Trustworthy data | Live test of every engine; answer log with evidence keys; measured/estimate labels; repeat sampling; AI analysis (brands, sentiment, recommended); resolve redirect-wrapped citation links; cost ledger; budget cap | One real answer with cited URLs is recorded per engine, and the Answers page shows AI-detected brands |
| 2. Prompt library | 15–100+ prompts per client from keyword data, People Also Ask, related searches, Reddit, Quora, competitor FAQs, Search Console; each with category, commercial score, volume, intent, branded/unbranded/competitor tag; user approves each | One seed topic yields 30+ candidates with sources, and approved ones appear in the library |
| 3. Automation | Daily / weekly / monthly / custom schedule; background queue; retries; fixed core prompt set; daily metric snapshots; real trend chart | A run starts without a button press and the chart shows a line after two runs |
| 4. Intelligence | Citation ledger (domains and pages, first/last seen); sources vs citations; source types; competitor table; opportunity engine with four classes; 0–30 / 30–60 / 60–90 day plan | Each opportunity opens the answers behind it |
| 5. Local SEO layer | Map pack position; listing accuracy; reviews; rival link strength | A local business sees its map pack rank per search term |
| 6. Agents | Content brief, schema, llms.txt, robots.txt, outreach and listing agents that run in the tool and report back; action inbox with approve / edit / dismiss | An agent run produces a draft in the inbox |
| 7. Client delivery | Revocable share link; PDF, CSV, Excel, JSON export; alerts; change log | A client opens the report without logging in |
| 8. Extras | GA4 and Search Console connection; AI crawler logs; estimated prompt volume | Traffic and crawler pages show data |

Opportunity classes: **A Profiles** (a directory or review site is cited: strengthen the profile if AI already names you beside it, claim it only if AI never does), **B Displaceable** (another site's page holds the citation: rival pages, forums and video, press, official sources), **C Coverage** (a gap in the client's own coverage: weak topic, weak engine, own site not cited, negative tone), **D Owned** (your page is cited but you are not named: make it quotable), **E Entity** (listing problems: fix them).

Recommendation rules (set by the user on 2026-10-02):
- Advice must be realistic for the evidence. Never tell a client to "claim a listing" on a site where AI already names them.
- One action per situation, listing the sites or pages it covers, not one near-identical action per site.
- Steps come from the user's own playbooks (`src/lib/playbooks.ts`) and name the playbook. Where the playbooks are silent, the step is tagged "General practice, not from your playbooks".
- Steps follow the client's business type (local service, online store, online or national), saved per project and editable on Pages & Opportunities.

Not to be built: ranking position; panel-based prompt volume (needs a commercial data contract).

## 5. Prompt library rules

- No generic templates. Every prompt records its source.
- Default mix: 20% branded, 80% unbranded; intent split 25% informational, 50% commercial, 25% transactional.
- An AI model removes duplicates and off-topic items and rewrites keyword-style lines as natural questions.
- Nothing enters scheduled runs until the user approves it.

## 6. Design direction

The user likes the reference report's look and wants this tool to be unique, more agentic, more elegant and still data-rich.

- Each screen opens with a short agent briefing: what changed, why, and the next action. Charts sit beneath as evidence.
- Agents are shown as a team at work: what is running, what was found, what awaits approval.
- Any number opens the answers behind it. Measured and estimated figures look different at a glance.
- Calm and dense: restrained palette, one accent colour, light and dark themes.
- Its own name, logo, type pairing and chart style.
- Two faces: an operator workspace and a simpler client report.

Design base and tool name are not yet chosen; see open decisions in `progress.md`.

## 7. Engineering rules

- Match the surrounding code style. `src/lib/` uses single quotes and no semicolons; `src/app/` routes and pages use double quotes and semicolons.
- Server components cannot hold event handlers; put interactive pieces in a `"use client"` component.
- Form posts redirect with status 303.
- Read credentials only through `getCredential()` in `src/lib/credentials.ts`. A key saved in the app overrides `.env.local`.
- Collection errors are thrown as `CollectionError` with a code; `not_configured` and `auth` stop a run.
- For Claude API code, load the `claude-api` skill first and follow it.
- After schema changes, restart the dev server so the new Prisma client loads.
- Remove test data you create. Do not leave failed checks or dummy keys in the database.
- Move files to the Trash instead of deleting them permanently.

## 8. How to work with the user

- The user is a business owner and SEO professional, not a developer. Explain in plain words; avoid code in replies unless asked.
- Give a plan and wait for confirmation before building features.
- Back claims with sources. Say plainly what is verified, what is an estimate and what is untested.
- State costs before anything that spends API credit.
