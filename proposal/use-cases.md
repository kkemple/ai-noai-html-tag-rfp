# Use Cases

## Documentation Sites

A developer asks an agent to integrate against an API whose documentation has version-specific warnings, required scopes, and deprecated examples on the same page. Today those rules often live in `/llms.txt`, a separate Markdown endpoint, or hidden MDX blocks that drift from the rendered documentation and sit far from the example they govern. `<ai>` lets the documentation author place generation rules directly beside the affected endpoint or code example, and the agent-readable view emits them there. `<noai>` lets the author exclude feedback widgets and unrelated examples from that same walk.

## Publishers and News Organizations

A publisher wants an article page to remain discoverable while withholding licensed body text, syndicated photography, or paywalled sections from agent consumption. Page-level `noai` meta tags are too blunt because the same page contains metadata, navigation, author bios, captions, and protected article content. `<noai>` lets the publisher draw the boundary around the actual protected region rather than withholding or exposing the whole document.

## Artist Galleries and Creative Portfolios

An artist wants captions, alt text, exhibition dates, and contact information to remain discoverable, but does not consent to agent consumption of the original work. Current workarounds — low-resolution images, watermarks, removing work from indexable pages — damage discovery. Wrapping the work in `<noai>` creates an element-level consent signal while leaving surrounding descriptive text available.

## E-commerce Product Detail Pages

A product page contains specifications, price, availability, recommendations, A/B-tested copy, and session-specific promotions. Schema.org can describe the product, but it does not carry agent-facing directives such as whether to mention a current promotion or how to summarize compatibility constraints. `<ai>` can provide local generation guidance for the product decision, emitted beside that decision, and `<noai>` can exclude dynamic recommendation widgets and personalization modules from the same walk.

## Internal Enterprise Applications

An internal assistant reads a procurement, HR, incident-management, or admin workflow page on behalf of an employee. The page contains workflow-specific rules and a large amount of chrome: admin controls, empty states, analytics beacons, step indicators, and transient validation messages. `<ai>` can explain the workflow decision, required handoff, or API-preferred route, while `<noai>` removes chrome that otherwise consumes context and increases extraction error.

## Authentication and Human-Gated Workflows

A workflow reaches a login form, registration step, OAuth consent screen, passwordless email step, or CAPTCHA. The correct behavior may be to use a native API, open an OAuth flow with specific scopes, request human action, or stop. Root-level files such as `auth.md`, `AGENTS.md`, and `/llms.txt` can describe that policy, but the agent may encounter the boundary thousands of tokens after reading the file. A co-located `<ai>` block keeps the authentication instruction at the point of use. The view emits that block where it was authored, so the instruction stays next to the boundary in the text the agent reads. A surrounding `<noai>` block can prevent the CAPTCHA widget or security chrome from being treated as task content.

## Forms and Constrained Submissions

A support-ticket form, quote request, configuration manifest, or onboarding screen imposes structural constraints through HTML attributes and server validation, but the author also needs experiential constraints: summary length, tone, density, required context, and clarification behavior. Native form attributes determine validity; a neighboring `<ai>` block determines fitness. The agent-readable view emits that block beside the form, where it was authored. The agent can check both before submitting, revise its output locally, or ask the user for missing information before interacting with the form.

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

The view of this section emits the instructions immediately before the form fields. Each visible control contributes a short stub of its label and type, on the same line as its label under the user-agent stylesheet. The banner, CAPTCHA, and submit button are skipped. Navigation stays in the view. The same output is in the [specification draft](./proposal.md#examples).

## Accessibility Integrations

A user-agent or assistive-technology integration can show a "Read Summary" view for a dense page. Read Summary uses the in-place agent-readable view of the subtree the affordance targets. The walk emits every `<ai>` element it reaches where that element was authored. Current workarounds require separate accessible versions, heuristic reader modes, or ARIA attributes that were not designed to carry summary-level content. An `aria-details` link can still point at one human-readable `<ai>` block. That link is separate from Read Summary.

## Developer Tooling and IDE Integration

An IDE or code-aware agent reads a documentation page while generating code. Without a native primitive, the tool scrapes the full page, guesses which code block is current, and carries boilerplate into context. With `<ai>`, the IDE can prefer the local generation rules and version notes, which the view emits where the author placed them, while still falling back to visible content outside `<noai>`.

## Search and Indexing

Search engines and AI-assisted answer surfaces can use `<ai>` content as a clean extraction aid while continuing to index the rendered page for ranking, snippets, and quality signals. Divergence between `<ai>` content and visible content remains measurable, which gives indexing systems a way to penalize cloaking rather than rewarding hidden prompt stuffing.

## Multi-Modal Content

A page contains a canvas visualization, 3D scene, embedded video player, or interactive diagram that does not translate into text without specialized analysis. Agents currently spend context trying to denoise the rendered object or hallucinate descriptions from surrounding prose. `<noai>` lets the author exclude the object from the agent-readable view, and `<ai>` can provide a textual description or operation summary, emitted where the author placed it.
