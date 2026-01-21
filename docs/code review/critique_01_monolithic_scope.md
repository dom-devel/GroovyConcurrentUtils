# Critique 01: Monolithic Scope and Packaging

This critique focuses on the "everything in one library" shape and the impact on adoption.

## What this means
- The project ships multiple distinct paradigms as a single artifact.
- Users cannot adopt just one part without pulling the rest.

## Evidence in this repo
- Multiple pillars under `src/main/groovy/org/softwood`: `actor`, `dag`, `promise`, `dataflow`, `pool`, `config`, `security`, `gstream`.
- A single `build.gradle` with heavy dependencies that are only needed by subsets of features.

## Why it matters for open source
- Adoption friction: teams want to opt into one capability without a large dependency surface.
- Dependency conflicts: pulling many unrelated libs increases the chance of classpath clashes.
- Maintenance: changes in one subsystem ripple into release cadence for all subsystems.

## Example impact
- A user who wants only TaskGraph gets Hazelcast, Vert.x, RSocket, and Nashorn even if they do not need those features.
- A user who wants only Actors inherits workflow/task dependencies they do not need.

## Options (presented for decision)
1) Multi-module split (core + plugins)
   - Core: minimal runtime and API contracts.
   - Plugins: integrations (SQL, messaging, object storage), remoting, clustering, persistence.
   - Pros: smaller installs; clearer boundaries.
   - Cons: more build/publish complexity.
2) Monolith with "feature packs"
   - Keep one repo but publish multiple artifacts (e.g., `groovyconcurrent-core`, `groovyconcurrent-workflow`, etc.).
   - Pros: less structural change; still modular to consumers.
   - Cons: still requires careful dependency curation.
3) Keep monolith, but reduce scope
   - Pick a flagship system and move everything else to "experimental."
   - Pros: simplest short term.
   - Cons: still all-or-nothing for users.

## Possible solution path
- Split into 4-6 modules: core, workflow, actors, integrations, resilience, persistence.
- Define a small shared contract module for common interfaces.
- Move heavy dependencies into plugin modules only.

## Decision questions
- Which subsystem should be the core (workflow, actors, or async primitives)?
- Is the team willing to maintain multiple published artifacts?
