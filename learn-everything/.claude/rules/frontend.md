# Frontend & UI Rules

paths:
  - components/**
  - app/**
  - lib/hooks/**

---

## Component Architecture

### File Organization
```
components/
├── onboarding/
│   ├── TopicSelector.tsx      # Self-contained, no shared state
│   ├── BackgroundAssessment.tsx
│   └── ObjectiveSelector.tsx
├── dashboard/
│   ├── WeekView.tsx           # Main layout container
│   ├── StageCard.tsx          # Reusable stage block
│   ├── ResourceItem.tsx       # Single resource with interactions
│   ├── QuizModal.tsx          # Quiz question + feedback
│   ├── SprintEngine.tsx       # Timer + sprint session
│   ├── SkillRadar.tsx         # Recharts radar chart
│   ├── Heatmap.tsx            # Contribution grid
│   ├── Journal.tsx            # Session notes interface
│   └── Sidebar.tsx            # Navigation + course info
└── ui/
    ├── ProgressBar.tsx
    ├── Badge.tsx
    ├── Modal.tsx
    ├── Timer.tsx
    └── Tabs.tsx
```

### Naming Conventions
- **Components**: PascalCase, one per file
- **Files**: Match component name exactly (e.g., `StageCard.tsx`)
- **Props Interface**: `${ComponentName}Props` (e.g., `StagecardProps`)
- **Hooks**: camelCase, prefix with `use` (e.g., `useProgress`)
- **Constants**: UPPER_CASE (e.g., `STAGE_COLORS`)
- **Utilities**: camelCase, descriptive (e.g., `calculateMasteryRatio`)

### Component Structure
```typescript
// Imports
import React from 'react';
import { Button } from '@/components/ui/Button';
import { useProgress } from '@/lib/hooks/useProgress';

// Types
interface ComponentNameProps {
  courseId: string;
  onUpdate?: (data: UpdatePayload) => void;
}

// Component
export function ComponentName({ courseId, onUpdate }: ComponentNameProps) {
  const [state, setState] = React.useState(initialValue);
  const { data } = useProgress(courseId);

  return (
    <div className="space-y-4">
      {/* Content */}
    </div>
  );
}

ComponentName.displayName = 'ComponentName';
```

### Key Rules
- **One component per file** (except very small UI atoms can be grouped)
- **No prop drilling** — use context for shared state (courses, user, progress)
- **Props are immutable** — don't modify props
- **Props interface before component** — makes it clear what the component needs
- **Default exports discouraged** — use named exports (easier refactoring)

---

## Tailwind & shadcn/ui Conventions

### Color Palette
Based on the agent course dashboard:
- **Primary**: `blue-600` (trust, focus)
- **Success**: `green-600` (mastery, completion)
- **Warning**: `yellow-500` (review needed, caution)
- **Danger**: `red-600` (required, urgent)
- **Secondary**: `gray-700` (neutral, background)
- **Accent**: `purple-600` (highlights, skill radar)

### Spacing
- Use Tailwind's spacing scale: `space-y-2`, `space-x-4`, `gap-6`
- Never hardcode pixel values
- Margins on components should be applied by parent (margin-less components)

### Common Patterns
```typescript
// Containers
<div className="p-6 rounded-lg border border-gray-200 bg-white">
  {/* Content */}
</div>

// Buttons
<button className="px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 transition">
  Action
</button>

// Cards with shadow
<div className="p-4 rounded-lg shadow-md bg-white hover:shadow-lg transition">
  {/* Content */}
</div>

// Responsive grid
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
  {/* Items */}
</div>
```

### Typography
- **Headings**: `font-inter font-bold text-xl` (use h1-h6 semantically)
- **Body**: `font-inter text-base text-gray-700`
- **Small**: `text-sm text-gray-600`
- **Mono**: `font-mono text-sm` (for code)

### Dark Mode
- All components must support dark mode
- Use Tailwind's `dark:` prefix
```typescript
<div className="bg-white dark:bg-gray-900 text-gray-900 dark:text-white">
```

### Responsive Design
- **Mobile-first**: Style mobile, then add `md:`, `lg:`, `xl:` breakpoints
- **Typical breakpoints**:
  - `md:` (768px): Tablet
  - `lg:` (1024px): Desktop
  - `xl:` (1280px): Large desktop
- **Never hide content on mobile** — adapt instead
- Dashboard sidebar: visible on desktop, hamburger menu on mobile

---

## Animation & Transitions

### Principles
- Subtle, purposeful animations (not distracting)
- ~150-300ms for micro-interactions
- Use CSS transitions over JavaScript when possible
- Accessibility: respect `prefers-reduced-motion`

### Common Patterns
```typescript
// Fade in/out
<div className="opacity-0 hover:opacity-100 transition-opacity duration-200">
  Hover to reveal
