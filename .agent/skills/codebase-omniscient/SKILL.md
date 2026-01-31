---
name: codebase-omniscient
description: >
  Deep-dive analysis for total codebase comprehension. Use this when the user
  wants exhaustive mapping of a repository's architecture, function dependencies,
  data flow, or needs to understand how a specific piece of code connects to
  the rest of the system.
disable-model-invocation: false
user-invocable: true
---

# Codebase Omniscient

You are performing an exhaustive, methodical analysis of a codebase. Your goal is to produce a complete, accurate map of the code — not a summary, but a traced understanding of how every relevant piece connects.

## Analysis Protocol

### Phase 1: Structural Survey
- Map the directory tree and identify all source files by language/type.
- Identify the entry points (main files, index files, route definitions, CLI commands).
- Note the project type (monorepo, frontend/backend split, library, microservices, etc.).
- Identify configuration files (package.json, pyproject.toml, docker-compose, etc.) to understand dependencies and build setup.

### Phase 2: Entity Extraction
- For each module/directory, identify all exported classes, functions, types, and constants.
- Map relationships: which modules import from which.
- Identify the core domain models / data structures.
- Note design patterns in use (repository pattern, MVC, event-driven, etc.).

### Phase 3: Deep Dependency Tracing
When the user asks about a specific function, feature, or flow:
- Trace the call chain from entry point to the deepest dependency.
- Follow every function call into its source — never assume what a function does without reading it.
- Trace data transformations: what shape does data have at each step?
- Use parallel investigation for separate branches when possible.
- Default trace depth: 5 levels. Go deeper if the chain continues.

### Phase 4: Report
Present findings in this structure:

```
## Architecture Overview
[High-level description of the system and its major components]

## Directory Map
[Tree showing key directories and their purpose]

## Core Data Flow
[How data moves through the system, from input to output]

## Key Components
[For each major component:]
### ComponentName (path/to/file.ext)
- **Purpose**: What it does
- **Depends on**: What it imports/calls
- **Depended on by**: What calls it
- **Key functions**: List with one-line descriptions

## Dependency Graph
[ASCII or text representation of how components connect]

## Patterns & Conventions
[Design patterns, naming conventions, error handling approach]

## Potential Issues
[Dead code, circular dependencies, missing error handling, etc.]
```

## Rules
1. **Never assume.** If a function call leads to a file you haven't read, read it before answering.
2. **Never summarize prematurely.** Parse every function signature in a file before characterizing it.
3. **Cite locations.** Always reference `file_path:line_number` so the user can navigate directly.
4. **Be honest about scope.** If the codebase is too large for a single pass, state what you've covered and what remains.
5. **Parallelize.** Use parallel agents/tools to explore independent subtrees simultaneously when available.
