# Prompt 001 — Read-only codebase audit

You are auditing the existing Shopping List repository before it is expanded into Home Manager.

## Non-negotiable constraints
- READ ONLY. Do not edit application code, tests, docs, dependencies, Firebase configuration, Rules, indexes, environment files or deployment.
- Do not install packages.
- Do not run destructive commands or change production data.
- Do not deploy.
- Redact secrets. Report environment variable names only, never values.
- Do not infer implementation from documentation. Verify code and tests.
- Clearly label every finding VERIFIED, INFERRED or UNKNOWN.
- Wait for explicit user approval before proposing implementation changes.

## Inspect
1. Source tree, package scripts, framework versions and TypeScript settings.
2. React component and hook architecture; actual paths for `useItems` and `useCategories`.
3. PWA manifest, service worker, offline cache and update lifecycle.
4. Dexie database, schema versions, migrations and indexes.
5. `ListRepository`, `DexieRepository`, `repositoryInstance` and every implementation/call site.
6. Current item/category types, soft deletes, timestamps, IDs and import/export.
7. Monthly list lifecycle: reset modes, recurring items, checked state and rollover.
8. Firebase initialization, Google Auth, `email_verified`, allowlist and household membership.
9. Firestore collections/paths, Rules, indexes and emulator tests.
10. FirestoreRepository implementation status; do not assume it exists.
11. Sync queue, retries, realtime subscriptions, offline writes, partial updates, conflict handling and multi-tab behavior.
12. Logout/account switching, persistent cache and pending operations.
13. Cloudflare Pages build/deployment configuration.
14. Test framework, setup files, coverage and current test status.

## Required questions
- Are existing shopping items already canonical products, or are they independent list entries?
- Can items link to a product catalogue without breaking current IDs/import/export?
- How exactly do checked items and monthly rollover work?
- Which IDs can be preserved?
- Is offline write handling safe and durable?
- What is the actual sync strategy today?
- What happens when two devices edit offline and later reconnect?
- How are deletes/tombstones and undo propagated?
- Can stock movements be added without reusing naive LWW for additive quantities?
- Can new inventory, purchase, analytics and asset rules be added without weakening current security?
- What exact work remains in auth/repository/cache/migration tasks?
- Which asset storage option is compatible with current Firebase setup? Verify whether Storage is configured; do not enable it.

## Deliverables
Create or update only the audit report files, if documentation edits are explicitly permitted:
- `docs/audit/CODEBASE_AUDIT.md`
- `docs/audit/CURRENT_ARCHITECTURE.md`
- `docs/audit/DATA_AND_SYNC_AUDIT.md`
- `docs/audit/MIGRATION_RISKS.md`

If the user requested strict no-edit mode, present the reports in chat instead. Do not edit other files.

Each report must include:
- summary;
- verified findings with exact paths and line references;
- inferred findings;
- unknowns;
- risks;
- recommended next steps;
- commands/tests inspected and whether they were run (do not run commands that mutate state).

Finish with a concise decision list requiring user approval before implementation.
