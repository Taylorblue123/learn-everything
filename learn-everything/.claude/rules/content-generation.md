# Content Generation Rules

paths:
  - lib/ai/**
  - app/api/generate-course/**
  - app/api/generate-quizzes/**

---

## Overview

The content generation pipeline is the heart of Learn Everything. It takes:
- **Input**: Topic + user background/goals
- **Process**: Call Claude API with structured prompts
- **Output**: Course structure (weeks, stages, items, resources), quizzes, bridge content

All generated content MUST be validated before going live.

---

## The Pipeline

```
User Input (Topic + Background)
  ↓
Onboarding Assessment
  ├─ Learning background (ML/CS/other experience)
  ├─ Study capacity (5-8 hrs/week)
  ├─ Goals (career, research, hobby)
  └─ Constraints (time zone, preferences)
  ↓
Course Generation (Claude)
  ├─ Analyze topic, decompose into skills/concepts
  ├─ Structure by 5 learning stages per week
  ├─ Assign priority labels (Required/Recommended/Deep Dive)
  ├─ Curate resources (papers, videos, exercises)
  ├─ Generate bridge content (CS→domain connections)
  └─ Output: JSON course structure
  ↓
Quiz Generation (Claude)
  ├─ Per item, generate 2-3 questions
  ├─ Mix question types
  ├─ Calibrate difficulty to ~70% success
  └─ Output: Question bank with immediate feedback
  ↓
Validation (Human)
  ├─ Review course outline
  ├─ Check for gaps, dependencies, flow
  ├─ Verify bridge analogies are accurate
  ├─ Grade quiz questions for learning value
  └─ Flag for revision if needed
  ↓
Go Live
```

---

## Course Generation

### Input Structure
```typescript
interface CourseGenerationRequest {
  topic: string;                    // "AI Agents", "Quantum Computing", etc.
  userBackground: {
    education: string;              // e.g., "BS Computer Science"
    experience: string[];           // ["5 years software eng", "some ML"]
    programmingLanguage?: string;   // e.g., "Python"
  };
  learningGoals: string[];          // ["Use in my job", "Understand theory"]
  studyCapacity: {
    hoursPerWeek: number;           // 5-8
    sessionLength: number;          // 25, 45, 60 (minutes)
  };
  courseLength: {
    weeks: number;                  // 8, 12, etc.
    targetDepth: 'introductory' | 'intermediate' | 'advanced';
  };
}
```

### Prompt Structure
The course generation prompt has multiple sections:

```
ROLE: You are an expert curriculum designer specializing in personalized learning.

CONTEXT:
- Topic: {topic}
- User background: {background summary}
- Study capacity: {hours/week}
- Course length: {weeks}
- Learning science principles applied: (list of 5-stage progression, productive failure, etc.)

TASK: Generate a course structure for {topic} that is:
1. Scaffolded from user's background to advanced concepts
2. Organized into 5-stage learning progressions per week
3. Balanced between theory (30%) and practice (70%)
4. Includes explicit bridges from user's prior knowledge
5. Has clear priority labels (Required/Recommended/Deep Dive)

OUTPUT: A JSON object with this schema:
{
  "courseTitle": string,
  "description": string,
  "weeks": [
    {
      "weekNumber": number,
      "title": string,
      "description": string,
      "bridgeNote": string (explicit connection to user background),
      "learningObjectives": string[],
      "stages": [
        {
          "stageName": "Warm Up" | "Explore" | "Learn" | "Deepen" | "Reflect",
          "timeEstimate": number (minutes),
          "goal": string,
          "items": [
            {
              "id": string (auto-generate),
              "title": string,
              "description": string,
              "type": "reading" | "video" | "exercise" | "discussion" | "reflection",
              "priority": "Required" | "Recommended" | "Deep Dive",
              "resources": [
                {
                  "title": string,
                  "url": string (or "to-be-sourced"),
                  "depth": "skim" | "study" | "implement" (for papers),
                  "estimatedTime": number (minutes)
                }
              ],
              "learningObjective": string (specific, measurable)
            }
          ]
        }
      ]
    }
  ]
}

VALIDATION RULES:
- Every week must have all 5 stages
- Warm Up: 5 min max
- Explore: 15-25 min, productive failure focus
- Learn: 25-35 min, core instruction + bridges
- Deepen: 20-30 min, quizzes + exercises
- Reflect: 8-12 min, journaling
- Each week totals 60-90 min (fits "5-8 hrs/week" study capacity)
- Required items prerequisite to next week
- Bridge notes must be specific and non-obvious
```

### Sourcing Resources
For resources marked "to-be-sourced":
1. **Preferred sources** (in order of priority):
   - Academic papers (arXiv, scholar.google.com, ResearchGate)
   - Textbooks (O'Reilly, MIT Press, Manning)
   - Free educational content (MIT OpenCourseWare, fast.ai, Distill.pub)
   - Documented code/GitHub repositories (for implementation examples)
   - High-quality blog posts (by recognized experts, not Medium)

2. **After generation**, manually verify URLs are active and relevant
3. **Fallback**: If a resource isn't available, describe it and mark for manual sourcing

4. **For papers**: Use arXiv identifiers when possible (more stable URLs)

### Bridge Content Quality Check
After generation, verify each bridge note:
- [ ] Is it specific to this user's background? (Not generic)
- [ ] Does the analogy break down? (Check false equivalences)
- [ ] Is it a useful connection? (Does it reduce cognitive load?)
- [ ] Is it 2-3 sentences max? (Not a lengthy explanation)

**Example good bridge:**
"In Python, you use `if/else` for conditional logic; in RL, a policy is like a learned function that maps states to actions."

**Example bad bridge:**
"This is kind of like something you might know." (Vague)

---

## Quiz Generation

### Input Structure
```typescript
interface QuizGenerationRequest {
  courseId: string;
  itemId: string;                   // Single item to create quizzes for
  learningObjective: string;        // From course structure
  difficulty: 'introductory' | 'intermediate' | 'advanced';
  count: number;                    // Usually 2-3 questions per item
}
```

### Prompt Structure
```
ROLE: You are an expert assessment designer creating quizzes that test deep understanding, not memorization.

CONTEXT:
- Learning objective: {objective}
- Topic: {course topic}
- Difficulty level: {difficulty}
- Expected success rate: ~70% (hard enough to require retrieval, not so hard it's demoralizing)

TASK: Generate {count} high-quality quiz questions that test whether the learner can:
1. Explain the concept in their own words
2. Apply the concept to a new situation
3. Distinguish this concept from related ones

OUTPUT: A JSON object with this schema:
{
  "questions": [
    {
      "id": string (auto-generate UUID),
      "type": "multiple_choice" | "true_false" | "short_answer",
      "text": string (clear, unambiguous wording),
      "learningObjective": string (why we're asking this),
      "correctAnswer": string | boolean | object,
      "explanation": string (explain why the answer is correct),
      "options": [                  // Only for multiple_choice
        {
          "id": string,
          "text": string,
          "feedback": string         // Why this is wrong (teaching moment)
        }
      ],
      "rubric": string              // For short_answer: how to grade
    }
  ]
}

VALIDATION RULES FOR EACH QUESTION:
- Multiple choice: 4 options (1 correct, 3 plausible distractors)
- Distractors must reflect common misconceptions (not trick answers)
- True/false: provide explanation for both sides
- Short answer: rubric must be objective (not "reasonable interpretation")
- Explanation: 2-3 sentences explaining correct answer + why distractors are wrong
- Language: clear, no ambiguity, no trick wording
```

### Question Type Distribution
Over a full course (not per week):
- 50% multiple choice (conceptual, broader coverage)
- 30% true/false (quick checks, misconception probing)
- 20% short-answer (deep understanding, transfer)

### Difficulty Calibration
- **Introductory**: Should be solvable with knowledge from Learning stage (past lessons)
- **Intermediate**: Requires integration across multiple concepts
- **Advanced**: Requires transfer to new scenario or synthesis

Test calibration post-launch:
- Track success rate per question
- If <50% success: too hard, revise or add scaffolding
- If >85% success: too easy, increase difficulty or depth
- Adjust SM-2 schedule accordingly

---

## Validation Process

### Before Go-Live
Human reviewer must:

1. **Course Structure**
   - [ ] All 5 stages present each week
   - [ ] Time estimates realistic (totals 60-90 min/week)
   - [ ] Learning objectives specific and measurable
   - [ ] Resources exist and are relevant
   - [ ] Bridge notes are accurate and useful
   - [ ] Priority labels make sense (Required items are truly blocking)
   - [ ] Progression feels logical (topics build on each other)

2. **Bridge Content**
   - [ ] Each bridge is specific to the user's background
   - [ ] Analogy doesn't break down
   - [ ] Non-obvious connection (not trivial)
   - [ ] Reduces cognitive load for this learner

3. **Quiz Questions**
   - [ ] Tests understanding, not memorization
   - [ ] Difficulty ~70% success rate (calibrated to stage)
   - [ ] Explanations are clear and teaching-focused
   - [ ] Distractors reflect common misconceptions
   - [ ] Language is unambiguous

### Validation Checklist Template
```json
{
  "courseId": "...",
  "reviewDate": "2026-03-28",
  "reviewer": "human_name",
  "status": "approved" | "revise" | "rejected",
  "issues": [
    {
      "severity": "critical" | "major" | "minor",
      "category": "structure" | "bridge" | "quiz" | "resource",
      "description": "...",
      "itemId": "..." (if applicable),
      "suggestedFix": "..."
    }
  ],
  "notes": "..."
}
```

### Revision Workflow
If issues found:
1. Flag specific items for revision
2. Send revision request back to Claude with feedback
3. Re-validate before go-live

Critical issues (e.g., factually wrong bridge, nonsensical quiz) block go-live.
Minor issues can be flagged for post-launch improvement.

---

## Prompt Engineering Best Practices

### Clarity
- Use explicit examples (not just descriptions)
- Break complex requests into numbered steps
- Define terms that might be ambiguous

### Structure
- Use markdown headers for sections
- Use JSON schemas for expected output format
- Use inline examples for reference

### Constraints
- Always include validation rules
- Be explicit about limitations (e.g., "don't use this approach because...")
- Specify output format precisely

### Few-Shot Examples
When generating a new type of content, include 1-2 examples:

```
EXAMPLE BRIDGE NOTE (Good):
User background: 5 years web development in JavaScript
Course topic: Machine Learning
Example: "In JavaScript, you write functions that map inputs to outputs;
in ML, we write loss functions that penalize wrong predictions, then optimize
to minimize that loss."

EXAMPLE QUIZ QUESTION (Good):
Learning objective: Understand backpropagation
Question type: Multiple choice
Question: "Why do we use the chain rule in backpropagation?"
Options:
A) To compute gradients efficiently layer by layer (CORRECT)
B) To make the neural network bigger
C) To reduce the learning rate
Explanation: "Backpropagation uses the chain rule to compute partial derivatives
(gradients) for each layer without recomputing everything from scratch.
B is wrong because network size is separate from backpropagation algorithm.
C is wrong because learning rate is a hyperparameter, not derived from chain rule."
```

---

## Error Handling

### Claude API Errors
- **Rate limit**: Retry with exponential backoff (1s, 2s, 4s, ...)
- **Invalid request**: Log error, show user-friendly message ("Course generation failed, try again")
- **Context length exceeded**: Simplify input (fewer learning goals, shorter background)

### Validation Errors
- **Schema mismatch**: Log detailed error, request regeneration with stricter prompt
- **Missing required fields**: Flag for human review before rejecting
- **Resource URLs invalid**: Attempt to re-source, or mark as "pending manual sourcing"

### Fallback
If generation fails after retries:
- Offer to generate a simpler course (fewer weeks)
- Use template course (generic outline user can customize)
- Escalate to human curator

---

## Performance Optimization

### Caching
- Cache generated courses by topic + user background hash
- Reuse bridge notes for similar user backgrounds
- Cache validated quiz banks per learning objective

### Async Processing
- Course generation is async (user gets status updates)
- Quiz generation happens in background after course approved
- Don't block user on content generation

### Streaming (Optional)
For better UX:
- Stream course structure as it's generated (sections appear incrementally)
- Show live token usage to users
- Allow users to refine mid-generation

---

## Quality Metrics

Track these over time:

- **Course Completion Rate**: % of learners finishing all weeks
- **Quiz Success Rate**: % answering correctly (should average ~70%)
- **User Ratings**: Thumbs up/down on course quality
- **Time vs. Estimate**: Did actual study time match projection?
- **Learner Feedback**: Text feedback on clarity, pacing, relevance

Use metrics to improve prompts and validation process.

---

## Summary Checklist

Before shipping generated content:

- [ ] **Course Structure**: All 5 stages, realistic time, clear objectives
- [ ] **Bridge Content**: Specific, accurate, useful to this learner
- [ ] **Resources**: URLs verified, relevant, right "depth" (skim/study/implement)
- [ ] **Quizzes**: Test understanding, ~70% difficulty, clear feedback
- [ ] **Learning Science**: 30/70 theory-practice, productive failure in Explore, spacing in Deepen
- [ ] **Validation**: Human review passed, no critical issues
- [ ] **Errors**: Handled gracefully, user informed
