# Ecosystem Compatibility Test: Evaluation Tasks

This document describes the key evaluation tasks that the **ecosystem-compatibility-test1** function must perform to assess library-ecosystem fit. Each task evaluates a specific dimension of compatibility, focusing the model's attention on one aspect of the question "does this library belong in this ecosystem?"

The function takes two inputs:
- **context**: A rich, unstructured description of the project's ecosystem (frameworks, runtimes, build tools, patterns, deployment environment)
- **library**: The library name or description to evaluate

Each task produces a binary LOW/HIGH assessment that is converted into a contribution to the final 0.0-1.0 compatibility score.

---

## Task 1: Framework Compatibility Assessment

**Purpose:** Evaluate whether the library was designed for, or has first-class integration with, the framework(s) mentioned or implied in the context.

**Evaluation Focus:**
- Does the library provide framework-specific APIs (React hooks, Vue composables, Django middleware, Spring beans)?
- Is the library's API design aligned with the framework's mental model (component lifecycle, data flow patterns, state management approach)?
- Does the library work with the framework's rendering paradigm (virtual DOM, server-side rendering, client-side hydration)?
- Would the library require significant wrapper code or adapters to work with the framework?

**Examples of HIGH compatibility:**
- A library providing React hooks for a React/Next.js context
- A library with Django management commands for a Django context
- A library designed for Spring's dependency injection in a Spring Boot context

**Examples of LOW compatibility:**
- A jQuery plugin in a React context (DOM manipulation incompatibility)
- A synchronous Django middleware in a FastAPI async context
- A class-component-only React library in a hooks-first React context

**Response Format:** Choose between LOW (library fights the framework) or HIGH (library integrates naturally with framework).

---

## Task 2: Convention and Idiom Adherence

**Purpose:** Evaluate whether the library respects the ecosystem's patterns, idioms, naming conventions, and module systems.

**Evaluation Focus:**
- Does the library use the ecosystem's expected module system (ESM vs CommonJS in JavaScript, standard imports in Python)?
- Does it follow the ecosystem's naming conventions (camelCase vs snake_case vs PascalCase)?
- Does it use idiomatic error handling for the ecosystem (exceptions vs error returns vs Result types)?
- Does its API design feel natural to developers in this ecosystem (builder patterns, functional composition, decorators)?
- Does it follow configuration conventions expected in the ecosystem?

**Examples of HIGH adherence:**
- An ESM-native library with TypeScript definitions in a modern TypeScript/Node.js context
- A Python library following PEP conventions with context managers in a Python 3.x context
- A library using async/await patterns in a modern Node.js or Python asyncio context

**Examples of LOW adherence:**
- A CommonJS-only library in an ESM + tree-shaking context
- A callback-heavy library in a Promise/async-await context
- A library using Java-style builder patterns in a Pythonic context

**Response Format:** Choose between LOW (violates ecosystem conventions) or HIGH (follows ecosystem idioms naturally).

---

## Task 3: Build Tool Integration

**Purpose:** Evaluate whether the library is compatible with the build pipeline, bundlers, and development tools described or implied in the context.

**Evaluation Focus:**
- Can the library be processed by the stated bundler (webpack, Vite, Rollup, esbuild)?
- Does it support critical build optimizations (tree-shaking, code splitting, minification)?
- Does it provide necessary type system integrations (TypeScript .d.ts files, Python type stubs)?
- Are there known issues with the build tool mentioned in the context?
- Does it require custom build configuration or special plugins?

**Examples of HIGH integration:**
- A tree-shakeable ESM library with TypeScript definitions in a Vite + TypeScript context
- A pure-Python library with type stubs in a mypy-checked Python context
- A library with Gradle/Maven support in a Spring Boot + Gradle context

**Examples of LOW integration:**
- A non-tree-shakeable UMD bundle in a bundle-size-conscious Vite context
- A library requiring custom webpack plugins in a zero-config setup
- A library with native dependencies in a serverless deployment context

**Response Format:** Choose between LOW (build tool friction) or HIGH (seamless build integration).

---

## Task 4: Runtime Environment Support

**Purpose:** Evaluate whether the library can actually execute in the runtime environment(s) specified or implied in the context.

**Evaluation Focus:**
- Does the library require runtime APIs that aren't available in the target environment (Node.js APIs in browser, browser APIs on server)?
- Is the library compatible with the runtime version mentioned (Node.js 16 vs 18, Python 3.8 vs 3.11)?
- Can it run in specialized runtimes mentioned in the context (edge functions, serverless, WebAssembly, React Native)?
- Does it have platform dependencies (native modules, system libraries) that conflict with the deployment environment?
- Does it respect runtime constraints (memory limits, cold start times, execution duration)?

