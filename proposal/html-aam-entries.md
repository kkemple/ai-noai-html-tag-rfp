# HTML-AAM Entries for `<ai>` and `<noai>`

These entries are proposed additions to the *HTML Accessibility API Mappings 1.0* specification (https://www.w3.org/TR/html-aam-1.0/), §3 "HTML Element Role Mappings." They follow the format and conventions of the existing entries for `<script>`, `<style>`, `<template>`, and `<noscript>`.

## `<ai>`

**Default Role:** No corresponding role.

**ARIA roles, states, and properties:** No `role` attribute permitted. No `aria-*` attributes permitted.

**Accessibility API Mappings:** Not mapped. The element is excluded from the accessibility tree by the user-agent stylesheet rule `ai { display: none !important; }` and by the structural exclusion specified in the HTML Living Standard. The element may be exposed indirectly when referenced as the target of an `aria-details`, `aria-labelledby`, or `aria-describedby` relationship, per WAI-ARIA 1.3 §5.2.7.3. The element may also be exposed when the user agent enters the temporary view produced by `getAgentReadableView` on the subtree a "Read Summary" affordance targets. That view is the same in-place walk: it emits every non-empty `<ai>` element the walk reaches where it was authored, as dedented text inside an ai fence. A user agent may present that fenced block as a callout. The callout is a presentation of a provenance label and confers no elevated trust. An empty `<ai>` emits nothing. An `<ai>` element inside a heading, link text, or table cell is unfenced. On an element the subtree is that element; on `Document` it is the document element, the same scoping `querySelectorAll` and `innerHTML` use for an element. Standard accessibility-tree mappings apply to the temporary view.

**Comments:** Contents are raw text, authored as CommonMark. The user agent does not parse that Markdown. The tokenizer uses the RAWTEXT state, the state used for `<style>`. The DOM interface is `HTMLElement`. Raw text is `textContent`. The element is metadata content, flow content, and phrasing content, analogous to `<script>`. The agent-readable view emits the dedented text where the element was authored, inside an ai fence whose info string is `ai`. The fence is a provenance label. It confers no elevated trust. The element is excluded from the accessibility tree the way `<script>` and `<style>` are.

## `<noai>`

**Default Role:** No corresponding role.

**ARIA roles, states, and properties:** Any role, state, or property valid on a generic flow-content container (equivalent permissions to `<div>`).

**Accessibility API Mappings:** The `<noai>` element itself does not contribute to the accessibility tree. Children are mapped per their own element semantics. The element's exclusion behavior applies only to the agent-readable view from `getAgentReadableView` on a subtree that contains it. That walk skips the `<noai>` subtree and continues with the content around it. Invoking the method on a `<noai>` element, or on an element inside one, returns the empty string, matching `isAgentReadable`. The DOM interface is `HTMLElement`. Rendering, accessibility-tree exposure, and assistive-technology behavior of descendants are unaffected. `aria-live` regions within `<noai>` continue to announce normally.

**Comments:** `<noai>` does not relieve any WCAG obligation that applies to its descendants. A `<canvas>`, `<img>`, or interactive control wrapped in `<noai>` retains its accessibility-tree semantics and its conformance obligations. The creator chooses what `<noai>` contains, including content covered by WCAG 2.4.5, 2.4.6, or 3.3.2. Authoring guidance discourages wrapping primary navigation, other wayfinding, form labels, and headings, because agent-mediated users lose a way through the page. See [authoring-guidance.md](./authoring-guidance.md#scope-of-noai).

## Related Specifications

- WAI-ARIA 1.3: https://www.w3.org/TR/wai-aria-1.3/
- ARIA in HTML: https://www.w3.org/TR/html-aria/
- CORE-AAM 1.2: https://www.w3.org/TR/core-aam-1.2/
- HTML-AAM 1.0: https://www.w3.org/TR/html-aam-1.0/
- Accessibility Object Model (WICG): https://wicg.github.io/aom/
- WCAG 2.2: https://www.w3.org/TR/WCAG22/

## Cross-Specification Coordination

Implementation of this proposal requires coordinated changes across the following specifications.

- **HTML Living Standard.** Add element definitions for `<ai>` and `<noai>`, the parsing model (RAWTEXT for `<ai>`), `getAgentReadableView` on `Element` and `Document` defined from the `innerText` rendered text collection steps, `isAgentReadable`, and the `:agent-readable` and `:agent-excluded` pseudo-classes, defined in HTML the way `:defined` and `:open` are. Add the user-agent stylesheet rule `ai { display: none !important; }` to §15 "Rendering" (UA stylesheet appendix).
- **HTML Accessibility API Mappings 1.0.** Add the entries above to §3 "HTML Element Role Mappings."
- **ARIA in HTML.** Add `<ai>` to the "No corresponding role" table (parallel to `<script>` and `<style>`). Add `<noai>` to the flow-content table with transparent default semantics (parallel to `<div>`).
- **Accessibility Object Model (optional).** Read Summary is a user-agent affordance over `getAgentReadableView()`. It does not depend on the Accessibility Object Model. Specify a `readableSummary` extension if the "Read Summary" affordance is exposed as an AOM-level property rather than as a user-agent-internal feature.
- **CORE-AAM 1.2.** No amendment required; existing exclusion rules in §3.3 apply automatically.
- **WAI-ARIA 1.3.** No amendment required; existing §5.2.7.3 ("Excluding the subtree of a hidden element") covers the `aria-details`-through-hidden case.

## Conformance Test Requirements

The web-platform-tests suite must include conformance tests verifying:

- `<ai>` content is absent from the accessibility tree across all major platform accessibility APIs (UIA, AX API, AT-SPI, Android Accessibility) under default user-agent behavior.
- `<ai>` content is exposed to the accessibility tree when referenced by `aria-details` from a visible element, per WAI-ARIA 1.3 §5.2.7.3.
- `<noai>` does not modify the accessibility tree exposure of its descendants.
- `aria-live` regions within `<noai>` continue to announce mutations.
- The user-agent stylesheet rule `ai { display: none !important; }` cannot be overridden by author CSS in a manner that exposes `<ai>` content to the accessibility tree.
