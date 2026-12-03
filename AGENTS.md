# AGENTS.md

This repository contains a standards-incubation proposal for two new HTML elements: `<ai>` and `<noai>`.

## What This Is

A proposal package for WICG, W3C TAG, WHATWG HTML, browser-vendor review, and the Agentic AI Foundation. The documents are prose — explainers, specification drafts, risk analyses, and authoring guidance — not code.

## Repository Structure

### Proposal
- `proposal/explainer.md` — TAG-shaped explainer. Canonical proposal document.
- `proposal/proposal.md` — Engineering-facing specification draft.

### Design Rationale
- `proposal/considered-alternatives.md` — Why attributes, meta directives, parallel endpoints, and other shapes don't fit.
- `proposal/use-cases.md` — Concrete scenarios across docs sites, publishers, galleries, enterprise apps, auth boundaries, forms, and accessibility.
- `proposal/faq.md` — Anticipated objections and answers.

### Safety and Accessibility
- `proposal/risks-and-mitigations.md` — Abuse vectors and mitigations.
- `proposal/authoring-guidance.md` — Non-normative authoring patterns and anti-patterns.
- `proposal/html-aam-entries.md` — Proposed accessibility API mappings.
- `proposal/security-privacy-questionnaire.md` — W3C Self-Review Questionnaire answers.

### Project
- `ROADMAP.md` — 12-month roadmap.
- `GOVERNANCE.md` — Open governance model.
- `CONTRIBUTING.md` — How to contribute.
- `SECURITY.md` — Security policy and reporting.

## How to Help

- Review for technical accuracy, standards-process correctness, and accessibility completeness.
- Flag inconsistencies across documents.
- Suggest missing use cases, risks, or FAQ entries.
- Do not modify the authorial voice or rhetorical structure without discussion.

## Key Terms

- **`<ai>`** — Metadata content, flow content, and phrasing content, as `<script>` is. Contents are raw text, authored as CommonMark, excluded from the render tree. The user agent does not parse that Markdown. Opt-in: content intended for agent consumption. The agent-readable view emits the element's dedented text where the element was authored, inside a backtick fence with the info string `ai`. An empty `<ai>` emits nothing. Inside a heading, link text, or table cell, the text is unfenced and whitespace-collapsed onto that line.
- **`<noai>`** — Flow content. Contents render normally and are excluded from the agent-readable view, together with their descendants. Opt-out: content withheld from agents. The creator chooses the scope. A root that is `<noai>` or inside `<noai>` produces the empty string.
- **Agent-readable view** — The Markdown string from `getAgentReadableView()` on `Element` or `Document`. On an element the scope is that element's subtree; on `Document` the scope is the document element. The string is defined by HTML's `innerText` rendered text collection steps, with two modifications: a `<noai>` subtree contributes nothing, and each non-empty `<ai>` element contributes its dedented text as a block where it was authored, inside one backtick fence for the view. The fence length is the greater of 3 and one more than the longest run of U+0060 GRAVE ACCENT in the descendant text content of the root, in the `href` and `alt` values of the root and its descendants, and in any `<ai>` text. The info string is `ai`. The fence is a provenance label and confers no elevated trust. Dedent runs before fencing. A baseline of Markdown markers covers headings, lists, links, `<pre>`, tables, images, and form controls. The `pre` fence length comes from that element's own block text. Other elements contribute what `innerText` would. The output depends on rendering in the same way `innerText` does, including `innerText`'s fallback when the root is not being rendered. Read Summary uses this string. A user agent may present a fenced ai block as a callout. `<ai>` and `<noai>` use `HTMLElement`. `ShadowRoot` does not have the method.
- **Faithful representation** — Authoring guidance that `<ai>` content should not contradict the surrounding visible content. It is not a specification requirement.
