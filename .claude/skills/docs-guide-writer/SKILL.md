---
name: docs-guide-writer
description: "Specialist writing lane for SuprSend concept and usage docs — concept pages, implementation guides, quickstarts, AI-integration guides, troubleshooting/FAQ additions and changelog entries. Used by the docs executor for any brief page whose doc_type is concept, guide, quickstart, ai_integration, faq or changelog. Focus is understanding: a fresh outline built from the reader's questions, simple language, and one real customer scenario carried through the page."
---

# Guide writer

Guides and concept pages answer "what is this, when do I use it, and how do I build it
in my product?". Here judgement matters more than completeness: what to include, in
what order, and which example makes it click. The shared rules in `suprsend-docs-writer`
apply: trace every fact to a source, edit without overwriting, plain words.

Read `references/learnings.md` first.

## Procedure

1. **Name the reader** from the brief's persona and the signal. If a customer asked
   the question in Slack or email, that customer is the reader.
2. **List their questions in order** and build the outline from them
   (`suprsend-docs-writer` → Step 2). Don't start from a template. For an update, first
   check if the current outline already has a place for the answer. If it does, use it.
   A clarification usually comes down to one or two sentences in the Note or section that
   already covers the topic. Don't build a new subsection with `<Steps>`, a persona
   scenario or code around it, even if the brief asks for one. Write the short version
   and mention the brief's larger plan under Gaps (#271).
3. **Carry one scenario through the page.** Open with why this persona needs it (one
   line), then show the setup, code and result for that same scenario.
4. **Link to reference, don't copy it.** Show only the fields the scenario uses, then
   link to the API/SDK reference for the full list. Field tables live on reference pages.
   Keep other cross-links few: when the reader only needs to see something (what the
   recipient sees, where a setting sits), put the screenshot on this page instead of
   "see X". One "read more" link to the page with the full details is enough.
   Leave API edge cases to the reference too: what only API or CLI callers hit (defaults,
   limits, null handling, what a full replace does) doesn't get a field table, Note or
   Warning here. The reference page or one FAQ answer covers it. When a change makes the
   risk an existing Warning describes go away for dashboard users, delete the Warning
   instead of rewriting it around the API case (#350, #345).
5. **Cover the routes the feature supports:** dashboard, API, SDKs, AI tools (MCP/CLI/Agent
   Skills), as Tabs or signposted sections. Only routes the sources confirm.
6. **Dashboard steps come from a flow run.** Button and menu names in `<Steps>` are the
   ones the browser clicked (`docs-ui-flows`), and every screenshot is a real capture.
   One screenshot per decision point, cropped and highlighted.
7. **Troubleshooting** only from real signals: the errors and confusions in the Slack or
   support thread that triggered the brief are the best FAQ entries you'll ever get.
8. **Changelog entries** say what the reader can now do and why it matters to them, with
   one link. No setup steps. Use the Step 1.5 competitor research for framing. Open with
   one plain sentence that says what the feature is, then, in its own paragraph, the real
   moment it is for: the most common, highest-pain one, even if that isn't the brief's
   persona (the persona still drives the page examples). Then say what's different about
   ours and state the one trade-off honestly. Date the entry with the **release** date, not today's date; ask if
   the source doesn't give it.

## Never

- Never pad a page to look complete: no generic Overview, "Benefits" list or Next steps
  cards that don't point somewhere useful.
- Never explain internals the reader doesn't need to act.
- Never mix persona worlds in one page.
- Never create a new page when the brief's content fits sections of existing pages. If a
  brief asks for a new page that looks like it belongs in existing ones, say so in the
  executor summary's Gaps instead of writing it.
