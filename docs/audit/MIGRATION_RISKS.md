# Migration risks — pending

Status: NOT STARTED. Complete during T-001.

Document risks and mitigations for:
- preserving Shopping List IDs and behavior;
- linking legacy items to canonical products;
- household and repository transition;
- Dexie → Firestore migration;
- offline pending writes and cache isolation;
- stock movement idempotency;
- new Firestore/Storage security rules;
- asset upload/cache;
- analytics data quality and historical completeness.

Do not recommend destructive migration before identifying backups, rollback and data ownership.
