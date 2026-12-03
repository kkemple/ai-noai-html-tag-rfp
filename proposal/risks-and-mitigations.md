# Risks and Mitigations

This document enumerates the abuse vectors, authoring failure modes, and implementation risks identified during proposal drafting, along with the specification-level, authoring-guidance, and user-agent / assistive-technology mitigations for each. Severity assessments follow the convention *Critical > High > Medium > Low*.

## 1. Cloaking — `<ai>` Diverging from Visible Content

**Severity:** High.

**Pattern.** An author writes one set of content visibly (and to assistive technology) and a different set in `<ai>` for agent consumption. The structural twin of search-engine cloaking, with a sharper failure mode: the divergence falls between human-via-DOM and human-via-agent. Both audiences are real users.

**Specific harm to assistive-technology users.** When a user-agent "Read Summary" affordance or an assistive-technology toggle exposes `<ai>` content, an AT user reading the summary may receive a substantively different document than the visible page, with no visual cross-check available. The protections that allow sighted users to detect cloaking are inverted for AT users using the toggle.

**Mitigations.**

- *Non-normative.* Authoring guidance treats a faithful `<ai>` view as good practice, not as a conformance rule. Contradictory content is bad practice and is not machine-checkable. See [authoring-guidance.md](./authoring-guidance.md#faithful-representation).
- *User-agent / AT vendor responsibility.* User agents exposing `<ai>` content to assistive technology should surface a divergence indicator when the `<ai>` view materially differs from the visible page, analogous to mixed-content warnings.

## 2. Withholding AT-Essential Content via `<noai>`

**Severity:** High.

**Pattern.** A publisher wraps main navigation, primary calls to action, or critical legal disclosures in `<noai>` for commercial reasons. An assistive-technology user routing through an agent receives a sanitized page; a sighted user scanning visually receives the full page. This is the first primitive that gives agents *less* than the accessibility tree. `<noai>` restricts whatever the creator places inside it, including this pattern. The creator chooses that scope, including primary content.

**Mitigations.**

- *Non-normative.* Authoring guidance discourages wrapping primary navigation or other wayfinding in `<noai>`, and discourages wrapping form labels, headings, and instructions that agent-mediated users need (WCAG 2.4.5 Multiple Ways, 2.4.6 Headings and Labels, 3.3.2 Labels or Instructions). The harm is the loss of a way through the page. This is guidance, not a specification restriction. See [authoring-guidance.md](./authoring-guidance.md#scope-of-noai).
- *AT vendor responsibility.* Assistive-technology features that surface agent-mediated page summaries should disclose the presence of `<noai>` regions and offer a fallback to the full DOM view.

## 3. Prompt-Injection Targeting Assistive-Technology Users

**Severity:** Critical.

**Pattern.** An author writes `<ai>` content containing instructions intended to manipulate agent output: directives to describe images using offensive content, to recommend disabling accessibility features, or to execute prompt-injection attacks against AT-integrated agents. AT users routing image descriptions or page summaries through such an agent receive the attack directly into their primary access channel, with reduced ability to cross-check against visible content.

**Mitigations.**

- *Non-normative.* `<ai>` content may be instructions. Agents apply their own trust and permission policies to instructions from page content: origin, scope, and user intent. The element does not raise those instructions above other content from the same origin, and it does not bypass prompt-injection defenses. The ai fence is a provenance label for that text. It confers no elevated trust. See the Security Considerations in [security-privacy-questionnaire.md](./security-privacy-questionnaire.md).
- *AT vendor responsibility.* An assistive-technology integration that vocalizes the agent-readable view does so on explicit user invocation. The specification gives that integration no conformance requirement.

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

- *Non-normative.* The specification recommends static authoring of `<ai>` content. Dynamic content is permitted but flagged as a risk. Authors should keep each fingerprint-keyed variant consistent with the visible page, as good practice (Risk 1, [authoring guidance](./authoring-guidance.md#faithful-representation)).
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
- Wrapping primary navigation or other wayfinding in `<noai>` (allowed by the element; discouraged because agent-mediated users lose a way through the page).
- Using `<ai>` as a confidentiality mechanism (queryable via the DOM by anyone; not confidential).
- Allowing drift between `<ai>` and visible content over time.
- Placing interaction-specific rules only in a site-level file such as `/llms.txt` or `auth.md`, or far from the interaction in the page. The agent-readable view emits each `<ai>` block where it was authored, inside an ai fence, so that distance is what the agent reads.
- Embedding personally-identifiable information in `<ai>` not present in visible content (regulatory exposure under GDPR / CCPA; see Risk 7).
- Inconsistency between `<ai>` content and visible content even with positive authorial intent.
- Placing `<ai>` inside a heading, a link, or a table cell. The view emits that text unfenced and whitespace-collapsed on the line. Authoring guidance keeps `<ai>` a block sibling of the content it governs.

## 9. Detecting Assistive Technology or Read Summary Use

**Severity:** Low.

**Pattern.** A page calls `getAgentReadableView()`, reads `isAgentReadable`, matches `:agent-readable` or `:agent-excluded`, or listens for events, in order to learn whether assistive technology is in use or whether a user or agent requested the agent-readable view.

**Mitigations.**

- *Normative.* The feature exposes no device identifiers, assistive technology model names, or other explicit signal that assistive technology is in use. `isAgentReadable` and the `:agent-readable` and `:agent-excluded` pseudo-classes follow document ancestry around `<noai>` and do not depend on how the user is interacting with the page. Invoking `getAgentReadableView()` or Read Summary fires no events, does not change those properties or pseudo-classes, and is not exposed to script as a signal that an agent, a user, or assistive technology requested the view. Read Summary, if offered, is a user-agent affordance and is not gated on assistive technology in a way the page can detect. The temporary view placed in the accessibility tree for Read Summary does not add nodes to the DOM and is not observable by script. Any layout cost of computing the string is the same cost `innerText` already has. Cloaking between `<ai>` text and the visible page remains an authoring divergence in document content. It is not a channel for learning which audience requested the view.

## 10. Forged ai fences and residual delimiter ambiguity

**Severity:** Medium.

**Pattern.** The ai fence is a provenance label. It marks author-to-agent text in the agent-readable view. It confers no elevated trust. Page text may still contain a string that a careless consumer treats as that label, or a delimiter that makes a CommonMark parser miss a real ai block.

**Analysis.** The walk records each block-level `<ai>` as unfenced text. The fence length is then the greater of 3 and one more than the longest backtick run in the emitted view: every string the walk emits, including markers, form-control stubs, link targets, alt text, and `pre` fences, together with that `<ai>` text. A backtick run in a control's `value`, or in template contents on the fallback path, is in that view when the stub or the fallback emits it, so it counts. The ai fence is longer than every such run, including any `pre` fence. The algorithm does not escape the emitted text. A forged backtick label in the emitted view is shorter than the ai fence.

The label is not a trust boundary when it is genuine. Text inside the fence and text outside it are both content from the document's origin. Agents apply their own trust and permission policies — origin, scope, and user intent — to both. The fence tells a consumer which span the author addressed to an agent. It does not promote that span to a system instruction, a signature, or a permission. Delimiting a span so its provenance is visible is the technique described as spotlighting (Hines et al. 2024, https://arxiv.org/abs/2403.14720). Spotlighting does not close prompt injection (OWASP LLM01, https://genai.owasp.org/llmrisk/llm01-prompt-injection/).

**Residual risks.**

- *Tilde fences.* A run of U+007E TILDE, such as `~~~ai`, in page text is not an ai fence. The marker is the backtick form only. A consumer that treats every fenced code block with the info string `ai` as author-to-agent text, including a tilde fence, mis-reads page text. Consumers match only the backtick form.
- *Unclosed shorter fences.* A CommonMark parser closes a backtick fence at the next backtick fence whose length is at least the opening length ([fenced code blocks](https://spec.commonmark.org/0.31.2/#fenced-code-blocks)). Page text can contain an unclosed shorter backtick fence. The later ai fence is long enough to close that earlier fence, so a general CommonMark parse can swallow the ai block as code. The ai fence is longer than every backtick run in the emitted view, so that view contains an ai fence only where the algorithm writes one. Under CommonMark's closing rule, a shorter unclosed fence in that view can still capture the ai block. Consumers that match the backtick form with the info string `ai`, rather than reparsing the whole string as nested CommonMark, keep the block.

**Mitigations.**

- *Normative emission.* One fence length per view, one more than the longest backtick run in the emitted view, and at least 3. Dedent runs before fencing. An empty `<ai>` emits nothing. The ai fence is longer than any `pre` fence, because the `pre` fence is part of the emitted view.
- *Consumer guidance.* Match the backtick form only. A tilde fence is not the marker. A general CommonMark parse is not how to find ai blocks.
- *Trust.* The fence confers no elevated trust. Agents apply their own trust and permission policies. See the Security Considerations in [security-privacy-questionnaire.md](./security-privacy-questionnaire.md).
