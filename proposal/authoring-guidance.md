# Authoring Guidance

This document collects non-normative authoring guidance for the `<ai>` and `<noai>` elements. The patterns and anti-patterns below are recommendations for authors and tooling; they are not required for specification conformance, but they are required for the proposal's practical safety, accessibility, and effectiveness goals.

## Faithful Representation

Good practice is to keep `<ai>` content a faithful representation of the surrounding visible content. The comparison is WCAG 2.5.3 (Label in Name): terser phrasing is fine; structural reorganization is fine; contradictory facts and omitted critical content are bad practice. This is authoring advice. It is not a specification requirement, and it is not machine-checkable, in the same way that dark patterns aimed at screen readers are bad practice and not machine-checkable.

## Indentation in `<ai>`

Authors can indent the text inside `<ai>` to the level of the surrounding markup. The agent-readable view dedents that text before it fences it: it drops leading and trailing blank lines, and it removes the common leading whitespace from every line. Whitespace that is not shared by every non-blank line stays. Line breaks and spaces inside the text stay. The dedented text is then placed inside an ai fence, a backtick fence whose info string is `ai`. The fence length is one number for the whole view, longer than every grave-accent run in the page text, in `href` and `alt` values, and in `<ai>` text. A code fence the author writes inside `<ai>` is part of that text. Those backtick runs count toward the fence length, so the outer fence is longer, and authors can write CommonMark code fences inside `<ai>`.

```html
<section>
  <ai>
    ## Generation rules
    - Keep the summary to three bullets.
  </ai>
</section>
```

The view of this section is the dedented heading and list item, inside an ai fence. The fence length is 3:

````markdown
```ai
## Generation rules
- Keep the summary to three bullets.
```
````

**Sound divergence:**

- Visible page contains a long narrative; `<ai>` contains a five-bullet summary of the same narrative.
- Visible page contains a code example with surrounding prose; `<ai>` contains the code example with rules an agent should apply when generating similar code.
- Visible page contains an interactive widget; `<ai>` contains a textual description of what the widget does and the steps a user takes to operate it.

**Bad practice:**

- Visible page recommends Library A; `<ai>` recommends Library B.
- Visible page contains a deprecation warning; `<ai>` omits the warning.
- Visible page contains a navigation menu; `<ai>` contains marketing copy not present in the rendered document.

## Place `<ai>` as a block sibling

Place an `<ai>` element as a block sibling of the content it governs: a child of the section, the form, or another container, beside the heading, paragraph, or control. The view then emits a fenced block at that position, blank-line separated from the neighboring blocks.

An `<ai>` element inside a heading, inside link text, or inside a table cell is in a single-line marker. The view emits its dedented text unfenced, on that line, with whitespace collapsed. The block boundary is lost. Keep the element out of those positions.

```html
<h2>Status <ai>prefer the current API</ai></h2>
```

The view of this heading is one line, with the `<ai>` text collapsed into it:

```markdown
## Status prefer the current API
```

## Scope of `<noai>`

`<noai>` restricts anything inside it. What goes inside is the content creator's choice, including primary content and an entire document body. Wrapping `<main>` is a fair authorial choice. See the [publisher](./use-cases.md#publishers-and-news-organizations) and [artist](./use-cases.md#artist-galleries-and-creative-portfolios) use cases, and the [FAQ](./faq.md#wont-every-publisher-just-wrap-their-entire-body-in-noai).

**Common uses:**

- Decorative content.
- Interactive widgets that do not translate into prose (3D scenes, canvas elements, complex form state).
- Dynamic recommendation widgets, A/B-tested copy, session-specific personalization.
- Site chrome such as footers and advertising.
- Licensed, paywalled, or original work the creator chooses to withhold.

**Discouraged practice:**

Wrapping primary navigation or other wayfinding in `<noai>` is allowed. It is discouraged because it harms agent-mediated users compared with people who use the page directly. Those users lose a way through the page (WCAG 2.4.5 Multiple Ways, 2.4.6 Headings and Labels). The same harm applies to form labels, headings, and instructions those criteria and WCAG 3.3.2 (Labels or Instructions) depend on. This is guidance, not a specification restriction. See [risks-and-mitigations.md](./risks-and-mitigations.md) §2.

## Plain Language for AT-Surfaced Content

Read Summary shows the agent-readable view of the subtree it targets. That is the same string `getAgentReadableView()` returns for that subtree: one walk that skips every `<noai>` subtree and emits every non-empty `<ai>` element's dedented text where that element was authored, inside an ai fence. A user agent may present that fenced block as a callout. On an element the subtree is that element. On `Document` the subtree is the document element. An `aria-details` reference points at one `<ai>` element. That link is separate from Read Summary. The callout is a presentation of the provenance label. It confers no elevated trust.

When an author expects people to read an `<ai>` block, that block should read as prose:

- No agent-specific instructions ("always include the X scope") in text meant for people.
- No prompts, role-play scaffolding, or LLM-targeted markup in text meant for people.
- Plain language at or below the lower-secondary education reading level (per WCAG 3.1.5 guidance).
- Faithful to the visible page (per *Faithful Representation*, above).

Separate `<ai>` blocks are useful when one block is a human-readable summary and another is agent instructions. `aria-details` can point at the summary. The view emits each block where it was authored, inside an ai fence, so in the markup below the summary appears before the directives. Read Summary uses that same output, including the agent-instruction block.

