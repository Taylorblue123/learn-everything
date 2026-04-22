# Learn Everything — Architecture Overview

> **Audience**: Hermes Autumn Must Agent and future contributors. This is a big-picture map, not an implementation guide. The Hermes agent should make its own technical decisions as it builds.

---

## System Concept

Learn Everything is a **learning agent** — not just a dashboard, but an AI system that actively participates in the learner's journey. Think of it as three layers:

```
┌─────────────────────────────────────────────────┐
│                 DASHBOARD LAYER                  │
│    Interactive workspace the learner lives in    │
│    (weeks, stages, quizzes, progress, journal)   │
├─────────────────────────────────────────────────┤
│                  AGENT LAYER                     │
│    AI that generates, adapts, and responds       │
│    (course gen, quiz gen, gap analysis, bridges)  │
├─────────────────────────────────────────────────┤
│               KNOWLEDGE LAYER                    │
│    Persistent state: courses, progress, mastery  │
│    (database, user profiles, learning history)    │
└─────────────────────────────────────────────────┘
```

### Dashboard Layer

The learner's home. Shows the current week's 5-stage progression, mastery states, skill radar, heatmap/streaks, sprint timer, journal. This is what the V3 HTML prototype demonstrates visually.

### Agent Layer

The Claude API-powered intelligence. It:

- Analyzes a topic and the learner's background to generate a personalized course
- Creates bridge content connecting what the learner knows to what they need to learn
- Generates quizzes that test understanding (not memorization)
- Could eventually adapt the plan based on performance (adaptive difficulty, re-sequencing)

### Knowledge Layer

Persistent storage for everything: user profiles, course structures, mastery records, quiz attempts, journal entries, spaced repetition schedules. PostgreSQL + Prisma as planned, but the Hermes agent should decide the exact schema.

---

## The Learning Loop

The core user experience is a continuous loop:

```
  ┌──────────────┐
  │  ONBOARD     │ ← "What do you want to learn?" + background assessment
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │  GENERATE    │ ← AI creates personalized course with bridges, priorities, stages
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │  STUDY       │ ← Learner works through 5-stage weeks on the dashboard
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │  TEST        │ ← Quizzes verify understanding, feed mastery tracking
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │  TRACK       │ ← Progress visualization: radar, heatmap, streaks, gaps
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │  ADAPT       │ ← Spaced repetition, gap identification, plan adjustment
  └──────┴───────┘
         │
         └──→ back to STUDY (or GENERATE if new topic)
```

---

## Planned Tech Stack

| Layer      | Technology                                          | Why                                          |
| ---------- | --------------------------------------------------- | -------------------------------------------- |
| Frontend   | Next.js App Router, TypeScript, Tailwind, shadcn/ui | SSR, file routing, type safety, dark mode    |
| Backend    | Next.js API routes                                  | Same repo, simple deployment                 |
| Database   | PostgreSQL + Prisma                                 | Typed queries, JSONB flexibility, migrations |
| AI         | Anthropic Claude API                                | Long context, structured output, reasoning   |
| Validation | Zod                                                 | Runtime type checking at API boundaries      |
| Deployment | Vercel (planned)                                    | Zero-config Next.js hosting                  |

The Hermes agent has full latitude to adjust these choices if there's a good reason.

---

## What Exists vs What Needs Building

| Component                      | Status      | Notes                                                                |
| ------------------------------ | ----------- | -------------------------------------------------------------------- |
| Study plan (CMSC848N)          | Done        | `AI_Agents_Self_Study_Plan.md` — 15 weeks of curated content         |
| Dashboard UX prototype         | Done        | V3 HTML file, deployed at `deploy/index.html`                        |
| Learning science framework     | Done        | 4 rules files in `.claude/rules/`                                    |
| Design spec & conventions      | Done        | `CLAUDE.md` with full architecture vision                            |
| Dashboard improvement research | Done        | 7 improvements with academic citations                               |
| Next.js app scaffolding        | Not started | Empty directory structure only                                       |
| Database schema                | Not started | Types described in docs but no Prisma schema                         |
| AI course generation pipeline  | Not started | Prompt designs documented in `content-generation.md`                 |
| Quiz engine                    | Not started | Design documented in `content-generation.md` + `learning-science.md` |
| Progress tracking system       | Not started | 3-state mastery, spaced repetition, radar — all designed, none built |
| Onboarding flow                | Not started | Topic → background → objectives wizard                               |

---

## Key Constraints for the Hermes Agent

1. **Learning science rules are non-negotiable** — Read `learning-science.md` before building any feature that touches pedagogy
2. **Build for the AI agents course first, but generically** — The CMSC848N course is the test case, but the system should work for any topic
3. **The V3 dashboard is the UX reference** — Open `AI_Agents_Dashboard_V3.html` in a browser to see the target aesthetic
4. **Single-user is fine for MVP** — Don't over-engineer auth or multi-tenancy
5. **The agent should feel like a collaborator** — The dashboard is a co-learning space, not a content dump

---

## Open Questions for Hermes to Decide

These are intentionally left open — the Hermes agent should make judgment calls:

- **Local-first or cloud-first?** — Should data live in SQLite locally or PostgreSQL in the cloud?
- **How much to port from V3?** — Rewrite from scratch in React, or extract patterns from the HTML prototype?
- **Streaming vs polling for course generation?** — The content-generation rules suggest both; pick what's simplest
- **How to handle resource URL validation?** — Papers move, links break. Cache? Manual review? Automated checking?
- **Sprint engine scope** — Full Pomodoro-style timer, or simpler "daily study checklist" first?
- **MCP integration** — Should the agent use MCP servers to access external tools (search, browse, etc.)?

---

_Created: April 2026_
_For: Hermes Agent_
