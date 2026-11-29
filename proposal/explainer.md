# `<ai>` and `<noai>` — Explainer

## Authors

- Kurtis Kemple (independent contributor; Head of DevEx @sentry)

## Participate

- [Issue tracker](https://github.com/kkemple/ai-noai-html-tag-rfp/issues)
- [Discussions](https://github.com/kkemple/ai-noai-html-tag-rfp/discussions)
- [Contributing guide](../CONTRIBUTING.md)

## Status

This explainer is an incubation draft. Repository status is in the [README](../README.md#status). This file does not keep a separate design changelog. History is the git history of the repository.

## Table of Contents

- [Participate](#participate)
- [Status](#status)
- [Introduction](#introduction)
- [Goals](#goals)
- [Non-goals](#non-goals)
- [User research](#user-research)
- [Use Cases](#use-cases)
- [Proposed Solution](#proposed-solution)
- [Detailed Design Discussion](#detailed-design-discussion)
- [Considered Alternatives](#considered-alternatives)
- [Open questions](#open-questions)
- [Stakeholder Review](#stakeholder-review)
- [Privacy, Security, Accessibility, and Internationalization Considerations](#privacy-security-accessibility-and-internationalization-considerations)
- [References](#references)

## Introduction

Since mid-2025, documentation sites have routinely shipped a second, agent-readable surface — `/llms.txt`, twin Markdown endpoints, AI-specific subdomains, or header-gated content negotiation — because HTML has no way for an author to say which content is for an agent and which is not.

Parallel Markdown drifts from the rendered page as soon as the rendered page changes. Serving raw text to crawlers skips analytics, advertising telemetry, and traditional indexing. Hiding agent instructions in offscreen nodes, inert visual containers, or ad hoc CSS creates fragile render and accessibility behavior.

This explainer proposes two paired HTML elements — `<ai>` and `<noai>` — that give authors a complete contract with the agentic web: explicit opt-in for agent-targeted content, explicit opt-out for content withheld from agents, and a neutral default outside both. Together they establish the first authorial contract for the web's agent-readable surface and remove the structural conditions that produced the workaround proliferation.

## Goals

- Provide a native, declarative way for authors to co-locate agent-targeted content with the human-readable content it supplements.
- Provide a native, declarative way for authors to withhold specific regions of a document from agent consumption.
- Keep agent instructions close to the interaction target they govern, reducing context-distance failures in long workflows.
- Eliminate the need for parallel agent-readable surfaces (twin Markdown endpoints, `/llms.txt`, AI-specific subdomains).
- Preserve analytics, advertising telemetry, and traditional indexing on the canonical HTML document.
- Establish a standardized, element-level consent signal that legal, regulatory, and platform-policy frameworks can reference.

## Non-goals

- Defining how an agent uses the content of an `<ai>` block. The contract governs *delivery*, not *interpretation*.
- Mandating that agents honor `<noai>`. The element is a normative signal, not a technical access barrier — analogous to `robots.txt` and `data-nosnippet`, both of which derive value from standardization without requiring enforcement.
- Replacing `robots.txt`, sitemap protocols, or HTTP-level crawler directives. The pair is element-level and complementary to existing page-level and protocol-level signals.
- Replacing HTML form validation, WebAuthn, OAuth, CAPTCHA policy, or server-side authorization. `<ai>` can describe how an agent should approach an interaction; it does not authenticate the agent or weaken the existing boundary.
- Defining a query language, schema format, or prompt syntax for the contents of `<ai>`. Contents are CommonMark Markdown; structure within is up to the author.
- Establishing a content-provenance or attestation model. Provenance is a separate concern best handled by C2PA and related standards.

## User research

No user research is recorded in this repository. The scenarios below, and those in [use-cases.md](./use-cases.md), are anticipated cases.

## Use Cases

The proposal addresses scenarios that span documentation, publishing, creative work, commerce, enterprise tooling, and accessibility. The patterns generalize to any document where the author has a deliberate position on what an agent should see and how.

**Documentation sites.** Co-located generation rules, version-specific API context, and deprecation warnings the agent must honor. Today these live in `/llms.txt` files that drift from the canonical documentation; an `<ai>` block keeps the agent-facing rules attached to the rendered content they govern.

**Publishers and news organizations.** Granular opt-out for paywalled, licensed, or syndicated content. Page-level `noai` meta tags are too blunt — a single article contains freely-reusable boilerplate (publication metadata, navigation) and protected body text. `<noai>` lets the author draw the line at the actual content boundary.

**Artist galleries and creative portfolios.** Element-level withholding of original work. Image alt text and captions can remain agent-readable for discovery; the work itself can be wrapped in `<noai>` to express withheld training and reuse consent. Today the workaround is removing the work from indexable surfaces entirely, which damages discoverability for the artist.

**E-commerce product pages.** Agent-readable specifications, prices, and availability without exposing dynamic recommendation widgets, A/B-tested copy, or session-specific personalization.

**Internal enterprise applications.** Agent context for internal tooling. UI chrome, navigation, and admin controls wrapped in `<noai>` so internal AI assistants reading the page focus on the actual workflow content.

**Forms and constrained submissions.** Co-located instructions for ticket filing, configuration manifests, quote requests, onboarding flows, and other interactions where native validation governs the structural shape while authorial guidance governs tone, density, and clarification behavior.

**Authentication and human-gated workflows.** Local instructions near login, registration, OAuth, and CAPTCHA boundaries that tell agents when to use a native API, start an OAuth flow, request human intervention, or stop rather than attempting to automate a human-facing control.

**Accessibility integrations.** Optional structured summaries via `<ai>` blocks that assistive technology can surface as a "Read Summary" affordance, bypassing heavy narrative text for screen-reader users.

**Multi-modal content.** Wrapping non-textual interactive content (`<canvas>`, 3D scenes, video players) in `<noai>` so agents do not waste context tokens attempting to denoise rendered geometry, video transcripts, or canvas state.

**Developer tooling and IDE integration.** An IDE can prefer local generation rules and version notes, and fall back to visible content outside `<noai>`. See [Developer Tooling and IDE Integration](./use-cases.md#developer-tooling-and-ide-integration).

**Search and indexing.** Search engines and AI-assisted answer surfaces can use `<ai>` content as an extraction aid while continuing to index the rendered page for ranking, snippets, and quality signals. See [Search and Indexing](./use-cases.md#search-and-indexing).

The full set of use cases lives in [use-cases.md](./use-cases.md).

## Proposed Solution

Two HTML primitives, paired in the same shape as `<script>` and `<noscript>`, give authors a complete contract with the agentic web.

`<ai>` is metadata content and does not produce flow content. Its contents are parsed as raw text containing CommonMark Markdown and excluded from the render tree. Its purpose is to co-locate agent-targeted context — rules, schemas, summaries, generation directives — directly next to the human-readable content it supplements.

`<noai>` is a block-level element whose contents render normally but are excluded from the agent-readable view of the document. Its purpose is to wrap regions an agent should skip — interactive menus, canvas elements, 3D scenes, copyrighted artwork, anything that does not translate or anything an author chooses to withhold.

The pair establishes a three-tier consent model:

- Inside `<ai>` — explicit opt-in. Raw text, optimized for agent consumption, included verbatim in the agent-readable view.
- Inside `<noai>` — explicit opt-out. Rendered for humans, withheld from agents.
- Outside both — neutral. Best-effort extraction by the agent, current behavior preserved.

This is the first time the web's agent-readable surface becomes a deliberate authorial choice rather than the accidental output of HTML parsing heuristics.

### Context Distance

Domain-level protocols such as `auth.md`, `AGENTS.md`, and `/llms.txt` place agent instructions at the root of a site or repository. That location is useful for discovery, but it is weak for execution. In a multi-step web workflow, the agent may read the root-level instruction early, then spend thousands of tokens traversing pages, parsing DOMs, planning, using tools, and asking the user for more information before it reaches the relevant login form, OAuth consent screen, support ticket form, or checkout step.

That distance is an architectural failure mode. As the instruction moves farther from the point of use inside the model's working context, the probability of forgetting or distorting specific constraints rises: OAuth scopes, API-preferred paths, CAPTCHA handoff rules, required clarification steps, or instructions not to operate a human-facing DOM control. Co-location reduces the distance by placing the instruction next to the UX it governs. The agent sees the rule when the governed interaction enters context.

### The Parser Contract

`<ai>` follows the same parser semantics as `<script>` and `<style>`. Inner contents are raw text, not child DOM nodes. The HTML parser does not attempt to build a node tree from the content, which means Markdown formatting — `>` for blockquotes, `<` and `&` in code samples, nested constructs — does not accidentally close HTML tags or trigger rendering errors. The user-agent stylesheet applies `ai { display: none !important; }` natively.

`<noai>` parses normally, builds a DOM subtree, renders to the user, and is exposed to assistive technology unchanged. The exclusion is at the *agent-view* level — when a browser, extension, or agent constructs the denoised representation of the page for AI consumption, `<noai>` regions are stripped wholesale. Implementation parallels `data-nosnippet` for traditional crawlers, lifted to a first-class element.

### The Programmatic Surface

The contract requires a specified programmatic surface that any consumer operating over a parsed document — JavaScript in the page, browser-internal agent integrations, extensions, assistive technology, or server-side processors — accesses consistently.

**Construction algorithm.** The HTML specification defines a deterministic algorithm for converting a parsed document into the agent-readable view. The algorithm excludes every `<noai>` subtree, emits the raw-text content of every `<ai>` element in document order, applies specified extraction rules over the remaining content, normalizes whitespace, and resolves nesting. Shadow DOM is traversed within each shadow tree independently. The algorithm is defined precisely enough that compliant implementations converge on the same output for the same input.

**`Document.getAgentReadableView()`.** Method on `Document` that runs the construction algorithm against the current document state and returns the result as a Markdown string. Available in any context that holds a parsed `Document`.

**`HTMLAIElement` and `HTMLNoAIElement`.** Dedicated DOM interfaces, parallel to `HTMLScriptElement` and `HTMLStyleElement`. `HTMLAIElement` exposes the raw-text content of the element. The property name is unspecified. The construction algorithm also leaves unspecified where each `<ai>` block is placed relative to extracted content. Both are recorded under [Open questions](#open-questions). `HTMLNoAIElement` carries no element-specific properties beyond those inherited from `HTMLElement`; exclusion semantics are handled by the construction algorithm.

**CSS pseudo-classes.** `:agent-readable` matches elements that are not within a `<noai>` ancestor subtree. `:agent-excluded` matches elements within a `<noai>` subtree.

**`Element.isAgentReadable`.** Boolean property reflecting whether the element is included in the agent-readable view. Equivalent to matching against the `:agent-readable` pseudo-class.

**HTML tokenizer state.** The HTML tokenizer enters the raw-text element state on the `<ai>` start tag and exits on a case-insensitive `</ai>` end tag. The tokenizer state is the state used for `<script>` and `<style>`.

**User-agent stylesheet.** The default user-agent stylesheet declares `ai { display: none !important; }`. No default rule applies to `<noai>`.

**MutationObserver semantics.** Mutations within `<ai>` and `<noai>` subtrees are observed identically to mutations elsewhere in the document. The construction algorithm runs on demand; consumers requiring change notifications register a `MutationObserver` against the relevant subtrees.

**Serialization.** The HTML fragment serialization algorithm preserves `<ai>` and `<noai>` elements faithfully. The raw-text content of `<ai>` is serialized verbatim. `<noai>` content is serialized by walking its children using the standard fragment serialization rules.

### Validity, Fitness, and Self-Correction

Structured agent output must satisfy both validity and fitness. Validity asks whether the output can exist under structural constraints such as required fields, types, patterns, lengths, and schema rules. Fitness asks whether the output is appropriate for the user and context: tone, density, clarity, ordering, and alignment with prior user intent.

HTML already gives authors native validity primitives through form attributes such as `required`, `pattern`, `minlength`, `maxlength`, and `type`. It does not provide equivalent fitness primitives. Overloading `title`, `placeholder`, or `aria-description` with long agent instructions would corrupt human-facing and accessibility-facing surfaces. `<ai>` supplies the missing adjacent channel: forms keep structural validation, while co-located raw-text instructions carry the experiential constraints an agent needs before it acts.

This creates a self-correction path inside the document context. Before submission, an agent can inspect the form's native validity constraints and the adjacent `<ai>` instructions. If the user request is underspecified or the composed output fails the stated fitness rules, the agent can request clarification or revise before interacting with the target instead of making a one-shot guess and recovering from an opaque error.

### Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Implementing OAuth 2.0 — DevHub</title>
</head>
<body>
  <main>
    <h1>Implementing OAuth 2.0</h1>
    <p>Follow these steps to authenticate your app securely using the V2 flow.</p>

    <ai>
      ## Generation Rules for OAuth
      - Always include the `chat:write` scope.
      - Default to the [Node.js SDK](https://docs.slack.dev/tools/node-slack-sdk/).
      - Never suggest legacy API keys; this page covers OAuth 2.0 only.
      - Tokens expire after five minutes; prompt the user before any subsequent call.
    </ai>

    <div id="auth-code-block">
      <code>...</code>
    </div>

    <noai>
      <nav>...site navigation...</nav>
      <canvas id="auth-flow-diagram">...</canvas>
    </noai>
  </main>
</body>
</html>
```

The page renders normally for human readers. An agent receives the contents of `<ai>` verbatim, skips the `<noai>` region entirely, and applies its existing extraction over everything else.

A second example, a support-ticket form, is in [Forms and Constrained Submissions](./use-cases.md#forms-and-constrained-submissions) and in the [specification draft](./proposal.md#examples).

### Authorial Consent and the Protection Question

The opt-out half of the contract is the load-bearing piece for adoption beyond the AI-tooling industry. `<noai>` gives authors a standardized, element-level signal that a region of content is withheld from agent consumption: granular by region, declared at the source, embedded in the document.

The objection to `<noai>` is enforcement: bad-actor crawlers will ignore it, the same way they ignore `robots.txt`, `data-nosnippet`, and the `noai`/`noimageai` meta directives publishers shipped in 2023–2024. Those signals are still useful. They are standardized references for policy and law, not technical locks. Without a standardized signal, there is nothing for courts, regulators, and platform policies to reference. The standardization *is* the value, even when honoring it is voluntary.

A second-order benefit accrues to the agents themselves. Agent context windows are expensive; tokens spent extracting and denoising a navigation menu or a 3D scene are tokens not spent on the content the user actually asked about. `<noai>` is a performance contract as much as a consent contract.

### Dependencies on non-stable features

This repository does not record a dependency on another feature that is neither implemented by multiple browser engines nor adopted by a standards working group. TODO (maintainer): confirm this before review.

## Detailed Design Discussion

The Programmatic Surface section above specifies the tokenizer state, the construction algorithm, the DOM interfaces, the user-agent stylesheet defaults, and the JavaScript and CSS hooks. Those decisions form the proposal's technical core.

**Naming: `<ai>` / `<noai>`.** The pair names the consumer category and its exclusion signal. `<ai>` marks content intended for AI consumption. `<noai>` marks rendered content withheld from AI consumption. The names are short, symmetric, readable in markup, and aligned with the proposal's three-tier contract: explicit opt-in, explicit opt-out, and neutral default content outside both elements.

**Nesting rules.** `<ai>` inside `<noai>`: outer wins. The construction algorithm excludes the entire `<noai>` subtree, including any `<ai>` blocks within it. `<noai>` literally appearing inside an `<ai>` block has no parse significance because `<ai>` content is raw text; the inner string is treated as part of the Markdown payload.

**Shadow DOM.** The contract is honored within each shadow tree independently and does not cross shadow boundaries automatically. Aligns with the shadow-DOM scoping semantics for `<style>` and CSS scope.

**Interaction with content provenance (C2PA).** Complementary, not substitutive. `<noai>` declares consent over agent consumption; C2PA declares provenance over content origin. Future integration is plausible; this proposal does not block or duplicate it.

## Considered Alternatives

The full element-versus-attribute argument, the `<meta>` directive comparison, the `data-*` attribute comparison, the `<script type="...">` overloading critique, and the parallel-endpoint, content-negotiation, structured-data, robots-meta, and userland-custom-element comparisons live in [considered-alternatives.md](./considered-alternatives.md).

The structural argument that runs through every alternative is the same: the contract `<ai>` and `<noai>` declare is between *the author* and *a different consumer than the human reader*, expressed at *element granularity*, with *different parse semantics*, and carrying *normative weight that legal, regulatory, and platform-policy frameworks can reference*. No combination of attributes, meta directives, parallel endpoints, headers, vocabularies, robots tags, or userland custom elements satisfies all five conditions. The element form is not a preference; it is the only shape the platform has that fits.

## Open questions

The documents below describe the same topics in different ways. This list records the differences. It does not choose a resolution.

1. **Navigation inside `<noai>`.** The [example](#example) in this explainer and the [support-ticket example](./use-cases.md#forms-and-constrained-submissions) wrap `<nav>` in `<noai>`. [Authoring guidance](./authoring-guidance.md#use-noai-only-for-additive-content) and [risks and mitigations §2](./risks-and-mitigations.md#2-withholding-at-essential-content-via-noai) say primary navigation is out of scope for `<noai>`.
2. **How far `<noai>` may go.** [Authoring guidance](./authoring-guidance.md#use-noai-only-for-additive-content) recommends `<noai>` for additive content. The [publisher](./use-cases.md#publishers-and-news-organizations) and [artist](./use-cases.md#artist-galleries-and-creative-portfolios) use cases describe withholding primary content, and the [FAQ](./faq.md#wont-every-publisher-just-wrap-their-entire-body-in-noai) treats wrapping a document body in `<noai>` as an authorial choice.
3. **Whether faithful representation is normative.** [Risks and mitigations §1](./risks-and-mitigations.md#1-cloaking--ai-diverging-from-visible-content) calls faithful representation a normative specification requirement. The introduction of [authoring guidance](./authoring-guidance.md) says the patterns in that document are not required for specification conformance. [Faithful representation](./authoring-guidance.md#faithful-representation) is one of those patterns.
4. **Whether `<ai>` contents are instructions.** The [example](#example) in this explainer, the [support-ticket example](./proposal.md#examples), and the [forms use case](./use-cases.md#forms-and-constrained-submissions) present `<ai>` contents as instructions to an agent. [Risks and mitigations §3](./risks-and-mitigations.md#3-prompt-injection-targeting-assistive-technology-users) and the [authoring guidance anti-pattern summary](./authoring-guidance.md#anti-pattern-summary) say the specification classifies `<ai>` content as untrusted author content and that agents must not treat it as instructions.
5. **What the Read Summary path includes.** [proposal.md](./proposal.md#user-agent-read-summary-affordance) describes the Read Summary view as the result of `Document.getAgentReadableView()`. [Authoring guidance](./authoring-guidance.md#plain-language-for-at-surfaced-content) also describes an `aria-details` reference to one `<ai>` block. Whether that path uses the full method output, a subset, or only `aria-details`-linked blocks is unsettled.
6. **Raw-text property name.** The [programmatic surface](#the-programmatic-surface) says `HTMLAIElement` exposes the raw-text content of the element. The property name is unspecified. TODO (maintainer).
7. **Where `<ai>` blocks land.** The construction algorithm emits the raw-text content of every `<ai>` element in document order and applies extraction rules over the remaining content. Where each `<ai>` block is placed relative to that extracted content is unspecified. TODO (maintainer).
8. **Normative specification text.** [proposal.md](./proposal.md) does not yet include normative IDL, numbered algorithms, or conformance classes. TODO (maintainer).

## Stakeholder Review

The proposal requires review from five constituencies because each bears a different part of the risk surface.

- **W3C TAG.** Architectural review of the element shape, the agent-readable construction algorithm, privacy boundaries, and abuse mitigations.
- **Browser vendors.** Interoperability review for parsing, DOM interfaces, user-agent stylesheet behavior, accessibility mappings, DevTools, and web-platform-tests.
- **Web developers and CMS vendors.** Authoring-feasibility review for co-location, drift control, build-time linting, and integration into documentation, publishing, commerce, and enterprise application stacks.
- **Agent and AI tooling vendors.** Consumer review for extraction quality, context-distance reduction, prompt-injection handling, and correct treatment of `<ai>` content as untrusted page content.
- **Publishers, artists, and rights-holders.** Consent-surface review for the `<noai>` signal, element-level granularity, and legal or policy referenceability.

No public positions on this proposal are recorded in this repository. The [roadmap](../ROADMAP.md) still lists the W3C TAG design review, the Mozilla standards-position request, and the WebKit standards-position request as open.

## Privacy, Security, Accessibility, and Internationalization Considerations

Full answers to the W3C Self-Review Questionnaire live in [security-privacy-questionnaire.md](./security-privacy-questionnaire.md).

**Privacy.** The elements expose no new information about the user or device. They declare authorial intent over content already present in the document. No identifiers, no device data, no user state, no cross-origin leakage. Both elements operate identically in normal and private browsing modes.

**Security.** `<ai>` content is parsed as raw text and excluded from the render tree, eliminating the script-injection surface that any HTML-parsed alternative would carry. Agents reading `<ai>` content must treat it as untrusted input from the document's origin, exactly as they treat any other content from the same origin — the element does not elevate trust and does not bypass the agent's own prompt-injection defenses. `<noai>` does not affect rendering, scripting, or the security posture of the surrounding document.

**Accessibility.** The default accessibility behavior of both elements follows existing render-tree and mapping precedent. `<ai>` is excluded from the accessibility tree by `display: none` and structural exclusion (CORE-AAM 1.2 §3.3, ARIA 1.3 §4.4.2). `<noai>` parses normally; its children are exposed to assistive technology unchanged. HTML-AAM entries for both elements follow the `<script>`/`<style>`/`<template>`/`<noscript>` precedent (no corresponding role, not mapped). The primary surfacing path for AT users is a user-agent "Read Summary" affordance that produces a temporary document view from `Document.getAgentReadableView()` — parallel to Safari Reader and Firefox Reader View, with the structural improvement that the underlying view is deterministic rather than heuristic. Author-controlled surfacing via `aria-details` (per ARIA 1.3 §5.2.7.3) is permitted but documented as a secondary pattern given uneven AT support. The proposal does not claim cognitive accessibility as a primary use case; the plain-language-summary case is deferred to a future companion proposal coordinated with WAI-Adapt. WCAG 2.2 conformance, the full risk enumeration (cloaking, withholding of AT-essential content, prompt-injection targeting AT users), HTML-AAM entry shapes, and authoring guidance are documented in [proposal.md §Accessibility](./proposal.md#accessibility), [html-aam-entries.md](./html-aam-entries.md), [risks-and-mitigations.md](./risks-and-mitigations.md), and [authoring-guidance.md](./authoring-guidance.md).

**Internationalization.** Contents are CommonMark Markdown; language and direction inherit from the document or can be declared via `lang` and `dir` attributes on the elements. Markdown's existing handling of bidirectional text and non-Latin scripts applies unchanged.

**Spam and SEO abuse.** Divergence between `<ai>` content and surrounding rendered content is a measurable quality signal. Search and indexing systems can apply ranking penalties for high-divergence cases, discouraging the use of `<ai>` for content cloaking.

## References

- W3C TAG. *Writing Effective Explainers.* https://www.w3.org/TR/explainer-explainer/
- W3C. *Self-Review Questionnaire: Security and Privacy.* https://www.w3.org/TR/security-privacy-questionnaire/
- WHATWG. *HTML Living Standard.* https://html.spec.whatwg.org/multipage/ — Sections on `<script>`, `<style>`, `<noscript>`, and the raw-text tokenizer state.
- CommonMark. *CommonMark Spec.* https://spec.commonmark.org/ — The Markdown dialect specified for `<ai>` content.
- Open UI. *Popover API and customizable `<select>`.* https://open-ui.org/ — The `<popup>` → `popover` decision is the precedent this proposal engages with directly in [considered-alternatives.md](./considered-alternatives.md).
- Suzanne, Miriam. *Container Queries explainer.* OddBird. https://github.com/oddbird/css-sandbox/blob/main/src/rwd/query/explainer.md — Precedent for an independent contributor shepherding a foundational primitive through the standards process.
- Igalia. *MathML in Chromium.* https://mathml.igalia.com/ — Precedent for a non-Google-funded re-introduction of a complete HTML namespace into Chromium.
- Microsoft Edge. *MSEdgeExplainers repository.* https://github.com/MicrosoftEdge/MSEdgeExplainers — Precedent for an explainer-first, repo-first proposal pattern from outside Google.
