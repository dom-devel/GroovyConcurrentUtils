# Critique 10: Integration Strategy (Reflection-Based Connectors)

This critique focuses on the pattern of using reflection to avoid compile-time dependencies.

## What this means
- Many connectors instantiate SDK classes via `Class.forName()` and reflective calls.
- The core artifact contains adapter logic for many external services.

## Evidence in this repo
- SQL providers: `Class.forName` and reflective setup in `src/main/groovy/org/softwood/dag/task/sql/*.groovy`.
- NoSQL providers: reflection throughout `src/main/groovy/org/softwood/dag/task/nosql/*.groovy`.
- Object storage providers: reflective initialization in `src/main/groovy/org/softwood/dag/task/objectstorage/providers/*.groovy`.

## Why it matters for open source
- Reflection trades type safety for runtime errors that are harder to debug.
- SDK version drift becomes a runtime failure instead of a compile-time signal.
- The core jar grows heavy even if a user only needs one connector.

## Options (presented for decision)
1) Split connectors into normal dependency modules
   - Each connector depends on its SDK directly.
   - Pros: type safety, better error messages, smaller core.
   - Cons: more published artifacts.
2) Keep reflection but isolate to "optional" plugins
   - Core stays clean; reflection only in plugins.
   - Pros: preserves optional dependencies.
   - Cons: still runtime risk.
3) ServiceLoader-based plugins
   - Keep providers out of the core, load only when on classpath.
   - Pros: clean separation; no reflection for main logic.
   - Cons: adds plugin wiring complexity.

## Possible solution path
- Move each provider into a dedicated `taskgraph-connectors-*` module.
- Use explicit SDK dependencies in those modules.
- Keep a small provider interface in core (SPI) and load via ServiceLoader.

## Decision questions
- Is avoiding compile-time dependencies worth the runtime complexity?
- Which integrations are strategic enough to justify first-class modules?
