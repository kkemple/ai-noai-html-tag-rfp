### Explainer

https://github.com/kkemple/ai-noai-html-tag-rfp/blob/main/proposal/explainer.md

### The explainer

- [x] Includes the information requested by the [Explainer Explainer](https://w3ctag.github.io/explainer-explainer/#introduction).
- [ ] Follows the [Web Platform Design Principles](https://www.w3.org/TR/design-principles/).
- [x] Includes or links to answers to the [Security/Privacy Questionnaire](https://www.w3.org/TR/security-privacy-questionnaire/).
- [ ] Describes user research you did to validate the problem and/or design.

### Where and by whom is the work is being done?

- GitHub repo: https://github.com/kkemple/ai-noai-html-tag-rfp
- Primary contacts:
  - Kurtis Kemple (@kkemple), Independent, author
- Organization/project driving the design: Independent
- This work is being funded by: None stated
- Incubation and standards groups that have discussed the design:
  - None yet. `<link to WICG proposal>`
- Standards group(s) that you expect to discuss and/or adopt this work when it's ready: WHATWG HTML (https://github.com/whatwg/html)

### Feedback so far

- Multi-stakeholder feedback:
  - Chromium comments: None yet.
  - Mozilla comments: `<link to Mozilla standards-position>`
  - WebKit comments: `<link to WebKit standards-position>`
  - Developer, implementer, and civil-society review: none yet.
- Major unresolved issues with or opposition to this design: None recorded.

<!-- markdownlint-disable-next-line MD026 -->
### You should also know that...

Specification draft: https://github.com/kkemple/ai-noai-html-tag-rfp/blob/main/proposal/proposal.md

Security and privacy questionnaire: https://github.com/kkemple/ai-noai-html-tag-rfp/blob/main/proposal/security-privacy-questionnaire.md

Use cases: https://github.com/kkemple/ai-noai-html-tag-rfp/blob/main/proposal/use-cases.md

Considered alternatives: https://github.com/kkemple/ai-noai-html-tag-rfp/blob/main/proposal/considered-alternatives.md

Issue tracker: https://github.com/kkemple/ai-noai-html-tag-rfp/issues

No time constraint on this review.

The work is an incubation draft. The explainer records that no user research is in the repository, and that no public positions are recorded. The use cases are anticipated cases. The repository does not record an audit against the Web Platform Design Principles.

`<ai>` is raw text, authored as CommonMark, excluded from the render tree. The user agent does not parse that Markdown. `<noai>` renders normally; the creator chooses its scope. `getAgentReadableView()` walks a subtree with the rendered text collection steps behind `innerText`, omits each `<noai>` subtree, and emits each non-empty `<ai>` element where it was authored. Block-level text is wrapped in one backtick fence whose info string is `ai`. Inside a heading, link text, or table cell, the text is unfenced. The fence is a provenance label and confers no elevated trust. `<ai>` and `<noai>` use `HTMLElement`. The method returns a string and does not throw. Invoking it fires no events and is not exposed to script as a signal that an agent, a user, or assistive technology requested the view.
