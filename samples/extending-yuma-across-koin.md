# Moving Your Yuma AI Results to the Other Five Brands in 90 Days

**Author:** Nicolas Patron Uriburu
**Role applied:** Claude AI & Automation Specialist — Koin Limited
**Basis:** Public Yuma AI deployment on The Koin Club + standard e-commerce automation benchmarks + 18 months of Claude Code daily use across three client automation projects

---

## The Opportunity

Your Yuma AI deployment on **The Koin Club** is real shipping work:

- 40% of support tickets automated
- SLA improved from 6% to 57%
- 9x ROI
- 83% CS optimization

The natural question is not *"can we do it again"* — it's *"how fast, at what cost, and how do we avoid making it someone's second job."*

My thesis: **compound 50–70% of that lift across the remaining five brands in 90 days**, without hiring a second specialist. The range depends on per-brand ticket topology and tone complexity — Tilly Pig (parent-facing, simpler intents) will land nearer 70%, Wessex Mint (precious-metals, compliance-sensitive) closer to 50%. Day-30 audit data refines the projection.

---

## Day 30 — Audit (before architecture)

Before I build anything, I want numbers on seven things:

1. **Current AI footprint per brand.** Yuma is running on The Koin Club. What's running elsewhere? Manual CS? Different vendors? Internal tools?
2. **Ticket topology per brand.** Top 20 intents. % automatable vs. judgment-required vs. empathy-required (delayed gifts for Jonny's Sister falls here).
3. **Data availability.** Order systems (Shopify? custom?), CRM, helpdesk (Gorgias? Zendesk?), knowledge-base state per brand.
4. **Tone and brand voice.** Tilly Pig talks to parents. Wessex Mint talks to investors. One prompt cannot serve both credibly.
5. **Team readiness.** Who on CS is AI-fluent already. Who needs training.
6. **Baseline costs and volume per brand.** Tickets/month, cost per ticket (salary-loaded), current vendor contract terms, existing SLA commitments.
7. **Yuma contract review.** Extension terms, data portability, exit clause, mutual termination if scale-out doesn't work. Non-negotiable before architecture decisions.

**Output of audit**: a one-page per-brand scorecard (data, tooling, team readiness 1–5) + prioritized rollout order + projected lift range per brand. Ready for Head of Systems & Data + Finance review by end of Week 3.

---

## Architecture — Monolith First, Sub-Agents When Needed

The tempting move is to jump to *"six sub-agents plus a shared orchestrator."* That might be the right answer. It might also be premature complexity.

### Option A — Monolith with brand-context injection

One Claude Project. Brand identity, tone, product catalog, FAQs, and escalation rules injected dynamically at runtime based on the incoming ticket's brand tag.

| Dimension | Rating |
|---|---|
| Time to first automation | **Fast** (reuse Yuma patterns) |
| Maintenance cost | **Low** (one prompt surface) |
| Risk of cross-brand tone drift | **Medium-High** — mitigated by strong brand-context prompt |
| Eval cost | **Low** — shared suite with brand-specific branches |

### Option B — Shared orchestrator + per-brand sub-agents

Routing agent on top. Per-brand Claude Projects with independent prompts, skills, and eval suites. Shared MCP layer for Shopify/helpdesk/order data.

| Dimension | Rating |
|---|---|
| Time to first automation | **Slow** (orchestrator + 2 sub-agents minimum) |
| Maintenance cost | **Higher** — per-brand maintenance across six prompt surfaces |
| Risk of cross-brand tone drift | **Low** — isolation by design |
| Eval cost | **Higher** — per-brand regression suites |

### My recommendation

**Start with Option A for the first two brands**, if Day-30 audit data shows ticket topology and tone overlap is meaningful. Move to Option B per-brand **when tone drift surfaces as a real CSAT signal**, not upfront.

The only brand where I'd start with Option B on day one is **Wessex Mint** — precious-metals compliance (UK spot-price accuracy, FCA edges on investment language) creates a failure surface that doesn't exist in the others.

Shared MCP layer (Shopify, helpdesk, KB, NetSuite if present) is built once under either option — that investment doesn't change.

### Implementation notes (Claude Projects)

- Each isolated agent = a separate Claude Project with its own memory, skills, and eval harness.
- Shared orchestrator = one Project exposing routing as API tools. Sub-agents call orchestrator tools; orchestrator never back-calls sub-agents. Pub/sub, not bidirectional.
- Brand context injection (Option A) = structured context block prepended per request, versioned in git, changelog tracked.

---

## Risk Assessment — Koin Club Subscription Flows

Public Trustpilot reviews for The Koin Club flag subscription-enrollment confusion. Any automation touching retention is a regulatory and reputational exposure:

- **UK PECR** — electronic marketing consent requirements
- **CMA guidance on dark patterns** (2023 update) — sludge practices in cancellation flows are now active enforcement targets
- **Consumer Rights Act** — unfair terms in consumer contracts

### Mitigation (not a moral lecture — an engineering spec)

1. **Cancellation-first policy.** If the customer's message contains clear cancellation intent, the agent executes cancellation cleanly, confirms, and only then surfaces retention offers. No pre-cancellation upsell.
2. **Explicit eval suite.** A "customer intent = cancel" eval gate. Any agent version that fails this gate on staging never hits production.
3. **Legal sign-off as hard gate.** Build blocks on Legal/Compliance review before the retention flow touches production. Non-negotiable.
4. **Audit log.** Every retention-flow interaction logged with intent classification, actions taken, and outcome. Exportable for any future regulator inquiry.

This is not a policy I'd ask leadership to adopt — it's a scope boundary I'd want agreed in writing before building.

---

## Rollout Plan — 90 Days, Evals Before Production

| Week | Focus | Deliverable | Gate |
|---|---|---|---|
| 1–3 | Audit across all six brands | Scorecard + prioritized rollout + Yuma contract read-out | Head of S&D sign-off on audit |
| 4–6 | Shared MCP layer + orchestrator scaffold | Core infrastructure in staging | Integration tests pass |
| 7–8 | Tilly Pig sub-agent build + brand eval suite | Tilly Pig agent in staging with working evals | **Eval threshold: 85%+ pass on brand-critical intents** |
| 9 | Tilly Pig canary | 5% of Tilly Pig tickets routed to agent | Escalation rate < human baseline +10% |
| 10 | Tilly Pig ramp | 20% of tickets | CSAT within 5 points of human baseline |
| 11–12 | Retro + training session #1 | CS team trained on escalation flow + runbook | Team can edit a skill and run the eval suite independently |
| 13+ | Second brand rollout (likely Jonny's Sister or Wessex Mint) | Repeat pipeline | Same gates |

**Target by end of Q1**: two brands at Koin Club parity (~40% automation, SLA >50%), orchestrator + MCP layer in production, CS team trained to extend.

Evals precede production. Always.

---

## Metrics That Matter

Per brand and aggregated:

- **% tickets deflected** — AI fully resolves without human
- **SLA** — first response time, resolution time
- **CSAT on AI-handled tickets** — must track separately from human-handled; drop = signal
- **Escalation rate** — should decrease as skills mature
- **Cost per ticket** — AI vs. human baseline
- **Retention rate** pre vs. post — subscription brands especially (Koin Club, Wessex Mint). A clean cancellation flow may *increase* retention over 6 months via trust
- **Ticket volume per customer per month, trending** — deflation is good (bot handles simple issues); inflation is bad (surfacing deeper problems that weren't previously logged)
- **Evals passing rate** — regression suite per brand, gated for deployment

Red flags I'd watch for: CSAT drop on AI-handled vs. human-handled, rising escalation rate on a specific intent cluster, prompt drift after model updates.

---

## Where I Spend Time vs. What the Team Owns

This matters because **the failure mode of this role is "the consultant is the single point of failure"** — a bus-factor-of-one AI system that can't survive my vacation.

### I build
Orchestrator, MCP integrations, first two sub-agents (as templates), the eval framework, the brand-context injection pattern.

### Team owns (by month 6)
Subsequent sub-agents, new skill additions, eval updates per brand. Two or three people on the Systems & Data team should be able to extend the system without me involved.

### Non-negotiable review gates

- **CS lead + Head of S&D sign-off** on any agent change that affects customer-facing behavior. Target SLA: 3 business days max.
- **Finance sign-off** on any change that touches money flows (refunds, subscription changes).
- **Legal sign-off** on any change to Koin Club retention flows.

### Rollback

Every release is git-tagged. Revert time target: under 30 minutes from incident report to previous agent version active.

### Escalation

If review blocks a release, author + reviewer + Head of S&D sync within 1 week. No silent blocking.

---

## How I'd Work — ICM + GSD

This case study itself was structured using the same protocol I'd bring to Koin: **Isolated Context Management (ICM v3)** for per-brand context separation + **GSD pipeline** for stage-gated shipping.

- **ICM v3** — each brand is a Layer-0 (identity) + Layer-3 (glob-loaded conventions) container. Prevents Tilly Pig context from leaking into Wessex Mint decisions. Maintained by the team through `CLAUDE.md` and `CONTEXT.md` files, not tribal knowledge.
- **GSD v1.37+** — brainstorm → spec → discuss → plan → execute → verify → ship, with atomic commits and explicit review gates between stages. Training sessions follow the same structure so the team picks it up by doing.

Full methodology write-up: [`../research/methodology.md`](../research/methodology.md). This is replicable, not proprietary — I want your team owning it by month 6.

---

## Next Steps If Approved

1. **Confirm Yuma contract terms** — extension options, data portability, exit clause. Blocker or greenlight?
2. **Day 1 kick-off** — audit scope session with CS leads + Head of Systems & Data + Finance representative
3. **End of Week 3 milestone** — audit complete, prioritized rollout + projected-lift range per brand delivered
4. **Stakeholder sync cadence** — weekly during build, biweekly after first brand is live

The document above is the proposal as it stands. Live walkthrough available in the first call if useful.
