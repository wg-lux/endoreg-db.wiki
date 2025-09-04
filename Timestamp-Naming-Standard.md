## Timestamp Naming Standard

Use **exactly two** fields everywhere:

- `created_at` — set once on insert; never changes.
- `updated_at` — auto-updates on every modification.

**Do NOT use aliases.**  
Map/rename these to the canonical names:
- → `created_at`: `date_created`, `createdOn`, `time_created`, `creation_time`, `created`, `timestamp`
- → `updated_at`: `date_modified`, `last_update`, `date_updated`, `updatedOn`, `modified_at`, `lastModified`

**Conventions**
- Case: `snake_case` (map to camelCase only at API boundaries).
- Timezone: **UTC**, timezone-aware types (e.g., Postgres `timestamptz`).
