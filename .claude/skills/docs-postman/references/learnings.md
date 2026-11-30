# Learnings: docs-postman

Rules learned from human review of past runs. The docs-learner agent proposes additions
through a `skill-update` PR. Newest first. Format:

`- **YYYY-MM-DD** (PR #n) — what happened → rule now in effect`

Once a rule is absorbed into SKILL.md itself, the learner moves the entry to
"Absorbed" at the bottom so this file stays short.

## Active

_None yet._

## Absorbed
- **2026-10-01** (local `docs/postman-sync-full`) — Full openapi reconcile leaked live `ServiceToken SS.ST.*` values in saved-response headers, emitted `""` for array/object fields and empty `raw` bodies, and used description text as `response[*].status`; `postman_sync.py check` missed the leaks. → SKILL.md "What the collection must have" (sanitise saved responses, `[]`/`{}` and openapi `requestBody.example`, HTTP reason phrases) and Procedure step 6 (expanded check, squash before ship).
- **2026-09-29** (PR #252) — Collection passed newman but Postman `PUT /collections/{uid}` returned 400: placeholder ids instead of UUIDs, and environment-scope `variable[].type` values. → SKILL.md "Postman schema gotchas" (UUIDs everywhere, `string | boolean | any | number`, push via `postman_sync.py push` before merge).
