# AI Agent Blast Radius Checklist

A reusable skill for AI coding agents that forces a pre-change impact review before touching shared code, schemas, APIs, prompts, or release-critical workflows.

The goal is simple: make an agent pause long enough to ask, "What else will this break?"

## What It Catches

- Importers and callers of changed modules
- API request and response consumers
- Database table, field, enum, and migration dependents
- Shared type and validation contract drift
- Background job and scheduled task impact
- AI prompt, model, provider, and structured-output drift
- Documentation conflicts and stale implementation notes
- Security, privacy, logging, and cross-user access risks

## Files

- `SKILL.md` - the reusable agent skill
- `examples/example-invocation.md` - how to ask an agent to run it
- `examples/example-report.md` - sample output format
- `docs/customization-guide.md` - how to adapt it to another repo
- `docs/design-notes.md` - why the workflow is structured this way

## Use Cases

Use this before:

- Editing shared libraries
- Changing API response shapes
- Renaming fields or enums
- Adding migrations
- Changing authentication or authorization behavior
- Updating AI prompts, providers, models, or output contracts
- Removing old code paths

## Core Principle

Small-looking changes often have large hidden edges. This skill makes those edges visible before the agent commits to an implementation path.

