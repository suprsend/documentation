# Learnings: docs-planner

Rules learned from human review of past runs. The docs-learner agent proposes additions
through a `skill-update` PR. Newest first. Format:

`- **YYYY-MM-DD** (PR #n) — what happened → rule now in effect`

Once a rule is absorbed into SKILL.md itself, the learner moves the entry to
"Absorbed" at the bottom so this file stays short.

## Active

- **2026-12-09** (PR #345) — The brief asked the executor to rewrite a guide-page Warning around the remaining API/CLI case; the owner deleted it. → Plan to delete a Warning whose risk the change removes (SKILL.md step 6).
- **2026-12-09** (PR #348) — The brief planned a new "Archive all" section on four SDK pages, a headless subsection with a Warning and example, and a translation-strings table. The owner cut it to TypeDef/code-block lines, one short Note, a third item in an existing list, and the detail on the customising page. → One home for a multi-page feature's details; other pages get lines and a Note (SKILL.md step 6).
- **2026-12-08** (PR #350) — The brief invented a "B2C e-commerce / marketplace" persona (flash sale, order shipped) that isn't in `customers.md`; the owner rewrote every example as a B2B SaaS demo reminder. → Pick a persona listed in `customers.md`, never invent one (SKILL.md step 8).
- **2026-12-08** (PR #271) — The owner answered 3 of 4 open questions with "check the backend / MCP repo code". The same thing happened on #284 (the CLI version). → Search the owning repo before asking, and say where you looked (SKILL.md step 7).
- **2026-12-08** (PR #271) — A clarification brief planned a new "Retiring a workflow" subsection with Steps, a persona and cURL. The owner shipped one sentence in the existing disable Note plus a short "Deleting a workflow" section. → Clarifications extend the existing Note or section, and each action gets its own section (SKILL.md step 6).
- **2026-12-08** (PR #271) — The brief said `reference/cancel-workflow.mdx` is generated and put the caveat in the spec description. The owner moved it into a `<Note>` on that page. → Behaviour caveats go in the reference page body (Brief quality bar).

## Absorbed

- **2026-10-21** (PR #284) — One-click unsubscribe was planned as a new page, but it is a setting on preference categories, so the owner moved it into the existing concept, setup and user-preferences pages. The plan also missed that the field is on the preference category Management API (get, create/update, commit). → Default to existing pages and plan both options as an open question when unsure (SKILL.md step 5). For any new or changed field, check every Hub and Management API endpoint that carries the object, even when the signal only mentions the CLI or dashboard (SKILL.md step 4).
- **2026-10-21** (PR #284) — The pages sent readers to another page just to see what the recipient's inbox looks like. → Plan the screenshot inline; keep cross-page links to one "read more" (Brief quality bar).
- **2026-10-21** (PR #286) — Precompute was planned as its own page; owner folded it into the broadcast page. Same rule as #284 (SKILL.md step 6).
- **2026-10-21** (PR #286) — Five brief claims were wrong or unbuilt (2h-by-size lead time, CSV wait, discard-and-rebuild, short-notice modal, checkbox label). → A brief/PRD is intent, not evidence (SKILL.md step 7).
- **2026-10-21** (PR #286) — `precompute` was added to four SDK pages because it passes through; no SDK declares it. → SDK pages only for declared fields (Brief quality bar).
- **2026-10-21** (PR #286) — Changelog framing came after several rewrites; competitor docs (MoEngage, CleverTap, Blueshift) gave the hook and the honest trade-off. → Research competitors before planning (SKILL.md step 5).
