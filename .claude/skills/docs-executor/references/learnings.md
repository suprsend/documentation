# Learnings: docs-executor

Rules learned from human review of past runs. The docs-learner agent proposes additions
through a `skill-update` PR. Newest first. Format:

`- **YYYY-MM-DD** (PR #n) — what happened → rule now in effect`

Once a rule is absorbed into SKILL.md itself, the learner moves the entry to
"Absorbed" at the bottom so this file stays short.

## Active

- **2026-12-28** (PR #350, #346; weekly consolidation) — The owner filled a `{/* SCREENSHOT */}` placeholder by hand twice: on #350 the image was already in `brief.human_answers`, and on #346 the capture failed once and wasn't retried. → Use an attached image, retry the capture, and only then leave a placeholder, listed under Gaps (SKILL.md 4b).
- **2026-12-09** (PR #345) — A CLI block was fenced ```` ```bash norun ````, and the page showed "norun" as its title; the owner switched it to ```` ```shellscript ````. → Follow `suprsend-docs-writer` → "Samples that can't run" (SKILL.md step 4).

## Absorbed
- **2026-10-21** (PR #286) — An `<!-- SCREENSHOT -->` placeholder (prescribed by the skills) made MDX fail and blanked the page; old kebab-menu screenshots and click-paths were reused though the dashboard had changed. → `{/* */}` placeholders, compile every changed `.mdx`, treat existing screenshots as unverified on a rewrite (SKILL.md 4b, 6).
