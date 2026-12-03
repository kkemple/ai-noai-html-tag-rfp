# Frequently Asked Questions

## Why an element instead of an attribute?

`popover` is an attribute because it modifies the presentation and behavior of an existing element for the same human consumer. Agent-readable content serves a different consumer with a different parse mode and a separate construction algorithm. The `<script>` and `<style>` precedent is direct: when a consumer needs raw-text content outside ordinary rendering, HTML uses an element. The full argument lives in [considered-alternatives.md](./considered-alternatives.md).

## Why `<ai>` instead of `<llm>`, `<agent>`, or `<context>`?

AI is the umbrella category; LLMs and agents are specific components within it. An LLM is a current model architecture; an agent is a current runtime harness around a model. Both will evolve. Neither is what reads the page in the general case — what reads the page is "AI" in the broadest sense, and the vernacular has already settled there. `<llm>` ties the element to one model architecture and dates itself the moment a successor lands. `<agent>` names a runtime pattern rather than the consumer category, and would mis-name model-direct or post-agent consumption. `<context>` is too generic and collides with established meanings in framework ecosystems. `<ai>` names the consumer at the correct altitude of abstraction and matches the cadence of foundational HTML tags.

## Why isn't `<noai>` redundant with `robots.txt` or `<meta name="robots" content="noai">`?

Robots directives are page-level; `<noai>` is element-level. A single document routinely contains both content the author is willing to share and content the author is not willing to share. Page-level signals cannot draw the line at the actual content boundary.

## Bad-actor crawlers will ignore `<noai>`. What's the point?

The same critique applies to `robots.txt`, `data-nosnippet`, and the `noai`/`noimageai` meta tags publishers shipped in 2023 and 2024. None of those are technical barriers; all of them are legal-normative signals that courts, regulators, and platform policies can reference. The standardization is the value, even when honoring it is voluntary.

## Won't every publisher just wrap their entire body in `<noai>`?

Some will. That is a fair authorial choice and reflects a real preference about how content should circulate in the agentic web. `<noai>` restricts whatever the creator places inside it, including primary content and an entire document body. The proposal does not force trade. It standardizes how the trade is declared.

