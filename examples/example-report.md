# Example Report

```text
Blast Radius: YELLOW

Hard invariant violations:
- None found.

Pre-change checklist:
- Update shared validation schema for UserProfile.
- Update generated API docs after the response shape changes.
- Add a regression test for clients that omit displayName.

High-impact callers:
- web/src/hooks/useUserProfile.ts imports UserProfile.
- api/src/routes/account.ts serializes the response.
- mobile/src/screens/SettingsScreen.tsx renders profile.name directly.

API consumers:
- GET /account/profile is consumed by web and mobile.
- Mobile currently assumes name is non-null; displayName must not replace it without a migration.

Documentation drift:
- docs/api/account.md lists the current response fields and needs updating.

Recommended action:
- Proceed only if displayName is additive and nullable.
- Do not rename name in this phase.
```

