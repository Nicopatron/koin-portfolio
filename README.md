# Koin Portfolio — Nicolas Patron Uriburu

Application for **Claude AI & Automation Specialist** at Koin Limited.

This repo is a live portfolio of my AI + automation work, tailored to Koin: harness showcase, a concrete case study for the brand portfolio, and proof of shipped work across my own products and client engagements.

> **Built in Claude Code.** This README, the case study, and the supporting notes were all produced in a Claude Code session — the same environment I'd work in daily at Koin.

---

## About Me

I'm an AI + automation specialist from Buenos Aires. Daily Claude Code user since late 2024. Founder of two businesses:

- **E-Growth Management** — AI/automation consultancy for SMBs (clinics, real estate, wineries). I ship Claude-powered automations and train non-technical teams to operate them.
- **Medra** — Production SaaS for medical practice management. Real users. Next.js + TypeScript + Supabase.

Background: 4 years of Medicine (CEMIC) before pivoting to business and tech. B.S. in Global Business Management (UADE, 2024). English C1 (Cambridge).

---

## What I'd Bring to Koin

| Capability | Evidence |
|---|---|
| Multi-agent architectures | Custom harness with ~100 skills, sub-agents, orchestrators, skill graph |
| MCP integration | Running Context7, Tavily, Playwright, Notion in production |
| Prompt engineering at scale | Prompt libraries + evals for my own products and client work |
| Claude across surfaces | Chat, Code, Projects — daily driver for 18+ months |
| Automation platforms | n8n and Make deployed for clients; webhooks, REST, OAuth |
| Training non-tech users | E-Growth is literally this — guides, videos, template libs |
| Full-stack shipping | Medra in production: Next.js, TypeScript, Supabase |

---

## Case Study: Extending the Yuma AI Deployment Across Koin's Brand Portfolio

**[Read the full case study →](samples/extending-yuma-across-koin.md)**

Koin's public case study with Yuma AI on The Koin Club achieved 9x ROI and lifted SLA from 6% to 57% on support tickets. That result is replicable across the other five brands — but naive copy-paste will underperform because each brand has distinct tone, product complexity, and customer archetypes.

The case study walks through:

1. How I'd audit Koin's current AI footprint in the first 30 days
2. A proposed sub-agent architecture with per-brand specialists and a shared orchestrator
3. Why a brand-scoped Claude Projects + shared MCP layer beats one monolithic agent
4. Metrics, rollout plan, and guardrails for ethical retention (Koin Club specifically)

---

## Harness Showcase

I run a heavily customized Claude Code harness. A sample of what's running:

- **~100 custom skills** across content, code, research, and operations
- **Sub-agents**: dispatched for isolated tasks (exploration, review, debugging, research) to keep the main context lean
- **MCP layer**: Context7 (docs), Tavily (web search), Playwright (browser), Notion (knowledge), plus others per workspace
- **Skill graph**: MOC-style indexing so skills reference each other without bloating context
- **Memory system**: persistent file-based memory with retrieval protocols
- **Hooks**: pre-commit validation, secret scanning, typecheck on edit, post-task verification
- **Workspaces**: per-project CLAUDE.md + context routing for content, code, research, and consulting

I'm happy to walk through any of this live in a first call. Screenshots and example artifacts in [`research/harness-overview.md`](research/harness-overview.md).

---

## Links

- **LinkedIn**: [nicolas-patron-uriburu](https://linkedin.com/in/nicolas-patron-uriburu)
- **GitHub**: [Nicopatron](https://github.com/Nicopatron)
- **E-Growth Management**: [site link when live]
- **Medra**: production SaaS, demo available on request

## Contact

- **Email**: nicopatron96@gmail.com
- **Phone / WhatsApp**: +54 9 11 4975-6437
- **Timezone**: Buenos Aires (GMT-3). Fully available for UK business hours.
