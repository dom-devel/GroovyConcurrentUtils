# Critique 13: Documentation and Implementation Drift

This critique focuses on cases where docs describe features that the code does not provide.

## What this means
- Documentation includes DSLs or configuration options that do not exist in code.
- Users will copy examples and find them broken at runtime.

## Evidence in this repo
- `src/main/groovy/org/softwood/dag/docs/asciidoc/chapters/09-security.adoc` documents a `sandboxConfig { ... }` DSL.
- There is no `sandboxConfig` implementation outside this doc file (no matching code or DSL).

## Why it matters for open source
- Doc/code mismatches reduce trust faster than missing docs.
- Users spend time debugging examples that should work.
- Maintainers inherit a growing support burden.

## Options (presented for decision)
1) Delete or rewrite docs to match current behavior
   - Ensure every example is runnable.
2) Implement the documented DSL
   - Bring code up to the promised contract.
3) Mark as experimental or future
   - Explicitly flag as "planned" and remove from usage examples.

## Possible solution path
- Audit each doc example and cross-check against code.
- Maintain a "docs test" that compiles or runs sample snippets.
- Keep specs separate from plans, with clear labels.

## Decision questions
- Should docs describe only shipped features?
- Who owns keeping docs aligned with code?
