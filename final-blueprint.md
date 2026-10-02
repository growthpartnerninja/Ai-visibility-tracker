# Final blueprint: a pro, economical AI visibility tracker

Date: 2 October 2026. Status: **recommendation; nothing in the tool has been changed.**

Correction to my earlier analysis: the link you sent is the **client report** produced by the reference tool, not the tool itself. What I verified is the report and the data behind it; the operator side of that tool was not visible to me. The detailed evidence is in [reference-tool-analysis.md](reference-tool-analysis.md).

Prices below were read from each provider's pricing page on 2 October 2026. Token-based costs are marked as estimates and will be measured on the first real run.

## 1. How the reference tool works, in short

1. A library of 100 research-based prompts per client, each with category, commercial score, search volume and cost per click.
2. Twice a month, all prompts are sent to Google AI Overviews and AI Mode through DataForSEO. ChatGPT, Claude and Gemini are checked on 10 prompts each through DataForSEO's LLM API.
3. Every answer is saved in a log with its source, time, engine, prompt, cited pages and brands named.
4. Scripts turn that log into a citation ledger, competitor table, trend line and a scored opportunity list.
5. Prepared AI "agents" draft the fixes: content brief, schema, llms.txt, listing tasks.
6. The client opens a read-only live report through a private link.

## 2. Its weaknesses, turned into your strengths

| Weakness in the reference tool | What your tool will do instead |
|---|---|
| Chat engines measured on 10 prompts, once | Every engine measured on every prompt; repeat samples on the high-intent prompts |
| Chat engines answered by small API models | Real consumer interface wherever a scraper exists; anything API-based is labelled "API" |
| Gemini citations unreadable (99% are Google redirect links) | Resolve each redirect to its final address before storing, so the cited site is known |
| Competitor list polluted with page fragments and headings | An AI model extracts brand names and checks each against the business category before it counts |
| Sentiment from a word list; panel contradicts itself | AI-scored sentiment per brand, one stored result per answer, one formula everywhere |
| Share of voice shows "No competitors tracked yet" | Competitors required at setup, and new ones are suggested from the answers |
| Scans not comparable; visibility swings 15% to 73% | A fixed core prompt set measured every run; new prompts enter the trend only after two runs |
| Measured twice a month | Daily, weekly, monthly or custom schedule |
| Reddit treated as a directory to "get listed" on | Source types classified properly: directory, forum, publisher, rival, own site, each with its own action |
| Agents are prompts pasted by hand into Claude | Agents run inside the tool on a button or a schedule, and report what they did |
| One 4.9 MB file behind a link with a key | Real database, logins, per-client share links that can be revoked |
| One data provider | Provider chosen per engine, with your own keys |

What to keep from it, because it is done well: the "measured / estimate" label on every figure, counts shown beside every percentage, evidence links from each opportunity back to the answers, the four opportunity classes, the local SEO layer, and the in-app change log.

## 3. Keeping it economical

### Verified prices

| What | Provider | Price |
|---|---|---|
| Google results page, queued (about 5 minutes) | DataForSEO | $0.0006 |
| Google results page, live (about 6 seconds) | DataForSEO | $0.002 |
| AI Overview on that page | DataForSEO | adds one base price |
| Each expanded "People also ask" question | DataForSEO | $0.00015 |
| LLM answer, live | DataForSEO | $0.0006 + the model's own charge |
| Google AI Overview | Apify | $0.003 |
| Google AI Mode | Apify (community Actor) | $0.005 |
| ChatGPT, real interface | Apify (community Actor) | $0.008 |
| ChatGPT / Gemini / Perplexity, real interface | Apify official Actors | $0.20 on the free plan, about $0.005 on a paid plan |
| Google search with AI data | SerpApi | 250 free a month, then $0.025 down to $0.010 each |
| Gemini with Google Search | Google | 5,000 free a month, then $14 per 1,000 |
| Web search inside an answer | OpenAI, Anthropic | $10 per 1,000 searches, plus tokens |
| Batch processing | OpenAI, Anthropic | 50% off |

DataForSEO's price for AI Mode specifically was not on the page I read.

### Seven cost rules built into the tool

1. **Queue, don't rush.** Scheduled runs use DataForSEO's queued mode at $0.0006, not live at $0.002: 70% cheaper for the same data.
2. **Cheapest valid route per engine.** The tool picks the lowest-cost configured provider that returns real-interface data, and shows the price before a run starts.
3. **Sample where it matters.** One sample on every prompt; three samples only on high-intent prompts.
4. **Local database first.** Research data, audits and analysis results are reused until they expire. Repeat samples are never reused.
5. **Analyse once, in batch.** Each answer is analysed one time by a small model through batch processing at half price.
6. **Hard budget cap.** A monthly limit per client; the run stops at the cap and says so.
7. **Cost ledger.** Every call records what it cost, so the real cost per client is visible, not guessed.

