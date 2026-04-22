# Hermes Autumn Must Agent — Onboarding Guide

> **Purpose**: This document gives a new AI agent (or human contributor) full context to pick up the Learn Everything project and keep iterating. Read this first, then ARCHITECTURE.md for technical depth.

---

## 1. What Is This Project?

**Learn Everything** is an AI-powered learning agent that helps users systematically master any hardcore topic. The first use case is learning UMD's CMSC848N course on Generative AI Agents, but the system is designed to generalize to any subject.

### The Core Problem

Self-learners tackling advanced topics (agentic AI, quantum computing, compilers, etc.) face five interrelated challenges:

1. **Knowledge gap blindness** — They don't know what they don't know. A CS engineer trying to learn RL doesn't realize they're missing MDP foundations until they hit a wall on policy gradients.
2. **Resource overload** — Too many papers, videos, repos, blogs. No clear path through them.
3. **No adaptive study plan** — Static syllabi don't account for what the learner already knows or where they struggle.
4. **No progress accountability** — Without tracking, learners drift, skip hard parts, and lose momentum.
5. **Shallow learning illusion** — Watching a lecture feels like learning, but without retrieval practice and testing, retention is ~29% vs ~57% with active recall.

### The Solution: A Learning Agent

An AI agent that acts as a **personalized learning coach**:

| Agent Capability | What It Does |
|---|---|
| **Knowledge Gap Finder** | Assesses what you know, identifies prerequisites you're missing, generates bridge content |
| **Material Organizer** | Curates resources (papers, videos, exercises) with priority labels and reading depth guidance |
| **Study Plan Designer** | Creates week-by-week plans with 5-stage learning progressions grounded in education research |
| **Progress Monitor** | Tracks mastery (not just completion), schedules spaced repetition, surfaces skill gaps via radar charts |
| **Active Tester** | Generates quizzes that test understanding (not memorization), with immediate explanatory feedback |

All of this is presented in an **interactive dashboard** that the learner co-evolves with — not a static page, but a living workspace.

---

## 2. Project History & Evolution

### Phase 1: Static Dashboard (March 2026 — completed)

The project started as Watson's personal study companion for UMD CMSC848N:

- **V1** (`AI_Agents_Dashboard.html`): Basic HTML dashboard listing course resources by week
- **V2** (`AI_Agents_Dashboard_V2.html`): Improved layout, added checkboxes and progress tracking
- **V3** (`AI_Agents_Dashboard_V3.html`): Full-featured prototype — sidebar nav, CSS variables, progress bars, structured weekly layout. **Currently deployed** at `deploy/index.html`

Alongside the dashboards:
- `AI_Agents_Self_Study_Plan.md`: A detailed 15-week study plan (3 prereq weeks + 12 course weeks) mapping CMSC848N with supplementary resources, hands-on exercises, and key concepts per week
- `Dashboard_Improvement_Analysis.md`: A deep research document identifying 7 high-impact improvements grounded in learning science (Bjork, Vygotsky, Kapur, Zimmerman, etc.)

### Phase 2: Generalized Platform Design (March 2026 — documented, not built)

The insight: the *process* that created the AI agents dashboard (syllabus analysis → background assessment → bridge content → staged learning → quizzes → engagement) generalizes to ANY subject.

This led to designing the **Learn Everything** platform:
- `learn-everything/CLAUDE.md`: Full architectural vision, tech stack, directory structure, coding conventions
- `learn-everything/.claude/rules/`: Four detailed rules files covering learning science, frontend, content generation, and API design
- `learn-everything/.claude/settings.json`: Project configuration for Claude Code

**Critical note**: The `learn-everything/` directory has the folder structure planned out but **contains zero code**. No `package.json`, no `tsconfig.json`, no Next.js scaffolding. It's purely a design specification.

### Phase 3: Where You Come In (April 2026 — now)

The Hermes Autumn Must Agent picks up from here. The vision and design are solid. The implementation needs to begin.

---

## 3. What Exists Today (File Map)

