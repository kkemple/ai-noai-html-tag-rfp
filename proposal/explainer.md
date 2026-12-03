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
- [Stakeholder Review](#stakeholder-review)
- [Privacy, Security, Accessibility, and Internationalization Considerations](#privacy-security-accessibility-and-internationalization-considerations)
- [References](#references)

## Introduction

Since mid-2025, documentation sites have routinely shipped a second, agent-readable surface — `/llms.txt`, twin Markdown endpoints, AI-specific subdomains, or header-gated content negotiation — because HTML has no way for an author to say which content is for an agent and which is not.

Parallel Markdown drifts from the rendered page as soon as the rendered page changes. Root-level files such as `/llms.txt` and `auth.md` sit far from the content or interaction they govern. Serving raw text to crawlers skips analytics, advertising telemetry, and traditional indexing. Hiding agent instructions in offscreen nodes, inert visual containers, or ad hoc CSS creates fragile render and accessibility behavior.

This explainer proposes two paired HTML elements — `<ai>` and `<noai>` — that give authors a complete contract with the agentic web: explicit opt-in for agent-targeted content, explicit opt-out for content withheld from agents, and a neutral default outside both. Together they establish the first authorial contract for the web's agent-readable surface and remove the structural conditions that produced the workaround proliferation.

## Goals

- Provide a native, declarative way for authors to co-locate agent-targeted content with the human-readable content it supplements.
- Provide a native, declarative way for authors to withhold specific regions of a document from agent consumption.
- Keep agent instructions close to the interaction target they govern, in the source and in the agent-readable view, reducing context-distance failures in long workflows.
- Eliminate the need for parallel agent-readable surfaces (twin Markdown endpoints, `/llms.txt`, AI-specific subdomains).
- Preserve analytics, advertising telemetry, and traditional indexing on the canonical HTML document.
- Establish a standardized, element-level consent signal that legal, regulatory, and platform-policy frameworks can reference.

## Non-goals

- Defining how an agent uses the content of an `<ai>` block. The contract governs *delivery*, not *interpretation*.
- Mandating that agents honor `<noai>`. The element is a normative signal, not a technical access barrier — analogous to `robots.txt` and `data-nosnippet`, both of which derive value from standardization without requiring enforcement.
- Replacing `robots.txt`, sitemap protocols, or HTTP-level crawler directives. The pair is element-level and complementary to existing page-level and protocol-level signals.
- Replacing HTML form validation, WebAuthn, OAuth, CAPTCHA policy, or server-side authorization. `<ai>` can describe how an agent should approach an interaction; it does not authenticate the agent or weaken the existing boundary.
- Defining a query language, schema format, or prompt syntax for the contents of `<ai>`. Authors write the contents as CommonMark; structure within is up to the author. The user agent does not parse that Markdown.
- Establishing a content-provenance or attestation model. The ai fence labels author-to-agent text in the agent-readable view and confers no elevated trust. Provenance and attestation are a separate concern best handled by C2PA and related standards.

## User research

No user research is recorded in this repository. The scenarios below, and those in [use-cases.md](./use-cases.md), are anticipated cases.

## Use Cases

The proposal addresses scenarios that span documentation, publishing, creative work, commerce, enterprise tooling, and accessibility. The patterns generalize to any document where the author has a deliberate position on what an agent should see and how.

**Documentation sites.** Co-located generation rules, version-specific API context, and deprecation warnings the agent must honor. Today these live in `/llms.txt` files that drift from the canonical documentation. An `<ai>` block keeps the agent-facing rules attached to the rendered content they govern, and the agent-readable view emits those rules at that point.

**Publishers and news organizations.** Granular opt-out for paywalled, licensed, or syndicated content. Page-level `noai` meta tags are too blunt — a single article contains freely-reusable boilerplate (publication metadata, navigation) and protected body text. `<noai>` lets the author draw the line at the actual content boundary.

**Artist galleries and creative portfolios.** Element-level withholding of original work. Image alt text and captions can remain agent-readable for discovery; the work itself can be wrapped in `<noai>` to express withheld training and reuse consent. Today the workaround is removing the work from indexable surfaces entirely, which damages discoverability for the artist.

**E-commerce product pages.** Agent-readable specifications, prices, and availability without exposing dynamic recommendation widgets, A/B-tested copy, or session-specific personalization.

**Internal enterprise applications.** Agent context for internal tooling. UI chrome and admin controls wrapped in `<noai>` so internal AI assistants reading the page focus on the actual workflow content.

**Forms and constrained submissions.** Co-located instructions for ticket filing, configuration manifests, quote requests, onboarding flows, and other interactions where native validation governs the structural shape while authorial guidance governs tone, density, and clarification behavior.

**Authentication and human-gated workflows.** Local instructions near login, registration, OAuth, and CAPTCHA boundaries that tell agents when to use a native API, start an OAuth flow, request human intervention, or stop rather than attempting to automate a human-facing control.

**Accessibility integrations.** Optional structured summaries via `<ai>` blocks that assistive technology can surface as a "Read Summary" affordance, bypassing heavy narrative text for screen-reader users.

**Multi-modal content.** Wrapping non-textual interactive content (`<canvas>`, 3D scenes, video players) in `<noai>` so agents do not waste context tokens attempting to denoise rendered geometry, video transcripts, or canvas state.

**Developer tooling and IDE integration.** An IDE can prefer local generation rules and version notes, and fall back to visible content outside `<noai>`. See [Developer Tooling and IDE Integration](./use-cases.md#developer-tooling-and-ide-integration).

**Search and indexing.** Search engines and AI-assisted answer surfaces can use `<ai>` content as an extraction aid while continuing to index the rendered page for ranking, snippets, and quality signals. See [Search and Indexing](./use-cases.md#search-and-indexing).

The full set of use cases lives in [use-cases.md](./use-cases.md).

## Proposed Solution

Two HTML primitives, paired in the same shape as `<script>` and `<noscript>`, give authors a complete contract with the agentic web.

`<ai>` is metadata content, flow content, and phrasing content, as `<script>` is. Its contents are raw text, authored as CommonMark, and excluded from the render tree. The user agent does not parse that Markdown. Its purpose is to co-locate agent-targeted context — rules, schemas, summaries, generation directives — directly next to the human-readable content it supplements. The agent-readable view emits that context at the same point, inside an ai fence.

`<noai>` is flow content. Its contents render normally and are excluded from the agent-readable view of the document, together with their descendants. It restricts whatever the creator places inside it. That can be canvas elements, 3D scenes, copyrighted artwork, anything that does not translate, or any other region the creator chooses to withhold, including primary content.

The pair establishes a three-tier consent model:

- Inside `<ai>` — explicit opt-in. Raw text, optimized for agent consumption, emitted where the element was authored after dedent: leading and trailing blank lines and the common leading whitespace are removed, and the remaining text is placed inside an ai fence whose info string is `ai`. An empty result after dedent emits nothing. Inside a heading, link text, or table cell, the remaining text is unfenced and whitespace-collapsed onto that line.
- Inside `<noai>` — explicit opt-out. Rendered for humans, withheld from agents. If the root of the view is a `<noai>` element or sits inside one, the view is the empty string.
- Outside both — neutral. Included by the agent-readable view algorithm the same way `innerText` includes it, with the baseline Markdown markers.

This is the first time the web's agent-readable surface becomes a deliberate authorial choice rather than the accidental output of HTML parsing heuristics.

### Context Distance

Domain-level protocols such as `auth.md`, `AGENTS.md`, and `/llms.txt` place agent instructions at the root of a site or repository. That location is useful for discovery, but it is weak for execution. In a multi-step web workflow, the agent may read the root-level instruction early, then spend thousands of tokens traversing pages, parsing DOMs, planning, using tools, and asking the user for more information before it reaches the relevant login form, OAuth consent screen, support ticket form, or checkout step.

That distance is an architectural failure mode. As the instruction moves farther from the point of use inside the model's working context, the probability of forgetting or distorting specific constraints rises: OAuth scopes, API-preferred paths, CAPTCHA handoff rules, required clarification steps, or instructions not to operate a human-facing DOM control. Co-location reduces the distance by placing the instruction next to the UX it governs. The agent-readable view emits that `<ai>` block where the author wrote it, inside an ai fence, interleaved with the extracted content around it. The rule and the boundary stay adjacent in the text the agent reads.

### The Parser Contract

`<ai>` is tokenized in the RAWTEXT state used for `<style>`. Inner contents are raw text, not child DOM nodes. The HTML parser does not attempt to build a node tree from the content, which means Markdown formatting — `>` for blockquotes, `<` and `&` in code samples, nested constructs — does not accidentally close HTML tags or trigger rendering errors. The user-agent stylesheet applies `ai { display: none !important; }` natively.

`<noai>` parses normally, builds a DOM subtree, renders to the user, and is exposed to assistive technology unchanged. The exclusion is at the *agent-view* level — when a browser, extension, or agent constructs the denoised representation of the page for AI consumption, `<noai>` regions are stripped wholesale. Implementation parallels `data-nosnippet` for traditional crawlers, lifted to a first-class element.

### The Programmatic Surface

The contract requires a specified programmatic surface that any consumer operating over a parsed document — JavaScript in the page, browser-internal agent integrations, extensions, assistive technology, or server-side processors — accesses consistently.

**Construction algorithm.** `getAgentReadableView()` does one walk of a subtree and returns Markdown. On an element the subtree is that element, as with `querySelectorAll` and `innerHTML`. On `Document` the subtree is the document element. The walk is HTML's rendered text collection steps — the `innerText` getter — with two modifications: a `<noai>` element and its descendants contribute nothing, and each non-empty `<ai>` element contributes its dedented text where it was authored, held as unfenced text until the walk finishes, which is the exception for `<ai>`'s own `display: none`. An empty `<ai>` element contributes nothing. An `<ai>` element inside a heading, link text, or table cell contributes that text unfenced, and the line collapses its whitespace. Nodes `innerText` skips are skipped the same way. After the walk, the ai fence length is the greater of 3 and one more than the longest backtick run in the emitted view. Each block-level `<ai>` contribution is then wrapped in a backtick fence of that length whose info string is `ai`. A root that is `<noai>` or inside `<noai>` returns the empty string. A root that is not being rendered, including a disconnected element, and a non-CSS user agent, follow `innerText`'s fallback and use that same length. The method returns a string and does not throw. The fence is longer than every backtick run in the emitted view, so the view contains an ai fence only where the algorithm writes one, and the algorithm does not escape the emitted text. A closed baseline of Markdown markers covers headings, lists, links, `<pre>`, tables, images, and form controls. A `pre` fence is part of the emitted view, so the ai fence is longer than any `pre` fence. Every other element contributes what `innerText` would. The output is the string that algorithm defines, the same as `innerText`. The numbered steps, the marker table, the IDL, and the conformance classes are in the [specification draft](./proposal.md#the-programmatic-surface).

**`getAgentReadableView`.** A method on `Element` and `Document`. It returns that Markdown string and does not throw. Each `<ai>` block appears where the author wrote it, inside an ai fence, among the rest of the view. Invoking the method or Read Summary fires no events, does not change `isAgentReadable` or the `:agent-readable` and `:agent-excluded` pseudo-classes, and is not exposed to script as a signal that an agent, a user, or assistive technology requested the view. Read Summary uses the same string for the subtree it targets. A user agent may present a fenced ai block in that string as a callout. Read Summary is not offered only to assistive technology users in a way the page can detect. The temporary view it places in the accessibility tree does not add nodes to the DOM and is not observable by script. `ShadowRoot` does not have the method.

**Element interfaces.** `<ai>` and `<noai>` use `HTMLElement`, as `<section>`, `<nav>`, and `<noscript>` do. There is no `HTMLAIElement`. `<ai>` exposes no element-specific attributes or behavior. Its raw text is `textContent`. The walk emits the dedented form of that text at the element's position, inside the ai fence. Callers find `<ai>` elements with existing selectors, such as `querySelectorAll('ai')`.

**CSS pseudo-classes.** `:agent-readable` matches an element that is not a `<noai>` element and has no `<noai>` ancestor. `:agent-excluded` matches a `<noai>` element and any element with a `<noai>` ancestor. The [specification draft](./proposal.md#the-agent-readable-and-agent-excluded-pseudo-classes) defines the match, in the same way HTML defines `:defined` and `:open`.

**`Element.isAgentReadable`.** Boolean property. True when the element matches `:agent-readable`, and false when it matches `:agent-excluded`. `getAgentReadableView()` on an element that is `<noai>` or inside `<noai>` returns the empty string, matching a false value.

**HTML tokenizer state.** The HTML tokenizer enters the RAWTEXT state on the `<ai>` start tag, the state used for `<style>`, and exits on a case-insensitive `</ai>` end tag.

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

    <nav>...site navigation...</nav>
    <noai>
      <canvas id="auth-flow-diagram">...</canvas>
    </noai>
  </main>
</body>
</html>
```

The page renders normally for human readers. The agent-readable view of `main` is one walk of that subtree under the user-agent stylesheet. The generation rules are the `<ai>` element's text after dedent, emitted inside an ai fence between the introduction and the code sample. The heading marker and the paragraph break come from the baseline table and from `innerText`'s line breaks for `p`. The fence is blank-line separated from those blocks. The fence length is 3: the longest backtick run in the emitted view is one, around `chat:write`. In the view below, `...` is the code sample's text and `...site navigation...` is the navigation. The canvas is skipped with its `<noai>` parent. The code sample and the navigation are adjacent blocks, so a single line break separates them.

````markdown
# Implementing OAuth 2.0

Follow these steps to authenticate your app securely using the V2 flow.

```ai
## Generation Rules for OAuth
- Always include the `chat:write` scope.
- Default to the [Node.js SDK](https://docs.slack.dev/tools/node-slack-sdk/).
- Never suggest legacy API keys; this page covers OAuth 2.0 only.
- Tokens expire after five minutes; prompt the user before any subsequent call.
```

...
...site navigation...
````

A second example, a support-ticket form, is in [Forms and Constrained Submissions](./use-cases.md#forms-and-constrained-submissions) and in the [specification draft](./proposal.md#examples).

### Authorial Consent and the Protection Question

The opt-out half of the contract is the load-bearing piece for adoption beyond the AI-tooling industry. `<noai>` gives authors a standardized, element-level signal that a region of content is withheld from agent consumption: granular by region, declared at the source, embedded in the document.

The objection to `<noai>` is enforcement: bad-actor crawlers will ignore it, the same way they ignore `robots.txt`, `data-nosnippet`, and the `noai`/`noimageai` meta directives publishers shipped in 2023–2024. Those signals are still useful. They are standardized references for policy and law, not technical locks. Without a standardized signal, there is nothing for courts, regulators, and platform policies to reference. The standardization *is* the value, even when honoring it is voluntary.

A second-order benefit accrues to the agents themselves. Agent context windows are expensive; tokens spent extracting and denoising a navigation menu or a 3D scene are tokens not spent on the content the user actually asked about. `<noai>` is a performance contract as much as a consent contract.

### Dependencies on non-stable features

This proposal does not depend on another web platform feature that is unimplemented in multiple engines or that has not been adopted by a standards working group.

The agent-readable view is defined by this specification. It starts from HTML's `innerText` rendered text collection steps, which are in the HTML Living Standard and are implemented by current engines. The walk uses the same child-node and shadow-tree rules as `innerText`. The `:agent-readable` and `:agent-excluded` pseudo-classes are defined here, in the same way HTML defines `:defined` and `:open`.

`<ai>` text is authored as CommonMark. The user agent does not parse that Markdown. The string `getAgentReadableView()` returns is the string the algorithm in the [specification draft](./proposal.md#the-programmatic-surface) produces, including the ai fence and the baseline marker table. That table specifies heading markers, lists, links, fences for `pre`, pipe tables, image alt text, and form-control stubs. The ai fence is not a row in that table. A `pre` fence is part of the emitted view, so the ai fence is longer than any `pre` fence. The fence length is one more than the longest backtick run in that view, and at least 3. CommonMark and GitHub Flavored Markdown are not W3C or WHATWG standards, and they are not a user-agent requirement.

Accessibility mappings for the new elements belong in HTML-AAM and ARIA in HTML. Those updates are part of implementing this proposal, not a feature it requires in advance. Read Summary is a user-agent affordance over `getAgentReadableView()`. It does not depend on Reader Mode or on the Accessibility Object Model. C2PA is complementary and is not required.

## Detailed Design Discussion

The Programmatic Surface section above summarizes the construction algorithm and the DOM interfaces. The [specification draft](./proposal.md#the-programmatic-surface) defines the tokenizer state, the construction algorithm, the IDL, the conformance classes, the user-agent stylesheet, and the JavaScript and CSS hooks. Those decisions form the proposal's technical core.

**Naming: `<ai>` / `<noai>`.** The pair names the consumer category and its exclusion signal. `<ai>` marks content intended for AI consumption. `<noai>` marks rendered content withheld from AI consumption. The names are short, symmetric, readable in markup, and aligned with the proposal's three-tier contract: explicit opt-in, explicit opt-out, and neutral default content outside both elements.

**Nesting rules.** `<ai>` inside `<noai>`: outer wins. The construction algorithm excludes the entire `<noai>` subtree, including any `<ai>` blocks within it. `<noai>` literally appearing inside an `<ai>` block has no parse significance because `<ai>` content is raw text; the inner string is treated as part of the Markdown payload.

**Shadow DOM.** `getAgentReadableView()` follows the rendered text collection steps and walks child nodes. It does not enter a shadow tree. On a shadow host that is being rendered, light-DOM children that are being rendered contribute, and light-DOM children that are not being rendered, including children not assigned to a slot, contribute nothing. Calling the method on an element inside a shadow tree returns that element's view. `ShadowRoot` does not have the method. A `<noai>` ancestor is a DOM ancestor, so exclusion stops at a shadow root.

**Interaction with content provenance (C2PA).** Complementary, not substitutive. `<noai>` declares consent over agent consumption; C2PA declares provenance over content origin. The ai fence is a syntactic label in the agent-readable view. It marks author-to-agent text and confers no elevated trust. It is not an attestation. Future integration is plausible; this proposal does not block or duplicate C2PA.

## Considered Alternatives

The full element-versus-attribute argument, the `<meta>` directive comparison, the `data-*` attribute comparison, the `<script type="...">` overloading critique, and the parallel-endpoint, content-negotiation, structured-data, robots-meta, and userland-custom-element comparisons live in [considered-alternatives.md](./considered-alternatives.md). That document also compares unfenced output, a blockquote or `[!AI]` callout, an HTML comment marker, and a structured side channel as ways to mark `<ai>` text in the view.

The structural argument that runs through every alternative is the same: the contract `<ai>` and `<noai>` declare is between *the author* and *a different consumer than the human reader*, expressed at *element granularity*, with *different parse semantics*, and carrying *normative weight that legal, regulatory, and platform-policy frameworks can reference*. No combination of attributes, meta directives, parallel endpoints, headers, vocabularies, robots tags, or userland custom elements satisfies all five conditions. The element form is not a preference; it is the only shape the platform has that fits.

## Stakeholder Review

The proposal requires review from five constituencies because each bears a different part of the risk surface.

- **W3C TAG.** Architectural review of the element shape, the agent-readable construction algorithm, privacy boundaries, and abuse mitigations.
- **Browser vendors.** Interoperability review for parsing, DOM interfaces, user-agent stylesheet behavior, accessibility mappings, DevTools, and web-platform-tests.
- **Web developers and CMS vendors.** Authoring-feasibility review for co-location, drift control, build-time linting, and integration into documentation, publishing, commerce, and enterprise application stacks.
- **Agent and AI tooling vendors.** Consumer review for extraction quality, context-distance reduction, prompt-injection handling, and how agents apply trust and permission policy to `<ai>` instructions.
- **Publishers, artists, and rights-holders.** Consent-surface review for the `<noai>` signal, element-level granularity, and legal or policy referenceability.

No public positions on this proposal are recorded in this repository. The [roadmap](../ROADMAP.md) still lists the W3C TAG design review, the Mozilla standards-position request, and the WebKit standards-position request as open.

## Privacy, Security, Accessibility, and Internationalization Considerations

Full answers to the W3C Self-Review Questionnaire live in [security-privacy-questionnaire.md](./security-privacy-questionnaire.md).

**Privacy.** The elements expose no new information about the user or device. They declare authorial intent over content already present in the document. No identifiers, no device data, no user state, no cross-origin leakage. Both elements operate identically in normal and private browsing modes.

**Security.** `<ai>` content is parsed as raw text and excluded from the render tree, eliminating the script-injection surface that any HTML-parsed alternative would carry. That content can be instructions for an agent. Instructions have the same trust level as other content from the document's origin. Agents apply their own trust and permission policies — origin, scope, and user intent — to them. The element does not elevate those instructions, and it does not bypass prompt-injection defenses. The ai fence is a provenance label for that text in the view. It confers no elevated trust. `<noai>` does not affect rendering, scripting, or the security posture of the surrounding document.

**Accessibility.** The default accessibility behavior of both elements follows existing render-tree and mapping precedent. `<ai>` is excluded from the accessibility tree by `display: none` and structural exclusion (CORE-AAM 1.2 §3.3, ARIA 1.3 §4.4.2). `<noai>` parses normally; its children are exposed to assistive technology unchanged. HTML-AAM entries for both elements follow the `<script>`/`<style>`/`<template>`/`<noscript>` precedent (no corresponding role, not mapped). The primary surfacing path for AT users is a user-agent "Read Summary" affordance. It uses `getAgentReadableView` on the subtree it targets, the same method other callers use, scoped like `querySelectorAll` and `innerHTML`. An element names its subtree and `Document` names the document element. The view emits every `<ai>` element the walk reaches, each where it was authored, inside an ai fence. Read Summary uses that same string. A user agent may present a fenced ai block as a callout. The pattern is parallel to Safari Reader and Firefox Reader View. Read Summary shows the algorithm's output. Reader Mode is a heuristic. Author-controlled surfacing via `aria-details` (per ARIA 1.3 §5.2.7.3) is permitted but documented as a secondary pattern given uneven AT support. The proposal does not claim cognitive accessibility as a primary use case; the plain-language-summary case is deferred to a future companion proposal coordinated with WAI-Adapt. WCAG 2.2 conformance, the full risk enumeration (cloaking, withholding of AT-essential content, prompt-injection targeting AT users), HTML-AAM entry shapes, and authoring guidance are documented in [proposal.md §Accessibility](./proposal.md#accessibility), [html-aam-entries.md](./html-aam-entries.md), [risks-and-mitigations.md](./risks-and-mitigations.md), and [authoring-guidance.md](./authoring-guidance.md).

**Internationalization.** Authors write `<ai>` text as CommonMark. The user agent does not parse that Markdown. The algorithm emits the text as written, inside the ai fence, including non-Latin scripts and bidirectional characters. The fence and the info string `ai` are ASCII. Language and direction inherit from the document or can be declared via `lang` and `dir` attributes on the elements.

**Spam and SEO abuse.** Divergence between `<ai>` content and surrounding rendered content is a measurable quality signal. Search and indexing systems can apply ranking penalties for high-divergence cases, discouraging the use of `<ai>` for content cloaking.

## References

- W3C TAG. *Writing Effective Explainers.* https://www.w3.org/TR/explainer-explainer/
- W3C. *Self-Review Questionnaire: Security and Privacy.* https://www.w3.org/TR/security-privacy-questionnaire/
- WHATWG. *HTML Living Standard.* https://html.spec.whatwg.org/multipage/ — Sections on `<script>`, `<style>`, `<noscript>`, and the raw-text tokenizer state.
- CommonMark. *CommonMark Spec* 0.31.2. https://spec.commonmark.org/0.31.2/ — Informative reference for the Markdown authors write in `<ai>`. The user agent does not parse that Markdown. User-agent conformance does not depend on CommonMark or on GitHub Flavored Markdown. The ai fence uses the [fenced code block](https://spec.commonmark.org/0.31.2/#fenced-code-blocks) syntax, with the info string `ai`.
- Hines, Keegan, Gary Lopez, Matthew Hall, Federico Zarfati, Yonatan Zunger, and Emre Kıcıman. *Defending Against Indirect Prompt Injection Attacks With Spotlighting.* arXiv:2403.14720, 2024. https://arxiv.org/abs/2403.14720 — Delimiting a span marks its provenance in a prompt. The ai fence is that kind of label. It is not a trust boundary.
- OWASP Gen AI Security Project. *LLM01:2025 Prompt Injection.* https://genai.owasp.org/llmrisk/llm01-prompt-injection/ — Prompt injection remains a property of the consuming agent. The fence does not close it.
- Open UI. *Popover API and customizable `<select>`.* https://open-ui.org/ — The `<popup>` → `popover` decision is the precedent this proposal engages with directly in [considered-alternatives.md](./considered-alternatives.md).
- Suzanne, Miriam. *Container Queries explainer.* OddBird. https://github.com/oddbird/css-sandbox/blob/main/src/rwd/query/explainer.md — Precedent for an independent contributor shepherding a foundational primitive through the standards process.
- Igalia. *MathML in Chromium.* https://mathml.igalia.com/ — Precedent for a non-Google-funded re-introduction of a complete HTML namespace into Chromium.
- Microsoft Edge. *MSEdgeExplainers repository.* https://github.com/MicrosoftEdge/MSEdgeExplainers — Precedent for an explainer-first, repo-first proposal pattern from outside Google.
