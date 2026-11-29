# Governance

## Overview

The `<ai>` and `<noai>` proposal is an open standards-incubation project. It is not controlled by any single organization. Governance is designed to support the transition from a single-author proposal to a community-maintained standards effort under neutral stewardship.

## Roles

### Maintainers

Maintainers have commit access, review authority over pull requests, and responsibility for the proposal's technical direction.

**Current maintainers:**
- Kurtis Kemple (@kkemple) — project originator

Maintainer additions require nomination by an existing maintainer and consensus among existing maintainers. The project actively seeks maintainers from different organizations, standards bodies, and constituencies (browser vendors, agent vendors, publishers, accessibility experts, CMS maintainers).

### Contributors

Anyone who opens an issue, submits a pull request, provides feedback in linked standards threads, or participates in working-group discussions is a contributor. No organizational affiliation is required.

### Reviewers

Reviewers are contributors with domain expertise who are invited to provide structured review on specific documents or topic areas. Reviewer status does not carry commit access. Current review areas include:

- **Standards process** — W3C TAG, WICG, WHATWG HTML procedure and precedent.
- **Accessibility** — WCAG conformance, AT vendor behavior, HTML-AAM entries.
- **Security** — prompt-injection vectors, cloaking detection, PII exposure.
- **Agent integration** — MCP, AGENTS.md, agent-framework consumption patterns.
- **Authoring** — CMS integration, build-time tooling, editorial workflow.

## Decision-Making

### Proposal changes

Substantive changes to the specification, explainer, or risk analysis require a pull request reviewed by at least one maintainer. For changes that affect the proposal's shape (element design, parser contract, programmatic surface), the maintainer should seek input from relevant reviewers and allow a reasonable comment period (at least 7 days for shape-level changes).

### Consensus and disagreement

The project operates by rough consensus. When contributors disagree:

1. Discussion happens in the relevant issue or pull request.
2. The responsible maintainer summarizes the positions and proposes a resolution.
3. If consensus cannot be reached, the decision is escalated to the full maintainer group.
4. If maintainers disagree, the decision is documented with the reasoning for the chosen path and dissenting positions are recorded.

### Neutrality

No single organization controls the proposal's direction. If the project is accepted into the Agentic AI Foundation, AAIF governance policies take precedence over this document where they conflict. The project will adopt AAIF's Technical Charter and operate under the Linux Foundation's neutral governance framework.

## Standards-Body Relationship

This project produces a proposal package. It does not produce a specification. Specification work happens in the appropriate standards venue:

- **WICG** for incubation.
- **WHATWG HTML** for specification text.
- **W3C** for TAG review, HTML-AAM, and ARIA coordination.

Decisions made by standards bodies supersede decisions made in this repository. The project's role is to produce the strongest possible proposal and to incorporate standards feedback faithfully.

## Code of Conduct

Contributors are expected to engage respectfully and constructively. The project adopts the [Contributor Covenant Code of Conduct](./CODE_OF_CONDUCT.md). If accepted into AAIF, the foundation's Code of Conduct applies.

## Amendments

This governance document may be amended by pull request with maintainer approval. Changes to governance structure (adding roles, changing decision-making process, modifying neutrality commitments) require a 14-day comment period.