```
Learn-Everything/
├── ONBOARDING.md                          ← YOU ARE HERE
├── ARCHITECTURE.md                        ← Technical deep dive & roadmap
│
├── AI_Agents_Self_Study_Plan.md           ← 15-week CMSC848N study plan (complete)
├── Dashboard_Improvement_Analysis.md      ← 7 improvements grounded in learning science
│
├── AI_Agents_Dashboard.html               ← V1 prototype (basic)
├── AI_Agents_Dashboard_V2.html            ← V2 prototype (improved)
├── AI_Agents_Dashboard_V3.html            ← V3 prototype (full-featured, deployed)
├── deploy/
│   └── index.html                         ← V3 deployed here
│
└── learn-everything/                      ← THE NEXT.JS APP (design only, no code)
    ├── CLAUDE.md                          ← Master context doc (vision, conventions, commands)
    ├── .claude/
    │   ├── settings.json                  ← Project settings for Claude Code
    │   └── rules/
    │       ├── learning-science.md        ← NON-NEGOTIABLE pedagogy rules (read this!)
    │       ├── frontend.md                ← UI/component conventions
    │       ├── content-generation.md      ← AI prompt pipelines for course/quiz generation
    │       └── api-routes.md              ← Backend API design patterns
    ├── app/                               ← Empty (planned: Next.js App Router pages)
    ├── components/                         ← Empty (planned: React components)
    ├── lib/                               ← Empty (planned: business logic)
    ├── types/                             ← Empty (planned: TypeScript types)
    ├── prisma/                            ← Empty (planned: DB schema)
    └── tests/                             ← Empty (planned: test suites)
```

---

## 4. The Learning Science Foundation (Non-Negotiable)

Every feature MUST be grounded in education research. This is the project's core differentiator. The full details are in `learn-everything/.claude/rules/learning-science.md`, but here's the essence:

### 5-Stage Learning Progression (per week)

| Stage | Time | Purpose | Research Basis |
|-------|------|---------|----------------|
| **Warm Up** | ~5 min | Activate prior knowledge, set intent | Vygotsky (ZPD) |
| **Explore** | ~20 min | Productive failure — struggle before instruction | Kapur (effect size 0.37–0.58) |
| **Learn** | ~30 min | Core content: lectures, papers, videos | Sweller (Cognitive Load Theory) |
| **Deepen** | ~25 min | Quizzes, exercises, applied problems | Roediger (retrieval practice) |
| **Reflect** | ~10 min | Journal, metacognition, plan next steps | Zimmerman (SRL) |

### 3-State Mastery Tracking

- **None** → never attempted
- **Consumed** → read/watched but understanding unverified
- **Mastered** → can explain + apply, verified via quiz/exercise

### Priority Signaling

- **Required** — must understand for next week
- **Recommended** — solidifies understanding
- **Deep Dive** — optional, for going deeper

### Other Principles

