# Learnings: docs-postman

Rules learned from human review of past runs. The docs-learner agent proposes additions
through a `skill-update` PR. Newest first. Format:

`- **YYYY-MM-DD** (PR #n) — what happened → rule now in effect`

Once a rule is absorbed into SKILL.md itself, the learner moves the entry to
"Absorbed" at the bottom so this file stays short.

## Active

- **2026-12-09** (PR #345) — The "sync latest from the Postman app" pull overwrote the Cancel Workflow request that #271 had changed on `main` but never published to Postman. The owner restored it by hand. → Diff the pull against the base and restore requests a merged PR changed (SKILL.md Inputs).

## Absorbed

- **2026-10-01** (local `docs/postman-sync-full`) — Live staging `ServiceToken SS.ST.*` values leaked into saved-response headers, empty bodies were emitted for array/object fields, and `status` held description text; `postman_sync.py check` missed it. → SKILL.md "What the collection must have" (sanitise saved responses, `[]`/`{}` bodies hydrated from `requestBody.example`, reason-phrase `status`) and Procedure step 6 (expanded check, squash before ship).
- **2026-09-29** (PR #252) — Postman API rejected the collection: placeholder ids instead of UUIDs, and environment-scope `variable[].type` values. → SKILL.md "Postman schema gotchas" (`uuid.uuid4()` ids, `string|boolean|any|number` types, push via `postman_sync.py push` before merge).
