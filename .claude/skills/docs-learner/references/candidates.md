# Candidate lessons

Patterns seen once. Promote to a rule on the second sighting (docs-learner, Mode A step 2).
Drop after 60 days if not seen again.

Format: `- **YYYY-MM-DD** (PR #n) — pattern → proposed rule → target file`

- **2026-12-08** (PR #353) — a version minimum changed (Go 1.25 → 1.27.3); the brief listed one page and said "no other edits", but `reference/cli-quickstart.mdx` still states the old value. The step-4 grep looked for the feature, not for the old value → when a signal changes a value (version, limit, default, price, timeout), also `grep -rn` the docs for the old value and its variants (`1.25`, `1.25.x`) and list every hit as a page → `docs-planner/SKILL.md` step 4 (drop after 2027-02-06 if not seen again)
- **2026-12-08** (PR #353) — the reviewer found another page still stating the changed fact's old value, but called it a should-fix "outside the brief's scope", and the PR merged without it, so the docs still contradict each other → a page that still states the old value of the fact the PR changes is a page the planner missed: mark it 🔴 and send it back as `fix`, don't leave it optional → `docs-reviewer/SKILL.md` (drop after 2027-02-06 if not seen again)
- **2026-12-08** (PR #351) — the brief told the executor which colour bar to give the new and previous release blocks ("older releases are blue"), but the page doesn't colour blocks by age: red mostly marks Bugfix-only releases and green marks Features releases. The executor followed the page instead, the reviewer agreed, and the owner merged with no edits → when `pages[].what` specifies markup or styling on an existing page (colours, components, block layout), check the page's existing pattern first and cite it as evidence (e.g. "Bugfix-only blocks use `bg-red-500`, 32 of them"), or just write "match the neighbouring blocks of the same type" → `docs-planner/SKILL.md` Brief quality bar (drop after 2027-02-06 if not seen again)
