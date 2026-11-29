# Native HTML Primitives for the Agentic Web (`<ai>` and `<noai>`)

In the last eighteen months, every documentation site of any size has shipped some version of a parallel agent-readable surface — `/llms.txt`, twin Markdown endpoints, AI-specific subdomains, header-gated content negotiation. The workarounds are not aesthetic preferences. They are the observable signature of a missing primitive: the web has no native way for an author to declare which content is meant for an agent to read and which is not.

The cost of routing around the absence is structural. Markdown endpoints decouple from their HTML source and drift the moment a developer updates the rendered page. Serving raw text to crawlers bypasses analytics, advertising telemetry, and traditional indexing. Hiding agent instructions in offscreen nodes, inert visual containers, or ad hoc CSS workarounds creates fragile render and accessibility behavior. None of these are sustainable; all of them are ubiquitous.

The pain is not hypothetical and it is not future. Every person reading this document is, on some other tab, currently using an AI to read the web on their behalf.

## Two Primitives, One Authorial Contract

Two HTML primitives, paired in the same shape as `<script>` and `<noscript>`, give authors a complete contract with the agentic web.

`<ai>` is a block-level element whose contents are parsed as raw text containing CommonMark Markdown and excluded from the render tree. Its purpose is to co-locate agent-targeted context — rules, schemas, summaries, generation directives — directly next to the human-readable content it supplements.

`<noai>` is a block-level element whose contents render normally but are excluded from the agent-readable view of the document. Its purpose is to wrap regions an agent should skip — interactive menus, canvas elements, 3D scenes, copyrighted artwork, anything that does not translate or anything an author chooses to withhold.

The pair establishes a three-tier consent model:

- Inside `<ai>` — explicit opt-in. Raw text, optimized for agent consumption, included verbatim in the agent-readable view.
- Inside `<noai>` — explicit opt-out. Rendered for humans, withheld from agents.
- Outside both — neutral. Best-effort extraction by the agent, current behavior preserved.

This is the first time the web's agent-readable surface becomes a deliberate authorial choice rather than the accidental output of HTML parsing heuristics.

## Context Distance and Native Placement

Agents executing workflows routinely encounter human-centric security boundaries: login forms, multi-step registration screens, passwordless handoffs, OAuth consent pages, and CAPTCHAs. When the correct path is an API call, OAuth flow, device-code exchange, or human handoff, the agent needs deterministic instructions at the moment the boundary is encountered.

Domain-level parallel protocols — `auth.md`, `AGENTS.md`, `/llms.txt`, AI-specific documentation endpoints — put that instruction far from the interaction target. The agent often loads the root-level file at the beginning of a long workflow, then traverses pages, parses DOMs, calls tools, runs planning loops, and interacts with the user before it reaches the relevant form. The greater the token distance between the instruction and the required interaction, the more likely the model is to lose the specific constraint: an OAuth scope, a callback URL rule, an instruction not to automate a CAPTCHA, or the requirement to switch from DOM interaction to a native API.

The failure is not only editorial drift. It is context distance. The web platform should not require a new Markdown file for every sub-domain of agent interaction when the consuming architecture works best with local constraints. Element-level primitives solve the placement problem by co-locating the directive with the UX it governs. The agent processes the instruction when the barrier enters its working context, rather than depending on a remembered root-level rule from an earlier phase of the workflow.

## Why an Element, and Not an Attribute

The element-versus-attribute question collapsed `<popup>` into the `popover` attribute in 2022 and is the first question this proposal must answer. The answer differs because the consumer differs.

`popover` was a render concern — same human reader, different presentation — so an attribute on existing elements was sufficient. Agent context is a different consumer entirely, with its own parsing model: raw text rather than a DOM subtree, ignored by the render tree, surfaced through a separate query path. That is precisely the structural condition that justified `<script>` and `<style>` as elements rather than attributes — different consumer, different parse mode, dedicated element. The precedent is direct.

The `<noai>` partner reinforces the element shape: an attribute could mark a single node, but wrapping a complete region of the DOM — a navigation, an interactive widget, a gallery — requires a container. Attributes do not contain.

## The Parser Contract

