# Methodology — The Playbook I'd Bring to Koin

Three documented approaches I operate daily. Together they form a replicable workflow: **ICM v3** for context structure, **GSD v1.37+** for stage-gated shipping, **Clief Notes** for research-grounded context engineering.

The core claim: the knowledge lives in artifacts (`CLAUDE.md`, `CONTEXT.md`, `SKILL.md`, stage deliverables), not in my head. The team can own this by month six.

---

## Why This Matters for a Multi-Brand E-Commerce Group

Koin has six brands. Each has distinct customer archetypes, tone, product complexity, and commercial model. The temptation in AI rollouts is to build one big agent that "understands all brands." That's how you get Wessex Mint investor-grade language leaking into Tilly Pig parent responses — and CSAT dropping on both.

ICM + GSD + Clief Notes together solve three specific Koin problems:

- **Cross-brand context bleed** → ICM's Layer-0/Layer-3 separation with isolated workspaces
- **Bus-factor-of-one dependency on one specialist** → GSD's explicit stage artifacts mean the team can pick up where I left off
- **Context rot at scale** (six brands × evolving product catalogs × seasonal campaigns) → Clief Notes' principles keep the system legible as it grows

---

## ICM v3 — Isolated Context Management

Based on Van Clief & McDermott (*arXiv:2603.16021v2*) and Hashimoto / ETH Zurich research on constraint-based agent instruction design.

Six-layer model:

- **Layer 0** — Identity + hard blocks + brand voice. **< 60 lines.** No conditional logic.
- **Layer 1** — Workspace routing. Prescriptive "Your task → Go here → You'll also need" tables.
- **Layer 2** — Skills, loaded on demand via the skill graph.
- **Layer 3** — Rules, glob-loaded (only load `supabase.md` when editing SQL, etc).
- **Layer 4** — Plugins and MCPs.
- **Layer 5** — Hooks for automated checks.

### Why < 60 lines on Layer 0

Because the agent reads it every session. Bloat here taxes every task. The ETH Zurich rule is not arbitrary — it forces the operator to pick what is truly global vs. what belongs in a workspace.

### Why Layer 3 is glob-loaded

The Chroma "Context Rot" paper (Jul 2025) showed accuracy drops 13–85% as input length grows, even with perfect retrieval. Glob-loading means rules only appear in context when actually relevant. Universal tax, targeted benefit.

### How this maps to Koin

- Layer 0 at Koin → shared identity ("you are a Koin Limited customer support agent")
- Layer 1 → brand-scoped workspaces (one `CLAUDE.md` per brand)
- Layer 2 → brand-specific skills (refund policy Koin Club, spot-price lookup Wessex Mint)
- Layer 3 → compliance rules glob-loaded when topics trigger them (PECR rule loads on retention-flow topics)
- Layer 5 → hooks for deterministic guardrails (e.g., block any agent response that contains unapproved investment language in Wessex Mint)

The System Head of S&D and the CS leads can each edit the layer they own without breaking others.

---

## GSD v1.37+ — Get Shit Done Pipeline

Formalized 7-stage pipeline for non-trivial work:

```
brainstorm → spec → discuss → plan → execute → verify → ship
```

Each stage has an explicit artifact: `SPEC.md`, `DISCUSS.md`, `PLAN.md`, `VERIFICATION.md`, `SHIP.md`. Atomic commits per stage. Checkpoints between stages. Deviation handling when reality breaks the plan.

### Why stages with artifacts beat "just build it"

Two reasons:

1. **Review gates are visible.** A CS lead signing off on a brand-agent change signs off on a concrete `SPEC.md` + `VERIFICATION.md`, not on vibes.
2. **Handoff is cheap.** If I'm on leave when Bubba Boo needs its second sub-agent, someone else picks up at the `PLAN.md` stage. No tribal knowledge transfer required.

### How training sessions at Koin would be structured

Training is itself run through GSD. Session 1 is the `brainstorm` + `spec` of the agent modification. The team watches me work through `discuss` and `plan`. By session 3 the team is running `execute` and `verify` with me reviewing their `SHIP.md`.

By month 6, the team is running the whole pipeline. I'm reviewing weekly.

---

## Clief Notes Methodology — Context Engineering Principles

Applied principles, sourced from Anthropic's context-engineering guidance, Chroma's "Context Rot" paper, and recent arXiv work on context-length effects:

### The 60/30/10 budget

Production AI systems are roughly:

- **60% traditional code** (business logic, data access, integrations)
- **30% orchestration logic** (routing, state, retries, error handling)
- **10% raw AI calls** (the actual prompt + completion)

If your system is 80% AI calls, you're either doing research or paying too much. For Koin's customer support automation this ratio is a design target, not a vague aspiration.

### Lost-in-the-middle

Information in the middle of long contexts loses 20+ points of accuracy vs. information at the start or end. Applied: hard rules and identity go at the start; communication style at the end; reference material in glob-loaded rules instead of stuffed into the main prompt.

### Pre-work overhead < 20%

If the harness eats more than 20% of the context window before any actual task data arrives, something is wrong. Audit regularly.

### Desktop ↔ Code split

Two different modes of working with Claude:

- **Desktop / Chat** — thinking partner, challenge assumptions, pressure-test decisions
- **Code** — execution, iteration, direct file editing

Planning ROI is real: 15 minutes of Desktop thinking + 30 minutes of Code execution beats 2 hours of code-first flailing. This is how I'd approach architecture decisions at Koin — Desktop for the "which brand do we touch first" debate, Code for the implementation.

---

## Replicability — The Point of the Whole Exercise

The failure mode of this role is simple: one AI consultant becomes the single point of failure. System breaks when they're on vacation. Knowledge dies when they leave.

ICM + GSD + Clief Notes are designed against that failure mode. Every piece is:

- **Documented** in a file at a known location
- **Versioned** in git
- **Editable** by someone with domain knowledge but not AI expertise
- **Testable** via the eval framework before hitting production

By month 6 at Koin, the Systems & Data team should be adding new brand skills, updating existing agents, and running the eval suite — without me touching a keyboard. If they can't, I've failed the role.

---

## References

- Van Clief & McDermott, *Isolated Context Management for LLM Agents* (arXiv:2603.16021v2)
- Anthropic, *Effective Context Engineering for AI Agents* (2025)
- Chroma Research, *Context Rot: The Effect of Context Length on LLM Performance* (July 2025)
- arXiv, *Context Length Alone Hurts LLM Performance* (October 2025)
- Hashimoto et al. / ETH Zurich — constraint-based agent design research

---

This is the playbook I'd implement at Koin. It's not proprietary, it's not a black box, and it's not in my head. Happy to open-source internal variants as we build.
