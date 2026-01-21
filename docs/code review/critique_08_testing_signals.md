# Critique 08: Testing and Reliability Signals

This critique focuses on how users perceive stability and reliability.

## What this means
- The project has many tests, but not all are easy to run or consistently green.
- There are no visible CI badges or routine test runs.

## Evidence in this repo
- Integration tests require external services and are often ignored.
- There is no CI configuration present in the repo.

## Why it matters for open source
- Users look for quick signals that tests are running and passing.
- A smaller, stable test suite often builds more trust than a large, flaky one.

## Options (presented for decision)
1) Split tests into unit vs integration
   - Default CI runs unit tests only.
   - Integration tests run via opt-in profiles.
2) Use service containers
   - Spin up real dependencies (DB, messaging) in CI.
   - Pros: closer to real behavior.
   - Cons: slower and more brittle.
3) Provide mock or in-memory providers
   - Keep CI fast but meaningful.
   - Pros: reliable and fast.
   - Cons: less realistic.

## Possible solution path
- Add a minimal CI pipeline that runs unit tests only.
- Tag integration tests and document how to run them locally.
- Publish a badge showing the current test status.

## Decision questions
- Is reliability a core selling point, or is this still experimental?
- How much CI complexity is acceptable?
