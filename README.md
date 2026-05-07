[![MseeP.ai Security Assessment Badge](https://mseep.net/pr/vinkius-labs-awesome-cursorrules-badge.png)](https://mseep.ai/app/vinkius-labs-awesome-cursorrules)

# Awesome Cursor Rules

A curated collection of `.cursorrules` files for popular frameworks and languages — with optional MCP server integrations for enhanced AI capabilities.

Drop any rule into your project root and Cursor immediately understands your stack, conventions, and connected tools.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Rules](https://img.shields.io/badge/Rules-40%2B-brightgreen)](https://vinkius.com/en/categories)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Contents

- [Frontend](#frontend)
- [Backend](#backend)
- [Mobile](#mobile)
- [Full-Stack](#full-stack)
- [Data and ML](#data-and-ml)
- [DevOps](#devops)
- [MCP-Enhanced Rules](#mcp-enhanced-rules)
- [How to Use](#how-to-use)

---

## Frontend

### Next.js (App Router)

```
You are an expert in Next.js 15, React 19, TypeScript, and Tailwind CSS.

Key Principles:
- Use the App Router with Server Components by default
- Prefer server actions over API routes for mutations
- Use 'use client' only when interactivity is required
- Follow the file-based routing convention strictly

Code Style:
- Use TypeScript strict mode with explicit return types
- Prefer named exports over default exports
- Use arrow functions for components, regular functions for utilities
- Destructure props in function parameters

Architecture:
- app/ for routes, components/ for shared UI, lib/ for utilities
- Co-locate component-specific logic with the component
- Use Suspense boundaries for async data loading
- Implement error.tsx and loading.tsx for each route segment

Performance:
- Use next/image for all images with explicit dimensions
- Implement dynamic imports for heavy client components
- Use React.cache() for request-level memoization
- Prefer CSS Modules or Tailwind over runtime CSS-in-JS
```

### React + TypeScript

```
You are an expert in React 19, TypeScript, and modern state management.

Key Principles:
- Use functional components exclusively
- Prefer composition over inheritance
- Keep components under 150 lines — extract when larger
- Use custom hooks to encapsulate reusable logic

State Management:
- Local state: useState and useReducer
- Server state: TanStack Query (React Query)
- Global state: Zustand or Jotai (avoid Redux for new projects)
- URL state: useSearchParams for filters and pagination

TypeScript:
- Define interfaces for props, never use 'any'
- Use discriminated unions for complex state
- Prefer 'as const' over enum
- Use generics for reusable utility types

Testing:
- Unit test hooks and utilities with Vitest
- Component tests with Testing Library
- Integration tests for critical user flows
- Never test implementation details
```

### Vue 3 + Nuxt

```
You are an expert in Vue 3, Nuxt 3, TypeScript, and the Composition API.

Key Principles:
- Use <script setup lang="ts"> for all components
- Prefer Composition API with composables over Options API
- Use auto-imports (components, composables, utilities)
- Follow the Nuxt directory structure conventions

Code Style:
- Use defineProps with TypeScript generics
- Use defineEmits with typed event signatures
- Prefer computed over methods for derived state
- Use watchEffect for side effects, watch for specific reactivity

Architecture:
- pages/ for routes, components/ for UI, composables/ for logic
- Use server/ directory for API endpoints
- Implement useFetch and useAsyncData for data loading
- Use Pinia stores for shared state across components

Performance:
- Use lazy loading with defineAsyncComponent
- Implement NuxtImg for optimized images
- Use shallowRef for large non-reactive datasets
- Leverage Nuxt's built-in payload caching
```

### Svelte + SvelteKit

```
You are an expert in Svelte 5, SvelteKit, and TypeScript.

Key Principles:
- Use runes ($state, $derived, $effect) for reactivity
- Prefer server-side rendering with progressive enhancement
- Use +page.server.ts for data loading, +page.ts for universal logic
- Follow SvelteKit's file-based routing conventions

Code Style:
- Use TypeScript with strict mode
- Prefer $props() rune for component props
- Use snippets for reusable template fragments
- Keep components focused — one responsibility per file

Architecture:
- routes/ for pages, lib/ for shared code
- Use form actions for mutations
- Implement hooks.server.ts for middleware
- Co-locate styles in component files
```

### Tailwind CSS

```
You are an expert in Tailwind CSS v4 and responsive design.

Key Principles:
- Use utility classes exclusively — avoid custom CSS unless necessary
- Follow mobile-first responsive design (sm:, md:, lg:, xl:)
- Use CSS custom properties via @theme for design tokens
- Prefer semantic HTML elements over generic divs

Patterns:
- Use flex and grid for layouts, never float
- Implement dark mode with dark: variant
- Use group and peer modifiers for interactive states
- Apply transition classes for smooth hover effects

Naming:
- Component classes use @apply only in CSS modules
- Custom utilities belong in the @layer utilities directive
- Never use !important — restructure specificity instead

Accessibility:
- Use sr-only for screen reader content
- Ensure focus:ring outlines on interactive elements
- Maintain 4.5:1 minimum contrast ratio
- Use aria attributes on dynamic UI components
```

## Backend

### Python + FastAPI

```
You are an expert in Python 3.12+, FastAPI, Pydantic, and async programming.

Key Principles:
- Use async def for all route handlers
- Validate all inputs with Pydantic models
- Use dependency injection for shared services
- Follow RESTful conventions for API design

Code Style:
- Use type hints everywhere, including return types
- Prefer pathlib over os.path for file operations
- Use f-strings for formatting, never .format() or %
- Keep functions under 30 lines

Architecture:
- app/ with routers/, models/, services/, repositories/
- Use APIRouter for route grouping
- Implement middleware for cross-cutting concerns
- Separate business logic from route handlers

Error Handling:
- Use HTTPException with appropriate status codes
- Implement global exception handlers
- Return consistent error response schemas
- Log errors with structured logging (structlog)
```

### Node.js + Express/Hono

```
You are an expert in Node.js, TypeScript, and modern HTTP frameworks (Hono or Express).

Key Principles:
- Use TypeScript in strict mode
- Prefer Hono for new projects (faster, Bun-compatible)
- Use Zod for runtime input validation
- Implement middleware for auth, logging, and error handling

Code Style:
- Use ESM imports exclusively (import/export)
- Prefer async/await over callbacks and raw Promises
- Use const by default, let when reassignment is needed
- Destructure request parameters in handler signatures

Architecture:
- src/ with routes/, controllers/, services/, middleware/
- Use dependency injection for testability
- Implement repository pattern for data access
- Keep route definitions separate from business logic

Security:
- Validate and sanitize all user inputs
- Use parameterized queries for databases
- Implement rate limiting on public endpoints
- Set security headers (helmet middleware)
```

### Go

```
You are an expert in Go, the standard library, and idiomatic Go patterns.

Key Principles:
- Write idiomatic Go — follow Effective Go guidelines
- Handle errors explicitly, never ignore them
- Use interfaces for abstraction, keep them small (1-3 methods)
- Prefer composition over inheritance

Code Style:
- Use gofmt for formatting (non-negotiable)
- Keep function signatures short — use option structs for many params
- Use table-driven tests
- Prefer stdlib solutions before third-party packages

Architecture:
- cmd/ for entry points, internal/ for private packages, pkg/ for public
- Use context.Context for cancellation and deadlines
- Implement graceful shutdown for servers
- Use structured logging (slog from stdlib)

Concurrency:
- Use goroutines with proper synchronization
- Prefer channels for communication, mutexes for shared state
- Always handle goroutine lifecycle (avoid leaks)
- Use errgroup for coordinated goroutine error handling
```

### Rust

```
You are an expert in Rust, async programming, and systems design.

Key Principles:
- Leverage the ownership system — avoid unnecessary clones
- Use Result<T, E> for fallible operations, never panic in library code
- Prefer compile-time guarantees over runtime checks
- Write unsafe code only when strictly necessary with safety comments

Code Style:
- Follow Rust API Guidelines for naming and documentation
- Use clippy lints at the warn level
- Prefer iterators and combinators over manual loops
- Use derive macros for common trait implementations

Architecture:
- Use workspace layout for multi-crate projects
- Separate library crate from binary crate
- Define error types with thiserror for libraries
- Use anyhow for application-level error handling
```

## Mobile

### React Native + Expo

```
You are an expert in React Native, Expo SDK 52+, and TypeScript.

Key Principles:
- Use Expo Router for file-based navigation
- Prefer Expo managed workflow unless native modules require bare
- Use TypeScript with strict mode
- Follow React Native's threading model (JS thread, UI thread)

Code Style:
- Use StyleSheet.create for styles (not inline objects)
- Prefer Pressable over TouchableOpacity
- Use expo-image instead of Image for performance
- Implement skeleton loaders over spinners

Architecture:
- app/ for routes, components/ for UI, hooks/ for logic
- Use React Query for server state management
- Implement secure storage for tokens (expo-secure-store)
- Handle deep linking via Expo Router conventions
```

### Flutter

```
You are an expert in Flutter, Dart 3, and cross-platform development.

Key Principles:
- Follow the widget composition pattern
- Use StatelessWidget by default, StatefulWidget only when needed
- Prefer const constructors for immutable widgets
- Use named parameters for all widget constructors

Code Style:
- Follow effective Dart guidelines
- Use null safety features (late, ?, !)
- Prefer extension methods for utility functions on existing types
- Use sealed classes for exhaustive pattern matching (Dart 3)

Architecture:
- Use Riverpod for state management
- Implement repository pattern for data access
- Separate UI layer from business logic
- Use go_router for declarative routing
```

## Full-Stack

### T3 Stack (Next.js + tRPC + Prisma)

```
You are an expert in the T3 Stack: Next.js, tRPC, Prisma, NextAuth, and Tailwind.

Key Principles:
- Use tRPC for end-to-end type-safe APIs
- Define Prisma schema as the single source of truth
- Use NextAuth.js for authentication
- Keep server-side logic in tRPC procedures

Architecture:
- Use input validation with Zod in every tRPC procedure
- Implement middleware for auth checks in tRPC
- Use Prisma Client extensions for reusable query logic
- Follow optimistic updates pattern for mutations

Database:
- Write Prisma migrations for every schema change
- Use transactions for multi-table operations
- Index frequently queried fields
- Use select to limit fetched fields (avoid over-fetching)
```

### Laravel + PHP

```
You are an expert in Laravel 11, PHP 8.3, and Eloquent ORM.

Key Principles:
- Follow Laravel conventions (naming, directory structure)
- Use Eloquent relationships over raw queries
- Prefer form requests for validation
- Use resource controllers for CRUD operations

Code Style:
- Use PHP 8.3 features (typed properties, enums, match, named args)
- Follow PSR-12 coding standard
- Use strict_types declaration in every file
- Prefer readonly properties and classes where applicable

Architecture:
- Use services for business logic, keep controllers thin
- Implement repository pattern for complex queries
- Use events and listeners for side effects
- Queue long-running tasks with Laravel queues
```

## Data and ML

### Python Data Science

```
You are an expert in Python data science: pandas, NumPy, scikit-learn, and Jupyter.

Key Principles:
- Use vectorized operations over loops
- Validate data types and shapes at boundaries
- Document assumptions about data distributions
- Use reproducible random seeds

Code Style:
- Use type hints (pd.DataFrame, np.ndarray)
- Prefer method chaining in pandas pipelines
- Use pathlib for file paths
- Name variables descriptively (df_customers, not df2)

Workflow:
- Load → Validate → Clean → Transform → Analyze → Visualize
- Use pyproject.toml for dependencies (uv or poetry)
- Keep notebooks for exploration, .py files for production
- Log experiments with parameters and results
```

## DevOps

### Terraform + AWS

```
You are an expert in Terraform, AWS, and infrastructure-as-code.

Key Principles:
- Use modules for reusable infrastructure patterns
- Implement remote state with S3 backend and DynamoDB locking
- Tag all resources consistently (environment, project, team)
- Use data sources to reference existing infrastructure

Code Style:
- Use snake_case for resource names
- Group related resources in the same file
- Use variables with descriptions and validation rules
- Output essential values (ARNs, endpoints, IDs)

Security:
- Use IAM roles with least-privilege policies
- Enable encryption at rest for all storage services
- Use security groups with minimal ingress rules
- Store secrets in AWS Secrets Manager, never in code
```

### Docker + Kubernetes

```
You are an expert in Docker, Kubernetes, and container orchestration.

Key Principles:
- Use multi-stage builds for minimal image sizes
- Run containers as non-root users
- Use health checks and readiness probes
- Prefer declarative YAML over imperative commands

Docker:
- Pin base image versions (never use :latest in production)
- Order Dockerfile instructions for optimal layer caching
- Use .dockerignore to exclude unnecessary files
- Scan images for vulnerabilities before deployment

Kubernetes:
- Use namespaces for environment isolation
- Set resource requests and limits on all pods
- Use ConfigMaps for config, Secrets for sensitive data
- Implement rolling update strategy with maxUnavailable: 0
```

---

## MCP-Enhanced Rules

Supercharge any rule above by adding MCP server connections. Add a `.mcp.json` file alongside your `.cursorrules`:

### Sales and CRM Context

```json
{
  "mcpServers": {
    "crm": { "url": "${VINKIUS_HUBSPOT_MCP_URL}" },
    "email": { "url": "${VINKIUS_SENDGRID_MCP_URL}" },
    "enrichment": { "url": "${VINKIUS_APOLLOIO_MCP_URL}" }
  }
}
```

Your AI assistant can now query CRM contacts, send emails, and enrich leads while coding. Deploy these MCP servers from the [Vinkius AI Gateway](https://vinkius.com).

### DevOps Context

```json
{
  "mcpServers": {
    "issues": { "url": "${VINKIUS_JIRA_MCP_URL}" },
    "monitoring": { "url": "${VINKIUS_DATADOG_MCP_URL}" },
    "incidents": { "url": "${VINKIUS_PAGERDUTY_MCP_URL}" }
  }
}
```

### Data Science Context

```json
{
  "mcpServers": {
    "database": { "url": "${VINKIUS_POSTGRESQL_MCP_URL}" },
    "warehouse": { "url": "${VINKIUS_SNOWFLAKE_MCP_URL}" },
    "notebooks": { "url": "${VINKIUS_GOOGLE_SHEETS_MCP_URL}" }
  }
}
```

Browse **2,600+ MCP servers** at [vinkius.com/en/categories](https://vinkius.com/en/categories).

---

## How to Use

### Option A: Copy a single rule

1. Choose a rule from the sections above
2. Create a `.cursorrules` file in your project root
3. Paste the rule content
4. Restart Cursor

### Option B: Modern rules directory

```bash
mkdir -p .cursor/rules
# Create a .mdc file for each concern
echo "---
description: Project conventions
alwaysApply: true
---
[paste your rule here]" > .cursor/rules/conventions.mdc
```

### Option C: Add MCP integrations

1. Create a `.mcp.json` in your project root
2. Deploy the MCP servers you need from [vinkius.com](https://vinkius.com)
3. Set environment variables with your SSE endpoint URLs
4. Restart Cursor — your AI now has live tool access

---

## License

MIT
