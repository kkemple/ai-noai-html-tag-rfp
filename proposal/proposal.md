# Native HTML Primitives for the Agentic Web (`<ai>` and `<noai>`)

Normative IDL, numbered algorithms, and conformance classes are not written yet. TODO (maintainer): add them. Related open questions are in the explainer: [Open questions](./explainer.md#open-questions).

Since mid-2025, documentation sites have routinely shipped a second, agent-readable surface because HTML has no way for an author to say which content is for an agent and which is not. This document is the engineering-facing specification draft. The problem statement is in the explainer: [Introduction](./explainer.md#introduction).

## Two Primitives, One Authorial Contract

`<ai>` and `<noai>` are a pair, in the same shape as `<script>` and `<noscript>`. The narrative for the pair and the three-tier contract is in the explainer: [Proposed Solution](./explainer.md#proposed-solution).

- `<ai>` is metadata content and does not produce flow content. Its contents are raw text (CommonMark Markdown), excluded from the render tree, and emitted in the agent-readable view where the element was authored.
- `<noai>` is a flow-content container. Its contents render normally and are excluded from the agent-readable view.
- Outside both, content is neutral: best-effort extraction, as today.

## Context Distance and Native Placement

Agents executing workflows routinely encounter human-centric security boundaries: login forms, multi-step registration screens, passwordless handoffs, OAuth consent pages, and CAPTCHAs. When the correct path is an API call, OAuth flow, device-code exchange, or human handoff, the agent needs deterministic instructions at the moment the boundary is encountered.

Domain-level parallel protocols — `auth.md`, `AGENTS.md`, `/llms.txt`, AI-specific documentation endpoints — put that instruction far from the interaction target. The agent often loads the root-level file at the beginning of a long workflow, then traverses pages, parses DOMs, calls tools, runs planning loops, and interacts with the user before it reaches the relevant form. The greater the token distance between the instruction and the required interaction, the more likely the model is to lose the specific constraint: an OAuth scope, a callback URL rule, an instruction not to automate a CAPTCHA, or the requirement to switch from DOM interaction to a native API.

The failure is editorial drift and context distance. The web platform should not require a new Markdown file for every sub-domain of agent interaction when the consuming architecture works best with local constraints. Element-level primitives solve the placement problem by co-locating the directive with the UX it governs. The agent-readable view emits that directive where it was authored, interleaved with the extracted content around it. The agent reads the instruction beside the barrier, in the same passage of text.

## Why an Element, and Not an Attribute

The element-versus-attribute question collapsed `<popup>` into the `popover` attribute in 2022 and is the first question this proposal must answer. The answer differs because the consumer differs.

`popover` was a render concern — same human reader, different presentation — so an attribute on existing elements was sufficient. Agent context is a different consumer entirely, with its own parsing model: raw text rather than a DOM subtree, ignored by the render tree, surfaced through a separate query path. That is precisely the structural condition that justified `<script>` and `<style>` as elements rather than attributes — different consumer, different parse mode, dedicated element. The precedent is direct.

The `<noai>` partner reinforces the element shape: an attribute could mark a single node, but wrapping a complete region of the DOM — a navigation, an interactive widget, a gallery — requires a container. Attributes do not contain.

## The Parser Contract

`<ai>` is tokenized as raw text, on the same pattern as `<script>` and `<style>`: the contents are not child DOM nodes, so Markdown characters such as `<`, `>`, and `&` do not form tags. The user-agent stylesheet applies `ai { display: none !important; }`. `<noai>` parses and renders normally; a conforming agent-readable view omits its subtree. The narrative is in the explainer: [The Parser Contract](./explainer.md#the-parser-contract).

## The Programmatic Surface

Any consumer of a parsed document uses the same surface. The narrative is in the explainer: [The Programmatic Surface](./explainer.md#the-programmatic-surface).

**Construction algorithm.** `getAgentReadableView` does one walk of the scoped subtree in document order. On an element the scope is that element's subtree; on `Document` the scope is the document. Scoping matches `querySelectorAll` and `innerHTML`. The walk skips every `<noai>` subtree. It emits every `<ai>` element it reaches, as that element's raw `textContent`, exactly where the element was authored, interleaved with the extracted remaining content. The walk normalizes whitespace and resolves nesting. Shadow DOM is traversed within each shadow tree independently. The algorithm is defined precisely enough that compliant implementations converge on the same output for the same input.

**`getAgentReadableView`.** A method on `Element` and `Document`. It runs the construction algorithm and returns the Markdown string. That string is the in-place walk: each `<ai>` block appears where the author wrote it, among the extracted content around it. Normative IDL is not written yet. See [Open questions](./explainer.md#open-questions). Available in any context that holds a parsed document.

**Element interfaces.** `<ai>` and `<noai>` use `HTMLElement`, as `<section>`, `<nav>`, and `<noscript>` do. `<ai>` exposes no element-specific attributes or behavior. Its raw text is `textContent`, and the walk emits that text at the element's position. Callers find `<ai>` elements with existing selectors, such as `querySelectorAll('ai')`.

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

## Examples

The OAuth documentation example is in the explainer: [Example](./explainer.md#example).

A form-centered example shows the validity and fitness split explicitly:

```html
<section id="support-ticket-intake">
  <nav>...customer portal navigation...</nav>
  <noai>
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

The form attributes define what the submitted payload must structurally satisfy. The `<ai>` block defines how the agent should shape the summary before submission and when it should stop to request clarification. The agent-readable view of this section emits that block immediately before the form fields. The `<noai>` regions are absent from the view. Navigation remains. The rendered human interface is unchanged.

```markdown
...customer portal navigation...

## Agent Instructions: Support Ticket Generation
When filing a ticket on behalf of the user, satisfy these experiential constraints:
- Density: Summarize the core issue in exactly three bullet points.
- Tone: Objective and technical. Remove user emotion from the summary.
- Context: Append the user's current OS and browser version to the `description` payload.
- Self-correction: If the user request is too vague to form three bullets, ask the user for clarification before interacting with this form.

Issue Title

Detailed Description
```

## Authorial Consent and the Protection Question

`<noai>` is the element-level opt-out: a region rendered for people and withheld from the agent-readable view. Bad-actor crawlers can ignore it, just as they can ignore `robots.txt` and `data-nosnippet`. The signal is a standardized reference for policy and law, not a technical lock. The full argument is in the explainer: [Authorial Consent and the Protection Question](./explainer.md#authorial-consent-and-the-protection-question).

## Accessibility

The default accessibility behavior of `<ai>` and `<noai>` follows existing render-tree and mapping precedent. CORE-AAM 1.2 §3.3 and ARIA 1.3 §4.4.2 specify that elements with `display: none` are excluded from the accessibility tree across all platform mappings (MSAA/IA2, UIA, AX API, AT-SPI, Android Accessibility). The user-agent stylesheet rule `ai { display: none !important; }`, combined with the structural exclusion specified for the element itself, deterministically removes `<ai>` content from the accessibility tree. `<noai>` parses normally; its children are exposed to assistive technology with their native semantics unchanged, and the element itself does not contribute to the accessibility tree.

The HTML Accessibility API Mappings entries for both elements follow the precedent established by `<script>`, `<style>`, `<template>`, and `<noscript>`: no corresponding role, no ARIA attributes permitted on `<ai>`, no role-mapping for `<noai>`. ARIA in HTML lists `<ai>` in the "No corresponding role" table; `<noai>` accepts any ARIA role valid on a generic flow-content container, with transparent default semantics. The proposed entries are documented in [html-aam-entries.md](./html-aam-entries.md).

### Author-Controlled Surfacing

An author may associate an `<ai>` block with a visible element via `aria-details`, per ARIA 1.3 §5.2.7.3, which permits assistive technology to expose the text content of a `display: none` subtree referenced by `aria-details`, `aria-labelledby`, or `aria-describedby`. Current support is uneven (NVDA and JAWS implement it; VoiceOver partial). The proposal documents this as a permitted authoring pattern, not as the primary surfacing mechanism.

### User-Agent "Read Summary" Affordance

The primary surfacing path is a user-agent affordance — a browser-level "Read Summary" entry point. It calls `getAgentReadableView` on the subtree it targets and shows that same in-place output. Scoping is the same as for any other caller: like `querySelectorAll` and `innerHTML`, the subtree defaults to the document root. The view emits every `<ai>` element the walk reaches where it was authored, interleaved with the extracted content. The temporary view is in the accessibility tree at the time of invocation, so any conformant assistive technology consuming the platform accessibility API exposes the summary without requiring vendor-specific implementation. The pattern parallels existing browser Reader Mode features (Safari Reader, Firefox Reader View, Edge Immersive Reader, Chrome Reading Mode), with one structural improvement: `getAgentReadableView` is deterministic, while Reader Mode is heuristic. The user agent is responsible for entering and leaving the summary view, announcing boundaries, and providing a return path to the full document.

### WCAG 2.2 Conformance

The proposal claims WCAG 2.2 Level AA conformance for the platform feature itself; conformance of authored content remains the author's responsibility. Specific success criteria implicated:

- **1.3.1 Info and Relationships (Level A).** Satisfied by default. `<ai>` does not present visual information requiring programmatic relationship; `<noai>` preserves all native semantics of its children.
- **1.1.1 Non-text Content (Level A).** `<noai>` wrapping a `<canvas>`, `<img>`, or other non-text element does not relieve any text-alternative obligation. The wrapped element's accessibility semantics are preserved regardless of `<noai>` parentage.
- **2.4.5 Multiple Ways, 2.4.6 Headings and Labels, 3.3.2 Labels or Instructions.** `<noai>` may wrap content these criteria cover. The creator chooses that scope. Authoring guidance discourages wrapping primary navigation, other wayfinding, form labels, and headings, because agent-mediated users lose a way through the page. See [authoring-guidance.md](./authoring-guidance.md#scope-of-noai).
- **4.1.2 Name, Role, Value (Level A).** Satisfied. Neither element is a UI component.
- **4.1.3 Status Messages (Level AA).** `<ai>` is not a live region; `aria-live` on `<ai>` has no effect because contents are outside the accessibility tree. `aria-live` regions inside `<noai>` continue to fire announcements normally.

### Cognitive Accessibility

The proposal does not claim cognitive accessibility as a primary use case. The content style optimal for agent consumption (terse, instruction-heavy, structured) diverges from the content style required for users with cognitive and learning disabilities (plain language, narrative coherence, common vocabulary, predictable structure). A single `<ai>` block cannot serve both audiences without an explicit subtype distinction. The proposal acknowledges plain-language summaries as a documented user need (W3C COGA, *Making Content Usable for People with Cognitive and Learning Disabilities*, https://www.w3.org/TR/coga-usable/) and as a candidate technique for satisfying WCAG 3.1.5 (Reading Level), but defers the plain-language case to a future companion proposal coordinated with WAI-Adapt (https://www.w3.org/WAI/adapt/).

### Risks and Mitigations

The accessibility surface introduces specific abuse vectors: `<ai>`/visible content cloaking, `<noai>` withholding AT-essential content from agent-mediated users, prompt-injection targeting AT users, ARIA-interaction edge cases, user-agent stylesheet failure modes, and differential `<ai>` content by user-agent fingerprint. The full enumeration of vectors and mitigations is documented in [risks-and-mitigations.md](./risks-and-mitigations.md). Authoring patterns and anti-patterns are documented in [authoring-guidance.md](./authoring-guidance.md).

### Cross-Specification Coordination

Implementation requires coordinated updates to: HTML Living Standard (element definitions, parsing model, `getAgentReadableView` on `Element` and `Document`), HTML-AAM 1.0 (entries for both elements), ARIA in HTML (table entries), and optionally the Accessibility Object Model (a `readableSummary` extension if the user-agent affordance is specified at the AOM level rather than as a UA-internal feature). CORE-AAM 1.2 and WAI-ARIA 1.3 require no amendment.

## What the Pair Enables

A complete agent-readable view of any document, constructible by the consuming agent without scraping, without denoising, without a parallel endpoint, and without overriding the author's stated intent. The author writes one document. The browser renders it for humans. The agent constructs its view from the same source by one in-place walk: each `<ai>` block is emitted where it was authored, and each `<noai>` subtree is skipped.
