# Critique 04: Stubbed or Incomplete Integrations

This critique focuses on public APIs that exist but are not fully implemented.

## What this means
- Some integrations are present as placeholders or partial implementations.
- Users may only discover limitations at runtime.

## Evidence in this repo
- Object storage task/provider stubs with `UnsupportedOperationException`.
- Notification channels that only log instead of sending real messages.
- Features noted as "not yet implemented" in workflow tasks.

## Why it matters for open source
- Broken or stubbed APIs reduce trust in the library.
- Users cannot tell which features are production-ready.
- Incomplete behavior leads to confusion and support burden.

## Options (presented for decision)
1) Remove from core releases
   - Keep the code in a separate branch or experimental module.
   - Pros: users only see stable features.
   - Cons: less surface area in the short term.
2) Keep but mark as experimental
   - Use module naming (e.g., `-experimental`) and clear docs.
   - Pros: transparent; still available for early adopters.
   - Cons: still adds maintenance cost.
3) Implement minimal viable behavior
   - Provide real functionality for at least one provider in each category.
   - Pros: reduces "fake API" perception.
   - Cons: more engineering work.

## Possible solution path
- Move incomplete integrations into optional modules.
- Add "stability" labels in docs and API comments (stable/beta/experimental).
- Require explicit opt-in configuration to use experimental tasks.

## Decision questions
- Which integrations are essential to the flagship use case?
- Which should be removed or postponed until complete?
