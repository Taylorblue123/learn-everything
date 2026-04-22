# API Routes Rules

paths:
  - app/api/**
  - lib/db.ts
  - lib/auth.ts
  - types/api.ts

---

## Overview

API routes handle:
- Content generation (course, quizzes)
- User profile management
- Progress tracking (mastery updates, sprint sessions, journal entries)
- Course CRUD operations

All routes follow a consistent response format and validation strategy.

---

## Response Format

All API responses follow this schema:

```typescript
// Success (2xx)
{
  "success": true,
  "data": T,
  "meta": {
    "timestamp": "2026-03-28T10:30:00Z",
    "requestId": "uuid-here"
  }
}

// Error (4xx, 5xx)
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR" | "NOT_FOUND" | "UNAUTHORIZED" | "RATE_LIMIT" | "INTERNAL_ERROR",
    "message": "Human-readable error message",
    "details": {} (optional, for debugging)
  },
  "meta": {
    "timestamp": "2026-03-28T10:30:00Z",
    "requestId": "uuid-here"
  }
}
```

### Implementation
```typescript
// lib/api/response.ts
export function successResponse<T>(data: T, meta?: Record<string, any>) {
  return {
    success: true,
    data,
    meta: {
      timestamp: new Date().toISOString(),
      requestId: crypto.randomUUID(),
      ...meta
    }
  };
}

export function errorResponse(
  code: ErrorCode,
  message: string,
  details?: Record<string, any>
) {
  return {
    success: false,
    error: { code, message, details },
    meta: {
      timestamp: new Date().toISOString(),
      requestId: crypto.randomUUID()
    }
  };
}

// app/api/courses/route.ts
export async function GET(req: Request) {
  try {
    const courses = await db.course.findMany();
    return Response.json(successResponse(courses));
  } catch (error) {
    console.error(error);
    return Response.json(
      errorResponse('INTERNAL_ERROR', 'Failed to fetch courses'),
      { status: 500 }
    );
  }
}
```

---

## Route Structure

```
app/api/
├── courses/
│   ├── route.ts              # GET list, POST create
│   └── [courseId]/
│       └── route.ts          # GET one, PATCH update
├── generate-course/
│   └── route.ts              # POST: orchestrate generation
├── generate-quizzes/
│   └── route.ts              # POST: generate quizzes for items
├── progress/
│   └── route.ts              # PUT: update mastery, log session
├── user/
│   └── route.ts              # GET profile, POST/PATCH settings
└── health/
    └── route.ts              # GET: sanity check
```

---

## Input Validation

Use Zod for all request body validation:

```typescript
// app/api/courses/route.ts
import { z } from 'zod';

const createCourseSchema = z.object({
  topic: z.string().min(1).max(200),
  description: z.string().optional(),
  userBackgroundId: z.string().uuid(),
  duration: z.object({
    weeks: z.number().int().min(4).max(52),
    hoursPerWeek: z.number().int().min(2).max(40)
  })
});

export async function POST(req: Request) {
  try {
    const body = await req.json();
    const validated = createCourseSchema.parse(body);

    // Proceed with validated data
    const course = await db.course.create({
      data: validated
    });

    return Response.json(successResponse(course), { status: 201 });
  } catch (error) {
    if (error instanceof z.ZodError) {
      return Response.json(
        errorResponse('VALIDATION_ERROR', 'Invalid request', error.errors),
        { status: 400 }
      );
    }
    throw error;
  }
}
```

### Schema Patterns
- **Required fields**: No `.optional()`
- **Strings**: Set `.min()` and `.max()` limits
- **Numbers**: Use `.int()` where appropriate, set bounds
- **IDs**: Use `.uuid()` for foreign keys
- **Dates**: Use `.date()` or ISO string with validation
- **Enums**: Use `z.enum(['value1', 'value2'])`

---

## Authentication & Authorization

For now, minimal auth (can expand later):

```typescript
// lib/auth.ts
export async function getCurrentUser(req: Request): Promise<User | null> {
  // TODO: Implement based on chosen auth method (session, JWT, etc.)
  // For MVP: return mock user or check simple API key
  const apiKey = req.headers.get('x-api-key');
  if (apiKey === process.env.ADMIN_API_KEY) {
    return { id: 'admin', email: 'admin@learn.local', role: 'admin' };
  }
  return null;
}

// app/api/courses/route.ts
export async function POST(req: Request) {
  const user = await getCurrentUser(req);
  if (!user) {
    return Response.json(
      errorResponse('UNAUTHORIZED', 'Authentication required'),
      { status: 401 }
    );
  }

  // Proceed with request
}
```

---

## Key Routes

### POST /api/generate-course
Orchestrates full course generation from topic + user profile.

```typescript
// Request
{
  "topic": "Machine Learning",
  "userBackgroundId": "uuid",
  "weeks": 8,
  "hoursPerWeek": 6
}

// Response
{
  "success": true,
  "data": {
    "courseId": "uuid",
    "status": "generating",
    "progress": 0,
    "estimatedSecondsRemaining": 60
  }
}

// Polling endpoint (WebSocket could replace)
GET /api/generate-course/:courseId/status

// Response
{
  "success": true,
  "data": {
    "status": "completed",
    "progress": 100,
    "course": { ...full course object... }
  }
}
```

### POST /api/generate-quizzes
Generate quizzes for a list of items in a course.

```typescript
// Request
{
  "courseId": "uuid",
  "itemIds": ["item1", "item2"],
  "difficulty": "intermediate"
}

// Response
{
  "success": true,
  "data": {
    "quizId": "uuid",
    "status": "generating",
    "itemCount": 2,
    "progress": 0
  }
}
```

### PUT /api/progress
Update learner progress (mastery state, session, journal).

```typescript
// Request
{
  "courseId": "uuid",
  "updates": [
    {
      "type": "mastery",
      "itemId": "uuid",
      "masteryState": "mastered",
      "timestamp": "2026-03-28T10:30:00Z"
    },
    {
      "type": "session",
      "sprintId": "uuid",
      "duration": 1500, // seconds
      "itemsCompleted": 5,
      "timestamp": "2026-03-28T10:30:00Z"
    },
    {
      "type": "journal",
      "date": "2026-03-28",
      "content": "Today I learned...",
      "reflection": "Next time I want to..."
    }
  ]
}

// Response
{
  "success": true,
  "data": {
    "updated": 3,
    "progress": {
      "masteredCount": 12,
      "totalItems": 45,
      "masteryRatio": 0.27
    }
  }
}
```

### GET /api/user/profile
Fetch current user's profile and settings.

```typescript
// Response
{
  "success": true,
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "Jane Doe",
    "background": {
      "education": "BS Computer Science",
      "experience": ["5 years software eng"],
      "programmingLanguage": "Python"
    },
    "preferences": {
      "themeMode": "dark",
      "notificationsEnabled": true,
      "sprintDuration": 25
    },
    "createdAt": "2026-03-01T00:00:00Z"
  }
}
```

---

## Error Handling

### Common Error Codes
- `VALIDATION_ERROR` (400): Invalid request body, schema mismatch
- `NOT_FOUND` (404): Resource not found
- `UNAUTHORIZED` (401): Not authenticated or missing API key
- `FORBIDDEN` (403): Authenticated but not authorized for resource
- `RATE_LIMIT` (429): Too many requests
- `CONFLICT` (409): Resource already exists or state conflict
- `INTERNAL_ERROR` (500): Server error, log it

### Logging
```typescript
// lib/logger.ts
export function logError(
  level: 'error' | 'warn',
  message: string,
  context?: Record<string, any>
) {
  console.error(JSON.stringify({
    timestamp: new Date().toISOString(),
    level,
    message,
    ...context
  }));
}

// Usage
logError('error', 'Course generation failed', {
  courseId: courseId,
  reason: error.message,
  stack: error.stack
});
```

---

## Database Interactions

All database calls use Prisma client from `lib/db.ts`:

```typescript
// lib/db.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = global as unknown as { prisma: PrismaClient };

export const db =
  globalForPrisma.prisma ||
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['info', 'warn', 'error'] : ['error']
  });

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = db;
}
```

### Query Patterns
```typescript
// Create
const course = await db.course.create({
  data: {
    title: 'Machine Learning',
    topic: 'ML',
    userId: userId,
    weeks: []
  },
  include: { weeks: true }
});

// Read
const course = await db.course.findUnique({
  where: { id: courseId },
  include: { weeks: { include: { stages: { include: { items: true } } } } }
});

// Update
const updated = await db.progress.update({
  where: { id: progressId },
  data: { masteryState: 'mastered', updatedAt: new Date() }
});

// Delete (be careful!)
const deleted = await db.journal.delete({
  where: { id: journalId }
});
```

### Transactions
For operations affecting multiple tables:

```typescript
const result = await db.$transaction(async (tx) => {
  const course = await tx.course.create({ data: courseData });

  for (const week of weeks) {
    await tx.week.create({
      data: { ...week, courseId: course.id }
    });
  }

  await tx.user.update({
    where: { id: userId },
    data: { currentCourseId: course.id }
  });

  return { course, weekCount: weeks.length };
});
```

---

## Async Operations & Webhooks

For long-running operations (course generation):

```typescript
// app/api/generate-course/route.ts
export async function POST(req: Request) {
  const { topic, userBackgroundId } = await req.json();

  // Create placeholder course record
  const course = await db.course.create({
    data: {
      title: topic,
      status: 'generating',
      userId: userId
    }
  });

  // Start generation in background (don't await)
  generateCourseInBackground(course.id, topic, userBackgroundId)
    .catch((error) => {
      logError('error', 'Background course generation failed', { courseId: course.id, error: error.message });
    });

  // Return immediately with status
  return Response.json(
    successResponse({ courseId: course.id, status: 'generating' }),
    { status: 202 } // Accepted
  );
}

async function generateCourseInBackground(courseId: string, topic: string, userBackgroundId: string) {
  try {
    const structure = await courseGenerator.generate(topic, userBackgroundId);

    // Save to database
    await db.course.update({
      where: { id: courseId },
      data: {
        status: 'completed',
        structure: structure, // Store as JSONB
        updatedAt: new Date()
      }
    });
  } catch (error) {
    await db.course.update({
      where: { id: courseId },
      data: { status: 'failed', error: error.message }
    });
  }
}
```

---

## Testing Routes

Each route should have integration tests:

```typescript
// app/api/courses/__tests__/route.test.ts
import { POST, GET } from '../route';

describe('POST /api/courses', () => {
  it('creates a course with valid input', async () => {
    const req = new Request('http://localhost:3000/api/courses', {
      method: 'POST',
      body: JSON.stringify({
        topic: 'Test Topic',
        userBackgroundId: 'uuid-123',
        weeks: 4,
        hoursPerWeek: 5
      })
    });

    const res = await POST(req);
    const json = await res.json();

    expect(res.status).toBe(201);
    expect(json.success).toBe(true);
    expect(json.data.courseId).toBeDefined();
  });

  it('rejects invalid input', async () => {
    const req = new Request('http://localhost:3000/api/courses', {
      method: 'POST',
      body: JSON.stringify({ topic: '' }) // Invalid
    });

    const res = await POST(req);
    const json = await res.json();

    expect(res.status).toBe(400);
    expect(json.success).toBe(false);
    expect(json.error.code).toBe('VALIDATION_ERROR');
  });
});
```

---

## Summary Checklist

Before submitting an API route:

- [ ] **Response format**: Matches standard (success/error with meta)
- [ ] **Input validation**: Uses Zod, clear error messages
- [ ] **Error handling**: Catches all cases, logs appropriately
- [ ] **Authentication**: Checks user permissions where needed
- [ ] **Database**: Uses transactions for multi-table operations
- [ ] **Async**: Long operations return 202 + status polling
- [ ] **Tests**: Integration tests for happy path + error cases
- [ ] **Documentation**: Comments explain non-obvious logic