Wrapping primary navigation or other wayfinding is allowed. Authoring guidance discourages it, because agent-mediated users lose a way through the page. See [Scope of `<noai>`](./authoring-guidance.md#scope-of-noai).

## How does this interact with `robots.txt` and crawler directives?

The mechanisms are complementary. Page-level robots directives govern fetch and indexing. `<ai>` and `<noai>` govern element-level treatment within fetched documents. A site can use both.

## How does this interact with C2PA / content credentials?

The mechanisms are complementary. C2PA addresses provenance; `<noai>` addresses agent-consumption consent. Future integration work is plausible but not required for the initial specification.

## What about Schema.org / JSON-LD?

Schema.org describes what content *is*: a Product, an Article, a Person, or an Event. `<ai>` describes how an agent should treat the local content. They coexist at different layers.

## Why not just standardize `/llms.txt`?

A separate file drifts from the source of truth, fragments analytics and indexing, and provides no opt-out mechanism. It also has the wrong placement for long-running workflows. The agent may read `/llms.txt` at the beginning of a session, then reach the relevant form, OAuth screen, or content boundary much later after the instruction has moved far away in context. The proposal puts the agent-readable surface back in the canonical document, at the element it governs. The view emits that element's text where the author placed it, inside an ai fence, so the rule stays next to the content it governs.

## Why not use `auth.md`, `AGENTS.md`, or another root-level protocol for agent workflows?

Root-level protocols are useful for broad orientation, but they do not solve element-level execution. Authentication, registration, CAPTCHA handoff, and constrained form submission happen at specific boundaries inside a page or workflow. Instructions about those boundaries lose reliability when they are stored in a site-level file and consumed long before the boundary appears. `<ai>` is local: the instruction sits beside the login form, OAuth flow, or submission target. The agent-readable view emits the block at that position, inside an ai fence, so the author's placement is what the agent sees when it makes the decision.

## Is this just an AI-industry feature?

No. The opt-out half is the load-bearing piece for non-AI-industry adoption. `<noai>` is what publishers, artists, and rights-holders need from the web platform, and it does not exist in any standardized form today.

## Does this conflict with Web Environment Integrity (WEI) or other rejected proposals?

No. WEI was an attestation feature that gave servers a signal about the client environment. This proposal is the opposite shape: authors declaring intent about their content, with no client-side attestation, no server-side enforcement, and no integrity claims.

## How does an agent actually construct the agent-readable view?

`getAgentReadableView()`, on `Element` and `Document`, returns a Markdown string. On an element the subtree is that element, as with `querySelectorAll` and `innerHTML`. On `Document` the subtree is the document element. Before the walk, the algorithm chooses one ai fence length for the view: the greater of 3 and one more than the longest run of U+0060 GRAVE ACCENT in the descendant text content of the root, in the `href` and `alt` values of the root and its descendants, and in any `<ai>` text. The walk is the rendered text collection steps behind `innerText`, with two modifications: a `<noai>` subtree contributes nothing, and each non-empty `<ai>` element contributes its dedented text where the author wrote it, inside a backtick fence of that length with the info string `ai`, even though `<ai>` is not rendered. An empty `<ai>` contributes nothing. An `<ai>` element inside a heading, link text, or table cell contributes that text unfenced, collapsed onto the line. Other elements contribute what `innerText` would, except for a closed baseline of Markdown markers for headings, lists, links, `<pre>`, tables, images, and form controls. A root that is `<noai>` or inside `<noai>` returns the empty string. A root that is not being rendered, and a tool that does not apply CSS, follow `innerText`'s fallback and use the same fence. The output is the string that algorithm defines, the same as `innerText`. `<ai>` and `<noai>` use `HTMLElement`. Callers find elements with existing selectors, such as `querySelectorAll('ai')`. Read Summary uses that same string for the subtree it targets. A user agent may present a fenced ai block as a callout. The IDL, the steps, and the conformance classes are in the [specification draft](./proposal.md#the-programmatic-surface). Producers that claim to produce the view match the algorithm. Consumers of the string have no conformance requirements.

## Why are `<ai>` blocks fenced, and why is that not a trust boundary?

The fence keeps the author's text one literal block in the Markdown string. Headings, lists, and code fences the author writes inside `<ai>` stay inside that block, because the ai fence is longer than every grave-accent run in the view's text, `href` values, `alt` values, and `<ai>` text. The algorithm does not escape page text. Dedent runs first. The info string is exactly `ai`.

The info string is a provenance label. It marks text the author addressed to an agent. It confers no elevated trust, no signature, and no permission. Text inside the fence and text outside it are both content from the document's origin. Agents apply their own trust and permission policies — origin, scope, and user intent — to both. A callout in Read Summary is a presentation of that label.

The marker is the backtick form only. A tilde fence such as `~~~ai` in page text is not an ai fence. An unclosed shorter backtick fence in page text can make a CommonMark parser treat the real ai fence as the closer of that earlier fence and swallow the block. Consumers match the backtick form with the info string `ai`. [Spotlighting](https://arxiv.org/abs/2403.14720) is the precedent for delimiting a span so a model can see where it came from. The delimiter does not replace the agent's own prompt-injection defenses ([OWASP LLM01](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)). See [risks-and-mitigations.md](./risks-and-mitigations.md#10-forged-ai-fences-and-residual-delimiter-ambiguity).

## Does `<ai>` replace form validation or server-side schemas?

No. Native validation remains responsible for structural validity: required fields, types, patterns, lengths, and server-side acceptance. `<ai>` can carry fitness guidance: tone, density, summary shape, context that should be included, and clarification rules. A well-authored form uses both. The form tells the agent what shape the payload must have; the adjacent `<ai>` block tells the agent what a good payload should be for this interaction.

## What is agentic self-correction in this proposal?

Agentic self-correction is the agent's ability to compare its intended action against local constraints before execution. If the form requires at least fifty characters and the `<ai>` block requires exactly three objective bullets, the agent can check both before submitting. If the user's request is too vague to satisfy the local instructions, the agent can ask for clarification instead of guessing, submitting an unfit payload, and recovering from an opaque error.

## What about nested `<ai>` inside `<noai>` (or vice versa)?

`<ai>` inside `<noai>`: outer wins. The construction algorithm excludes the entire `<noai>` subtree, including any `<ai>` blocks within it. `<noai>` literally appearing inside an `<ai>` block has no parse significance because `<ai>` content is raw text; the inner string is treated as part of the Markdown payload.

## Is the content of `<ai>` trusted by the agent?

`<ai>` content can be instructions. The instruction sits next to the markup it applies to. It has the same trust level as any other content from the document's origin. The element does not elevate trust. The ai fence in the agent-readable view is a provenance label for that text. It marks author-to-agent content and confers no elevated trust. Agents apply their own trust and permission policies — origin, scope, and user intent — to those instructions. The element does not bypass prompt-injection defenses.

## Does `<ai>` work with Shadow DOM?

The method walks child nodes, as `innerText` does, and does not enter a shadow tree. On a shadow host that is being rendered, light-DOM children that are being rendered contribute, and light-DOM children that are not assigned to a slot contribute nothing, because they are not being rendered. Text in the shadow tree is the view of an element inside that tree. `ShadowRoot` does not have `getAgentReadableView()`. A `<noai>` element outside the shadow tree is not an ancestor of nodes inside it.

## Will this break existing pages?

No. The elements are new; the parser changes are additive. Pages that do not use the elements behave identically to today. Pages that do use them gain the contract; nothing existing is removed.

## How does this affect SEO?

Search engines that respect the contract get a cleaner, authoritative surface to index, typically improving extraction quality. Pages remain fully indexable. Divergence between `<ai>` content and surrounding rendered content is a measurable quality signal that crawlers can use for ranking, which discourages SEO spam.