</div>

// Slide + fade (e.g., for modals)
<div className="transform scale-95 opacity-0 group-hover:scale-100 group-hover:opacity-100 transition duration-300">
  Modal
</div>

// Color transition
<div className="bg-gray-200 hover:bg-blue-200 transition-colors duration-200">
  Hover color
</div>

// Smooth scroll
<html style={{ scrollBehavior: 'smooth' }} />

// Progress bar fill
<div className="bg-gray-200 h-2 rounded-full overflow-hidden">
  <div
    className="bg-green-600 h-full transition-all duration-500"
    style={{ width: `${progress}%` }}
  />
</div>
```

### No Animation Guidelines
- Don't animate layout shifts (causes jank) — use explicit dimensions
- Don't animate on mount without user interaction
- Don't chain animations (stagger instead via CSS or small delays)

---

## Accessibility

### WCAG 2.1 AA Compliance
- **Contrast**: Text must have 4.5:1 ratio on white/dark background
- **Focus**: All interactive elements must have visible `:focus-visible` state
- **Labels**: Form inputs have associated `<label>` elements
- **ARIA**: Use `aria-label`, `aria-live`, `aria-current` where appropriate
- **Keyboard**: All interactions possible via keyboard (no mouse-only)

### Implementation
```typescript
// Accessible button
<button
  className="px-4 py-2 bg-blue-600 text-white rounded focus-visible:outline-2 outline-offset-2 outline-blue-600"
  aria-label="Save progress"
  onClick={handleSave}
>
  Save
</button>

// Accessible form
<label htmlFor="topic-input" className="block text-sm font-medium mb-2">
  What do you want to learn?
</label>
<input
  id="topic-input"
  type="text"
  aria-describedby="topic-hint"
  className="border rounded px-3 py-2 focus:outline-none focus-visible:ring-2 ring-blue-600"
/>
<p id="topic-hint" className="text-sm text-gray-600 mt-1">
  Suggest a subject or skill you'd like to learn.
</p>

// Modal with focus management
<div
  role="dialog"
  aria-labelledby="modal-title"
  aria-modal="true"
  ref={modalRef}
>
  <h2 id="modal-title">Confirm Action</h2>
</div>
```

### Testing
- Use axe DevTools or similar to check compliance
- Test with keyboard navigation (Tab, Enter, Escape)
- Test with screen reader (e.g., NVDA, VoiceOver)

---

## Quiz Modal Pattern

The QuizModal is a key component, used across the app:

```typescript
interface QuizModalProps {
  isOpen: boolean;
  question: Question;
  onAnswer: (answer: Answer) => void;
  onClose: () => void;
  isLoading?: boolean;
}

