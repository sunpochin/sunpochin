## Hi, I'm Patrick Sun ([@sunpochin](https://github.com/sunpochin))

Senior Software Engineer with **15+ years** of commercial software development and long-term maintenance experience across **TypeScript, Vue, Nuxt, React**, automated testing, and CI/CD.

- **Background**: Early engineer (#21) at **KKBOX** (built the company's first Hudson/Jenkins CI/CD pipeline and automated testing workflow across ~13 years), and core frontend engineer for **WisdomHall** (15.66M pageviews / 257K users in 2024).
- **Focus (2026)**: Building production web apps, serverless AI bots, deterministic evaluation pipelines, and a **Five-Piece Production AI Agent Harness**.
- **Links**: [Engineering Portfolio](https://sunpochin.github.io/work/) · [Agent Harness Reference Architecture](https://sunpochin.github.io/work/agent-harness/) · [Interactive Trace Diagram](https://sunpochin.github.io/work/agent-harness/diagram.html) · [CakeResume](https://www.cakeresume.com/sunpochin) · [sunpochin@gmail.com](mailto:sunpochin@gmail.com)

---

### Five-Piece Production Agent Harness ([Reference Architecture ↗](https://sunpochin.github.io/work/agent-harness/))

> End-to-end reliability loop combining **3 self-built deterministic repositories** with **2 integrated/forked open-source tools** ([Interactive Trace-Motion Diagram ↗](https://sunpochin.github.io/work/agent-harness/diagram.html)):

| Stage | Component | Role | Verified Evidence |
| --- | --- | --- | --- |
| **1. Context Handoff** | [`Riho-He/antigravity-compaction-guard`](https://github.com/Riho-He/antigravity-compaction-guard) *(OSS integration + [fork](https://github.com/sunpochin/antigravity-compaction-guard))* | Durable `/handoff` SHA-256 relay at `260k/300k` context watermarks | `196.8 s → 8.8 s` cold-cache TTFT, `−16.4%` (`~2.9 h`) counterfactual wait across `3,034` turns, `340` amnesia re-reads eliminated |
| **2. Session Recovery** | [`sunpochin/antigravity-session-radar`](https://github.com/sunpochin/antigravity-session-radar) *(self-built)* | Deterministic 6-state discovery & `< 1 ms` `O(1)` auto-archive hook | `102–295 ms` (`~0.1 s`) & `0` discovery tokens vs. `~13.5 min` / `~5.12M` tokens multi-turn LLM hunt (`~8,000×` faster) |
| **3. Behavioral Discipline** | [`sunpochin/agent-verification-skills`](https://github.com/sunpochin/agent-verification-skills) *(self-built)* | Five zero-dep `awm-*` evidence-chain playbooks | `23/23 (100.0%)` catch, `0/13 (0.0%)` FP offline synthetic-harness benchmark (vs. `2/23` catch, `4/13` FP bare heuristics) |
| **4. Merge Gate** | [`sunpochin/reviewlatch`](https://github.com/sunpochin/reviewlatch) *(self-built · `npx reviewlatch` v0.3.0)* | Fail-closed PR latch (`HEAD == reviewed SHA`, threads, pinned App IDs) | `374/374` adversarial/control cases (`0%` FP), `526/526` unit tests, & `149 / 150` OSS orgs audited (`2,980` merged PRs; `57.7%` human-gate gaps) |
| **5. Traceable Maps** | [`tt-a1i/archify`](https://github.com/tt-a1i/archify) *(OSS integration + [fork](https://github.com/sunpochin/archify))* | Typed JSON IR → deterministic interactive HTML/SVG & Delta diffs | `9/9` showcase validation, finite `trace` motion, & 4-viewport (`1440×900`–`2048×1320`) headless Chrome `visual-check` |

---

### Open Source Contributions

- [`typescript-eslint/typescript-eslint#13479`](https://github.com/typescript-eslint/typescript-eslint/pull/13479) (`MERGED`) — Implemented the fix and range tests for [#13154](https://github.com/typescript-eslint/typescript-eslint/issues/13154) (quadratic `O(n²)` parsing performance on large generated / `.d.ts` files) by scoping `findNextToken` calls to the enclosing AST node and using `modifier.parent` for nested namespaces in `fixExports`.

---

### Featured Projects (2026)

- **[ReviewLatch](https://github.com/sunpochin/reviewlatch)** (`npx reviewlatch` · npm `v0.3.0`) — Zero-dependency fail-closed PR merge gate CLI & GitHub Action for multi-model AI coding workflows. Verified with `374/374` adversarial/control cases (`526` passing tests) and empirical read-only audit across `149` public OSS orgs (`2,980` merged PRs).
  - Companion harness repos: [antigravity-session-radar](https://github.com/sunpochin/antigravity-session-radar) · [agent-verification-skills](https://github.com/sunpochin/agent-verification-skills) · [5-Piece Reference Architecture](https://sunpochin.github.io/work/agent-harness/)
- **[Care-translate](https://github.com/sunpochin/care-translate)** — Serverless Traditional Chinese ↔ Indonesian caregiving translation LINE Bot (TypeScript, Hono, Cloudflare Workers, D1). 900+ Vitest tests (98% coverage), 245 deterministic safety-signal checks, and a 54-case translation eval spec.
- **[Family Health Note (Portfolio)](https://github.com/sunpochin/family-health-note-portfolio)** · [Live](https://family-health-note.vercel.app/) — Mobile-first family caregiving PWA (React 18, TypeScript, Supabase RLS, Gemini Multimodal API, Python offline evals, Playwright E2E) with 0% Fatal on 32 synthetic medicine-label eval cases.
- **[Field of Blooms](https://github.com/sunpochin/field-of-blooms-v2)** — Voice-first elder-companion LINE + Telegram Bot (Cloudflare Workers, Gemini Live API, two-layer LLM-as-a-Judge eval, 306 Vitest tests).

---

### Tech Stack

- **Frontend & Web**: TypeScript, JavaScript, Vue 2/3, Nuxt 2/3, React 18, Tailwind CSS, Vite, PWA
- **Testing & Quality**: Playwright (E2E), Vitest, pytest, mypy, SonarQube, LLM Evals & Safety Gates
- **Backend & Infra**: Node.js, Bun, Hono, Cloudflare Workers & D1, Supabase (PostgreSQL RLS), Python (FastAPI / Pydantic v2), Docker
- **CI/CD**: GitHub Actions, Hudson / Jenkins, Bitbucket Pipelines
- **Past Systems**: C++ (MFC), C# (.NET), ROS / Gazebo / CARLA
