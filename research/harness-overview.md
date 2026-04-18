# Harness Overview

My daily Claude Code environment is a heavily customized harness. This is a high-level map — happy to walk through live in an interview.

---

## Layers

```
┌─────────────────────────────────────────────────────────┐
│  Layer 0 — Global CLAUDE.md                              │
│  Identity, hard blocks, brand voice, workflow phases     │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│  Layer 1 — Context Router (workspaces)                   │
│  Content · Code · Research · Consulting · Sistema        │
│  Each workspace has own CLAUDE.md + CONTEXT.md           │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│  Layer 2 — Skills (~100 custom)                          │
│  MOC-style skill graph, loaded on demand                 │
│  Content · Code · Research · GSD workflow                │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│  Layer 3 — Rules (glob + always-load)                    │
│  Per-stack conventions (TS, Next, Tailwind, Supabase)    │
│  Always: workflow-phases, comms, security                │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│  Layer 4 — MCPs                                          │
│  Context7 · Tavily · Playwright · Notion · Memory · etc  │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│  Layer 5 — Hooks                                         │
│  Pre-commit validation · typecheck on edit · secret      │
│  scanning · post-task verify · session observer          │
└─────────────────────────────────────────────────────────┘
```

---

## Sub-agent Dispatch

Main context stays lean. Heavy work goes to specialized agents:

- **Explorer** — read-only codebase search, pattern matching, file location
- **General-purpose** — multi-step research, web, synthesis
- **Code-reviewer** — independent review, no context bleed from main thread
- **Debugger** — systematic investigation of failures
- **Plan / build-error-resolver** — architecture or surgical fixes

Agents return compact summaries. Main thread keeps cognitive budget for decisions, not searches.

---

## MCPs in Production

| MCP | Use |
|---|---|
| Context7 | Library documentation lookup before writing code against new APIs |
| Tavily | Web search for research and verification |
| Playwright | Browser automation, scraping, UI testing |
| Notion | Knowledge base read/write |
| Memory | Persistent graph-like memory for entities and relations |
| Stitch (Medra) | Design-to-code generation for product work |

Rule of thumb: never more than ~6 MCPs active at once to avoid tool thrash in the model's tool selection.

---

## Memory System

File-based persistent memory at `~/.claude/projects/-Users-nico/memory/`. Organized by type (user, feedback, project, reference) with an index at MEMORY.md. Retrieval protocol: map task → domain → read specific files before responding.

This is how I scale context across sessions: a new conversation starts informed.

---

## Workflow Framework — GSD

"Get Shit Done" pipeline: brainstorm → spec → discuss → plan → execute → verify → ship. Each stage has explicit artifacts (SPEC.md, PLAN.md, VERIFICATION.md). Atomic commits, checkpoint protocols, deviation handling.

This is what I'd bring to the Koin role for any non-trivial build: structured stages with explicit sign-offs, not vibes-driven work.

---

## What This Means for the Role

The specific things Koin's posting calls out — sub-agents, orchestrators, prompt libraries, Claude Projects, evals, documentation, training — map directly to layers of this harness. The work at Koin is (a) applying this methodology to a multi-brand e-commerce business and (b) training the team to operate it without me being a single point of failure.

Happy to go deeper on any layer in the interview.
