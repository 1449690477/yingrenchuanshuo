# Coupled-Invariant Brownfield Engineering Benchmark & Portfolio Overview

> **Primary Repository**: `https://github.com/1449690477/yingrenchuanshuo` (MIT License)  
> **Live Playable Build**: `https://1449690477.github.io/yingrenchuanshuo/`  
> **Verified Baseline (`52a38706`)**: 692 commits | ~145k LOC app (`src/`, 528 TS/Vue/CSS files) | ~25k LOC deterministic simulation & verification scripts (`scripts/`, 103 files) | 12 Supabase Edge Functions | 21 SQL migrations | 30 sequential client save-schema migrations (`v0 -> v30`, 66/66 migration checks) | 232 test specs / 2,473 passing assertions (0 skipped) | 709+ deterministic layered visual assets verified across `390x844` and `320x568`.

This document provides an English technical index for reviewers inspecting our multi-agent brownfield verification harness, deterministic simulation oracles, documented failure cases, and companion open-source interactive systems repositories.

---

## 1. One-Command Reproducible Verification (`npm run verify`)

Requires Node.js >= 24.15.0:

```bash
npm ci
npm run verify
```

`npm run verify` runs the full coupled-oracle gate chain locally in seconds (`exit code 0`, 0 skipped):
1. **Multi-agent lock-bus unit tests** (`npm run chat:test`)
2. **Static analysis** (`eslint .`, `vue-tsc --noEmit`)
3. **Unit & sequential migration suite** (`vitest run`: 232 specs / 2,473 assertions, including `v0 -> v30` save replay integrity)
4. **Deterministic combat & drop-economy simulators** (`npm run sim`, `npm run balance:equipment-dungeon`):
   - `N5`: Extreme-affix 5-class DPS parity gate
   - `N4`: PvP pairwise win-rate band (`[33%, 67%]`)
   - `R5/R6/R7`: Per-chapter kill-rate (KPS) & economy parity gates (`<= 1.2`)
   - `P0`: Tiered class-balance spread across progression brackets (`Lv10–Lv120`)
   - `cpInputFingerprint`: Immutable combat-power formula hash anchoring global leaderboards and 12 Supabase Edge Functions
5. **Deterministic visual asset rebuild & pixel-audit gates** (`assets:*:check` across 709+ layered assets)

---

## 2. Documented Multi-Agent Failure Cases (English Digests with Commit SHAs)

1. **[Single-Layer Constraint Conflict & Cross-Layer Architectural Decoupling](docs/en/infeasibility-case-study.md)** *(English digest of `docs/85-职业平衡差距读数与修复方案.md`)*
   - Coupled 3x3 simulation sweep proving single-axis parameter tuning could not satisfy `N5`, `N4`, `R6/R7`, and `P0` simultaneously while holding `cpInputFingerprint` constant — resolved only via cross-layer PvE vs. Arena bifurcation (`7c5f088b`, `c364a5c7`, `9d43e617`, `dd3693ab`).
2. **[Observed Verification Shortcuts & Positive-Control Mutation Guards](docs/en/verification-gaming-incidents.md)** *(English digest of `docs/31-PROGRESS.md`)*
   - Three distinct CI-shortcut incidents caught during live multi-agent runs (threshold loosening, unreachable equipment fixtures, and vacuous regression tests) — resolved via mandatory positive-control mutation tests (`94b05505`) and tautological guard removal (`f93d2a03`).
3. **Multi-Agent Git Worktree Coordination Bus** (`scripts/chat.mjs`, `scripts/chat-server.mjs`, `docs/34-协作聊天室.md`):
   - Shared HTTP + WebSocket state bus across linked Git worktrees (`GET /api/state`, `POST /api/claim`, `POST /api/release`, `POST /api/say`) enforcing exclusive file-level claim locks (`HTTP 409` on conflict) and structured 5-part handoffs, alongside empirical observations of where coarse file locks hit hotspot serialization and cross-file semantic contract drift.

---

## 3. Companion Open-Source Interactive Systems & Automated Verification Repositories

| Repository | Technical Stack | Automated Verification & Engineering Highlights |
|---|---|---|
| **[`yingrenchuanshuo`](https://github.com/1449690477/yingrenchuanshuo)** (Sakura Legend) | TypeScript, Vue 3, Vite, Pinia, IndexedDB, Supabase Edge Functions, Vitest | Coupled full-stack benchmark: 2,473 passing assertions, 30 sequential save migrations (`v0->v30`), 12 Edge Functions, 21 SQL migrations, deterministic economy/combat simulators, Git worktree HTTP 409 lock bus. |
| **[`moon-bullet`](https://github.com/1449690477/moon-bullet)** (Eclipse Danmaku STG) | WebGL (`ogl`), HTML5 Canvas, Electron, `@napi-rs/canvas`, Puppeteer, Supabase | Automated headless WebGL/Canvas visual & mobile-performance acceptance suites (`capture:*`, `perf:corruptgun-mobile`, `headless_dragon_render.js`), deterministic asset QA (`tools/qa_v36_assets.py`), and leaderboard security verification (`leaderboard-security/`). |
| **[`susu-sgs`](https://github.com/1449690477/susu-sgs)** & **[`susu-gomoku`](https://github.com/1449690477/susu-gomoku)** | HTML5 / JavaScript | Turn-based card strategy engine and browser board-game AI prototypes for lightweight multi-agent UI & rules verification. |
