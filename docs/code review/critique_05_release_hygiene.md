# Critique 05: Operational Maturity and Release Hygiene

This critique focuses on the project signals that open source users rely on to judge stability.

## What this means
- The repo does not yet show strong signals for publishing and long-term maintenance.
- Artifact metadata and branding are inconsistent.

## Evidence in this repo
- Publishing metadata in `build.gradle` references unrelated names and URLs.
- No visible CI configuration, changelog, or release policy.
- No CONTRIBUTING or governance notes.

## Why it matters for open source
- Users need confidence that the library is maintained and versioned predictably.
- Inconsistent metadata causes trust issues in package registries.
- A lack of process increases friction for contributors.

## Options (presented for decision)
1) Minimal hygiene pass
   - Fix artifact metadata and add a short release policy.
   - Pros: quick improvement in trust.
   - Cons: still informal.
2) Full OSS readiness pass
   - Add CI, changelog, semver policy, contribution guide, and security policy.
   - Pros: strong adoption signal.
   - Cons: time and maintenance overhead.

## Possible solution path
- Normalize Maven metadata to match the project name and repo.
- Add a simple CI pipeline that runs unit tests.
- Add CONTRIBUTING.md and CHANGELOG.md with basic guidelines.

## Decision questions
- Is the goal to publish to Maven Central soon?
- How much maintenance capacity exists for releases and support?
