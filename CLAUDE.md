# ghost-sync — Project Instructions

This is a documentation-only project. There is no application code, no build step, no tests.

## What This Is

A prompt engineering pattern for Claude Code that prevents AI coding assistants from scaffolding projects with stale dependency versions. The deliverables are markdown files that users copy into their own projects.

## Files

| File | Purpose |
|------|---------|
| `README.md` | Public-facing docs — problem statement, quick start, FAQ |
| `ghost-sync.md` | Full pattern reference — ecosystem-specific rules, audit prompts |
| `CLAUDE.md` | This file — project instructions for contributors |
| `LICENSE` | MIT |

## Contribution Standards

- Write for practitioners, not academics. Be direct.
- Every instruction in the pattern must be actionable by Claude Code (no aspirational hand-waving).
- Test new patterns by actually using them in a Claude Code session before adding them.
- Keep the README quick-start block under 15 lines — that's the thing most people will copy.

## Dependency Management (ghost-sync)

Yes, this project eats its own cooking. Before suggesting any tooling or dependencies for this project (even dev tooling like linters or formatters), search for the current stable version first.
