# Koin Portfolio — Nicolas Patron Uriburu

Application for **Claude AI & Automation Specialist** at Koin Limited.

Three pieces here: who I am, a case study on extending your Yuma AI deployment across all six brands, and a technical map of the harness I operate daily.

> Written in Claude Code, from a custom harness. This is the same environment I'd work in at Koin.

---

## About Me

AI + automation specialist from Buenos Aires. Daily Claude Code user since late 2024.

I run two businesses:

- **E-Growth Management** — AI/automation consultancy for SMBs (healthcare, real estate, wineries). Claude-powered automations, n8n workflows, training for non-technical teams.
- **Medra** — SaaS for medical practice management. Private beta with clinics in Buenos Aires. Stack: Next.js, TypeScript, Supabase. Demo available on request.

Background: 4 years of Medicine at CEMIC (2015–2020) before pivoting to business and tech. B.S. in Global Business Management, UADE Business School (2021–2024). English C1 (Cambridge), near-C2 operationally.

Public signal: [100hires-portfolio](https://github.com/Nicopatron/100hires-portfolio) — a portfolio I built for a different role (now on hold) that shows the same methodology as this repo.

---

## What I'd Bring to Koin

| Capability | Evidence |
|---|---|
| Multi-agent architectures | Custom Claude Code harness — 107 active custom skills, 29 automation hooks across 6 execution phases |
| Plugin / MCP stack | Context7 (docs), Playwright (browser), Notion (KB), Superpowers (meta-skills), Skill-creator, Frontend-design, TypeScript LSP |
| Prompt engineering at scale | Prompt libraries + style guides per workspace. Evals wired into my `GSD` pipeline before any production change |
| Claude across surfaces | Chat, Code, Projects. 18+ months daily. Operator, not hobbyist |
| Automation platforms | n8n and Make deployed across clients. REST, webhooks, OAuth flows |
| Training non-technical users | E-Growth is this — guides, videos, template libraries per client |
| Full-stack shipping | Medra runs on Next.js + TypeScript + Supabase. I built it end-to-end |

---

## Case Study: Moving Your Yuma AI Results to the Other Five Brands in 90 Days

**[Read the full case study →](samples/extending-yuma-across-koin.md)**

Your Yuma deployment on The Koin Club is real shipping work: 9x ROI, SLA from 6% to 57%. My proposal walks through how to compound that across Tilly Pig, Jonny's Sister, Bubba Boo, Wessex Mint, and Pastel Sixteen **without hiring a second specialist**.

The case study covers:

1. A 30-day audit of your current AI footprint and the five things I'd want numbers on before touching architecture (including your Yuma contract terms)
2. A trade-off matrix between a monolithic brand-context approach and sub-agent orchestration — with a recommendation to start simpler if audit data allows
3. A rollout plan with **evals gating every production change** (canary at 5%, ramp at 20%, not before)
4. Risk assessment on Koin Club's subscription flows under UK PECR / CMA dark-patterns guidance
5. Metrics worth tracking beyond CSAT — retention rate, ticket-volume trending, cost-per-ticket delta per brand

---

## Methodology — How I Work

Three documented approaches I bring from my own harness. All three are **replicable by your team**: the knowledge lives in artifacts (`CLAUDE.md`, `CONTEXT.md`, `SKILL.md`), not in my head.

- **ICM v3** (Isolated Context Management) — per-brand Claude Projects with explicit layer boundaries. Cuts context bleed across brands.
- **GSD v1.37+** — 7-stage pipeline (brainstorm → spec → discuss → plan → execute → verify → ship) with atomic commits and review gates.
- **Clief Notes** — research-driven context engineering. 60/30/10 budget (code / orchestration / AI calls), lost-in-the-middle mitigation.

Full write-up: [`research/methodology.md`](research/methodology.md). Harness details: [`research/harness-overview.md`](research/harness-overview.md).

---

## Links

- **LinkedIn**: [nicolas-patron-uriburu](https://linkedin.com/in/nicolas-patron-uriburu)
- **GitHub**: [Nicopatron](https://github.com/Nicopatron)

## Contact

- **Email**: nicopatron96@gmail.com
- **Phone / WhatsApp**: +54 9 11 4975-6437
- **Timezone**: Buenos Aires (GMT−3). Fully available for UK business hours.
