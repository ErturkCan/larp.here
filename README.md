# LARP.here

**An identity card for developers, issued from what you actually did.**

[larp.here](https://larp.here) reads real activity through read-only connectors and turns it into a public card at `larp.here/<handle>`: an archetype, proof badges, quirks and a level. Sign in with GitHub and the card is issued from your GitHub activity alone. Every other source is optional.

I designed and built it on my own. The product code lives in a private repository. This repository is the public overview: what it does, how it works and what it looks like.

[![Can Erturk on LARP](https://larp.here/api/card/erturkcan)](https://larp.here/erturkcan)

*A live card from `/api/card/<handle>`. Anyone can embed theirs in a README the same way.*

## Get a card

Open [larp.here](https://larp.here) and sign in with GitHub. The first sync runs right away and the card appears when it finishes. Connect more sources later from Settings.

## Screens

The screenshots below come from a local build: my own profile and card, plus fictional demo members (`demo-*`) for Explore, the city page and compare.

<img src="docs/landing.png" width="820" alt="LARP.here landing page with a sample card" />

*Landing.*

<img src="docs/card.png" width="820" alt="A member card: archetype, two badges, verified school, name and level" />

*The card: archetype, two pinned badges, a verified school and the lifetime level.*

<img src="docs/profile.png" width="820" alt="A profile with a verified school, the card, links, a source tile and the source panels" />

*Profile: name and verified school above the card, then links to other accounts, a tile per connected source, the source panels and what was earned.*

<img src="docs/setup.png" width="820" alt="The setup page after the first sync, showing the new card and what it was issued from" />

*Setup, after the first sync: the new card, the GitHub numbers behind it, badges, quirks and the next badges in reach.*

<img src="docs/readme-step.png" width="820" alt="The README step with a preview of the card in a GitHub README" />

*README step: a preview of the card in a GitHub README, light or dark, and one button to copy the snippet.*

<img src="docs/explore.png" width="820" alt="Explore with a world map, a people grid and a level leaderboard" />

*Explore: a world map of members by city, people by archetype, leaderboards for the world or one city, then the cities.*

<img src="docs/city.png" width="820" alt="A city page with its own leaderboard" />

*A city page with its own leaderboard and member wall.*

<img src="docs/compare.png" width="820" alt="Two cards side by side with stat rows" />

*Compare: your card next to another member's, stat by stat.*

<img src="docs/settings.png" width="820" alt="Settings with the connected source first and every other source as a tile" />

*Settings: connected sources first, then every other source as a tile.*

## What it does

- **GitHub is enough.** Sign-in with GitHub issues a full card. Other sources add to it.
- **19 connectable sources.** GitHub, LeetCode, Codeforces, Codewars, AtCoder, Stack Exchange, Hugging Face, Lichess, Chess.com, Monkeytype, ORCID, Wikipedia, OpenStreetMap, iNaturalist, Duolingo, Bluesky, Mastodon, DEV and Steam.
- **AI usage from local logs.** A small `larp` CLI reads local Claude Code, Codex, Gemini CLI, opencode and GitHub Copilot CLI logs and sends totals only: tokens, requests, sessions, active days and model ids. No prompts, messages, file paths or project names leave the machine. It can sync hourly in the background.
- **Rule engine.** Turns stored totals into stats, one archetype, proof badges, quirks, stamps and a level. The rules and thresholds are public on the spec page.
- **Lifetime levels.** XP and levels only go up. A badge tier, once earned, is kept.
- **Links and verified orgs.** A profile shows links to the member's other accounts as listed on GitHub, and any school or company they verified with an email code.
- **Explore.** A world map of members by city, people by archetype, world and city leaderboards, and search.
- **README embed.** One SVG card renderer serves the profile, the README image at `/api/card/<handle>` and PNG share images.
- **Privacy by default.** Read-only connections, only totals stored, sections you can hide, and maps at city level only.

## How it works

```mermaid
flowchart LR
    U[Member] -->|GitHub sign-in| W[Next.js app on Vercel]
    W -->|connect sources| DB[(Supabase Postgres + RLS)]
    C[Cron] --> S[Sync worker]
    S -->|one queue per source| Q[Connectors]
    Q -->|read-only APIs| X[GitHub, LeetCode, Codeforces, Lichess, ...]
    Q -->|totals only| DB
    L[larp CLI] -->|AI usage totals| W
    DB --> R[Rule engine: stats, archetype, badges, level]
    R --> DB
    DB --> K[Card renderer: SVG and PNG]
    K --> P["larp.here/handle and /api/card/handle"]
```

- **Monorepo (pnpm):** a Next.js App Router app, plus packages for the rule engine, connectors, card renderer, CLI and shared schemas.
- **Database:** Postgres on Supabase with row-level security on every table, Vault for tokens and one queue per source.
- **Sync:** a cron queues every connection that is due. Each source has its own queue and rate limit.
- **Quality gates:** every pull request runs lint, typecheck, unit tests and a production build, then applies all migrations to a fresh database and runs the pgTAP suite.

## Stack

TypeScript, Next.js, React, CSS Modules, Supabase (Postgres, RLS, Vault, pgmq), pgTAP, Vitest, resvg, Vercel, Cloudflare DNS, GitHub Actions.

## Status

Open to anyone with a GitHub account since December 2026. The first 500 members get a print number on their card.

## Contact

Built by [Can Erturk](https://erturks.com). Questions or access to the code for hiring purposes: [LinkedIn](https://www.linkedin.com/in/canetrk).
