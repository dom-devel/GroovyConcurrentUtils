# Critique 02: Unclear Primary Product Identity

This critique focuses on product positioning for open source adoption.

## What this means
- The repo presents multiple "main" products in parallel.
- A new user cannot tell what the core problem or flagship feature is.

## Evidence in this repo
- Separate, full-length docs for TaskGraph, Promises, Actors, and Gstream under `docs/`.
- Multiple top-level packages that appear equally central.
- No single top-level README that frames a single "hero" use case.

## Why it matters for open source
- A clear identity is how people decide "is this for me?"
- Ambiguous identity leads to lower adoption and higher support load.
- It is harder to design API stability when the product boundaries are fuzzy.

## Options (presented for decision)
1) Position as a workflow engine
   - Flagship: TaskGraph.
   - Actors/promises/dataflow become internal or optional utilities.
2) Position as a concurrency toolkit
   - Flagship: Promise/Dataflow/Actors.
   - TaskGraph becomes an optional workflow add-on.
3) Position as a "suite"
   - Market it as a bundled platform, but with explicit modules and entry points.
   - Requires strong documentation and clear module boundaries.

## Possible solution path
- Add a top-level README with a single opening statement and a one-screen quick start.
- Choose a flagship module and make other subsystems optional or "advanced."
- Reorganize docs so the flagship has a shortest path, and others are "related modules."

## Decision questions
- Which use case is the "hero" problem the project solves?
- What is the first 5-minute demo for a new user?
