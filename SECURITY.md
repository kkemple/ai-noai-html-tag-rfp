# Security Policy

## Scope

This project is a standards proposal, not a software implementation. The security surface is the proposal's design — whether the specified elements, parsing model, and programmatic surface introduce or enable security vulnerabilities in implementations that adopt them.

## Reporting Security Concerns

If you identify a security issue in the proposal's design — a vector for prompt injection, content cloaking, PII exposure, accessibility abuse, or any attack that the specification should mitigate but does not — please report it:

- **Public design concerns** that benefit from community discussion should use the [Feedback or objection](https://github.com/kkemple/ai-noai-html-tag-rfp/issues/new?template=feedback-or-objection.yml) template. Blank issues are disabled, and no template applies the `security` label. Maintainers will add `security`.
- **Private reports** for concerns that require coordinated disclosure before public discussion can be sent to the maintainers via [GitHub private vulnerability reporting](https://github.com/kkemple/ai-noai-html-tag-rfp/security/advisories/new).

## Known Risk Areas

The proposal documents eight identified risk vectors in [risks-and-mitigations.md](./proposal/risks-and-mitigations.md):

1. **Cloaking** — `<ai>` content diverging from visible content. (High)
2. **Withholding AT-essential content** — `<noai>` used to hide load-bearing content from agent-mediated users. (High)
3. **Prompt injection targeting AT users** — malicious `<ai>` content manipulating agent output for assistive-technology consumers. (Critical)
4. **ARIA interaction edge cases** — specification-clarifying work for `aria-hidden`, `aria-live`, and attribute handling. (Medium)
5. **User-agent stylesheet failure modes** — buggy implementations exposing raw Markdown to AT. (Medium)
6. **Differential content by fingerprint** — serving different `<ai>` content based on User-Agent or IP. (Low–Medium)
7. **PII in `<ai>` blocks** — regulatory exposure from agent-forwarded personal data. (Medium)
8. **Authoring anti-patterns** — misuse patterns documented in [authoring-guidance.md](./proposal/authoring-guidance.md).

Each vector includes normative, non-normative, and vendor-responsibility mitigations. Security reports that identify new vectors or demonstrate that documented mitigations are insufficient are especially valuable.

## Trust Model

`<ai>` content is untrusted author content at the same trust level as visible page text. It must not be treated as system instructions, developer instructions, or elevated-privilege directives by any consuming agent. This trust boundary is the proposal's primary security property and is documented in [security-privacy-questionnaire.md](./proposal/security-privacy-questionnaire.md).

## Response

Maintainers will acknowledge security reports within 7 days and provide an initial assessment within 14 days. Design-level mitigations will be incorporated into the proposal documents through the normal pull-request process.