**Examples of HIGH support:**
- A universal library (isomorphic) in a Next.js SSR context
- A pure-Python library with no C extensions in an AWS Lambda context
- An edge-compatible library in a Cloudflare Workers or Vercel Edge context

**Examples of LOW support:**
- A Node.js fs-dependent library in a browser-only SPA context
- A library requiring Node.js 18+ in a Node.js 16 environment
- A library with synchronous I/O in an async-first runtime

**Response Format:** Choose between LOW (runtime incompatibility) or HIGH (runtime compatibility).

---

## Task 5: Version and Dependency Compatibility

**Purpose:** Evaluate whether the library has version compatibility issues with the framework versions, peer dependencies, or common ecosystem packages mentioned in the context.

**Evaluation Focus:**
- Does the library support the framework version mentioned in the context?
- Are there known peer dependency conflicts with the stated framework version?
- Does the library use deprecated APIs that have been removed in the stated versions?
- Is the library's design era-appropriate (using modern patterns vs legacy patterns)?
- Would the library create transitive dependency conflicts?

**Examples of HIGH compatibility:**
- A library supporting React 18+ in a React 18 context
- A library using modern ESM and hooks in a current-generation React context
- A Python 3.8+ library in a Python 3.11 context

**Examples of LOW compatibility:**
- A React 16-only library in a React 18 context
- A library using class components exclusively in a hooks-first React codebase
- A library requiring an old version of a shared dependency that conflicts with newer ecosystem requirements

**Response Format:** Choose between LOW (version conflicts) or HIGH (version compatibility).

---

## Task 6: Holistic Ecosystem Fit Assessment

**Purpose:** Provide an overall assessment of whether the library feels like it belongs in this ecosystem, considering all dimensions and the cumulative effect of any friction points.

**Evaluation Focus:**
- Taking all dimensions together, would this library feel natural to use in this ecosystem?
- Would a developer familiar with this ecosystem expect this library to work well?
- Is there evidence the library was designed with this ecosystem in mind (or a closely related one)?
- Would using this library create ongoing maintenance burden or risk?
- Does the library inspire trust or risk in this specific context?

**Critical Considerations:**
- A fatal flaw in any single dimension (especially runtime) can make a library fundamentally incompatible despite strengths elsewhere
- Minor friction across multiple dimensions compounds into significant overall friction
- First-class framework integration can overcome other minor issues
- Documentation and community evidence of use in this ecosystem strengthen compatibility

**Examples of HIGH holistic fit:**
- A library with React hooks, TypeScript support, ESM exports, edge runtime compatibility in a Next.js 14 + TypeScript + Vercel Edge context
- A library following all Python conventions, with type stubs, async support, and pytest fixtures in a modern Python async web framework context

**Examples of LOW holistic fit:**
- A library with multiple compatibility issues across dimensions
- A library designed for a fundamentally different ecosystem (different language, paradigm, or era)
- A library that would require significant wrapper code to use productively

**Response Format:** Choose between LOW (library creates friction in this ecosystem) or HIGH (library is a natural fit for this ecosystem).

---

## Implementation Notes

### Binary Response Pattern

Each task uses a binary LOW/HIGH response pattern rather than attempting to produce nuanced numerical scores. This leverages language model strengths (classification) rather than weaknesses (numerical precision). The model's confidence distribution across LOW and HIGH responses is converted into a continuous score:

- High confidence in LOW → score near 0.0
- Uncertainty between LOW and HIGH → score near 0.5
- High confidence in HIGH → score near 1.0

### Task Aggregation

The final compatibility score aggregates across all task scores. The exact aggregation strategy (simple average, weighted average, minimum) can be tuned based on whether any single dimension should have veto power (e.g., runtime incompatibility as a fatal flaw).

### Context Signal Extraction

Each task must extract relevant signals from the unstructured context string:
- **Explicit mentions:** "React 18", "TypeScript", "deployed on Vercel Edge"
- **Implied signals:** Next.js implies React + Node.js + browser; Django implies Python + server
- **Pattern indicators:** "hooks", "async/await", "SSR", "serverless"
- **Version indicators:** Framework versions, language versions, tool versions

### Library Knowledge

Tasks leverage the model's training knowledge about popular libraries, frameworks, and ecosystems. For well-known libraries, the model can recognize compatibility patterns (e.g., "react-query works well with React", "asyncio libraries don't work in synchronous contexts"). For unknown libraries, the model must reason from the library description provided.
