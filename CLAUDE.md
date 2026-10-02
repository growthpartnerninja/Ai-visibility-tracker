# AI Visibility Tracker

A tool that measures how often AI answer engines (ChatGPT, Claude, Gemini, Perplexity, Google AI Overviews, Google AI Mode) mention and cite a business, shows which sources drive those answers, and tells the owner what to do next. Target: a pro-level product that is reliable for business owners and cheap to run.

Read these before working. They are loaded with this file:

@instructions.md
@memory.md
@progress.md

## Layout

```
app/                    Next.js application (the tool)
  prisma/schema.prisma  Database schema; prisma/dev.db is the local SQLite file
  src/app/              Pages and API routes
  src/lib/collection/   Answer collection: Apify, DataForSEO, official APIs
  src/lib/credentials.ts  Encrypted API key storage
  src/lib/detection.ts  Brand and mention detection (to be replaced by AI analysis)
  src/lib/metrics.ts    Visibility, citation rate, share of voice formulas
docs/                   Research and plans (long form)
.claude/launch.json     Dev server config, name "ai-visibility", port 3000
```

## Stack

Next.js 16 (App Router), React 19, TypeScript, Prisma 5 with SQLite, NextAuth v5 (credentials login), Recharts, Zod. SDKs installed: `@anthropic-ai/sdk`, `openai`, `@google/genai`.

`app/AGENTS.md` applies inside `app/`: this Next.js version has breaking changes, so read the relevant guide in `app/node_modules/next/dist/docs/` before writing Next.js code.

## Commands

Run from `app/`:

| Task | Command |
|---|---|
| Dev server | `npm run dev` (or start the "ai-visibility" preview) |
| Type check | `npx tsc --noEmit` |
| Lint | `npx eslint src` |
| Apply schema changes | `npx prisma db push` then `npx prisma generate`, then restart the dev server |
| Seed providers and demo user | `npm run db:seed` |

There is no test suite yet. After a change: type check, lint, then exercise the affected screen in the running app.

## Non-negotiable rules

1. **No invented numbers.** Every figure shown to a user is either measured from stored answers or labelled "estimate". A value that was not measured shows a dash, never a zero.
2. **Evidence for everything.** Any metric, opportunity or insight must trace back to the stored answers that produced it.
3. **Spend the user's money carefully.** Follow the cost rules in `instructions.md`. Never run a paid collection without the user's go-ahead, and never loop paid calls without a cap.
4. **Secrets stay server-side.** Never print, log or return API key values. Never read out the contents of `.env` or `.env.local`.
5. **Plan before large changes.** The user wants a plan confirmed before the tool is changed. Small fixes are fine; new features need agreement first.
6. **Keep `progress.md` current.** Update it at the end of every working session, and add durable facts or decisions to `memory.md`.
