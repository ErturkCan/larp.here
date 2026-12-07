# LARP.here

**An identity card for developers, issued from what you actually did.**

[larp.here](https://larp.here) reads real activity through read-only connectors (commits, contest ratings, solved problems, chess ratings, typing tests) and turns it into a public record at `larp.here/<handle>`: an archetype, proof badges, quirks and a level. There is no feed, no likes and no DMs. Just the card and a quiet directory behind it.

I designed and built it on my own, from the database schema to the card renderer. It is live, and anyone can sign in with GitHub.

[![Can Erturk on LARP](https://larp.here/api/card/erturkcan)](https://larp.here/erturkcan)

*My card, rendered live by the `/api/card/<handle>` endpoint. Anyone can embed theirs in a README the same way.*

> The product code lives in a private repository. This repository is the public overview: what it does, how it works and what it looks like.

## Screens

<img src="docs/landing.png" width="820" alt="LARP.here landing page with a stack of archetype cards" />

*Landing: the eight archetypes as a deck of cards.*

<img src="docs/profile.png" width="820" alt="A LARP.here profile page with the Sprinter card at level 20" />

*Profile: the card first, then share formats (PNG, Story, Square, receipt, README SVG) and the Record, grouped by realm.*

<img src="docs/spec.png" width="820" alt="The public spec page listing every stat, its source, scale and weight" />

*Spec: every stat, scale, weight and threshold is public. Nothing on the card is a black box.*

## What it does

- **Connectors:** GitHub and Lichess over OAuth. Chess.com, Codeforces, Codewars, LeetCode and Monkeytype from public profiles. Wikipedia, OpenStreetMap, iNaturalist, Hugging Face, Stack Exchange, ORCID and AtCoder are verified with a code you place in your bio.
- **Rule engine:** turns raw totals into five stats (Shipping, Logic, Strategy, Speed, AI), one of eight archetypes, proof badges, quirks, 74 stamps and a level. Only real output earns XP. Paid metrics never count, and audience numbers are capped.
- **Card renderer:** one SVG renderer used everywhere, on the profile, as a README image, as a PNG through resvg, and as Story, Square and receipt share images.
- **CLI:** a small `larp` command reports AI coding tool usage as aggregate totals only. Session content never leaves the machine.
- **Directory:** city hubs (`/in/<city>`) and verified school or company hubs (`/org/<domain>`) unlock once 25 verified members join.
- **Privacy by default:** read-only tokens, no raw activity stored, only a salted hash of school and work emails, maps at city level only.

## How it works

```mermaid
flowchart LR
    U[Member] -->|GitHub sign-in| W[Next.js app on Vercel]
    W -->|connect sources| DB[(Supabase Postgres + RLS)]
    C[Vercel Cron, daily] --> S["/api/cron/sync worker"]
    S -->|per-source pgmq queues| Q[Connectors]
    Q -->|read-only APIs| X[GitHub, LeetCode, Codeforces, Lichess, ...]
    Q -->|totals only| DB
    DB --> R[Rule engine: stats, archetype, badges, level]
    R --> DB
    DB --> K[Card renderer: SVG and PNG]
    K --> P["larp.here/&lt;handle&gt; and /api/card/&lt;handle&gt;"]
```

- **Monorepo (pnpm):** `apps/web` (Next.js 16 App Router), `packages/rules`, `packages/connectors`, `packages/card`, `packages/cli` and `packages/shared` (zod schemas for sources and realms).
- **Database:** Postgres on Supabase with row-level security on every table, Vault for tokens, Storage for organisation logos and one `pgmq` queue per source. 44 migrations and 26 pgTAP test files.
- **Sync:** a daily cron queues every connection that is due. Each source has its own hourly rate limit. A source is switched off for everyone only if a canary account fails too, so one broken profile cannot take a connector down.
- **Quality gates:** every pull request runs lint, typecheck, unit tests and a production build, then applies all migrations to a fresh database and runs the pgTAP suite. UI changes ship with before and after screenshots.
- **Infrastructure:** Vercel for hosting and cron, Cloudflare for DNS, Resend for email from `mail.larp.here` with DKIM, SPF and DMARC.

## Stack

TypeScript, Next.js 16, React, CSS Modules, Supabase (Postgres, RLS, Vault, Storage, pgmq), pgTAP, Vitest, resvg, Vercel, Cloudflare DNS, Resend, GitHub Actions.

## Status

Open sign-up since December 2026. The first 500 members get a print number on their card (`2026 · 1ST PRINT · #001` to `#500`). Next up: more sources (Steam, YouTube, Last.fm, Strava export) and wallet passes.

## Contact

Built by [Can Erturk](https://erturks.com). Questions or access to the code for hiring purposes: [LinkedIn](https://www.linkedin.com/in/canetrk).
