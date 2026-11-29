# Authoring Guidance

This document collects non-normative authoring guidance for the `<ai>` and `<noai>` elements. The patterns and anti-patterns below are recommendations for authors and tooling; they are not required for specification conformance, but they are required for the proposal's practical safety, accessibility, and effectiveness goals.

## Faithful Representation

`<ai>` content must be a faithful representation of the surrounding visible content. The same boundary that WCAG 2.5.3 (Label in Name) draws between accessible names and visible labels applies: terser phrasing is acceptable; structural reorganization is acceptable; contradictory facts and omitted critical content are not.

**Compliant divergence:**

- Visible page contains a long narrative; `<ai>` contains a five-bullet summary of the same narrative.
- Visible page contains a code example with surrounding prose; `<ai>` contains the code example with rules an agent should apply when generating similar code.
- Visible page contains an interactive widget; `<ai>` contains a textual description of what the widget does and the steps a user takes to operate it.

**Non-compliant divergence:**

- Visible page recommends Library A; `<ai>` recommends Library B.
- Visible page contains a deprecation warning; `<ai>` omits the warning.
- Visible page contains a navigation menu; `<ai>` contains marketing copy not present in the rendered document.

## Use `<noai>` Only for Additive Content

**Recommended uses of `<noai>`:**

- Decorative content not load-bearing for the page's purpose.
- Interactive widgets that do not translate into prose (3D scenes, canvas elements, complex form state).
- Dynamic recommendation widgets, A/B-tested copy, session-specific personalization.
- Site chrome (footers, secondary navigation, advertising) that is not the page's content.

**Anti-patterns:**

- Wrapping `<main>` in `<noai>` defeats the proposal's purpose; agents receive nothing useful.
- Wrapping primary navigation in `<noai>` harms agent-mediated users compared to direct-DOM users (see [risks-and-mitigations.md](./risks-and-mitigations.md) §2).
- Wrapping form labels, headings, or any content required for WCAG 2.4.5 (Multiple Ways), 2.4.6 (Headings and Labels), or 3.3.2 (Labels or Instructions) in `<noai>` is non-conformant.

## Plain Language for AT-Surfaced Content

When an author intends `<ai>` content to be surfaced to assistive-technology users via the user-agent "Read Summary" affordance or via `aria-details` association, the content must read as prose to a human:

- No agent-specific instructions ("always include the X scope") in the surfaced text.
- No prompts, role-play scaffolding, or LLM-targeted markup.
- Plain language at or below the lower-secondary education reading level (per WCAG 3.1.5 guidance).
- Faithful representation of the visible page (per *Faithful Representation*, above).

If the `<ai>` content includes both AT-surfaceable and agent-only material, separate `<ai>` blocks are recommended — one for human-readable summary, one for agent-targeted directives — with the AT-surfaceable block referenced by `aria-details`.

