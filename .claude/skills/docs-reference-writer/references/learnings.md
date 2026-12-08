# Learnings: docs-reference-writer

Rules learned from human review of past runs. The docs-learner agent proposes additions
through a `skill-update` PR. Newest first. Format:

`- **YYYY-MM-DD** (PR #n) — what happened → rule now in effect`

Once a rule is absorbed into SKILL.md itself, the learner moves the entry to
"Absorbed" at the bottom so this file stays short.

## Active

- **2026-12-08** (PR #271) — A "disabling or deleting doesn't cancel runs" caveat went into the `openapi.yaml` description. The owner moved it to a `<Note>` in `reference/cancel-workflow.mdx`. That matches the 9 existing reference pages with body notes, and none use `x-mint.content`. → The rule that sent extra prose to `x-mint.content` is replaced (SKILL.md, where reference content lives).

## Absorbed
