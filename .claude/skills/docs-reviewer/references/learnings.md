# Learnings: docs-reviewer

Rules learned from human review of past runs. The docs-learner agent proposes additions
through a `skill-update` PR. Newest first. Format:

`- **YYYY-MM-DD** (PR #n) — what happened → rule now in effect`

Once a rule is absorbed into SKILL.md itself, the learner moves the entry to
"Absorbed" at the bottom so this file stays short.

## Active

_None yet._

## Absorbed
- **2026-10-15** (local `docs/verify-claims-against-source`) — Reviewer deferred to a brief or existing doc when it disagreed with code. → SKILL.md step 3: order of truth is code > PRD/brief > existing docs; a mismatch is a Blocker citing the code file and line.
- **2026-10-15** (local `docs/verify-claims-against-source`) — A full-page audit found six wrong behavioural claims past reviewers missed by checking only the diff and `facts[]`. → SKILL.md step 3: validate every claim on each changed page and on neighbouring pages the diff references, against the listed authoritative repos; flag cross-doc contradictions with the repo that resolves them.
- **2026-10-01** (local `docs/postman-sync-full`) — Live `SS.ST.*` tokens in saved responses were caught only by a manual grep; the sync script reported clean. → SKILL.md step 5c "Postman secret sweep": independent sweep of every header in the collection; any hit is a blocker.
- **2026-10-21** (PR #286) — Review caught brief claims that contradicted code (fixed 2h `prep_lead`, timestamps in dashboard timezone not UTC, static lists not waited for) and SDK rows for an undeclared field. → Check brief-sourced behaviour against code, and check SDK request schemas before accepting SDK doc changes.