`<ai>` follows the same parser semantics as `<script>` and `<style>`. Inner contents are raw text, not child DOM nodes. The HTML parser does not attempt to build a node tree from the content, which means Markdown formatting — `>` for blockquotes, `<` and `&` in code samples, nested constructs — does not accidentally close HTML tags or trigger rendering errors. The user agent stylesheet applies `ai { display: none !important; }` natively.

`<noai>` parses normally, builds a DOM subtree, renders to the user, and is exposed to assistive technology unchanged. The exclusion is at the *agent-view* level — when a browser, extension, or agent constructs the denoised representation of the page for AI consumption, `<noai>` regions are stripped wholesale. Implementation parallels `data-nosnippet` for traditional crawlers, lifted to a first-class element.

## The Programmatic Surface

The contract requires a specified programmatic surface that any consumer operating over a parsed document — JavaScript in the page, browser-internal agent integrations, extensions, assistive technology, or server-side processors — accesses consistently.

**Construction algorithm.** The HTML specification defines a deterministic algorithm for converting a parsed document into the agent-readable view. The algorithm excludes every `<noai>` subtree, emits the raw-text content of every `<ai>` element in document order, applies specified extraction rules over the remaining content, normalizes whitespace, and resolves nesting. Shadow DOM is traversed within each shadow tree independently. The algorithm is defined precisely enough that compliant implementations converge on the same output for the same input.

**`Document.getAgentReadableView()`.** Method on `Document` that runs the construction algorithm against the current document state and returns the result as a Markdown string. Available in any context that holds a parsed `Document`.

**`HTMLAIElement` and `HTMLNoAIElement`.** Dedicated DOM interfaces, parallel to `HTMLScriptElement` and `HTMLStyleElement`. `HTMLAIElement` exposes the raw-text content of the element. `HTMLNoAIElement` carries no element-specific properties beyond those inherited from `HTMLElement`; exclusion semantics are handled by the construction algorithm.

**CSS pseudo-classes.** `:agent-readable` matches elements that are not within a `<noai>` ancestor subtree. `:agent-excluded` matches elements within a `<noai>` subtree.

**`Element.isAgentReadable`.** Boolean property reflecting whether the element is included in the agent-readable view. Equivalent to matching against the `:agent-readable` pseudo-class.

**HTML tokenizer state.** The HTML tokenizer enters the raw-text element state on the `<ai>` start tag and exits on a case-insensitive `</ai>` end tag. The tokenizer state is the state used for `<script>` and `<style>`.

**User-agent stylesheet.** The default user-agent stylesheet declares `ai { display: none !important; }`. No default rule applies to `<noai>`.

**MutationObserver semantics.** Mutations within `<ai>` and `<noai>` subtrees are observed identically to mutations elsewhere in the document. The construction algorithm runs on demand; consumers requiring change notifications register a `MutationObserver` against the relevant subtrees.

**Serialization.** The HTML fragment serialization algorithm preserves `<ai>` and `<noai>` elements faithfully. The raw-text content of `<ai>` is serialized verbatim. `<noai>` content is serialized by walking its children using the standard fragment serialization rules.

## Validity, Fitness, and Agentic Self-Correction

Structured agent output has to satisfy two different constraints. Structural validity asks whether the output can exist: required fields, input types, regex patterns, length bounds, schema rules, and server-side acceptance. Experiential fitness asks whether the output is the right output for the user and the situation: tone, density, explanation style, ordering, omission of irrelevant emotion, and alignment with prior user context.

HTML already gives authors strong vocabulary for validity. Form controls can declare `required`, `pattern`, `minlength`, `maxlength`, `type`, and other constraints that an agent can inspect before it acts. HTML does not give authors comparable vocabulary for fitness. There is no native attribute for "use a formal tone," "summarize in exactly three bullets," "prioritize clarity over density," or "ask the user for clarification before submitting if the request is underspecified." Overloading `title`, `placeholder`, `aria-description`, or other human-facing attributes with paragraph-length prompt engineering corrupts the accessibility surface and misuses attributes designed for brief human guidance.

`<ai>` closes that gap without changing form validation. The form remains responsible for validity. The co-located `<ai>` block carries experiential constraints and self-correction rules that the agent can read immediately before composing or submitting data. The agent can compare its intended output against both the native form constraints and the adjacent authorial instructions before execution, producing a closed-loop correction path inside the same document context rather than a one-shot guess followed by opaque generic error states.

