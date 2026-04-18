# Extending the Yuma AI Deployment Across Koin's Brand Portfolio

**Author:** Nicolas Patron Uriburu
**Date:** April 2026
**Purpose:** Portfolio case study for the Claude AI & Automation Specialist role at Koin Limited

> This is a **thought exercise** — I don't have access to Koin's internal data. Numbers below are illustrative assumptions based on the public Yuma AI case study (9x ROI, SLA 6% → 57%, 40% ticket automation, 83% CS optimization) and standard e-commerce benchmarks. The point is to show how I'd approach the problem, not claim precision.

---

## The Opportunity

Koin's public case study with Yuma AI on **The Koin Club** hit:

- 40% of support tickets automated
- SLA improved from 6% to 57%
- 9x ROI
- 83% CS optimization

That's real, shipped AI. The natural question: **how much of that lift is replicable across Tilly Pig, Jonny's Sister, Bubba Boo, Wessex Mint, and Pastel Sixteen — and how fast?**

My thesis: **most of it, but not via a single shared agent.** Each brand has a distinct customer, tone, and product set. A naive rollout that reuses The Koin Club's prompts would underperform. A well-architected sub-agent system with a shared core can get you 70–80% of the lift per brand in under 90 days.

---

## Day 30 — Audit

Before building, I'd spend the first three weeks mapping what already exists:

1. **Current AI footprint per brand.** Yuma on Koin Club is one deployment — what's running for the other five? Manual CS only? Different vendors? Internal tools?
2. **Ticket topology per brand.** What are the top 20 intent categories? What % are automatable vs. require judgment vs. require empathy (e.g., delayed gifts for Jonny's Sister)?
3. **Data availability.** Order systems (Shopify? custom?), CRM, helpdesk (Gorgias? Zendesk?), knowledge base state per brand.
4. **Tone and brand voice.** Tilly Pig talks to parents; Wessex Mint talks to investors. One agent cannot credibly serve both.
5. **Team readiness.** Who on CS is AI-fluent already? Who needs training?

**Output**: a one-page per-brand scorecard rating automation readiness (data, tooling, team) on a 1–5 scale, with a prioritized rollout order.

---

## Proposed Architecture

```
              ┌─────────────────────────────────┐
              │     Orchestrator Agent (Core)    │
              │  Routing · policy · escalation   │
              └──────────────┬──────────────────┘
                             │
     ┌───────────┬───────────┼───────────┬───────────┬───────────┐
     ▼           ▼           ▼           ▼           ▼           ▼
  Koin Club  Tilly Pig  Jonny's Sis  Bubba Boo  Wessex Mint  Pastel Sixteen
   sub-agent  sub-agent   sub-agent   sub-agent   sub-agent    sub-agent

            Each with its own Claude Project:
            - Brand voice prompts and style guide
            - Product catalog + FAQ
            - Brand-specific SOPs and escalation rules
            - Evals tuned to brand-critical intents

                  Shared MCP Layer (all agents)
     ┌───────────┬───────────┬───────────┬───────────────────┐
     ▼           ▼           ▼           ▼                   ▼
  Shopify     Helpdesk   Order DB    Knowledge Base   NetSuite / ERP
   (orders)    (tickets)   (lookup)    (policies)      (inventory)
```

### Why sub-agents per brand

- **Tone fidelity.** A Wessex Mint customer asking about precious-metal spot prices expects a different register than a Tilly Pig parent asking where their piggy bank is. One prompt cannot serve both without being mediocre at both.
- **Failure isolation.** A bad prompt update on Bubba Boo shouldn't degrade Koin Club performance.
- **Independent eval loops.** Each brand gets its own regression suite. New brand agents can't ship until evals pass.
- **Per-brand business logic.** Koin Club has subscription mechanics that don't exist elsewhere. That lives in the Koin Club sub-agent's skill set, not the shared core.

### Why a shared orchestrator

- **Policy consistency.** Escalation rules, refund thresholds, and guardrails are set once.
- **Cross-brand analytics.** Leadership sees a unified dashboard.
- **Tooling reuse.** MCPs for Shopify, helpdesk, and knowledge bases are the same layer per brand — built once.

---

## Ethical Guardrails (Koin Club specifically)

Public Trustpilot reviews for The Koin Club flag confusion around subscription enrollment. Any automation that touches retention flows has to be tuned to **help the customer** — cancel clearly when asked, explain terms in plain English, and surface unsubscribe paths rather than bury them.

I'd propose a **"customer intent first" policy** baked into the orchestrator: if the customer's message contains clear cancellation intent, the agent executes that action cleanly and without friction. Retention offers come *after* the action is confirmed, not before. This protects brand reputation and aligns with UK consumer protection expectations — and it's the kind of call a human in the role should make, not something to optimize blindly.

I'd want a sign-off from leadership on this before building the retention flow.

---

## Rollout Plan (First 90 Days)

| Week | Focus | Deliverable |
|---|---|---|
| 1–3 | Audit across all six brands | Scorecard + prioritized rollout |
| 4–6 | Shared MCP layer + orchestrator scaffold | Core infrastructure live in staging |
| 7–9 | First sub-agent: Tilly Pig (simpler than Koin Club) | Tilly Pig agent handling 20% of tickets |
| 10–12 | Evals + iteration + training session #1 | Internal CS team trained on escalation flow |
| 13+ | Rollout to second brand (Jonny's Sister or Wessex Mint) | Repeat |

**Target by end of Q1**: two brands at Koin Club parity (~40% automation, SLA >50%), orchestrator + MCP layer in prod.

---

## Metrics I'd Track

Per brand and aggregated:

- **% tickets deflected** (AI fully resolves without human)
- **SLA** (first response time, resolution time)
- **CSAT** on AI-handled tickets (don't hide this — if it's worse than human, the agent needs work)
- **Escalation rate** (how often AI punts to human — should decrease as skills mature)
- **Cost per ticket** (AI vs. human baseline)
- **Evals passing rate** (regression suite per brand, gated for deployment)

Red flags I'd watch for: CSAT drop on AI-handled vs. human-handled (common failure mode), rising escalation rate on a specific intent cluster (skill gap), or prompt drift after model updates (evals catch this).

---

## Where I'd Spend Time Myself vs. Delegate

- **I build**: the orchestrator, the first two sub-agents (templates for the rest), the eval framework, the MCP integrations.
- **I train the team to build**: subsequent sub-agents, new skill additions, evals per brand. Goal: Koin has 2–3 people who can extend the system without me by month 6.
- **I don't build alone**: anything customer-facing without CS team review. Anything touching money or refunds without finance sign-off.

This is the scaling-not-automating principle: the goal is to multiply Koin's capability, not create a single point of dependency on me.

---

*This case study was written in Claude Code. Happy to walk through any section live.*
