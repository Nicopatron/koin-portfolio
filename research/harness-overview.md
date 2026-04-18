# Harness Overview

My daily Claude Code environment — what's running, how the layers stack, and why. The readable version; live walkthrough available if useful.

---

## Layer Model

```
┌─────────────────────────────────────────────────────────┐
│  Layer 0 — Global CLAUDE.md                              │
│  Identity, hard blocks, brand voice, workflow phases     │
│  < 60 lines (ICM constraint — see methodology.md)        │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│  Layer 1 — Context Router (workspaces)                   │
│  Content · Code · Research · Consulting · System         │
│  Each workspace has own CLAUDE.md + CONTEXT.md           │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│  Layer 2 — Skills (107 active, 42 archived)              │
│  MOC-style skill graph, loaded on demand                 │
│  Content · Code · Research · GSD workflow                │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│  Layer 3 — Rules (glob + always-load)                    │
│  Per-stack conventions (TS, Next, Tailwind, Supabase)    │
│  Always: workflow-phases, communication, security        │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│  Layer 4 — Plugins + MCPs (15 enabled plugins)           │
│  Context7 · Playwright · Notion · Superpowers            │
│  Frontend-design · Feature-dev · Supabase · TypeScript   │
│  LSP · Skill-creator · Claude-md-management · DX         │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│  Layer 5 — Hooks (29 scripts, 52 invocations)            │
│  Pre/PostToolUse · Stop · SessionStart · UserPrompt      │
│  Typecheck on edit · Secret scan · Pre-commit verify     │
│  Session observer · Skill usage tracker · Auto-dream     │
└─────────────────────────────────────────────────────────┘
```

Totals verified from my own `~/.claude/` — 107 active skills under `skills/`, 29 hook scripts under `hooks/` with 52 invocations in `settings.json`, 15 enabled plugins.

---

## ICM v3 — Isolated Context Management

Based on Van Clief & McDermott (*arXiv:2603.16021v2*) and Hashimoto/ETH Zurich research on constraint-based agent instructions.

- **Layer 0 is < 60 lines and contains no conditional logic.** Identity + hard blocks + brand voice. The agent reads it every time, so it can't afford to bloat.
- **Layer 3 rules are glob-loaded.** `web-stack.md` only loads on TypeScript files. `supabase.md` only loads on SQL files. Cuts irrelevant tokens on every session.
- **Layer 1 workspaces are addressable.** Each has its own `CLAUDE.md` + `CONTEXT.md` with a prescriptive routing table ("Your task → Go here → You'll also need").

**Why it matters for Koin**: a multi-brand e-commerce group has the exact same structural problem — six workspaces (brands), each with its own tone and catalog. ICM prevents cross-brand context bleed and makes each brand maintainable by a different person on the Systems & Data team.

---

## Skill Graph — MOC + Wikilinks

Skills are not a flat folder. They're a navigable graph using the Map-of-Content (MOC) pattern from the note-taking world:

- Each skill has a small frontmatter pointing to related skills
- High-level skills serve as MOCs linking to specific sub-skills
- Progressive disclosure — the main skill file is short; deeper material lives in `references/`, `assets/`, `tools/` subdirectories

The agent reads only what a task actually requires. Adding a new skill doesn't inflate every session's context budget — only the sessions that trigger that skill.

---

## Sub-Agent Dispatch

Architecturally designed for sub-agent dispatch. Main context stays lean; specialized work goes to isolated agents:

- **Explorer** — read-only codebase search, pattern matching, file location
- **General-purpose** — multi-step research, web, synthesis
- **Code-reviewer** — independent review without main-thread context bleed
- **Debugger** — systematic failure investigation
- **Plan** — architecture design for non-trivial tasks

Agents return compact summaries. Main thread keeps cognitive budget for decisions, not searches. The dispatch pattern is what I'd use for per-brand sub-agents at Koin.

---

## Plugins and MCPs

15 plugins enabled; the ones that matter most day to day:

| Plugin | Use |
|---|---|
| **Context7** | Library documentation lookup before writing code against new APIs |
| **Playwright** | Browser automation, scraping, UI testing |
| **Notion** | Knowledge base read/write |
| **Superpowers** | Meta-skill layer — brainstorming, planning, TDD, debugging skills |
| **Skill-creator** | Build and measure new skills |
| **Frontend-design** | Production-grade UI generation with design-system guardrails |
| **TypeScript LSP** | Type-aware code editing |
| **Supabase** | Schema + migration tooling |

Rule of thumb: never have more than ~6 heavy MCPs active in a single session. Tool schemas consume 38K–133K tokens just by existing (Chroma research, Jul 2025). Discipline matters more than count.

---

## Memory System

File-based persistent memory at `~/.claude/projects/-Users-nico/memory/`. Organized by type (user, feedback, project, reference) with an index at `MEMORY.md`. Retrieval protocol: map task → domain → read specific files before responding.

Includes pattern libraries: **societies-of-thought** (multi-agent reasoning patterns), **clief-notes** (context engineering research), **autoreason** (iterative output improvement). The memory isn't a scratchpad — it's a versioned reference layer.

---

## Auto-Dream — Scheduled Memory Consolidation

A `launchd`-scheduled hook (`auto-dream.sh`) runs memory consolidation on a cadence. Four-phase cycle:

1. **Orient** — survey recent session transcripts for new lessons
2. **Gather** — identify candidate memory updates, dedupe against existing
3. **Consolidate** — write or update memory files with provenance
4. **Prune** — retire stale or superseded memories

Prevents context rot over time. I've been running this for ~3 months.

---

## GSD v1.37+ — Workflow Framework

"Get Shit Done" — a formalized 7-stage pipeline for non-trivial work:

```
brainstorm → spec → discuss → plan → execute → verify → ship
```

Each stage has explicit artifacts: `SPEC.md`, `DISCUSS.md`, `PLAN.md`, `VERIFICATION.md`, `SHIP.md`. Atomic commits per stage. Checkpoints between stages. Deviation handling when reality breaks the plan.

This is what I'd bring to the Koin role for any non-trivial build: structured stages with explicit sign-offs, not vibes-driven work. And — critically — it's teachable. A non-technical operator can run the pipeline by following the contracts.

---

## Clief Notes Methodology

Context engineering principles baked into the harness, sourced from Anthropic's context-engineering guidance, the Chroma "Context Rot" paper (Jul 2025), and arXiv research on context-length effects (Oct 2025).

Key applied principles:

- **60/30/10 budget** — target ~60% traditional code, ~30% orchestration logic, ~10% raw AI calls in production systems
- **Lost-in-the-middle** — information in the middle of a long context loses 20+ points of accuracy vs. start/end. Rules and identity go at the start; communication style at the end
- **Pre-work overhead < 20%** of the usable context window
- **Desktop ↔ Code split** — Desktop-mode Claude for thinking, Code-mode for executing. Different tools, different modes

---

## What This Means for the Role

Every capability Koin's posting calls out — sub-agents, orchestrators, prompt libraries, Claude Projects, evals, documentation, training — maps directly to a layer of this harness. I've already built the methodology. The work at Koin is (a) applying it to a multi-brand e-commerce business, and (b) training your Systems & Data team to own it without me as a single point of failure.

The specifics on ICM, GSD, and Clief Notes — and why they're replicable by your team — are in [`methodology.md`](methodology.md).
