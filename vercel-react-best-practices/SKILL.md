---
name: vercel-react-best-practices
description: Apply Vercel Engineering's 70 React and Next.js performance optimization rules across 8 priority categories (waterfalls, bundle size, server performance, client fetching, re-renders, rendering, JS micro-optimizations) using vercel-labs/agent-skills. Use when writing, reviewing, or refactoring React components, Next.js pages, data fetching, or bundle performance.
allowed-tools: client
---
# Vercel React Best Practices

Optimize React and Next.js applications using the 70 production-tested performance rules across 8 priority categories from [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) (`skills/react-best-practices`).

## When to Use

- The user is writing, reviewing, or refactoring React components, Next.js App Router/Pages code, or Server/Client data fetching.
- The user wants to eliminate request waterfalls, shrink client bundle sizes, reduce unnecessary re-renders, or speed up SSR/RSC rendering.
- The user wants to install `vercel-react-best-practices` (or related Vercel skills) in Claude Code, Cursor, Codex, or Gemini CLI.

## Steps

### 1. Optional: Install `vercel-labs/agent-skills`

Requires Node.js `22.20+` for `npx skills`:

```bash
# Install React Best Practices for Claude Code (add -g for global)
npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices --agent claude-code

# Or install all Vercel agent skills
npx skills add vercel-labs/agent-skills
```

### 2. Prioritize Fixes by Impact Order

When auditing or writing React/Next.js code, tackle bottlenecks from highest to lowest impact:

1. **Eliminating Waterfalls (Critical)**: Defer `await` until branches need it; run independent async work concurrently with `Promise.all()` / `better-all`; use React `<Suspense>` boundaries to stream slow data without blocking the shell.
2. **Bundle Size Optimization (Critical)**: Avoid barrel-file imports (`import { Icon } from 'lucide-react'` instead of heavy barrels when not tree-shaken); use `next/dynamic` for heavy below-the-fold or modal components; defer non-critical third-party scripts (`@next/third-parties` or `afterInteractive`).
3. **Server-Side Performance (High)**: Deduplicate per-request fetches with `React.cache()`; minimize props serialized across the Server-to-Client (`'use client'`) boundary; parallelize Server Component data loading.
4. **Client-Side Data Fetching (Medium-High)**: Deduplicate client requests with SWR/React Query and use passive event listeners for scroll/touch handlers.
5. **Re-render Optimization (Medium)**: Derive state during render instead of syncing via `useEffect`; use lazy state initialization (`useState(() => parse())`) for expensive initial values; narrow `useEffect` dependencies to primitives.
6. **Rendering & JavaScript Performance (Low-Medium)**: Hoist static JSX outside components, use `content-visibility: auto` on long lists, combine multiple array passes into a single loop, and prefer `Set`/`Map` lookups over repeated `.find()`/`.includes()`.

### 3. Verify Measurable Impact

- Confirm TypeScript/build passes (`npm run build` / `next build`) and inspect bundle analyzer output or React DevTools Profiler / Core Web Vitals after changes.

## Gotchas

- **Fix waterfalls and bundles before micro-optimizing**: Shaving microseconds in a JS loop will not help if sequential `await` calls or a 400KB barrel import block initial render.
- **Avoid premature `useMemo`/`useCallback`**: Only memoize when passing stable callbacks to memoized children or guarding genuinely expensive computations; keep components simple first.
- **Keep secrets off `'use client'` boundaries**: Never pass sensitive server tokens or full database records into Client Component props, because Next.js serializes them into the HTML payload.
