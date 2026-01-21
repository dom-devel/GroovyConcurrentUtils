# Critique 14: Maintainability Signals in the Codebase

This critique focuses on patterns that suggest long-term maintenance risk.

## What this means
- Large, multi-purpose classes are harder to reason about and test.
- "FIX" comments in production code suggest patchwork rather than design intent.

## Evidence in this repo
- Very large classes:
  - `src/main/groovy/org/softwood/dag/task/TaskBase.groovy` (1238 lines).
  - `src/main/groovy/org/softwood/dag/TaskGraph.groovy` (1164 lines).
  - `src/main/groovy/org/softwood/gstream/Gstream.groovy` (1680 lines).
- Many code comments label fixes explicitly:
  - `src/main/groovy/org/softwood/actor/ActorSystem.groovy` includes "FIX" comments.
  - `src/main/groovy/org/softwood/promise/Promises.groovy` includes "FIX" comments.
  - `src/main/groovy/org/softwood/dag/Tasks.groovy` includes "FIX" comments.
  - `src/main/groovy/org/softwood/dag/task/messaging/RabbitMqProducer.groovy` includes "THE FIX" comments.

## Why it matters for open source
- Large files slow down new contributors and increase bug risk.
- "Fix" comments imply unstable logic and invite regressions.
- Refactoring becomes more expensive as files grow.

## Options (presented for decision)
1) Modular refactoring
   - Split large classes into focused components.
2) Replace "FIX" comments with tests
   - Capture behavior in tests, remove celebratory comments.
3) Add a "design notes" doc
   - Explain why large classes exist and what the refactor path is.

## Possible solution path
- Break TaskGraph/TaskBase into smaller strategy classes.
- Move DSL parsing into dedicated modules.
- Add targeted tests that justify removals of "FIX" comments.

## Decision questions
- Do you want to invest in refactoring now or later?
- Which classes are critical enough to prioritize?
