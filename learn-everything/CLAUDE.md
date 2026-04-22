# Learn Everything: Claude Code Context

## Agent Onboarding

**New here?** Start with these two files in the project root (one level up):
- `ONBOARDING.md` — Full project context, history, vision, learning science foundation, and what to do next
- `ARCHITECTURE.md` — Big-picture system architecture and open questions

Then come back here for coding conventions and detailed rules.

---

## Project Overview

**Learn Everything** is a generalized, AI-powered learning platform that evolved from Watson's self-study dashboard for UMD's CMSC848N (AI Agents) course. Rather than being course-specific, it now:

1. **Discovers what users want to learn** through conversational onboarding
2. **Assesses their background and learning objectives** using educational diagnosis
3. **Generates personalized learning portals** using Anthropic Claude API
4. **Tracks progress through learning science-backed engagement systems** (heatmaps, streaks, quizzes, sprint timers)

The core insight: the PROCESS that created the agent course dashboard (syllabus analysis → background assessment → bridge content → stage-based organization → quiz generation → engagement mechanics) generalizes to ANY subject.

### Problem It Solves

Most learners face:
- **Cognitive overload**: too many resources, unclear path
- **Motivation gaps**: no tracking, no habit loop
- **Knowledge gaps**: no bridge from what they know to what they need to learn
- **Shallow learning**: passive consumption vs. active retrieval

Learn Everything solves these through:
- Proactive scaffolding based on user background
- Learning-stage progression (Warm Up → Explore → Learn → Deepen → Reflect)
- Mastery tracking with retrieval-based quizzes
- Daily sprint mechanics to build habit
- Real-time heatmap + streak visualization

---

## Technical Architecture

**Stack:**
- **Frontend**: Next.js App Router with TypeScript
- **UI**: Tailwind CSS + shadcn/ui components
- **Backend**: Next.js API routes
- **Database**: PostgreSQL + Prisma ORM
- **AI**: Anthropic Claude API for content generation
- **Deployment**: Vercel

