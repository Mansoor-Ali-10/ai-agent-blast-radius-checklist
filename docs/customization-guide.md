# Customization Guide

Adapt the skill by replacing the generic categories with your repo's real ownership map.

## Add Local Surfaces

Examples:

- `packages/contracts/**` for shared API contracts
- `db/migrations/**` for schema changes
- `apps/mobile/**` for mobile UI
- `workers/**` for background jobs
- `ai/**` for prompt and provider logic

## Add Hard Rules

Good hard rules are short, verifiable, and tied to real risk:

- Never rename a database field without explicit approval.
- Never log request bodies containing user content.
- Every new tenant-owned table needs an access-control policy.
- Every prompt-bearing workflow needs a structured-output schema and eval.

## Keep It Fast

The skill is most useful when it runs before implementation. Prefer targeted searches and narrow file reads over broad audits.