This markup shows that split. The summary block is the `aria-details` target. `id`, `class`, `lang`, and `dir` are global attributes the [Naming and Identification](#naming-and-identification) section allows on `<ai>`.

```html
<article>
  <h2>Token lifetime</h2>
  <p aria-details="token-lifetime-summary">
    Access tokens in this flow expire after five minutes.
  </p>
  <ai id="token-lifetime-summary" class="summary" lang="en" dir="ltr">
    Access tokens in this flow expire after five minutes.
  </ai>
  <ai id="token-lifetime-directives" class="directives" lang="en" dir="ltr">
    When generating sample code for this section, state that access tokens expire after five minutes.
  </ai>
</article>
```

## Co-location and Context Distance

`<ai>` content lives in the same source file as the visible content it supplements. The contract's primary advantage over `/llms.txt` and similar parallel-endpoint workarounds is the reduction of both production drift and context distance. Authors should treat any divergence between `<ai>` and visible content as a bug.

Place `<ai>` blocks as close as possible to the content or interaction they govern. Instructions about an OAuth flow belong near the OAuth control or documentation section, not at the top of the page. Instructions about a form submission belong near the form, not in a global page summary. Local placement lets the consuming agent encounter the rule at the moment it needs the rule.

This markup places the `<ai>` block in the same section as the form. The numeric limits stay on the control.

```html
<section>
  <h2>Seat count</h2>
  <p>This form asks for a seat count from 1 to 20.</p>
  <form action="/quotes" method="post">
    <label for="seats">Seats</label>
    <input id="seats" name="seats" type="number" required min="1" max="20">
    <ai id="seats-summary" lang="en">
      This form asks for a seat count from 1 to 20.
    </ai>
  </form>
</section>
```

**Recommended tooling:**

- Build-time linting that diffs `<ai>` text against visible text and flags semantic divergence.
- CI tests that snapshot `<ai>` views across fingerprints (User-Agent, locale, geographic region) and fail on unexplained variation.
- Editorial review processes that update `<ai>` content alongside visible content as a matter of process discipline.

## Validity and Fitness Guidance

Use native HTML validation primitives for structural validity, and use `<ai>` for experiential fitness. Required fields, types, regex patterns, minimum lengths, maximum lengths, and input modes belong on the form controls. Tone, density, summary shape, clarification rules, and context inclusion requirements belong in adjacent `<ai>` content.

Do not place paragraph-length agent instructions in `title`, `placeholder`, `aria-label`, `aria-description`, or `aria-describedby` text. Those attributes serve human-facing and accessibility-facing purposes, and overloading them with prompt-style instructions makes the document worse for assistive technology users.

When an interaction can fail because user input is underspecified, state the self-correction rule explicitly in `<ai>` content: what the agent should check, what condition requires clarification, and what action must be avoided until clarification occurs. This guidance does not replace server validation; it reduces avoidable invalid or unfit submissions before the agent acts.

## `<ai>` is Not Confidential

`<ai>` content is queryable via the DOM by any script in the page and is included in the result of `Document.getAgentReadableView()`. The element does not provide confidentiality and must not be used to hide information from non-technical users while exposing it to agents.

If content must not be exposed to agents, place it in `<noai>` (which excludes it from the agent-readable view but renders normally to humans) or omit it from the document entirely.

## Personally-Identifiable Information

Personally-identifiable information, sensitive personal data, and content subject to regulatory restrictions (GDPR, CCPA, HIPAA) should not be placed in `<ai>` content unless the same information is present in the visible page and the author has documented the regulatory basis for exposure to agent consumers.

`<ai>` content is exposed to agents that may forward content to third-party LLM providers. Authors are responsible for the regulatory consequences of this transfer, including data-protection-impact-assessment and consent-tracking obligations under applicable jurisdictions.

## Static Authoring Recommended

Static `<ai>` content is recommended over dynamic content. Dynamic `<ai>` content (varied by User-Agent, IP, or session) creates a cloaking surface that auditing tools cannot easily detect.

When dynamic `<ai>` content is required (for example, a personalized agent context for a logged-in user), the author should document the variation explicitly and ensure that no fingerprint-keyed variant violates the *Faithful Representation* requirement.

## Naming and Identification

`<ai>` and `<noai>` blocks may carry standard global attributes including `id`, `class`, `lang`, and `dir`:

- `id` is recommended when the block is the target of an `aria-details` reference.
- `lang` and `dir` should be set if the `<ai>` content language differs from the document language. Markdown's existing handling of bidirectional text and non-Latin scripts applies.
- `class` may be used for tooling identification (test selectors, build-time linters).

ARIA attributes are not permitted on `<ai>`. ARIA attributes valid on a generic flow-content container are permitted on `<noai>`.

## Anti-Pattern Summary

The following anti-patterns appear in [risks-and-mitigations.md](./risks-and-mitigations.md) §8 and are reproduced here for authoring reference:

- Placing essential information only in `<ai>`. Both audiences lose. `<ai>` is supplementary, never primary.
- Wrapping `<main>` or other primary content in `<noai>`. Agents receive nothing; the primitive's purpose is defeated.
- Using `<ai>` as a confidentiality mechanism. `<ai>` is queryable by anyone; it is not confidential.
- Allowing drift between `<ai>` and visible content over time. Author processes must treat the two as a single editorial unit.
- Placing interaction-specific rules only in a site-level file when the governed interaction appears deeper in the document or workflow.
- Embedding personally-identifiable information in `<ai>` not present in visible content. Regulatory exposure under GDPR / CCPA.
- Inconsistency between `<ai>` content and visible content even with positive authorial intent.
- Authoring `<ai>` content as agent prompts or instructions intended to manipulate agent behavior toward users. The specification classifies `<ai>` content as untrusted author content; agents will not honor instructions placed in `<ai>` blocks.
