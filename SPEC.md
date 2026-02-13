SPEC: This is a scalar.function that evaluates ecosystem and framework compatibility for a library in a given project context.

INPUT SCHEMA:
{
  "type": "object",
  "properties": {
    "context": {"type": "string", "description": "Rich context describing framework, runtime, build tools, patterns"},
    "library": {"type": "string", "description": "Library name or description to evaluate"}
  },
  "required": ["context", "library"]
}

OUTPUT: A score from 0.0 to 1.0 where:
- 0.0 = Library fights the ecosystem, creates major friction or is incompatible
- 0.5 = Library works but with ecosystem awkwardness
- 1.0 = Library is first-class citizen in the ecosystem

EVALUATION CRITERIA:
1. Framework compatibility: Works with frameworks mentioned/implied (React, Django, Spring, Rails, etc.)?
2. Convention adherence: Respects ecosystem patterns, idioms, module systems?
3. Build tool integration: Compatible with build pipeline (webpack, vite, pytest, gradle, etc.)?
4. Runtime support: Works with stated/implied runtime (browser, Node.js version, Python version, serverless, edge)?
5. Version compatibility: Any known incompatibilities with common dependencies?

IMPLEMENTATION:
Use a vector.completion task analyzing framework signals from context. Provide two response options:
- LOW: Library creates ecosystem friction
- HIGH: Library integrates naturally with ecosystem

Convert binary response to 0-1 score. Analyze context for framework mentions (React hooks vs class components, Python version, Node.js version, build tools) and evaluate library fit accordingly.