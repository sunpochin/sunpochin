## Hi, I'm Patrick Sun ([@sunpochin](https://github.com/sunpochin))

Senior Software Engineer with **15+ years** of commercial software development and long-term maintenance experience across **TypeScript, Vue, Nuxt, React**, automated testing, and CI/CD.

- **Background**: Early engineer (#21) at **KKBOX** (built the company's first Hudson/Jenkins CI/CD pipeline and automated testing workflow across ~13 years), and core frontend engineer for **WisdomHall** (15.66M pageviews / 257K users in 2024).
- **Focus (2026)**: Building production web apps, serverless AI bots, deterministic evaluation pipelines, and open-source **AI Agent Harness** tooling.
- **Links**: [Portfolio / Resume](https://www.cakeresume.com/sunpochin) · [sunpochin@gmail.com](mailto:sunpochin@gmail.com)

---

### Open Source Contributions

- [`typescript-eslint/typescript-eslint#13479`](https://github.com/typescript-eslint/typescript-eslint/pull/13479) (`MERGED`) — Implemented the fix and range tests for [#13154](https://github.com/typescript-eslint/typescript-eslint/issues/13154) (quadratic `O(n²)` parsing performance on large generated / `.d.ts` files) by scoping `findNextToken` calls to the enclosing AST node and using `modifier.parent` for nested namespaces in `fixExports`.

---

### Featured Projects (2026)

- **[ReviewLatch](https://github.com/sunpochin/reviewlatch)** (`npx reviewlatch` · npm `v0.3.0`) — Zero-dependency fail-closed PR merge gate CLI & GitHub Action for multi-model AI coding workflows. Verified with 326/326 adversarial tests and audited 500 merged PRs across 25 public repos.
  - Companion harness repos: [antigravity-session-radar](https://github.com/sunpochin/antigravity-session-radar) · [agent-verification-skills](https://github.com/sunpochin/agent-verification-skills)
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
