---
name: agent-blast-radius
description: Run a pre-change blast radius check for planned or uncommitted edits. Finds callers, API consumers, schema dependents, scheduled jobs, AI workflow dependents, documentation conflicts, and release risks before implementation.
---

# Agent Blast Radius

Run this before changing shared code, schemas, API contracts, prompt-bearing AI workflows, release scripts, or anything likely to have hidden consumers.

## Inputs

Accept one of:

- No argument: inspect uncommitted changes with `git diff --name-only HEAD`.
- File path: analyze the likely impact of changing that file.
- Plan file: extract referenced file paths and analyze the proposed change surface.
- Short description: infer likely files and ask for missing paths only if needed.

## Step 1: Determine Change Surface

Identify the files, interfaces, and durable concepts affected by the proposed change.

Classify each item:

- Source module
- API route or RPC
- Shared type, schema, or validation contract
- Database migration, table, field, enum, index, trigger, or policy
- Background job, queue, scheduled task, or worker
- AI workflow, prompt, provider wrapper, model config, tool call, or structured output
- UI surface or user-facing copy
- Documentation, release, environment, or deployment file

## Step 2: Code Impact Checks

Run focused searches using the repo's fastest available search tool.

For each changed source module:

- Find imports.
- Find direct function, class, hook, or constant usage.
- Find tests that cover it.
- Identify public API or generated type exports.

For changed API routes or response shapes:

- Find frontend and backend consumers.
- Find request builders, query hooks, SDK wrappers, and generated client types.
- Verify callers tolerate added, removed, renamed, or nullable fields.

For changed schemas or migrations:

- Search table, field, enum, and index names across code, tests, docs, and fixtures.
- Treat field renames and enum removals as destructive unless explicitly approved.
- Verify validation contracts and generated database types stay in sync.
- Verify access-control policies remain user-scoped where applicable.

For changed scheduled jobs or workers:

- Find enqueue points, retry logic, idempotency keys, status fields, and dashboards.
- Check timeout, ordering, duplicate, and partial-failure behavior.

For changed AI workflows:

- Find prompt builders, model/provider registry entries, structured-output schemas, evals, fixtures, telemetry, and downstream consumers.
- Verify no new prompt/provider path bypasses central policy or observability.
- Verify secrets and model configuration stay isolated per workflow where the architecture requires it.
- Check for raw private data in logs, analytics, error messages, or audit events.

## Step 3: Documentation Conflict Checks

Extract 3-5 keywords from changed paths, field names, route names, concepts, and user-facing labels.

Search documentation and agent instructions for those keywords.

For each hit, classify:

- **Hard conflict**: violates an explicit safety, privacy, release, data-loss, or architecture rule.
- **Soft conflict**: contradicts an older decision or spec that may need updating.
- **Status mismatch**: progress or release docs describe a different state than the planned change.
- **Allowed historical reference**: retained changelog, decision history, or negative example.

Do not read the entire documentation tree by default. Read only the narrow files or sections needed to evaluate the conflict.

## Step 4: Risk Checklist

Always check:

- API response shape changes are reflected in every consumer.
- Shared schema changes are reflected in validation, generated types, tests, and docs.
- Access control remains scoped to the authenticated owner or tenant.
- Errors do not leak stack traces, secrets, provider details, or private content.
- Logs and telemetry are metadata-only for sensitive workflows.
- Retries are idempotent and do not duplicate durable side effects.
- Old paths are removed, migrated, or retained with a documented owner and removal condition.
- Documentation updates happen in the canonical owner file, not duplicated across indexes.

## Step 5: Report

Report in this order:

1. Hard invariant violations
2. Pre-change checklist from critical findings
3. Soft conflicts
4. AI workflow sync alerts
5. Field rename or destructive migration warnings
6. High-impact callers
7. API consumers
8. Schema/type consumers
9. Scheduled job impacts
10. Function signature impacts
11. Documentation drift
12. Recommended action

If a category has no findings, say so plainly.

## Output Standard

The report should be concise enough to act on but specific enough to verify:

- Include file paths.
- Include symbols, route names, or field names.
- Include the command or search pattern used when helpful.
- Separate blockers from follow-up work.
- Do not claim safety from absence of evidence; state what was searched.

