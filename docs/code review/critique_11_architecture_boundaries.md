# Critique 11: Architecture Boundaries and Cyclic Coupling

This critique focuses on cross-package dependencies that create implicit cycles.

## What this means
- The `cluster` package depends on both `actor` and `dag`.
- The `actor` and `dag` packages depend on `cluster`.
- This creates a logical cycle that becomes problematic if the repo is modularized.

## Evidence in this repo
- `src/main/groovy/org/softwood/cluster/HazelcastManager.groovy` imports actor and dag cluster types.
- `src/main/groovy/org/softwood/actor/ActorSystem.groovy` imports `org.softwood.cluster.HazelcastManager`.
- `src/main/groovy/org/softwood/dag/TaskGraph.groovy` imports `org.softwood.cluster.HazelcastManager`.

## Why it matters for open source
- Cycles make modularization and dependency management harder.
- They hide responsibility boundaries and complicate testing.
- Over time, cycles drive "spaghetti" dependencies in large projects.

## Options (presented for decision)
1) Extract a cluster SPI module
   - Define interfaces in a small `cluster-spi` module.
   - Actor/DAG depend on SPI; Hazelcast integration depends on SPI + actor/dag events.
2) Push clustering to adapters
   - Actor and DAG publish events; clustering listens externally.
   - Pros: core is clean.
   - Cons: more wiring.
3) Keep cycles but formalize the monolith
   - Accept coupling and avoid modular split.
   - Pros: least change.
   - Cons: blocks clean modularization.

## Possible solution path
- Introduce a small `cluster-api` with shared interfaces.
- Move Hazelcast implementation behind that API.
- Make actor/dag publish events to the API, not to Hazelcast directly.

## Decision questions
- Is modularization a real goal or a nice-to-have?
- Which side should own the cluster abstractions (core vs adapter)?
