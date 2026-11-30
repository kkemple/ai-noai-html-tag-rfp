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

- **`<ai>`** — Block-level element. Contents are raw text (CommonMark Markdown), excluded from the render tree. Opt-in: content intended for agent consumption, emitted in the agent-readable view where the element was authored.
- **`<noai>`** — Block-level element. Contents render normally but are excluded from the agent-readable view. Opt-out: content withheld from agents.
- **Agent-readable view** — The deterministic Markdown from one walk of a DOM subtree by `getAgentReadableView` on `Element` or `Document`. The subtree defaults to the document. The walk skips every `<noai>` subtree and emits each `<ai>` element's `textContent` where it was authored, interleaved with the extracted remaining content.
- **Faithful representation** — Authoring guidance that `<ai>` content should not contradict the surrounding visible content. It is not a specification requirement.