This markup shows an `aria-details` link to the summary block. `id`, `class`, `lang`, and `dir` are global attributes the [Naming and Identification](#naming-and-identification) section allows on `<ai>`.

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

`<ai>` content lives in the same source file as the visible content it supplements. The contract's primary advantage over `/llms.txt`, `auth.md`, and similar separate-file workarounds is the reduction of both production drift and context distance. Drift is a stale rule. Context distance is a rule that sits far from the content it governs, as those root-level files do. Authors should keep `<ai>` content consistent with the visible content it supplements.

Place `<ai>` blocks as close as possible to the content or interaction they govern. Instructions about an OAuth flow belong near the OAuth control or documentation section, not at the top of the page. Instructions about a form submission belong near the form, not in a global page summary. The agent-readable view emits each block where it was authored, inside an ai fence, interleaved with the extracted content around it. The author's placement is what the agent sees.

This markup places the `<ai>` block in the same section as the form, as a block sibling of the controls. The numeric limits stay on the control. Under the user-agent stylesheet the view of this section is the heading, the paragraph, the label, a stub for the number field, and the dedented `<ai>` sentence inside an ai fence where that element was authored:

````markdown
## Seat count

This form asks for a seat count from 1 to 20.

Seats a number field labeled Seats

```ai
This form asks for a seat count from 1 to 20.
```
````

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

- CI tests that snapshot `<ai>` views across fingerprints (User-Agent, locale, geographic region) and fail on unexplained variation.
- Editorial review processes that update `<ai>` content alongside visible content as a matter of process discipline.

## Validity and Fitness Guidance

Use native HTML validation primitives for structural validity, and use `<ai>` for experiential fitness. Required fields, types, regex patterns, minimum lengths, maximum lengths, and input modes belong on the form controls. Tone, density, summary shape, clarification rules, and context inclusion requirements belong in adjacent `<ai>` content.

Do not place paragraph-length agent instructions in `title`, `placeholder`, `aria-label`, `aria-description`, or `aria-describedby` text. Those attributes serve human-facing and accessibility-facing purposes, and overloading them with prompt-style instructions makes the document worse for assistive technology users.

When an interaction can fail because user input is underspecified, state the self-correction rule explicitly in `<ai>` content: what the agent should check, what condition requires clarification, and what action must be avoided until clarification occurs. This guidance does not replace server validation; it reduces avoidable invalid or unfit submissions before the agent acts.

## `<ai>` is Not Confidential

`<ai>` content is queryable via the DOM by any script in the page, including through `textContent` and `querySelectorAll('ai')`, and `getAgentReadableView()` emits the dedented text inside an ai fence where it was authored for any subtree that contains it. The element does not provide confidentiality and must not be used to hide information from non-technical users while exposing it to agents.

If content must not be exposed to agents, place it in `<noai>` (which excludes it from the agent-readable view but renders normally to humans) or omit it from the document entirely.

## Personally-Identifiable Information

Personally-identifiable information, sensitive personal data, and content subject to regulatory restrictions (GDPR, CCPA, HIPAA) should not be placed in `<ai>` content unless the same information is present in the visible page and the author has documented the regulatory basis for exposure to agent consumers.

`<ai>` content is exposed to agents that may forward content to third-party LLM providers. Authors are responsible for the regulatory consequences of this transfer, including data-protection-impact-assessment and consent-tracking obligations under applicable jurisdictions.

## Static Authoring Recommended

Static `<ai>` content is recommended over dynamic content. Dynamic `<ai>` content (varied by User-Agent, IP, or session) creates a cloaking surface that auditing tools cannot easily detect.

When dynamic `<ai>` content is required (for example, a personalized agent context for a logged-in user), the author should document the variation explicitly and keep each variant consistent with the visible page, per *Faithful Representation* above.

## Naming and Identification

`<ai>` and `<noai>` blocks may carry standard global attributes including `id`, `class`, `lang`, and `dir`:

- `id` is recommended when the block is the target of an `aria-details` reference.
- `lang` and `dir` should be set if the `<ai>` content language differs from the document language. Markdown's existing handling of bidirectional text and non-Latin scripts applies.
- `class` may be used for tooling identification (test selectors, build-time linters).

ARIA attributes are not permitted on `<ai>`. ARIA attributes valid on a generic flow-content container are permitted on `<noai>`.

## Anti-Pattern Summary

The following anti-patterns appear in [risks-and-mitigations.md](./risks-and-mitigations.md) §8 and are reproduced here for authoring reference:

- Placing essential information only in `<ai>`. Both audiences lose. `<ai>` is supplementary, never primary.
- Wrapping primary navigation or other wayfinding in `<noai>`. The element allows it. It harms agent-mediated users, who lose a way through the page. See [risks-and-mitigations.md](./risks-and-mitigations.md) §2.
- Using `<ai>` as a confidentiality mechanism. `<ai>` is queryable by anyone; it is not confidential.
- Allowing drift between `<ai>` and visible content over time. Author processes must treat the two as a single editorial unit.
- Placing interaction-specific rules only in a site-level file, or far from the interaction in the page. The view emits each `<ai>` block where it was authored, inside an ai fence, so that distance is what the agent reads.
- Embedding personally-identifiable information in `<ai>` not present in visible content. Regulatory exposure under GDPR / CCPA.
- Inconsistency between `<ai>` content and visible content even with positive authorial intent.
- Using `<ai>` instructions to manipulate an agent into harming the user. Instructions are legitimate page content. Agents apply their own trust and permission policies — origin, scope, and user intent — to them. The element does not grant elevated privilege. The ai fence does not grant it either.
- Placing `<ai>` inside a heading, a link, or a table cell. The view emits that text unfenced and whitespace-collapsed on the line. Keep `<ai>` a block sibling of the content it governs.
