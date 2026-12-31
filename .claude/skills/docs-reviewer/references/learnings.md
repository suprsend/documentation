# Learnings: docs-reviewer

Rules learned from human review of past runs. The docs-learner agent proposes additions
through a `skill-update` PR. Newest first. Format:

`- **YYYY-MM-DD** (PR #n) — what happened → rule now in effect`

Once a rule is absorbed into SKILL.md itself, the learner moves the entry to
"Absorbed" at the bottom so this file stays short.

## Active

- **2026-12-09** (PR #345) — The owner changed a ```` ```bash norun ```` fence to ```` ```shellscript ```` because Mintlify showed "norun" as the block's title. → `norun` on json or shell fences is a Should-fix (SKILL.md step 1).
- **2026-12-09** (PR #346, #350) — Third-party platform claims passed review twice: a wrong browser-support table (#350), and email threading that left out the matching-subject condition (#346). → Check platform claims against the platform's current docs, and check what else the promised outcome needs (SKILL.md step 3).
- **2026-12-08** (PR #350) — The reviewer passed an example built on a persona that isn't in `customers.md`; the owner replaced it. → Flag a persona that isn't in `customers.md` as Should-fix (SKILL.md step 7).

## Absorbed

- **2026-10-15** (local `docs/verify-claims-against-source`) — Reviewer deferred to a brief or existing doc over code. → SKILL.md step 3: order of truth is code > PRD/brief > existing docs; mismatch is a Blocker citing the code file and line.
- **2026-10-15** (local `docs/verify-claims-against-source`) — Full-page audit found old wrong claims past reviews missed by checking only the diff. → SKILL.md step 3: validate every behavioural claim on each changed page and referenced neighbours; authoritative repos listed.
- **2026-10-01** (local `docs/postman-sync-full`) — Live tokens in saved responses were caught only by a manual grep. → SKILL.md step 5c "Postman secret sweep".
- **2026-10-21** (PR #286) — Review caught brief claims that contradicted code (fixed 2h `prep_lead`, timestamps in dashboard timezone not UTC, static lists not waited for) and SDK rows for an undeclared field. → Check brief-sourced behaviour against code, and check SDK request schemas before accepting SDK doc changes.
- **2026-10-15** (local `docs/verify-claims-against-source`) — Reviewer deferred to briefs and existing docs when sources disagreed. → Order of truth code > PRD/brief > existing docs (SKILL.md step 3).
- **2026-10-15** (local `docs/verify-claims-against-source`) — Full-page audit found stale claims past reviews missed because only the diff was checked. → Verify every claim on each changed page and referenced neighbours against the listed authoritative repos; flag doc-vs-doc contradictions with the repo that resolves them (SKILL.md step 3).
- **2026-10-01** (local `docs/postman-sync-full`) — Live staging `ServiceToken` values in saved responses slipped past `postman_sync.py check`. → Independent Postman secret sweep of saved-response headers and `SS.ST./SS.WS./SS.API.` prefixes (SKILL.md step 5c).
