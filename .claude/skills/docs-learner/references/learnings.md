# Learnings: docs-learner

Rules learned from human review of past runs. The docs-learner agent proposes additions
through a `skill-update` PR. Newest first. Format:

`- **YYYY-MM-DD** (PR #n) — what happened → rule now in effect`

Once a rule is absorbed into SKILL.md itself, the learner moves the entry to
"Absorbed" at the bottom so this file stays short.

## Active

- **2026-11-30** (weekly) — Two #284 candidates were already rules via #286 and the #284 learning (planner step 4 "Check every API that carries the object", step 7 "intent, not evidence") but stayed in `candidates.md`. → When a Mode A run writes a rule, remove any candidate it covers in the same PR.

## Absorbed