## Example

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
      - Default to the [Node.js SDK](https://slack.dev/node-slack-sdk/).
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

A form-centered example shows the validity and fitness split explicitly:

```html
<section id="support-ticket-intake">
  <noai>
    <nav>...customer portal navigation...</nav>
    <div class="marketing-banner">Need help faster? Check our FAQ!</div>
  </noai>

  <ai>
    ## Agent Instructions: Support Ticket Generation
    When filing a ticket on behalf of the user, satisfy these experiential constraints:
    - Density: Summarize the core issue in exactly three bullet points.
    - Tone: Objective and technical. Remove user emotion from the summary.
    - Context: Append the user's current OS and browser version to the `description` payload.
    - Self-correction: If the user request is too vague to form three bullets, ask the user for clarification before interacting with this form.
  </ai>

  <form id="ticket-form" action="/api/v1/tickets" method="POST">
    <label for="ticket-title">Issue Title</label>
    <input type="text" id="ticket-title" name="title" required minlength="10" maxlength="80">

    <label for="ticket-description">Detailed Description</label>
    <textarea id="ticket-description" name="description" required pattern="^[\s\S]{50,}$"></textarea>

    <noai>
      <div class="turnstile-captcha-widget">...</div>
      <button type="submit">Submit Ticket</button>
    </noai>
  </form>
</section>
```

The form attributes define what the submitted payload must structurally satisfy. The `<ai>` block defines how the agent should shape the summary before submission and when it should stop to request clarification. The `<noai>` regions remove portal chrome and CAPTCHA implementation details from the agent-readable view while leaving the rendered human interface intact.

## Authorial Consent and the Protection Question

The opt-out half of the contract is the load-bearing piece for adoption beyond the AI-tooling industry. `<noai>` gives authors a standardized, element-level signal that a region of content is withheld from agent consumption: granular by region, declared at the source, embedded in the document.

The objection to `<noai>` is enforcement: bad-actor crawlers will ignore it, the same way they ignore `robots.txt`, `data-nosnippet`, and the `noai`/`noimageai` meta directives publishers shipped in 2023–2024. The objection is correct on its face and wrong about altitude. None of those signals are technical barriers; all of them are legal-normative signals that courts, regulators, and platform policies reference. Without a standardized signal, there is nothing to reference. The standardization *is* the value, even when honoring it is voluntary.

A second-order benefit accrues to the agents themselves. Agent context windows are expensive; tokens spent extracting and denoising a navigation menu or a 3D scene are tokens not spent on the content the user actually asked about. `<noai>` is a performance contract as much as a consent contract.

## Accessibility

The default accessibility behavior of `<ai>` and `<noai>` follows existing render-tree and mapping precedent. CORE-AAM 1.2 §3.3 and ARIA 1.3 §4.4.2 specify that elements with `display: none` are excluded from the accessibility tree across all platform mappings (MSAA/IA2, UIA, AX API, AT-SPI, Android Accessibility). The user-agent stylesheet rule `ai { display: none !important; }`, combined with the structural exclusion specified for the element itself, deterministically removes `<ai>` content from the accessibility tree. `<noai>` parses normally; its children are exposed to assistive technology with their native semantics unchanged, and the element itself does not contribute to the accessibility tree.

The HTML Accessibility API Mappings entries for both elements follow the precedent established by `<script>`, `<style>`, `<template>`, and `<noscript>`: no corresponding role, no ARIA attributes permitted on `<ai>`, no role-mapping for `<noai>`. ARIA in HTML lists `<ai>` in the "No corresponding role" table; `<noai>` accepts any ARIA role valid on a generic flow-content container, with transparent default semantics. The proposed entries are documented in [html-aam-entries.md](./html-aam-entries.md).

### Author-Controlled Surfacing

An author may associate an `<ai>` block with a visible element via `aria-details`, per ARIA 1.3 §5.2.7.3, which permits assistive technology to expose the text content of a `display: none` subtree referenced by `aria-details`, `aria-labelledby`, or `aria-describedby`. Current support is uneven (NVDA and JAWS implement it; VoiceOver partial). The proposal documents this as a permitted authoring pattern, not as the primary surfacing mechanism.

### User-Agent "Read Summary" Affordance

The primary surfacing path is a user-agent affordance — a browser-level "Read Summary" entry point that produces a temporary document view consisting of the result of `Document.getAgentReadableView()`. The temporary view is in the accessibility tree at the time of invocation, so any conformant assistive technology consuming the platform accessibility API exposes the summary without requiring vendor-specific implementation. The pattern parallels existing browser Reader Mode features (Safari Reader, Firefox Reader View, Edge Immersive Reader, Chrome Reading Mode), with one structural improvement: `Document.getAgentReadableView()` is deterministic, while Reader Mode is heuristic. The user agent is responsible for entering and leaving the summary view, announcing boundaries, and providing a return path to the full document.

### WCAG 2.2 Conformance

The proposal claims WCAG 2.2 Level AA conformance for the platform feature itself; conformance of authored content remains the author's responsibility. Specific success criteria implicated:

- **1.3.1 Info and Relationships (Level A).** Satisfied by default. `<ai>` does not present visual information requiring programmatic relationship; `<noai>` preserves all native semantics of its children.
- **1.1.1 Non-text Content (Level A).** `<noai>` wrapping a `<canvas>`, `<img>`, or other non-text element does not relieve any text-alternative obligation. The wrapped element's accessibility semantics are preserved regardless of `<noai>` parentage.
- **2.4.5 Multiple Ways, 2.4.6 Headings and Labels, 3.3.2 Labels or Instructions.** Content required to satisfy these criteria must not be wrapped in `<noai>`.
- **4.1.2 Name, Role, Value (Level A).** Satisfied. Neither element is a UI component.
- **4.1.3 Status Messages (Level AA).** `<ai>` is not a live region; `aria-live` on `<ai>` has no effect because contents are outside the accessibility tree. `aria-live` regions inside `<noai>` continue to fire announcements normally.

### Cognitive Accessibility

The proposal does not claim cognitive accessibility as a primary use case. The content style optimal for agent consumption (terse, instruction-heavy, structured) diverges from the content style required for users with cognitive and learning disabilities (plain language, narrative coherence, common vocabulary, predictable structure). A single `<ai>` block cannot serve both audiences without an explicit subtype distinction. The proposal acknowledges plain-language summaries as a documented user need (W3C COGA, *Making Content Usable for People with Cognitive and Learning Disabilities*, https://www.w3.org/TR/coga-usable/) and as a candidate technique for satisfying WCAG 3.1.5 (Reading Level), but defers the plain-language case to a future companion proposal coordinated with WAI-Adapt (https://www.w3.org/TR/adapt-content/).

### Risks and Mitigations

The accessibility surface introduces specific abuse vectors: `<ai>`/visible content cloaking, `<noai>` withholding AT-essential content from agent-mediated users, prompt-injection targeting AT users, ARIA-interaction edge cases, user-agent stylesheet failure modes, and differential `<ai>` content by user-agent fingerprint. The full enumeration of vectors and mitigations is documented in [risks-and-mitigations.md](./risks-and-mitigations.md). Authoring patterns and anti-patterns are documented in [authoring-guidance.md](./authoring-guidance.md).

### Cross-Specification Coordination

Implementation requires coordinated updates to: HTML Living Standard (element definitions, parsing model, `Document.getAgentReadableView()`), HTML-AAM 1.0 (entries for both elements), ARIA in HTML (table entries), and optionally the Accessibility Object Model (a `readableSummary` extension if the user-agent affordance is specified at the AOM level rather than as a UA-internal feature). CORE-AAM 1.2 and WAI-ARIA 1.3 require no amendment.

## What the Pair Enables

A complete agent-readable view of any document, constructible by the consuming agent without scraping, without denoising, without a parallel endpoint, and without overriding the author's stated intent. The author writes one document. The browser renders it for humans. The agent constructs its view from the same source, honoring the contract the author declared inline.

The web has had a contract like this for the rendered surface since 1991. It has not had one for the agent-readable surface, and the absence is now observable as visceral daily friction at the scale of every person using AI to read the web. Two tags, one contract, one source of truth. The cost of the absence has compounded long enough.
