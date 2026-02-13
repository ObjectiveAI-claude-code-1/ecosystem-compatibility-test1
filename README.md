# Ecosystem Compatibility Test

Evaluate how well a library integrates into a specific project ecosystem. This function scores library-ecosystem fit from 0.0 (creates friction/incompatible) to 1.0 (first-class citizen in ecosystem).

## Overview

Software libraries don't exist in isolation. Every library enters an ecosystem—a web of frameworks, runtimes, build tools, conventions, and community expectations. A library's value is inseparable from how well it fits into its ecosystem.

This function evaluates compatibility across five critical dimensions:

1. **Framework Compatibility** — Does the library integrate with the stated framework's mental model?
2. **Convention Adherence** — Does it respect the ecosystem's patterns, idioms, and module systems?
3. **Build Tool Integration** — Does it work seamlessly with the project's build pipeline?
4. **Runtime Support** — Can it actually execute in the target environment?
5. **Version Compatibility** — Are there dependency or version conflicts?

## Input Schema

```json
{
  "context": "Rich description of project ecosystem (frameworks, runtimes, build tools, patterns)",
  "library": "Library name, description, or characteristics to evaluate"
}
```

### context
A free-text description of the project's ecosystem. Examples:
- "Next.js 14 with App Router, TypeScript, Tailwind CSS, deployed on Vercel Edge Functions"
- "Django 4.2 REST API with pytest, async views, deployed on AWS Lambda"
- "React 18 SPA with Vite, TypeScript, tree-shaking enabled"
- "Python 3.11 async web framework with Poetry, type checking with mypy"

### library
The library to evaluate. Examples:
- "TanStack Query (react-query) - React hooks data fetching library"
- "Prisma ORM - Full-stack TypeScript ORM with migrations and type safety"
- "Tailwind CSS - Utility-first CSS framework"
- "A synchronous I/O library for Python"

## Output

A single floating-point score from 0.0 to 1.0:

- **0.0–0.3:** Severe friction or fundamental incompatibility
- **0.3–0.5:** Works but with significant awkwardness or multiple friction points
- **0.5–0.7:** Decent fit but notable rough edges
- **0.7–0.9:** Good fit with minor issues
- **0.9–1.0:** Natural, first-class ecosystem integration

## Evaluation Process

The function uses 6 specialized evaluations:

1. **Framework Compatibility** (5-point scale) — Assesses whether the library integrates with the framework's mental model
2. **Convention Adherence** (3-point scale) — Evaluates respect for ecosystem patterns and idioms
3. **Build Tool Integration** (4-point scale) — Checks bundler compatibility, optimization support, type artifacts
4. **Runtime Support** (5-point scale) — Critical evaluation of runtime environment compatibility
5. **Version Compatibility** (4-point scale) — Identifies peer dependency conflicts and API deprecation issues
6. **Holistic Fit** (binary) — Synthesizes all dimensions; recognizes fatal flaws and cumulative friction

The runtime support dimension is weighted higher (20%) because runtime incompatibility is a fatal flaw that cannot be worked around. The holistic assessment serves as an anchor, with extra weight (20%) to ensure cumulative friction is reflected even when individual dimensions score moderately.

## Scoring Philosophy

The function recognizes that:

- **Compatibility is contextual, not absolute** — The same library scores 0.95 in one ecosystem and 0.15 in another
- **Fatal flaws override other strengths** — Runtime incompatibility makes a library unsuitable regardless of other compatibility
- **Friction compounds** — A single adapter is manageable; adapters for module system, error handling, build config, and runtime combine into unsustainable burden
- **Trust matters** — Developers need confidence that a library will work with the next ecosystem update

## Use Cases

- **Dependency Selection** — Choose between multiple libraries with similar functionality
- **Migration Planning** — Audit existing dependencies against new ecosystem (e.g., migrating from CRA to Next.js)
- **Framework Recommendation** — Given preferred libraries, identify which ecosystem best supports them
- **Automated Auditing** — Large organizations can audit dependency ecosystem fit at scale
- **Library Author Guidance** — Understand what improvements increase ecosystem compatibility

## Examples

### Example 1: Perfect Fit
```
Context: "Next.js 14 App Router, TypeScript, React 18, Vite bundler, deployed on Vercel"
Library: "TanStack Query - Full React hooks support, TypeScript definitions, ESM exports, edge runtime compatible"
Score: ~0.95
Reasoning: Excellent across all dimensions—framework integration, modern conventions, build tool support, runtime compatibility, version alignment
```

### Example 2: Runtime Incompatibility
```
Context: "Browser-only React SPA"
Library: "fs-extra - Node.js file system utilities"
Score: ~0.0
Reasoning: Fatal runtime mismatch—requires Node.js APIs unavailable in browser environment
```

### Example 3: Multiple Minor Frictions
```
Context: "Vite + React 18 + TypeScript + tree-shaking-focused SPA"
Library: "Legacy jQuery plugin with CommonJS-only exports, no TypeScript definitions, large non-tree-shakeable bundle"
Score: ~0.2–0.3
Reasoning: Works but creates friction across multiple dimensions—convention mismatch, build tool friction, bundle size concerns
```

### Example 4: Good Fit with Minor Issues
```
Context: "Django 4.2 REST API with pytest, Python 3.11"
Library: "A well-maintained async HTTP client with modern async/await, type hints, but still supports older Django versions"
Score: ~0.75–0.85
Reasoning: Excellent runtime and convention fit; good async support; minor friction around version constraints that could affect future upgrades
```
