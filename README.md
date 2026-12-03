# `<ai>` and `<noai>` — Native HTML Primitives for the Agentic Web

A proposal for two paired HTML elements that give authors a complete contract with the agentic web: `<ai>` for explicit opt-in (agent-targeted content: raw text, authored as CommonMark, excluded from the render tree; the user agent does not parse that Markdown) and `<noai>` for explicit opt-out (rendered for humans, withheld from agents). Together they establish a three-tier consent model — opt-in, opt-out, neutral — and remove the need for parallel agent-readable surfaces (`/llms.txt`, twin Markdown endpoints, CSS hiding workarounds) that have proliferated in the absence of a native primitive.

## How to engage

1. Read the [explainer](./proposal/explainer.md) — it is the canonical proposal document.
2. Open an [issue](https://github.com/kkemple/ai-noai-html-tag-rfp/issues/new/choose) for objections, use cases, or specification issues.
3. Use [Discussions](https://github.com/kkemple/ai-noai-html-tag-rfp/discussions) for open questions.

## The Problem

Every documentation site, publisher, and enterprise application is now routing around the same missing primitive: the web has no native way for an author to declare which content is meant for an agent to read and which is not. The workarounds — `/llms.txt`, twin Markdown endpoints, AI-specific subdomains, CSS hiding, `data-*` attribute conventions — all fail by drift, by context distance, by accessibility corruption, or by absence of element-level consent.

`<ai>` and `<noai>` move the agent-readable contract into the canonical HTML source, next to the content or interaction it governs. The agent-readable view emits each `<ai>` block at that same point, inside an ai fence, interleaved with the extracted content, so a rule stays next to the content it governs in the text an agent reads. The fence is a provenance label. It marks author-to-agent text and confers no elevated trust. That adjacency is what `/llms.txt` and `auth.md` lose to drift and distance. One document, one source of truth, two consumers served.

## Documents

### Proposal

- [explainer.md](./proposal/explainer.md) — TAG-shaped explainer. Canonical proposal document.
- [proposal.md](./proposal/proposal.md) — Engineering-facing specification draft, including the IDL, the construction algorithm, and the conformance classes.

### Design Rationale

- [considered-alternatives.md](./proposal/considered-alternatives.md) — Element-vs-attribute, `<meta>` directives, `data-*`, `<script type="...">`, parallel endpoints, root-level protocols, and other ways to mark `<ai>` text in the view. Why none of the alternatives close the gap.
- [use-cases.md](./proposal/use-cases.md) — Concrete scenarios across docs sites, publishers, galleries, enterprise apps, authentication boundaries, constrained forms, and accessibility integrations.
- [faq.md](./proposal/faq.md) — Anticipated objections and answers.

### Safety and Accessibility

- [risks-and-mitigations.md](./proposal/risks-and-mitigations.md) — Abuse vectors with severity ratings and mitigations: cloaking, withholding of AT-essential content, prompt-injection targeting AT users, ARIA-interaction edge cases, UA-stylesheet failure modes, fingerprint-differential content, PII / regulatory exposure.
- [authoring-guidance.md](./proposal/authoring-guidance.md) — Non-normative authoring patterns and anti-patterns.
- [html-aam-entries.md](./proposal/html-aam-entries.md) — Proposed HTML Accessibility API Mappings entries for `<ai>` and `<noai>`, plus cross-specification coordination requirements.
- [security-privacy-questionnaire.md](./proposal/security-privacy-questionnaire.md) — Answers to the W3C Self-Review Questionnaire.

### Project

- [ROADMAP.md](./ROADMAP.md) — 12-month roadmap: standards foundation, specification and prototyping, implementation and evidence, adoption and iteration.
- [filings/README.md](./filings/README.md) — Draft text for the WICG proposal and the W3C TAG design review, and the URLs to file them at.
- [GOVERNANCE.md](./GOVERNANCE.md) — Open governance model, roles, decision-making, and neutrality commitments.
- [CONTRIBUTING.md](./CONTRIBUTING.md) — How to contribute.
- [SECURITY.md](./SECURITY.md) — Security policy and reporting.

## Relationship to Agentic Infrastructure

This proposal is complementary to existing agentic-ecosystem projects:

- **AGENTS.md** provides site-level agent orientation. `<ai>` and `<noai>` provide element-level agent contracts within individual pages, and the agent-readable view keeps each `<ai>` block next to the content it governs. The two operate at different granularities and reinforce each other.
- **MCP** defines tool interfaces for agent capabilities. `<ai>` defines the content contract between the web document and the agent. MCP tools that read web pages benefit directly from a standardized agent-readable view.
- **Agent frameworks** consume web content through scraping and heuristic extraction. A native agent-readable surface reduces extraction error, context waste, and drift for every agent that reads the web.

The proposal does not compete with any existing project. It fills the gap between site-level protocols and page-level content that no current standard addresses.

## Status

Standards-incubation proposal package for WICG, W3C TAG, WHATWG HTML, browser-vendor standards-position review, and implementation prototyping.

## Author

Kurtis Kemple. Independent contributor. Head of DevEx @sentry.

## License

[CC BY 4.0](./LICENSE)

## Feedback

Use repository issues for technical feedback, standards-position discussion, concrete specification issues, and authoring examples. Open-ended questions go to [Discussions](https://github.com/kkemple/ai-noai-html-tag-rfp/discussions). See [CONTRIBUTING.md](./CONTRIBUTING.md) for details.