**Directory Structure:**
```
learn-everything/
├── CLAUDE.md                           # This file
├── PROJECT_SUMMARY.md                  # Detailed origin + vision
├── .claude/
│   ├── settings.json
│   ├── rules/
│   │   ├── learning-science.md         # Non-negotiable pedagogy rules
│   │   ├── frontend.md                 # UI/component conventions
│   │   ├── content-generation.md       # AI prompt pipelines
│   │   └── api-routes.md               # Backend API design
│   └── skills/
│       └── generate-course/SKILL.md    # Skill for course generation
├── app/
│   ├── layout.tsx                      # Root layout
│   ├── page.tsx                        # Landing: topic discovery
│   ├── onboarding/
│   │   └── page.tsx                    # Multi-step background wizard
│   ├── dashboard/
│   │   ├── page.tsx                    # Course library + list
│   │   └── [courseId]/
│   │       ├── page.tsx                # Main dashboard (week view)
│   │       ├── sprint/page.tsx         # Daily 25-min sprint UI
│   │       ├── radar/page.tsx          # Skill radar visualization
│   │       ├── trajectory/page.tsx     # Heatmap + streaks + calendar
│   │       └── journal/page.tsx        # Session notes + reflection
│   └── api/
│       ├── generate-course/route.ts    # POST: syllabus → course structure
│       ├── generate-quizzes/route.ts   # POST: items → quiz questions
│       ├── user/route.ts               # GET/POST user profile
│       ├── courses/route.ts            # GET list, POST create
│       └── progress/route.ts           # PUT mastery updates
├── components/
│   ├── onboarding/
│   │   ├── TopicSelector.tsx           # "What do you want to learn?"
│   │   ├── BackgroundAssessment.tsx    # Learning history questionnaire
│   │   └── ObjectiveSelector.tsx       # Duration + intensity + goals
│   ├── dashboard/
│   │   ├── WeekView.tsx                # 4-stage week layout
│   │   ├── StageCard.tsx               # Warm Up/Explore/Learn/Deepen
│   │   ├── ResourceItem.tsx            # Single resource with checkbox + priority
│   │   ├── QuizModal.tsx               # Question modal with feedback
│   │   ├── SprintEngine.tsx            # 25-min timer + item selection
│   │   ├── SkillRadar.tsx              # Radar chart of mastery by skill
│   │   ├── Heatmap.tsx                 # GitHub-style contribution grid
│   │   ├── Journal.tsx                 # In-session notes interface
│   │   └── Sidebar.tsx                 # Course nav + stats
│   └── ui/
│       ├── ProgressBar.tsx             # Linear or circular progress
│       ├── Badge.tsx                   # Priority/status badges
│       ├── Modal.tsx                   # Generic modal wrapper
│       ├── Timer.tsx                   # Countdown timer
│       └── Tabs.tsx                    # Tab navigation
├── lib/
│   ├── ai/
│   │   ├── course-generator.ts         # Main orchestration for course creation
│   │   ├── quiz-generator.ts           # Quiz question generation
│   │   ├── bridge-generator.ts         # Background → domain bridge content
│   │   ├── prompts.ts                  # Prompt templates for Claude
│   │   └── validators.ts               # Validate generated JSON
│   ├── learning-science/
│   │   ├── spaced-repetition.ts        # SM-2 algorithm for review scheduling
│   │   ├── sprint-planner.ts           # Auto-generate daily sprints from items
│   │   ├── mastery-tracker.ts          # Consumed vs. mastered transitions
│   │   └── learning-stage.ts           # Stage progression logic
│   ├── hooks/
│   │   ├── useProgress.ts              # Fetch + update mastery state
│   │   ├── useSprint.ts                # Sprint timer + item state
│   │   └── useQuiz.ts                  # Quiz modal state + grading
│   ├── db.ts                           # Prisma client + db utilities
│   ├── auth.ts                         # Session/user auth (stub for now)
│   └── utils.ts                        # Shared utilities
├── types/
│   ├── course.ts                       # Course, Week, Stage, Item, Resource
│   ├── quiz.ts                         # Quiz, Question, Answer, Attempt
│   ├── user.ts                         # User, Profile, Settings
│   ├── progress.ts                     # MasteryRecord, Session, Journal
│   └── api.ts                          # Request/response types
├── prisma/
│   ├── schema.prisma                   # Database schema
│   └── migrations/                     # Migration history (auto-generated)
└── tests/
    ├── unit/                           # Unit tests for logic
    └── integration/                    # API + DB integration tests
```

---

## Design Decisions

### Why Next.js + TypeScript
- App Router provides file-based routing with natural nested layouts
- API routes in the same repo simplify deployment
- TypeScript catches errors early, crucial for complex state (mastery, progress)
- Full-stack SSR allows personalized dashboard on first load

### Why Prisma + PostgreSQL
- The original dashboard used in-memory state (WEEKS array in JS); this doesn't scale to multi-user
- Prisma provides type-safe DB operations that sync with TypeScript types
- PostgreSQL supports JSONB for flexible course structure storage
- Easy migrations as schema evolves

### Why Anthropic Claude API
- Long-context window ideal for analyzing course syllabi
- Reasoning capability needed for bridge content (connecting user background to domain)
- Can generate structured JSON (course outline, quiz questions) reliably
- Better at content that requires domain understanding vs. GPT for basic summarization

### Why Tailwind + shadcn/ui
- Consistency with modern design patterns
- Dark mode support built-in (for accessibility + night studying)
- Component library reduces duplication
- Responsive defaults keep mobile-first

### Why Learning Science is Non-Negotiable
Every feature must be grounded in education research:
- **Stage progression**: Kapur (productive failure), Vygotsky (ZPD), Zimmerman (self-regulated learning)
- **Mastery tracking**: Bjork (desirable difficulties), Ebbinghaus (spacing)
- **Quizzes**: Roediger (retrieval practice), Dunlosky et al. (spacing > cramming)
- **Engagement**: Deci & Ryan (autonomy), Csikszentmihalyi (flow), habit stacking
- **Content sequencing**: 30/70 theory-practice split, three-pass paper reading (Keshav)

