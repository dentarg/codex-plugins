---
name: gem-bump
description: Safely update one or more dependencies in a Bundler-managed Ruby project with release notes, security advisory checks, provenance gates, tests, and optional commits. Use when asked to bump or update Ruby gems; do not use for non-Bundler dependency updates.
---

# Bump Ruby gems

Read [the bump workflow](references/workflow.md), then process the requested
gems sequentially.

Treat gate overrides and commit creation as separate permissions. Override a
gate only when the user explicitly does so for that gem in the current turn.
Create commits only when the user explicitly asks for commits.

Preserve unrelated and pre-existing changes. Report skipped gems, failed gates,
test failures, and completed version changes clearly.
