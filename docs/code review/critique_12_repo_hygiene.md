# Critique 12: Repo Hygiene and Credibility Artifacts

This critique focuses on files and references that reduce credibility for public open source users.

## What this means
- The repo contains internal notes and local-path references.
- These artifacts signal "not curated for public consumption."

## Evidence in this repo
- `docs/TaskGraph_Documentation_Index.md` references local Windows paths and `claude_workspace`.
- `subgraph thoughts.txt` appears to be an internal scratch/AI prompt artifact at the repo root.

## Why it matters for open source
- Users judge trust quickly based on repo cleanliness.
- Internal artifacts imply the codebase is not production-ready.
- These files can distract contributors and users.

## Options (presented for decision)
1) Remove internal artifacts
   - Delete or move to a private workspace.
2) Quarantine under a private/dev folder
   - Keep but exclude from public release.
3) Replace with portable documentation
   - Convert local references into repo-relative docs.

## Possible solution path
- Remove `subgraph thoughts.txt` from the published tree.
- Rewrite doc indexes to use repo-relative links.
- Add a short "Docs Index" that points only to curated material.

## Decision questions
- Should this repo be treated as public-facing today?
- What is the minimum "clean room" standard for release?
