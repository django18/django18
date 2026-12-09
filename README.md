<div align="center">

# Avinash Dangi

**Senior Full-Stack & AI Engineer · Technical Lead · TypeScript / React / Python / AWS**

[![Email](https://img.shields.io/badge/Email-avinashdangi.26%40gmail.com-blue?style=flat-square&logo=gmail)](mailto:avinashdangi.26@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-avinash--dangi-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/avinash-dangi)
[![GitHub](https://img.shields.io/badge/GitHub-django18-181717?style=flat-square&logo=github)](https://github.com/django18)

*10 years shipping production software end-to-end · AI-native products · Remote-first since 2021*

</div>

---

## What I Do

I own products across the stack — React/Next.js and React Native frontends, Node.js and Python (Django, FastAPI) backends, LLM/RAG/voice/vision pipelines with proper evaluation — plus the AWS infrastructure, CI/CD, and security that keep them running.

Current focus: **AI-native products with real engineering discipline** — eval harnesses, CI accuracy gates, guardrails, and human-in-the-loop controls instead of vibes.

---

## Now — Technical Lead @ ViziSmart

*AI property-management platform for landlords, property managers, vendors & HOAs*

- Own the whole technical side: web, mobile, backend, AI video service, AWS infra, CI/CD, security. Top committer (~1,300 commits) after taking over a legacy agency codebase.
- Migrated a legacy Ionic app to a **pnpm + Turborepo monorepo** (React 18 + Vite web, Expo/React Native mobile) — shared design tokens, Zod-typed API client, 316 files to strict TypeScript with zero errors, EN/ES i18n across 57 screens.
- Shipped **production iOS and Android apps** via EAS, with Sentry crash reporting and server-verified Apple Sign-In.
- Built the **AI video inspection service** (FastAPI + Gemini) that detects property damage in walkthrough videos — 55-video ground-truth eval harness and a CI accuracy gate that blocks model/prompt regressions.
- Cut voice-assistant **time-to-first-audio from ~18s to ~7.6s** (Deepgram STT/TTS + LangChain agents) via streaming, MSE playback, and per-turn model routing; RAG chat on ChromaDB.
- Codified AWS in **Terraform** (GitHub OIDC, no long-lived keys): EC2 → auto-deploying ECS, RDS Postgres with secret rotation, S3 + CloudFront web.
- Led **incident response** for a compromised production server — contained with ~3 minutes of downtime, no data loss; ran a 52-finding backend security audit, each finding with a regression test.
- Built Stripe subscription billing end-to-end and an **agent-driven delivery pipeline on Claude Code**: agents take Linear issues through spec → build → test → independent review, auto-merging only when every gate passes.

```
TypeScript · React · React Native/Expo · Python · Django · FastAPI · PostgreSQL
Gemini · OpenAI · Deepgram · LangChain · AWS · Terraform · GitHub Actions · Stripe
```

---

## Kiln Studio — things I keep trying

My AI-native studio for experiments that have to earn their keep. Each one is a small bet, shipped end-to-end:

- **Odyssey** — free life-planning tool built as a giveaway, live at [kiln-odyssey.vercel.app](https://kiln-odyssey.vercel.app)
- **Agent studio** — vertical AI agents for real local businesses: a CA firm, an edtech, café ordering
- **Glaze** — AI-visibility (GEO) scans for local businesses, with a done-for-you playbook
- **home-watch** — AI monitoring layered on existing CCTV setups, piloted on real cameras
- **Casebook** — AI-generated puzzle/mystery reel series with solver-gated cases
- **imagefx** — one photo + one song → beat-synced effect reel, reusable on any image
- **AI literacy course** — Hindi reels teaching AI to elders and non-technical folks
- **Skill Stack** — open Claude Code skills + a builder reel series around them

Most die. The ones that survive become products. The pipeline itself — content engines, agent-run ads, a $200/week ledger-enforced validation harness — is the real asset.

---

## Career Arc

```
2026 – now   Technical Lead · ViziSmart      AI property management — full stack, AI, infra, security
2024 – 2026  Lead Engineer · SigIQ (PadhAI)  AI voice tutor, RAG practice engine, OCR+LLM grading · ~7K WAU
2024         Senior Engineer · Saxo Bank     Compliance-critical grids, FormBuilder, micro-frontends
2021 – 2023  Growth Engineer · LeadIQ        Server-driven UI onboarding, 40% retention lift
2019 – 2021  Frontend Engineer · Saxo Bank   React Native trading app, design-system primitives
2016 – 2019  Research Engineer · C-DOT       MERN network analysis, CI/CD + Cypress, −40% regressions
```

**SigIQ highlights** — led a team of three, owned PadhAI across Android/web/desktop: real-time AI Voice Tutor (X-State over WebSockets, streaming STT/TTS, human-in-the-loop controls), RAG practice engine over 8,000+ exam questions, OCR + LLM pipeline grading handwritten answers, Google Play Billing monetisation, OTA update service with rollout gating.

---

## Stack Snapshot

```typescript
const stack = {
  languages: ["TypeScript", "JavaScript (ES2024)", "Python", "SQL"],
  frontend:  ["React", "Next.js", "React Native/Expo", "Vite", "X-State", "Turborepo"],
  backend:   ["Node.js", "Django/DRF", "FastAPI", "GraphQL", "WebSockets", "Bun/Elysia"],
  data:      ["PostgreSQL", "MongoDB", "Redis", "Supabase"],
  ai:        ["Claude", "Gemini", "OpenAI", "RAG (ChromaDB)", "LangChain",
              "real-time voice (Deepgram)", "eval harnesses", "CI accuracy gates"],
  cloud:     ["AWS (ECS, RDS, S3, CloudFront, Lambda)", "Terraform", "GitHub Actions (OIDC)", "EAS"],
  quality:   ["Jest", "Playwright", "Cypress", "security audits", "incident response"],
} as const;
```

---

## Side Projects

**Scalp Scanner** — autonomous NSE F&O scanner with signals, backtesting, and a paper-trading loop; hard, unbypassable guardrails over every AI decision (Bun · Elysia · TypeScript · Supabase · Redis)

**[channel-brain](https://github.com/django18/channel-brain)** — a brain for any YouTube channel: dual-memory RAG (vector + knowledge graph) with verified citations; hallucinated evidence gets dropped, not rendered

**[pdf-signer](https://github.com/django18/pdf-signer)** — sign PDFs entirely in the browser; nothing is uploaded

---

<div align="center">

*B.E. Computer Engineering · NSIT, New Delhi · 2016*

</div>
