# Design Notes

AI agents are good at local edits and weaker at remembering the invisible contract around an edit. This skill compensates by turning hidden contracts into an explicit preflight.

The ordering is intentional:

1. Stop first on hard safety or data-loss violations.
2. Then identify callers and schema/API consumers.
3. Then check documentation and release drift.
4. Finally recommend whether to proceed, narrow scope, or redesign.

The skill is not a replacement for tests. It is a way to decide which tests and files must be examined before editing.