- **30/70 theory-practice split** (flip the typical 70/30 lecture-heavy course)
- **Spaced repetition** via SM-2 algorithm (review at 1, 3, 7, 14, 30 days)
- **Interleaved practice** (mix problem types, don't block by topic)
- **Bridge content** (map learner's existing knowledge to new domain concepts)
- **Quiz design** targeting ~70% first-attempt success rate, with immediate explanatory feedback

---

## 5. The First Use Case: CMSC848N AI Agents Course

The study plan in `AI_Agents_Self_Study_Plan.md` covers:

**Prerequisites (Weeks 0A–0C):**
- 0A: ML Foundations (neural nets, gradient descent, PyTorch)
- 0B: RL Basics (MDPs, Q-learning, policy gradients)
- 0C: LLM Foundations (transformers, attention, fine-tuning)

**Core Course (Weeks 1–12):**
1. Intro to AI Agents & RL
2. RLHF — DPO & GRPO
3. Bilevel Optimization & Alignment
4. Reasoning Models — CoT, MCTS
5. Self-Improvement — Weak-to-Strong
6. Agentive Workflows & Design Patterns
7. Memory, Planning & Reasoning
8. Web Agents
9. Code Agents — Generation & Debugging
10. Code Agents — Security
11. World Models — Robotics & Simulation
12. AI-Generated Content Detection & Watermarking

**Learner profile**: Strong CS background, no prior ML/RL experience. 5–8 hours/week.

---

## 6. Key Design Decisions Already Made

These decisions are documented in `learn-everything/CLAUDE.md` and the rules files:

| Decision | Rationale |
|----------|-----------|
| **Next.js App Router + TypeScript** | File-based routing, SSR for personalized dashboards, type safety |
| **Tailwind CSS + shadcn/ui** | Consistent design, dark mode, responsive |
| **PostgreSQL + Prisma** | Type-safe DB, JSONB for flexible course structures, migrations |
| **Anthropic Claude API** | Long context for syllabus analysis, structured JSON generation |
| **Zod for validation** | Runtime type checking on API boundaries |
| **Learning science as non-negotiable constraint** | Not a nice-to-have — every feature must be pedagogically grounded |

---

## 7. What the Hermes Agent Should Do Next

### Immediate Priority: Get the App Running

The `learn-everything/` directory needs to go from design docs to working code:

1. **Scaffold the Next.js app** — `npx create-next-app@latest` with TypeScript, Tailwind, App Router
2. **Set up Prisma** — Define the database schema based on the types described in CLAUDE.md
3. **Build the onboarding flow** — Topic selection → background assessment → objective setting
4. **Implement course generation** — Claude API integration to generate personalized course structures
5. **Build the dashboard** — Port V3's visual design into React components with the 5-stage learning model
6. **Add quiz engine** — Generate and serve quizzes with immediate feedback
7. **Add progress tracking** — Mastery states, heatmap, skill radar, spaced repetition scheduling

### Guiding Principles for Iteration

- **Start with the V3 dashboard as visual reference** — it's a working prototype of the UX
- **Build vertically first** — get one complete flow working (onboard → generate → dashboard → quiz → track) before expanding
- **Respect the rules files** — they encode hard-won design decisions and learning science constraints
- **The AI agents course is the first test case** — but build generically so any topic works
- **Dashboard is a co-learning space** — the user should feel like they're working WITH the agent, not just consuming content

### What NOT to Do

- Don't skip the learning science rules — they're the product's moat
- Don't build a generic "course viewer" — the 5-stage progression and mastery tracking are what make this different
- Don't over-engineer auth/multi-tenancy early — single-user local-first is fine for MVP
- Don't generate courses without the bridge content — it's the key to personalization

---

## 8. Related Ideas & Inspiration

### Similar Projects / Concepts

- **Khan Academy's Khanmigo** — AI tutor that guides learning, but course-specific rather than generalizable
- **Brilliant.org** — Staged learning with productive failure, excellent UX for math/science
- **Anki / SuperMemo** — Spaced repetition systems, but no course structure or adaptive planning
- **fast.ai** — Jeremy Howard's teaching philosophy (code-first, then theory) aligns with our Explore→Learn progression
- **Duolingo** — Habit loops and streak mechanics, but for language; our sprint engine serves similar purpose
- **Generative Agents (Stanford)** — Park et al.'s "AI Town" paper shows agents with memory and reflection, parallels our agent's learning memory

### Academic Foundations

- **Kapur's Productive Failure** (53-study meta-analysis): Problem-solving before instruction, effect sizes 0.37–0.58
- **Bjork's Desirable Difficulties**: Spacing, interleaving, retrieval practice > re-reading
- **Zimmerman's Self-Regulated Learning**: Forethought → performance → self-reflection cycle
- **Vygotsky's ZPD**: Scaffold from what learner knows to what they need to learn
- **Keshav's Three-Pass Paper Reading**: Skim → Study → Implement (our paper depth indicators)

### Emerging Directions to Consider

- **MCP (Model Context Protocol) integration** — Let the learning agent access external tools (search papers, check code, browse docs) via MCP servers
- **Multi-agent tutoring** — Separate agents for different roles: curriculum designer, quiz master, study buddy, progress analyzer
- **Adaptive difficulty** — Use quiz performance to dynamically adjust content difficulty and pacing
- **Peer learning simulation** — Agent plays "study partner" role, asks Socratic questions, debates concepts
- **Knowledge graph visualization** — Show concept dependencies as an interactive graph the learner explores
- **Voice/conversational mode** — Explain concepts aloud for "teach-back" verification of mastery

---

## 9. Quick Reference: Key Files to Read

| Priority | File | Why |
|----------|------|-----|
| 1 | This file (`ONBOARDING.md`) | Full context overview |
| 2 | `ARCHITECTURE.md` | Technical roadmap and implementation plan |
| 3 | `learn-everything/CLAUDE.md` | Detailed architecture, conventions, commands |
| 4 | `learn-everything/.claude/rules/learning-science.md` | Non-negotiable pedagogy rules |
| 5 | `Dashboard_Improvement_Analysis.md` | Research-backed design decisions |
| 6 | `AI_Agents_Self_Study_Plan.md` | The first course to implement |
| 7 | `learn-everything/.claude/rules/content-generation.md` | How AI generates courses/quizzes |
| 8 | `learn-everything/.claude/rules/frontend.md` | UI patterns and components |
| 9 | `learn-everything/.claude/rules/api-routes.md` | Backend API design |
| 10 | `AI_Agents_Dashboard_V3.html` | Visual reference for the dashboard |

---

*Document created: April 2026*
*For: Hermes Autumn Must Agent onboarding*
*Project owner: Watson*