export function QuizModal({ isOpen, question, onAnswer, onClose }: QuizModalProps) {
  const [selected, setSelected] = React.useState<string | null>(null);
  const [feedback, setFeedback] = React.useState<Feedback | null>(null);

  const handleSubmit = async () => {
    const answer = { questionId: question.id, value: selected };
    const result = await onAnswer(answer);
    setFeedback(result);
  };

  if (!isOpen) return null;

  return (
    <Modal onClose={onClose} title={question.learningObjective}>
      <div className="space-y-4">
        {/* Question text */}
        <p className="text-lg font-medium">{question.text}</p>

        {/* Options or input based on question type */}
        {question.type === 'multiple_choice' && (
          <div className="space-y-2">
            {question.options.map((option) => (
              <label key={option.id} className="flex items-center space-x-3 cursor-pointer p-3 border rounded hover:bg-blue-50">
                <input
                  type="radio"
                  name="answer"
                  value={option.id}
                  checked={selected === option.id}
                  onChange={(e) => setSelected(e.target.value)}
                />
                <span>{option.text}</span>
              </label>
            ))}
          </div>
        )}

        {/* Feedback (only after submission) */}
        {feedback && (
          <div className={`p-3 rounded-lg ${feedback.isCorrect ? 'bg-green-50 border border-green-200' : 'bg-red-50 border border-red-200'}`}>
            <p className="font-semibold mb-2">
              {feedback.isCorrect ? '✓ Correct!' : '✗ Not quite.'}
            </p>
            <p className="text-sm">{feedback.explanation}</p>
          </div>
        )}

        {/* Actions */}
        <div className="flex space-x-3">
          <Button variant="secondary" onClick={onClose}>
            Close
          </Button>
          {!feedback && (
            <Button onClick={handleSubmit} disabled={!selected}>
              Submit
            </Button>
          )}
        </div>
      </div>
    </Modal>
  );
}
```

---

## Dashboard Layout

Main dashboard structure:

```typescript
<div className="grid grid-cols-1 lg:grid-cols-4 gap-6 h-screen">
  {/* Sidebar */}
  <Sidebar className="col-span-1 hidden lg:block" />

  {/* Main content */}
  <main className="col-span-1 lg:col-span-3 overflow-y-auto p-6">
    <header className="mb-6">
      <h1 className="text-3xl font-bold mb-2">Week {weekNumber}</h1>
      <p className="text-gray-600">Learning stage: {currentStage}</p>
    </header>

    {/* Tabs or stage cards */}
    <div className="space-y-6">
      {stages.map((stage) => (
        <StageCard key={stage.id} stage={stage} />
      ))}
    </div>
  </main>
</div>
```

---

## Form Input Pattern

All forms use consistent styling:

```typescript
<form className="space-y-4">
  <div>
    <label htmlFor="email" className="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">
      Email
    </label>
    <input
      id="email"
      type="email"
      className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-600 dark:bg-gray-800 dark:border-gray-600 dark:text-white"
      placeholder="you@example.com"
    />
  </div>

  <button
    type="submit"
    className="w-full px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-600 transition"
  >
    Continue
  </button>
</form>
```

---

## State Management

### Context for Shared State
Use React Context for data shared across multiple components:

```typescript
// types/context.ts
export interface ProgressContextType {
  progress: Progress;
  updateMastery: (itemId: string, state: MasteryState) => Promise<void>;
  isLoading: boolean;
}

// lib/context/ProgressContext.ts
export const ProgressContext = createContext<ProgressContextType | undefined>(undefined);

export function useProgress() {
  const context = useContext(ProgressContext);
  if (!context) {
    throw new Error('useProgress must be used within ProgressProvider');
  }
  return context;
}

export function ProgressProvider({ children }: { children: React.ReactNode }) {
  const [progress, setProgress] = useState<Progress>(initialProgress);
  const [isLoading, setIsLoading] = useState(false);

  const updateMastery = async (itemId: string, state: MasteryState) => {
    setIsLoading(true);
    // API call
    setIsLoading(false);
  };

  return (
    <ProgressContext.Provider value={{ progress, updateMastery, isLoading }}>
      {children}
    </ProgressContext.Provider>
  );
}
```

### Local Component State
Use `useState` for UI state that doesn't need to be shared (e.g., modal open/close, form input).

### Data Fetching
Use a custom hook (e.g., `useFetch`) or SWR/TanStack Query for loading data, with proper error handling.

---

## Testing Components

Each component should have a test file:

```typescript
// components/dashboard/StageCard.test.tsx
import { render, screen } from '@testing-library/react';
import { StageCard } from './StageCard';

describe('StageCard', () => {
  it('renders stage name and time estimate', () => {
    const stage = { id: '1', name: 'Explore', timeEstimate: 20, items: [] };
    render(<StageCard stage={stage} />);
    expect(screen.getByText('Explore')).toBeInTheDocument();
    expect(screen.getByText('~20 min')).toBeInTheDocument();
  });
});
```

---

## Summary Checklist

Before submitting a component:

- [ ] **Props interface defined** at top of file
- [ ] **Proper Tailwind spacing** (no hardcoded px values)
- [ ] **Dark mode support** (tested with `dark:` classes)
- [ ] **Responsive design** (mobile, tablet, desktop)
- [ ] **Accessibility** (focus states, labels, ARIA)
- [ ] **No prop drilling** (use context if shared across 3+ levels)
- [ ] **Animation smooth** (if applicable, respects prefers-reduced-motion)
- [ ] **Tests written** (at minimum, happy path)
