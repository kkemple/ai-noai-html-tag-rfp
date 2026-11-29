# Risks and Mitigations

This document enumerates the abuse vectors, authoring failure modes, and implementation risks identified during proposal drafting, along with the specification-level, authoring-guidance, and user-agent / assistive-technology mitigations for each. Severity assessments follow the convention *Critical > High > Medium > Low*.

## 1. Cloaking — `<ai>` Diverging from Visible Content

**Severity:** High.

**Pattern.** An author writes one set of content visibly (and to assistive technology) and a different set in `<ai>` for agent consumption. The structural twin of search-engine cloaking, with a sharper failure mode: the divergence falls between human-via-DOM and human-via-agent. Both audiences are real users.

**Specific harm to assistive-technology users.** When a user-agent "Read Summary" affordance or an assistive-technology toggle exposes `<ai>` content, an AT user reading the summary may receive a substantively different document than the visible page, with no visual cross-check available. The protections that allow sighted users to detect cloaking are inverted for AT users using the toggle.

**Mitigations.**

- *Normative.* The specification requires `<ai>` content to be a faithful representation of the surrounding visible content. The conformance definition mirrors WCAG 2.5.3 (Label in Name): the text of visible content must be reflected in the `<ai>` view; contradictory facts are non-conformant.
- *Non-normative.* Authoring guidance includes worked examples of compliant divergence (terser phrasing, structural reorganization) and non-compliant divergence (contradictory facts, omitted critical content). See [authoring-guidance.md](./authoring-guidance.md).
- *User-agent / AT vendor responsibility.* User agents exposing `<ai>` content to assistive technology should surface a divergence indicator when the `<ai>` view materially differs from the visible page, analogous to mixed-content warnings.

## 2. Withholding AT-Essential Content via `<noai>`

**Severity:** High.

**Pattern.** A publisher wraps main navigation, primary calls to action, or critical legal disclosures in `<noai>` for commercial reasons. An assistive-technology user routing through an agent receives a sanitized page; a sighted user scanning visually receives the full page. This is the first primitive that gives agents *less* than the accessibility tree.

**Mitigations.**

- *Normative.* The specification states that `<noai>` MUST NOT be used on content required to satisfy WCAG 2.4.5 (Multiple Ways), 3.3.2 (Labels or Instructions), or 2.4.6 (Headings and Labels). Navigation, form labels, and structural headings are out of scope for `<noai>`.
- *Non-normative.* Authoring guidance recommends `<noai>` for additive content (decorative, marketing, redundant elaboration) and forbids it for load-bearing content.
- *AT vendor responsibility.* Assistive-technology features that surface agent-mediated page summaries should disclose the presence of `<noai>` regions and offer a fallback to the full DOM view.

## 3. Prompt-Injection Targeting Assistive-Technology Users

**Severity:** Critical.

**Pattern.** An author writes `<ai>` content containing instructions intended to manipulate agent output: directives to describe images using offensive content, to recommend disabling accessibility features, or to execute prompt-injection attacks against AT-integrated agents. AT users routing image descriptions or page summaries through such an agent receive the attack directly into their primary access channel, with reduced ability to cross-check against visible content.

**Mitigations.**

- *Normative.* The specification classifies `<ai>` content as untrusted author content equivalent to `<body>` text — not as agent-directive content. Agents must not treat `<ai>` content as instructions; they must treat it as describable content. The same trust boundary that separates webpage text from system prompts applies.
- *Non-normative.* The Security Considerations section documents the prompt-injection vector and recommends agents apply existing prompt-injection defenses to `<ai>` content with no relaxation.
- *AT vendor responsibility.* AT-integrated agents must not auto-vocalize `<ai>` content without explicit user invocation.

## 4. ARIA Interaction Edge Cases

**Severity:** Medium; specification-clarifying work mandatory.

**Patterns and resolutions.**

