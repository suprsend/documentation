# Learnings: docs-guide-writer

Rules learned from human review of past runs. The docs-learner agent proposes additions
through a `skill-update` PR. Newest first. Format:

`- **YYYY-MM-DD** (PR #n) — what happened → rule now in effect`

Once a rule is absorbed into SKILL.md itself, the learner moves the entry to
"Absorbed" at the bottom so this file stays short.

## Active

- **2026-12-14** (PR #350, #348; weekly consolidation) — The owner rewrote the changelog opening twice. On #350 they put a plain definition before the scenario, and on #348 they swapped the persona's moment for the most common, highest-pain one. → Changelog opens with a one-sentence definition, then the most common pain moment, which can differ from the persona (SKILL.md step 8). This changes the #286 "open with the real moment" wording.
- **2026-12-09** (PR #345, second sighting after #350) — The owner deleted a Warning on a guide page that had been rewritten to describe an API/CLI-only rename case (the reference and an FAQ already covered it). On #350 they cut API edge-case detail from a concept page. → API edge cases stay on the reference; delete a Warning whose risk is gone for dashboard users (SKILL.md step 4).
- **2026-12-08** (PR #271) — A clarification was written as a new subsection with Steps, a persona scenario, cURL and a Warning. The owner cut it to one sentence in the existing Note. → Clarifications stay inside the existing Note or section (SKILL.md step 2).

## Absorbed

- **2026-10-21** (PR #284) — Too many "see X" links between pages, including one whose only purpose was showing the Gmail Unsubscribe header. → Put a screenshot inline when the reader only needs to see it; one "read more" link per topic (SKILL.md step 4). New pages only when existing pages have no home for the content (SKILL.md, Never).
- **2026-10-21** (PR #286) — Owner asked for: durations tied to large lists, concrete benefit wording, no repeated sentences, generic "you" examples instead of a named persona in prose, "channel" not "address". → `suprsend-docs-writer` writing and examples rules.
- **2026-10-21** (PR #286) — Changelog was dated today instead of the release date and needed a moment-led hook plus the trade-off. → SKILL.md step 8.
