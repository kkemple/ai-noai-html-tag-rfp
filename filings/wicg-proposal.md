## Introduction

HTML has no way for an author to say, in the document, which content is for an agent and which is not. Documentation sites, publishers, and applications ship a second surface — `/llms.txt`, a twin Markdown endpoint, an AI-specific subdomain — because the canonical page cannot carry that distinction.

A site-level file drifts from the page as soon as the page changes. It also sits far from the form, login, or passage it governs. An agent that reads the file early in a long task can lose the constraint before it reaches the control. Co-locating the instruction with the content it governs keeps the rule next to that content, in the source and in the text the agent reads.

[Read the complete explainer][explainer]. The specification draft is [proposal.md][spec]. Answers to the W3C security and privacy questionnaire are in [security-privacy-questionnaire.md][questionnaire].

## Use Cases

- **Documentation.** Generation rules and version notes live in `/llms.txt` and drift from the page. An `<ai>` block stays on the page it governs, and the agent-readable view emits it at that point.
- **Publishers.** One article mixes reusable boilerplate and licensed body text. A page-level `noai` meta tag covers the whole page. `<noai>` withholds the region the creator chooses.
- **Forms.** Native attributes express structural validity. A neighboring `<ai>` block carries tone, density, and when to ask for clarification. `<noai>` withholds chrome that is not part of the task.
- **Authentication.** The instruction for a login, OAuth, or CAPTCHA boundary sits at that control, so it is still next to the boundary when the agent arrives.

Further cases are in [use-cases.md][use-cases].

## Proposed Solution

`<ai>` is metadata content, flow content, and phrasing content, as `<script>` is. Its contents are raw text, authored as CommonMark, and excluded from the render tree. The user agent does not parse that Markdown.

`<noai>` is flow content. Its contents render normally and are excluded from the agent-readable view, together with their descendants. The creator chooses the scope, including primary content. A root that is `<noai>`, or inside `<noai>`, produces the empty string. Content outside both is included the way `innerText` includes it, plus a baseline of Markdown markers for headings, lists, links, `pre`, tables, images, and form controls.

`getAgentReadableView()` on `Element` or `Document` returns a Markdown string from one walk. On an element the scope is that element's subtree. On `Document` the scope is the document element. The walk is HTML's rendered text collection steps, the steps behind `innerText`, with two changes: a `<noai>` subtree contributes nothing, and each non-empty `<ai>` element contributes its dedented text where it was authored. An empty `<ai>` contributes nothing. After the walk, each block-level `<ai>` contribution is wrapped in a backtick fence of one length for the view. Inside a heading, link text, or table cell, the text is unfenced and whitespace-collapsed onto that line. The fence length is the greater of 3 and one more than the longest backtick run in the emitted view. The info string is `ai`. The fence is a provenance label. It confers no elevated trust. `<ai>` and `<noai>` use `HTMLElement`. The method returns a string and does not throw. Invoking it fires no events and is not exposed to script as a signal that an agent, a user, or assistive technology requested the view.

A support form shows the placement. The `<ai>` block sits beside the fields it governs. The banner, the CAPTCHA, and the submit button are in `<noai>`.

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

Under the user-agent stylesheet, with no author CSS, `getAgentReadableView()` on that `section` returns the string below. The fence length is 3: the longest backtick run in the emitted view is one, in the code span around `description`. The `<noai>` regions are absent. Navigation remains. The labels and the controls are inline, so each label's text and that control's stub share a line.

````markdown
...customer portal navigation...

```ai
## Agent Instructions: Support Ticket Generation
When filing a ticket on behalf of the user, satisfy these experiential constraints:
- Density: Summarize the core issue in exactly three bullet points.
- Tone: Objective and technical. Remove user emotion from the summary.
- Context: Append the user's current OS and browser version to the `description` payload.
- Self-correction: If the user request is too vague to form three bullets, ask the user for clarification before interacting with this form.
```

Issue Title a text field labeled Issue Title Detailed Description a multiline text field labeled Detailed Description
````

## Feedback (Choose One)

Please provide all feedback below.

I welcome feedback in this thread, but encourage you to file bugs against [the Explainer][explainer].

[explainer]: https://github.com/kkemple/ai-noai-html-tag-rfp/blob/main/proposal/explainer.md "Explainer"
[spec]: https://github.com/kkemple/ai-noai-html-tag-rfp/blob/main/proposal/proposal.md "Specification draft"
[questionnaire]: https://github.com/kkemple/ai-noai-html-tag-rfp/blob/main/proposal/security-privacy-questionnaire.md "Security and privacy questionnaire"
[use-cases]: https://github.com/kkemple/ai-noai-html-tag-rfp/blob/main/proposal/use-cases.md "Use cases"