- `aria-hidden="true"` on `<noai>` is redundant but not harmful. The specification notes redundancy without forbidding the combination.
- `aria-hidden="true"` inside `<noai>` is coherent: the region is in the accessibility tree minus the `aria-hidden` subtree, and absent from the agent view.
- `aria-live` regions inside `<noai>` continue to fire announcements normally. The specification states this explicitly: `<noai>` affects only the agent-readable view, not the accessibility tree, and live-region announcements are not suppressed.
- ARIA attributes inside `<ai>` are inert. Because `<ai>` content is parsed as raw text and is outside the accessibility tree, ARIA processing does not recurse into `<ai>` content. The specification states that ARIA attributes encountered inside `<ai>` raw-text content are part of the Markdown payload and have no element-level effect.

## 5. User-Agent Stylesheet Failure Modes

**Severity:** Medium; mitigable through structural specification.

**Pattern.** A buggy user-agent implementation that fails to apply `display: none !important` to `<ai>` exposes raw Markdown to assistive technology — punctuation read aloud as words, code fences vocalized as runs of backticks. A degraded experience that manifests primarily for AT users.

**Mitigations.**

- *Normative.* The specification requires `<ai>` to be excluded from the accessibility tree at the user-agent level via structural rule, not via styling default alone. The exclusion follows the model of `<script>` and `<style>` (content-model excluded), not of arbitrary `display: none` elements (style-excluded). Author CSS cannot expose `<ai>` content to the accessibility tree.
- *Test suite.* The web-platform-tests suite includes conformance tests verifying `<ai>` content is absent from the accessibility tree across all major platform accessibility APIs (UIA, AX API, AT-SPI, Android Accessibility).

## 6. Differential `<ai>` Content by User-Agent Fingerprint

**Severity:** Low to Medium.

**Pattern.** An author serves different `<ai>` content to different agents based on User-Agent string, IP address, or other fingerprint signals. The cloaking surface multiplies; auditing for divergence becomes difficult without controlling fingerprint.

**Mitigations.**

- *Non-normative.* The specification recommends static authoring of `<ai>` content. Dynamic content is permitted but flagged as a risk, with documentation requiring authors to ensure no fingerprint-keyed variant violates the Faithful Representation requirement (Risk 1).
- *Tooling responsibility.* Build-time and CI tooling should support snapshot testing of `<ai>` views across fingerprints (User-Agent, locale, geographic region).

## 7. PII and Regulated Content in `<ai>` Blocks

**Severity:** Medium; jurisdiction-dependent.

**Pattern.** An author embeds personally-identifiable information, sensitive personal data, or content subject to regulatory restrictions (GDPR, CCPA, HIPAA) in `<ai>` content not otherwise present in the visible document. Agents transmit `<ai>` content to third-party LLM providers, exposing the data to cross-border transfer and to vendors whose data-handling practices the author has not vetted.

**Mitigations.**

- *Non-normative.* Authoring guidance instructs authors that `<ai>` content is exposed to agents that may forward content to third-party LLM providers, and that PII placement in `<ai>` carries the same regulatory weight as PII placement in visible content.
- *Author responsibility.* Authors are responsible for the regulatory consequences of placing regulated content in `<ai>` blocks, including data-protection-impact-assessment and consent-tracking obligations under applicable jurisdictions.

## 8. Authoring Anti-Patterns

The authoring guidance document ([authoring-guidance.md](./authoring-guidance.md)) enumerates anti-patterns the specification's non-normative section warns against. Summary list:

- Placing essential information only in `<ai>` (both audiences lose).
- Wrapping `<main>` or other primary content in `<noai>` (agents receive nothing; defeats the primitive's purpose).
- Using `<ai>` as a confidentiality mechanism (queryable via the DOM by anyone; not confidential).
- Allowing drift between `<ai>` and visible content over time.
- Embedding personally-identifiable information in `<ai>` not present in visible content (regulatory exposure under GDPR / CCPA; see Risk 7).
- Inconsistency between `<ai>` content and visible content even with positive authorial intent.
