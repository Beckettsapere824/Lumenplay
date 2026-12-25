[English](README.md) · [中文](README.zh-CN.md)

# LumenPlay

**A TikTok-style platform where anyone can create, publish, and play
educational games in the browser — no game-engineering required.**
Creators compose games from reusable building blocks, or by walking
through a 3-D house and setting rules on the objects in it. Players
discover games in an endless feed. Every play quietly produces
learning signals that rank the best games to the top.

Live demo: [egsp-web.vercel.app](https://egsp-web.vercel.app)

Built May–August 2026 as my first launched product (internal codename
EGSP, Educational Game Streaming Platform), taken offline after
evaluation, and open-sourced here as a legacy release. The code is
extracted from the private monorepo it grew in; internal strategy
documents and history stayed behind.

## How it works

The single contract between creators and the engine is the **GDF**
(Game Definition File) — a validated JSON document describing a game.
Games are data, not code: a game definition cannot black-screen,
because the built-in engine renders it and the schema rejects
anything malformed before it runs.

```text
Studio ──► GDF (JSON) ──► Engine (browser) ──► Learning signals
(compose / walk)  the contract   (renders & runs)   (decoupled education)
```

- **Two studios, one pipeline.** `raw-studio` composes bricks —
  dialogue, quests, stats, items, skills, puzzles, tech trees,
  economies, tactics — with a live preview of the real game.
  `mvp-studio-1` is a stylized 3-D house: walk it, click an object,
  set its rules. Both publish through the same moderation → browse →
  play pipeline.
- **Education decoupled from the game.** Creators mark which in-game
  events count as implicit assessments; playing fires them on an
  internal event bus that emits learning signals. Optional Mastery
  Gate and Spaced Repetition compose on top. Nothing has to look
  like a quiz.
- **Engine in two layers.** An Engine Capability Layer of atomic
  mechanics, and a Feature Module Layer on top, so game types share
  machinery instead of duplicating it. The explorable 3-D city scene
  was optimized from ~15 fps to ~55–60 fps on the web.
- **Write-in by agents.** SDK and MCP surfaces (`packages/lumenplay-mcp`)
  let external agents author games as GDF, plus a basic built-in
  agent mode.
- **Recommendation & operations.** A scoring worker aggregates
  completion, helpfulness, assessment pass-rate, recency, and likes
  into the quality score that orders the feeds. A Dev Center provides
  the moderation queue and a GDF tester.

## What I learned building it

I wrote 50+ educational games inside the system and adapted a
coding-in-games benchmark to test whether game data was actually
reusable and which quality indicators could be measured at all.
The conclusion was specific: the data path was technically feasible,
but commercially not a closed loop — it needed virality before its
advantage could compound, and block-based authoring still cost too
much per game. So I shelved it deliberately, and rejected pivots
(to-B modelling, sports hardware) that I did not believe in.
The scaling insight that survived: transfer the data-source burden
from experts and core teams to users and LLMs, instead of
synthesizing a complete knowledge graph alone. That insight is what
my current work at Noesyx Lab is built on.

## Repository layout

```text
apps/       web (Next.js) + api (Fastify, PostgreSQL)
packages/   engine, features, gdf-schema, mvp-engine-1,
            narrative-engine, runtime, script-runtime,
            lumenplay-mcp, llm-client, boost-base, skills-hub
bench/      evaluation harnesses (lp-bench, lp-cost, gcb)
scripts/    game builders and checks
infra/      docker compose + database migrations
docs/       deployment and API notes
```

## Run it

Requires Node ≥ 20 and pnpm.

```bash
pnpm install
pnpm infra:up        # Postgres via docker compose
cp .env.example .env # fill in your own values
pnpm migrate
pnpm dev:api         # API
pnpm --filter @egsp/web dev   # web
```

## Status

Legacy release, not actively developed. It is published as evidence
of a complete product — engine, studios, feed, scoring, moderation —
and of the evaluation that led me to shelve it. Issues and forks
welcome; expect rough edges where the extraction cut internal tooling.

## License

MIT