See `.claude/rules/learning-science.md` for specifics.

---

## Coding Conventions

### TypeScript
- Strict mode enabled
- No `any` types — use generics or union types
- Explicit return types on all functions
- Prefer interfaces for domain types, types for unions/primitives

### Components
- Functional components with hooks
- Naming: PascalCase, file path matches component name
- Props interface named `${ComponentName}Props`
- Place in `components/` with subdirectories matching app structure

### API Routes
- Handlers are `GET`, `POST`, `PUT`, `DELETE`
- Return JSON with `{ success: boolean, data?: T, error?: string }`
- Validate input with Zod
- Log requests in development

### Database
- Use Prisma client from `lib/db.ts` singleton
- Models should be singular and descriptive
- Relations use explicit foreign keys
- Timestamps on all models (createdAt, updatedAt)

### File Organization
- Keep `lib/` for business logic, `components/` for UI
- Group API routes by resource: `api/courses/`, `api/user/`, `api/progress/`
- Use barrel exports (`index.ts`) in lib directories

---

## Key Commands

```bash
# Development
npm run dev              # Start dev server (localhost:3000)
npm run build           # Production build
npm run start           # Run production build locally

# Database
npx prisma migrate dev  # Create + apply migration
npx prisma db push     # Push schema to DB (dev)
npx prisma studio     # Open DB GUI

# Testing & Linting
npm run test           # Run jest tests
npm run lint           # Run eslint
npm run type-check    # Run tsc type checking

# Deployment
npm run build && npm run start  # Manual production test
# Or push to GitHub for Vercel auto-deploy
```

---

## Learning Science Principles (Non-Negotiable)

**See `.claude/rules/learning-science.md` for full details.** Quick summary:

### 1. Five-Stage Learning Progression
Every course week is organized into stages:
1. **Warm Up** (5 min): Connect prior knowledge, set intent
2. **Explore** (20 min): Productive failure, grapple with problem before instruction
3. **Learn** (30 min): Core content, lectures, papers
4. **Deepen** (25 min): Quizzes, applied problems, bridge gaps
5. **Reflect** (10 min): Journal entry, next steps

### 2. Mastery Tracking (3-State)
- **None**: Never attempted
- **Consumed**: Read/watched, but not internalized
- **Mastered**: Can explain + solve problems, retrieved successfully

### 3. Priority Signaling
- **Required**: Must understand for next week
- **Recommended**: Solidifies understanding
- **Deep Dive**: Advanced, for going deeper

### 4. Quiz Design
- Test UNDERSTANDING not memorization
- Mix: multiple-choice, true/false, conceptual short-answer
- Calibrated to item's learning objective
- Immediate feedback (explain correct answer + why others are wrong)

### 5. Spaced Repetition
- First review: 1 day after mastery
- Then: 3 days, 7 days, 2 weeks, 1 month
- Auto-generated in sprint engine

### 6. 30/70 Theory-Practice Split
- 30% theory: lectures, papers, explanations
- 70% practice: exercises, quizzes, projects, implementation

---

## How to Start a New Feature

1. **Read the rules** in `.claude/rules/` matching your context
2. **Check types** in `types/` to understand data structures
3. **Reference existing components** for patterns (e.g., `StageCard.tsx` for UI patterns)
4. **Validate with learning science** — if it touches pedagogy, justify in `.claude/rules/learning-science.md`
5. **Add tests** before shipping

---

## Imports

Core rules and guidance are in separate files:
- Learning science principles: `@rules/learning-science.md`
- Frontend/UI conventions: `@rules/frontend.md`
- Content generation pipelines: `@rules/content-generation.md`
- API design: `@rules/api-routes.md`
- Course generation skill: `@skills/generate-course/SKILL.md`

See those files for deep dives on specific domains.
