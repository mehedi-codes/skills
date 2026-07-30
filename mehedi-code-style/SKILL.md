---
name: mehedi-code-style
description: Mehedi's personal TypeScript/React code style conventions — naming, imports, components, state management, error handling, and Tailwind practices
---

# Code Style (TypeScript / React)

Invoked when the user asks about code conventions, wants files written in the project's style, or says "code style", "my style", "follow the style".

## Fundamentals

- **TypeScript 7** with `erasableSyntaxOnly` — no enums, no namespaces, no parameter properties
- **Types over interfaces:** always `type` (PascalCase), never `interface`
- **Named arrow functions:** `const fn = () => {}` over `function fn()`
- **Inline named export over default:** `export const X` not `export default X` unless required (e.g., route files)
- **Semicolons:** yes, always
- **Spaces over tabs**
- **Line length:** ~120 characters max
- **Comments:** `//` with `====` separators for visual grouping

```ts
// ============================================================
// Auth utilities
// ============================================================

export const getSession = () => { ... }
```

## Naming Convention

| Thing | Case | Example |
|---|---|---|
| Variable | camelCase | `taskCount` |
| Function | camelCase | `handleClick` |
| Type | PascalCase | `type TaskStatus` |
| File (all) | hyphen-case | `api-client.ts`, `task-list.tsx` |
| Constant | camelCase | `taskStatus` |
| Custom CSS | hyphen-case (match Tailwind) | `.my-class` |
| API fields | snake_case (follow backend) | `task_id` |

## Imports

Order: third-party → internal → types, blank lines between groups.

Within each group, sort by line length (shortest first). No line breaks in import statements.

```ts
import { z } from 'zod/v4'
import { useSuspenseQuery } from '@tanstack/react-query'

import { AuthProvider } from '@/providers/auth'

import type { ContentfulStatusCode } from 'hono/utils/http-status'
```

- Always `import type` for type-only imports
- No default imports for non-default-exporting packages

## Error Handling

Frontend `AppError` class:

```ts
import type { ContentfulStatusCode } from 'hono/utils/http-status'

export class AppError extends Error {
  statusCode: ContentfulStatusCode
  isOperational: boolean

  constructor(
    statusCode: ContentfulStatusCode,
    message: string = 'An unexpected error occurred',
    isOperational = true,
    stack?: string,
  ) {
    super(message)
    this.name = this.constructor.name
    this.statusCode = statusCode
    this.isOperational = isOperational

    if (stack) {
      this.stack = stack
    } else {
      Error.captureStackTrace(this, this.constructor)
    }
  }
}
```

Use with a `tryCatch` wrapper:

```ts
export const tryCatch = async <T>(
  fn: () => Promise<T>,
): Promise<[T, null] | [null, AppError]> => {
  try {
    const data = await fn()
    return [data, null]
  } catch (error) {
    if (error instanceof AppError) return [null, error]
    return [null, new AppError(500, 'Unexpected error')]
  }
}
```

## React Components

- **Declaration:** `const ComponentName: React.FC<Props> = () => { ... }` (const arrow)
- **Placement:** bottom of file; all helpers/utilities above the component
- **File:** one component per file, hyphen-case (`task-list.tsx`)
- **When helpers grow large:** extract to a separate file (no strict naming rule)
- **Props destructuring:** ≤3 props → parameter destructure; >3 props → body destructure or dot access
- **JSX self-closing:** always when no children
- **Fragments:** `<>` by default, `<Fragment>` only when `key` needed

## State Management

- **Complex state:** Zustand
- **Medium state:** `useReducer`
- **Simple state:** `useState`
- **No `useEffect`** — derive data in render, use TanStack Query for async, callbacks for side effects

## TypeScript Practices

- Prefer `satisfies` over `as` assertions
- Avoid `as` — if needed, prefer the type-level approach
- No `any` — use `unknown` + narrowing, or `never` for exhaustiveness

## Tailwind / CSS

- Tailwind v4 with `@theme inline` tokens
- `--radius: 0rem` (boxy / Lyra style)
- Class ordering: Biome sorts automatically
- No custom CSS classes unless necessary; when needed, use hyphen-case

## Biome Configuration

Use `biome.json` for formatting/linting. Key settings:
- `lineWidth: 120`
- `indentStyle: space`
- `indentWidth: 2`
- `semicolons: always`
- `quoteStyle: single`
- `trailingCommas: all`
- `importOrder` with groups: third-party → internal → types
- `tailwindcss` plugin: enabled, class sorting on
