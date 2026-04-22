# Learning Science Rules

paths:
  - lib/learning-science/**
  - lib/ai/**
  - components/dashboard/**
  - app/dashboard/**
  - app/onboarding/**

---

## Core Principle

**Every feature that touches learning MUST be grounded in education research.** These are non-negotiable constraints that take precedence over engineering convenience.

The goal: maximize long-term retention and transfer, not short-term engagement metrics.

---

## 1. Five-Stage Learning Progression

### What It Is
Every week in a course is organized into 5 sequential learning stages, each with distinct pedagogical purpose:

1. **Warm Up** (~5 min)
   - Purpose: Activate prior knowledge, establish learning goal
   - Activities: Read objective, take diagnostic quiz (not graded), discuss why this matters
   - Cognitive load: Low
   - Research: Vygotsky's Zone of Proximal Development (ZPD)

2. **Explore** (~20 min)
   - Purpose: Productive failure—struggle with problem BEFORE instruction
   - Activities: Attempt exercises without help, grapple with difficult concepts
   - Why: Kapur's research shows pre-training on hard problems improves later instruction
   - NOT: watching lecture or passive input
   - Research: Kapur & Bielaczyc (2012) "Productive Failure"

3. **Learn** (~30 min)
   - Purpose: Core instruction and concept building
   - Activities: Lecture, papers (three-pass method), videos, explanations
   - Scaffolding: Use bridge content (CS background → domain-specific)
   - Cognitive load: Manage with Sweller's Cognitive Load Theory
   - Research: Keshav's "How to Read a Paper", multimedia principle (Mayer)

4. **Deepen** (~25 min)
   - Purpose: Retrieval practice and applying new knowledge
   - Activities: Quizzes, practice problems, code implementation, case studies
   - Spacing: Use SM-2 algorithm to schedule review
   - Mix: interleave different problem types (not blocked by type)
   - Research: Roediger & Karpicke (2006) "The Power of Testing Memory"

5. **Reflect** (~10 min)
   - Purpose: Metacognition, consolidation, plan next action
   - Activities: Journal prompt, summarize what was learned, identify gaps, set next goal
   - NOT: busywork—must be deliberate and introspective
   - Research: Zimmerman's Self-Regulated Learning (SRL), reflection cycle

### Implementation Rules
- **All courses MUST use this 5-stage structure per week.** No exceptions.
- Within each stage, content is **sequenced by priority**:
  - **Required**: Must complete to move forward
  - **Recommended**: Solidifies understanding, should complete
  - **Deep Dive**: Optional, for mastery and going deeper
- Stage cards in UI clearly label the stage, time estimate, and goal
- Don't allow skipping "Explore" → learner must engage with productive failure first
- Sprint engine should auto-generate items from Explore + Deepen stages (not Warm Up or Reflect)

---

## 2. Mastery Tracking (Three-State Model)

### What It Is
Every resource item has a mastery state that transitions through stages:

```
None (never attempted)
  ↓
Consumed (read/watched, but understanding unclear)
  ↓
Mastered (can explain + apply, retrieved successfully from memory)
```

### NOT a Binary (Seen/Unseen)
- Passive consumption ≠ mastery
- Must involve retrieval or application to transition to Mastered
- Quizzes and exercises are the evidence of mastery, not just marking done

### Transitions
- **None → Consumed**: User marks as read/watched (self-report or time-based)
- **Consumed → Mastered**: Only after:
  - Answering quiz question correctly, OR
  - Completing related exercise/implementation, OR
  - Passing self-assessment (e.g., explaining concept aloud)
- **Mastered → Review Queue**: After 1+ days, item re-enters spaced repetition schedule

### UI Signals
- Checkbox (visual progress) but with THREE states, not binary
- Mastered items show green checkmark
- Consumed items show gray half-check or "in progress" indicator
- None items show empty circle

### Rules
- Never auto-mark as Mastered (require evidence of understanding)
- Allow "unmask" if learner indicates confusion later
- Track mastery per item, not per week (granular)
- Surface mastery gaps in Radar visualization

---

## 3. Priority Signaling

### What It Is
Every learning resource has a **priority label** that signals importance without creating false urgency:

- **Required** (🔴 red): Essential for understanding next week or course goal. Prerequisite mastery expected.
- **Recommended** (🟡 yellow): Solidifies understanding, good for most learners. Important but not blocking.
- **Deep Dive** (🔵 blue): For learners who want mastery-plus, going deeper into theory or advanced applications.

### Why This Matters
Research: Kogut et al. on "choice overload" — too many options paralyze learners. Clear priority reduces cognitive load.

### Rules
- Every item MUST have a priority label
- Default sprint engine prioritizes Required → Recommended → Deep Dive
- Don't use priority as a way to artificially inflate perceived importance (avoid: "Required but optional")
- Communicate clearly: "You need this to understand topic X" (Required), "This will solidify your understanding" (Recommended), "Go here if you want to master this" (Deep Dive)
- Deep Dive should NOT be needed for next week's Required items

---

## 4. Quiz Design Principles

### What Quizzes Test
- **Understanding** (procedural + conceptual), not memorization
- **Transfer**: Can apply concept in new context?
- **Retention**: Retrieved from long-term memory, not short-term?

### What Quizzes DON'T Do
- Test trivia or factoids
- Focus on surface-level recall (dates, names, definitions only)
- Trick the learner with ambiguous wording
- Require memorized formulas without context

### Question Types
Mix across quizzes (don't repeat same type):
1. **Multiple Choice (MC)** – Conceptual understanding, 4 distractors
2. **True/False (T/F)** – Quick checks, can pair with "explain why"
3. **Short Answer** – Conceptual questions: "Why does X work?", "What would happen if...?"
4. **Code/Implementation** – For programming topics, write small function
5. **Ranking/Matching** – Relationships, priorities, concepts

### Feedback Rules
- Immediate feedback (not delayed)
- Explain WHY the correct answer is right
- Explain WHY each distractor is wrong (learning opportunity)
- Offer remediation link: "Need to review? Read X again."
- Don't shame: positive tone, position as "let's strengthen understanding"

### Difficulty Calibration
- Baseline: ~70% success rate on first attempt (hard enough to require retrieval, not so hard it's demoralizing)
- If <50% success: too hard, likely instruction gap (revise content)
- If >85% success: too easy, not testing retrieval
- Adjust per item based on attempts

### Constraints
- Minimum 3 questions per week (enforce spacing)
- Maximum 10 per week (avoid fatigue)
- Generated content MUST be validated by human review before going live (see content-generation.md)

---

## 5. Spaced Repetition (SM-2 Algorithm)

### What It Is
Items don't stay in "Mastered" forever. Research (Ebbinghaus forgetting curve) shows we need periodic retrieval to maintain memory.

After an item is mastered, schedule reviews:
- **Day 1**: Review immediately after mastery (rehearsal)
- **Day 3**: Three days later
- **Day 7**: One week later
- **Day 14**: Two weeks later
- **Day 30**: One month later
- **Then**: Monthly reviews for long-term retention

### SM-2 Algorithm (Simplified)
```
After correct answer:
  nextReviewDate = today + interval * easeFactor
  interval = 1 (first review), 3, 7, 14, 30, ...
  easeFactor = 1.3 (initial)
  If correct: easeFactor += 0.1
  If wrong: easeFactor -= 0.2 (but never < 1.3)

After wrong answer:
  interval resets to 1 (start spacing over)
```

### Sprint Integration
- Sprint engine daily generates "review queue" for items in spaced repetition schedule
- These appear as quiz items in the daily sprint
- User sees "This is a review quiz for {topic}" label
- Mix new Deepen items with review items in same sprint

### Rules
- Don't force review if user is on streak and feeling good (allow some flexibility)
- BUT: if review is skipped >5 days, auto-add to next sprint (maintenance)
- Track "review adherence" as a meta-learning metric (should be >80%)

---

## 6. The 30/70 Theory-Practice Ratio

### What It Is
Research consensus (Deliberate Practice, Growth Mindset literature) shows optimal learning splits roughly:
- **30%**: Theory, explanation, conceptual understanding (passive input)
- **70%**: Practice, problems, exercises, implementation (active retrieval)

Flip the typical course (usually 70% lecture / 30% homework).

### Application to Learn Everything
- **Warm Up + Learn stages**: ~35% of week time (theory)
- **Explore + Deepen + Reflect stages**: ~65% of week time (practice/struggle)
- Within Learn stage: papers/videos (passive) are scaffolded heavily with bridge content
- Quizzes and exercises are NOT optional "bonus" — they ARE the curriculum

### Monitoring
- Track time spent in each stage per week
- If practice drops below 60%, alert course designer
- If theory exceeds 40%, content is too lecture-heavy

### Rules
- Don't let theory-heavy resources dominate (e.g., 5 papers and 1 exercise = imbalanced)
- Exercises must be real (code that runs, problems with grading, not toy examples)
- Practice items should require 20+ minutes of work, not 2 minutes

---

## 7. Bridge Content: Connecting Prior Knowledge to New Domain

### What It Is
User comes with background (e.g., "I know Python and basic CS"). Domain is new (e.g., "I've never studied RL").

**Bridge content** explicitly connects them: "You know X in programming; in RL, it's analogous to Y."

### Why It Matters
Research: Schema theory (Bartlett, Chi) — new knowledge must connect to existing mental models. Explicit bridges reduce cognitive load and accelerate learning.

### Generation Process
1. Assess user's background (onboarding questionnaire)
2. For each week, identify prerequisite domain concepts
3. Generate 1-2 bridge notes per week: "If you know {prior concept}, think of this RL concept as..."
4. Bridge notes appear in Warm Up stage (not Learn, so they're not instruction, they're orientation)

### Examples
- **AI Agents course**: "You know graph search from algorithms; agents do tree search over states/actions."
- **Quantum computing**: "You know linear algebra matrices; quantum gates are unitary matrices."
- **Economics**: "You know supply/demand curves; in game theory, each player has a 'payoff function' like a demand curve."

### Rules
- Generate bridges for ALL cohorts if possible (maximize accessibility)
- Don't assume knowledge → ask (onboarding)
- Bridges should be 2-3 sentences, not lengthy
- Validate bridges (ask: does this analogy break down? false equivalence?)

---

## 8. Active Recall and Interleaving

### Active Recall
Every learning session should include retrieval opportunities:
- Quizzes during Learn stage (immediate recall)
- Exercises requiring application
- Reflection prompts asking learner to explain in own words
- NOT: re-reading notes, re-watching videos

### Interleaving
Mix problem types and topics in practice sessions, don't block by type:

**❌ BLOCKED** (ineffective):
```
Monday: All matrix algebra problems
Tuesday: All eigenvalue problems
```

**✓ INTERLEAVED** (effective):
```
Monday: Matrix problem #1, eigenvalue problem #1, matrix problem #2, eigenvalue problem #2, ...
```

Research: Rohrer & Taylor (2007) — interleaved practice improves transfer.

### Sprint Engine Rule
When auto-generating daily sprints:
- Mix Explore + Deepen items from different topics
- Don't sort by topic (breaks interleaving)
- Include 1-2 review items (spaced repetition)
- Randomize order within priority level

---

## 9. Productive Failure (Explore Stage)

### What It Is
Before instruction, learners should grapple with a problem they can't solve yet. This struggle—without immediate help—primes the brain to receive and integrate the instruction.

Research: Kapur & Bielaczyc (2012) — pre-exposure to hard problems increases learning gains from subsequent instruction by 30-40%.

### Why It Works
- Activates existing schemas
- Surfaces misconceptions (which instruction then corrects)
- Increases attention to upcoming instruction
- Improves retention of learned concepts

### Implementation
- Explore stage MUST come BEFORE Learn stage in the week
- Explore items should be hard (learners may fail, that's OK)
- Don't provide solution during Explore (frustration is part of the process)
- In Learn stage, explicitly revisit Explore problems and show solution
- Deepen stage then reinforces with similar (but not identical) problems

### Rules
- Never let learner skip Explore stage
- Signal clearly: "You might not be able to solve this yet—that's the point!"
- Collect data on Explore attempts (even failed ones have learning value)
- Don't grade Explore items harshly; goal is to struggle productively, not demonstrate mastery

---

## 10. Autonomy, Competence, Flow

### Deci & Ryan Self-Determination Theory
Intrinsic motivation requires:
1. **Autonomy**: Learner has choice (can pick Deep Dive topics, skip optional Recommended items)
2. **Competence**: Tasks are calibrated to ability (flow state, not too hard, not too easy)
3. **Relatedness**: Connection to purpose/community (e.g., "this skill is used in X real-world scenario")

### Csikszentmihalyi Flow State
Optimal engagement when:
- Challenge slightly exceeds current skill (edge of competence)
- Clear goals and immediate feedback
- Intrinsic motivation (not external reward)

### Implementation
- **Autonomy**: Deep Dive resources optional, Recommended but not Required, user can set own pace
- **Competence**: Quiz difficulty calibrated to ~70% success; sprint items auto-scaled by mastery
- **Relatedness**: Include 1-2 sentences per week explaining why this skill matters (career, research, life)
- **Flow**: Sprint timer is optional (don't force), but encourage focus sessions for habit

### Rules
- Don't gamify extrinsically (avoid: "earn points for streaks")—but DO use streaks as intrinsic habit tracker
- Streaks are about building consistency habit, not competition
- Celebrate mastery progress, not just completion
- Surface learner agency: "You chose to go deep on X, here are advanced resources"

---

## Summary Checklist for New Features

Before shipping any feature, verify:

- [ ] **Stages**: Does it fit into one of the 5 stages, or does it respect the stage progression?
- [ ] **Mastery**: Is mastery tracked correctly (3-state, not binary)?
- [ ] **Priority**: Are Required/Recommended/Deep Dive clearly labeled?
- [ ] **Quizzes**: Do quizzes test understanding, with immediate feedback?
- [ ] **Spacing**: Does new content integrate with spaced repetition?
- [ ] **30/70**: Is the theory-practice ratio balanced?
- [ ] **Bridges**: Are there connections to prior knowledge?
- [ ] **Retrieval**: Does the feature involve active recall?
- [ ] **Autonomy**: Can learner make meaningful choices?
- [ ] **Competence**: Is difficulty calibrated correctly?

If yes to 7+, ship it. If no to 3+, redesign.