### Worked example: one client, 100 prompts, weekly

| Item | Calculation | Per run |
|---|---|---|
| Google AI Overviews, DataForSEO queued | 100 × $0.0012 | $0.12 |
| Google AI Mode, Apify | 100 × $0.005 | $0.50 |
| ChatGPT interface, Apify, plus 2 extra samples on 44 high-intent prompts | 188 × $0.008 | $1.50 |
| Gemini with Google Search (within the free 5,000 a month) | tokens only, estimate | $0.38 |
| Claude with web search, 44 high-intent prompts | estimate | $1.54 |
| AI analysis of about 480 answers, batch | estimate | $0.72 |
| **Total** | | **about $4.76** |

That is roughly **$20 a month per client**. For scale, Otterly's Standard plan is $189 a month for 100 prompts on four platforms, although it runs daily and yours would run weekly. The three "estimate" rows depend on token counts and will be measured on the first run.

## 4. Provider options per engine

| Engine | Option A | Option B | Option C |
|---|---|---|---|
| Google AI Overviews | DataForSEO | Apify | SerpApi |
| Google AI Mode | DataForSEO | Apify | SerpApi |
| ChatGPT | Apify interface scraper | DataForSEO LLM API | OpenAI API |
| Gemini | Apify interface scraper | Google API | DataForSEO LLM API |
| Perplexity | Apify interface scraper | Perplexity API | DataForSEO LLM API |
| Claude | Anthropic API | DataForSEO LLM API | — |

Apify, DataForSEO and the four official APIs are already built into your tool and waiting for a live test. SerpApi would be new.

## 5. What to build

| Phase | Contents | Proves |
|---|---|---|
| 1. Trustworthy data | Live test; answer log with evidence keys; "measured / estimate" labels; repeat sampling; AI analysis; redirect resolving; cost ledger and budget cap | The numbers are real and affordable |
| 2. Prompt library | 100 prompts per client from keyword data, People Also Ask, related searches, Reddit, Quora, competitor FAQs; category, commercial score, volume, intent | The right questions are tracked |
| 3. Automation | Daily / weekly / monthly / custom schedule; queue; retries; fixed core prompt set; like-for-like trends | It runs without you |
| 4. Intelligence | Citation ledger; source types; competitor table; four-class opportunity engine with a stated score; 0–30 / 30–60 / 60–90 day plan | It tells the owner what to do |
| 5. Local SEO layer | Map pack position; listing accuracy; reviews; rival link strength | Local businesses get the full picture |
| 6. Agents | Content brief, schema, llms.txt, robots.txt, outreach and listing agents that run in the tool and report back | The work gets drafted, not just listed |
| 7. Client delivery | Live share link; PDF, CSV, Excel export; alerts; change log | Clients see it without logging in |
| 8. Extras | GA4 and Search Console; crawler logs; estimated prompt volume | Complete picture |

## 6. Design direction (second phase)

You like the reference design and want something unique: more agentic, more elegant, and still data-rich. My direction:

- **An agent that speaks first.** Each screen opens with a short briefing in plain words: what changed since the last run, why, and the one thing to do next. The charts sit beneath it as the evidence.
- **Agents shown as a team at work.** A visible activity strip: which agent is running, what it found, what is waiting for your approval. Approve, edit or dismiss in one click.
- **Evidence one click away.** Any number opens the answers behind it. Measured figures and estimates look different at a glance.
- **Calm and dense.** A restrained palette with one accent colour, generous spacing around the headline figures, compact tables below. Light and dark themes.
- **A distinct identity.** Its own name, logo, typeface pairing and chart style, so it does not read as a copy of the reference.
- **Two faces.** An operator workspace for running clients and agents, and a simpler client report for owners.

**One decision before I design:** your account has two saved design systems, "AEO GEO Services" and "Design System". The mock-ups can follow one of them, or start from a fresh identity made for this tool.

## 7. What I need from you

1. Design choice: "AEO GEO Services", "Design System", or a fresh identity.
2. A name for the tool, or permission to propose three.
3. Provider keys saved on the Platforms page: Apify and DataForSEO, plus one AI model key.
4. One real client to build against: brand, website, competitors, 3–5 seed topics.
5. Go-ahead to start Phase 1.
