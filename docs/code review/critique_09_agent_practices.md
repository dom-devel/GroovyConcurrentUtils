# Critique 09: Agent Practices and Spec Discipline

This critique focuses on repository hygiene for agent workflows and the separation of specs vs plans.

## What this means
- There is no visible standard for agent guidance, hooks, or automated checks.
- Documentation mixes specifications with implementation notes and to-do lists.

## Evidence in this repo
- No `AGENTS.md` or `CLAUDE.md` files were found at the repo root or subdirectories.
- No pre-commit configuration files were found (e.g., `.pre-commit-config.yaml`, `lefthook.yml`, `.husky/`).
- Documentation files blend design, implementation status, and future work (e.g., `docs/DLQ_Implementation_Summary.md` includes "future integration" and checklists alongside usage examples).
- There is no apparent standard format or location for specs (no `/specs` directory, templates, or naming convention).

## Why it matters for open source
- Contributors and agents need a single, predictable place to learn repo conventions.
- Without pre-commit hooks, quality checks become inconsistent and ad hoc.
- Mixing specs with plans makes it hard to know what is authoritative versus temporary.

## Options (presented for decision)
1) Minimal agent setup
   - Add one root `AGENTS.md` or `CLAUDE.md` with repo conventions.
   - Keep per-directory files optional.
2) Full agent docs hierarchy
   - Root guidance plus per-module `AGENTS.md` files.
   - Stronger clarity but more maintenance.
3) Spec/plan separation discipline
   - Create `docs/specs/` for authoritative behavior.
   - Create `docs/plans/` for implementation steps and to-do lists.
4) Pre-commit and automation
   - Add linting/test hooks as opt-in.
   - Require them in CI for consistent enforcement.

## Possible solution path
- Add a root `AGENTS.md` explaining repo structure, docs conventions, and build/test commands.
- Define a spec template (problem, requirements, constraints, non-goals) and a plan template (steps, risks, rollback).
- Move implementation summaries and checklists into `docs/plans/`.
- Keep specs free of code samples unless they are normative examples.

