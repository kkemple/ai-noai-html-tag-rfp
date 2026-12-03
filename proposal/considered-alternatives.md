# Considered Alternatives

Every proposal for a new HTML element must answer the question that killed `<popup>`: could this be done with an attribute, a meta directive, or an existing primitive instead? The question is the right one. The answer for `<ai>` and `<noai>` is no — and the reasons are structural, not preferential. Each alternative below was considered seriously; each fails for reasons specific to the consumer the proposal serves.

## The Element-versus-Attribute Question

`<popup>` collapsed into the `popover` attribute in 2022 because the *behavior* (modal display, dismissal, anchoring) was orthogonal to *what the thing is* (a `<div>`, a `<menu>`, a `<dialog>`). Authors needed to mark existing semantic elements with new presentational behavior. An attribute is the correct shape when behavior is added on top of an element that already has its own meaning. The Open UI decision was right for that case.

The `<ai>` case inverts the structural condition. The contents of an `<ai>` block have no existing element to attach to — they are not a div, not a section, not anything visible to the human reader. There is no host element whose behavior the new feature *modifies*; the entire purpose of the element is to address a different consumer with content the human reader never sees. The popover precedent therefore supports `<ai>`, not against it: when behavior modifies an existing semantic, use an attribute; when the semantic itself is new, use an element.

Three additional structural reasons reinforce the element shape.

The consumer is different. `popover` serves the same human reader, in the same render tree, through the same accessibility tree. `<ai>` serves an agent — a different consumer entirely, with its own parsing model, its own runtime expectations, and its own content format. The web platform's established pattern for "different consumer" is dedicated elements: `<script>` for the JavaScript engine, `<style>` for the CSS engine, `<template>` for deferred DOM construction, `<noscript>` for clients without scripting. Adding an attribute to a `<div>` cannot redirect content to a different engine. The element-shape is what the platform uses to mark the boundary between consumers, and `<ai>` is exactly that boundary.

The parse mode is different. `<ai>` content must be tokenized as raw text — characters like `<`, `>`, and `&` flow through without escaping, Markdown formatting (`>` for blockquotes, nested constructs, code fences) does not accidentally close HTML tags or trigger render errors. The HTML Living Standard tokenizer does not switch to one raw-text state for exactly two elements. Tree construction selects a text-handling family for specific start tags: script data for `<script>`; RAWTEXT for `<style>`, `<xmp>`, `<iframe>`, `<noembed>`, `<noframes>`, and `<noscript>` when scripting is enabled; and RCDATA for `<title>` and `<textarea>`. `<plaintext>` uses the PLAINTEXT state. The syntax category "raw text elements" is only `<script>` and `<style>`, which is narrower than those tokenizer families ([tokenization](https://html.spec.whatwg.org/multipage/parsing.html#tokenization)). There is no precedent in the platform for an attribute that changes its host element's tokenizer state, and creating one would introduce a category of attribute-driven parser modes that has no analog elsewhere in HTML. The cleanest, most precedented path is to add `<ai>` to the small set of elements whose contents are raw text.

Render-tree exclusion is element-shaped. The user-agent stylesheet must apply `display: none` to `<ai>` content by default, before any author CSS, in a way that survives ordinary author rules. UA stylesheets target elements by tag name; that is the only mechanism that produces the right default. There is no UA-stylesheet pattern for "any element carrying this attribute is excluded from rendering," and inventing one would require both new selector semantics and new specificity rules. The element-shape lets the contract use the existing UA-stylesheet machinery exactly as it was designed.

The opt-out half settles the question by example. `<noai>` wraps complete regions of the DOM — a navigation, a gallery, an interactive widget, a form. It is a *container*; attributes are markers, not containers. Forcing the opt-in half to be an attribute while the opt-out half remains an element produces asymmetric ergonomics for what is conceptually a single contract, which is a strong tell that the design is wrong. The pair must be element-shaped because the opt-out half cannot be expressed any other way.

The compact restatement: `popover` was an attribute because the behavior modified an existing element. `<ai>` and `<noai>` introduce content that has no host element to modify, parse in a mode no attribute can trigger, render under defaults no attribute can declare, and (in the opt-out case) wrap subtrees no attribute can contain. The same precedent that made `popover` an attribute makes `<ai>` and `<noai>` elements.

## A `<meta>` Directive in `<head>`

A page-level meta directive — for example, `<meta name="ai" content="...">` carrying a global summary or generation rules — was considered as the lightest-weight alternative. It fails on four grounds.

Granularity is wrong. A meta directive is page-level by construction. The proposal is fundamentally about element-level declaration: a single document routinely contains content the author wants to share with agents and content they do not, and the boundary between the two falls at the element level, not the page level. Page-level metadata cannot draw that line.

Co-location is lost. Agent-targeted intent declared in `<head>` drifts from the content it governs, and it sits far from that content in the text a consumer reads. A developer editing a paragraph in `<body>` does not see the meta directive at the top of the document; they see only the paragraph. The proposal embeds the contract inline with content. `/llms.txt`, `auth.md`, and twin Markdown endpoints fail because the rule drifts from the content it governs and sits far from it. The agent-readable view emits each `<ai>` block at that inline position, interleaved with the content around it.

The payload shape is wrong. `<meta>` carries name/content attribute pairs. It has no native way to express multi-line Markdown of arbitrary length. Encoding the payload as a string attribute value forces the author into escape-character hell and loses the readability that motivated using Markdown in the first place.

The opt-in half does not fit. Even granting that `<noai>` could be approximated by a meta directive carrying a list of CSS selectors to exclude, the opt-in half — adding agent-targeted content that does not exist in the rendered document — has no natural meta shape. The directive would devolve into pointing at sibling elements, reintroducing the indirection the co-location requirement was designed to eliminate.

## Parallel Endpoints (`/llms.txt`, Twin Markdown, Subdomain)

This is not a hypothetical alternative; it is what the web is doing right now in the absence of a primitive. The argument against it is empirical, not theoretical.

The agent-readable surface decouples from the source of truth. Every documentation site that has shipped a parallel Markdown surface has experienced production drift: a developer updates an API endpoint, an OAuth scope, a deprecation notice in the rendered page, and the parallel file is silently stale until someone notices. Drift is not a hypothetical failure mode; it is the dominant failure mode of every site that has tried this pattern.

Context distance compounds the drift. Root-level files such as `/llms.txt`, `auth.md`, and `AGENTS.md` are typically loaded at the beginning of a workflow, but the governed action may happen much later: after navigation, DOM extraction, planning loops, tool calls, and user clarification. The instruction is far from the interaction in the model's working context, so specific constraints are more likely to be forgotten or distorted. Authentication is the clearest case: an agent that read an OAuth rule thousands of tokens earlier may still attempt to operate the human-facing login form, omit a required scope, or fail to hand off a CAPTCHA. An element-level primitive keeps the rule next to the boundary it governs, and the agent-readable view emits that block at the same point in the text the agent reads.

Analytics and telemetry fracture. Serving raw Markdown bypasses tracking pixels, advertising telemetry, A/B testing infrastructure, and traditional search indexing. Sites that depend on behavioral analytics — every B2B SaaS, every publisher, every commerce site — lose visibility into a growing fraction of their traffic, and the fraction is growing precisely because agentic consumption is growing. The trajectory is unsustainable.

Indexing fracture compounds the drift. Search engines crawl HTML; some now also crawl `/llms.txt`. The two surfaces produce different snippet quality, different ranking signals, and (because of drift) different content. The author maintains two canonical sources whether they want to or not, and ranking systems must somehow reconcile them.

The opt-out half has no parallel-endpoint analog. A `noai.txt` file cannot exist coherently — withholding requires a positive signal at the location of the withheld content, which is in the HTML, not in a sibling file. The current workaround is fundamentally opt-in only and provides no path to a complete consent model.

The infrastructure cost falls on the wrong people. Generating, hosting, and synchronizing `/llms.txt` with a content-managed site is real engineering work that scales linearly with content volume. The cost is highest for small publishers, independent creators, and rights-holders with limited engineering resources — the exact groups whose participation determines whether the agentic web is plural or monopolized.

## `data-*` Attributes

A pure-userland convention — for example, `data-ai-content` on script-typed blocks, or `data-noai` on regions to exclude — was considered and fails on the same structural grounds as the element-versus-attribute argument, plus three more.

There are no parser semantics. `data-*` attributes are values on normally-parsed elements; they cannot switch the tokenizer to raw-text mode. The Markdown payload has no clean home.

The payload shape is too small for experiential constraints. Agent-facing guidance for tone, density, clarification behavior, and API preference routinely needs multi-sentence prose or structured Markdown. Encoding those instructions into attribute strings reproduces the same escape and readability problems as `<meta>`, and it invites authors to misuse `title`, `placeholder`, or ARIA description attributes for agent prompts. Those attributes have human-facing and accessibility-facing semantics; they are not a safe channel for paragraph-length agent instructions.

There is no render-tree default. The user-agent stylesheet cannot apply `display: none` to elements carrying a `data-*` attribute in a way that survives author CSS without `!important` workarounds, and even then, the content inside still parses as HTML, not as raw text.

There is no normative weight. `data-*` is reserved for application-specific data and is by definition non-standard. Every tool that invents its own convention (`data-llm-content`, `data-ai-skip`, `data-agent-context`) produces ecosystem fragmentation indistinguishable from the current state. Courts, regulators, and platform policies cannot reference an author convention as a standardized consent signal — and the standardization is the value of the opt-out half, even when honoring it is voluntary.

## `<script type="...">` Overloading

A repurposed `<script>` block — for example, `<script type="text/agent-context">` — was considered and fails for reasons specific to the existing semantics of `<script>`.

The semantic mismatch is severe. `<script>` carries executable code. Repurposing it for inert content confuses every tool that touches it: linters flag it as unparseable JavaScript, IDE syntax highlighters render it as broken code, accessibility checkers ignore it, CSP policies must whitelist a new script-type alongside actual scripts (weakening the security posture for a use case that has nothing to do with execution), and tooling that statically analyzes script content for security purposes either over-reports or under-reports.

The existing precedent is a warning, not a model. `<script type="application/ld+json">` already overloads `<script>` for inert structured data. It works only because JSON-LD slots into a narrow, well-understood role (machine-readable metadata for search) and is widely recognized as a workaround rather than a clean design. Doing it again for agent context compounds the kludge rather than resolving the underlying gap, and it does not solve the opt-out problem at all.

The opt-out half is incoherent in script form. `<script>`-shaped opt-out has no natural expression — there is no `<noscript>`-equivalent that wraps arbitrary content for agent exclusion, and inventing one inside the script-type system would create exactly the asymmetric ergonomics the element-versus-attribute argument identified.

## HTTP Header / Content Negotiation

Server-side content negotiation — varying the response by `Accept` header, `User-Agent`, or a custom header — was considered as a server-led alternative.

Server complexity makes it inaccessible. Content negotiation requires per-request server logic to detect the consumer and select among payloads. Static-site authors, small publishers, and creators using shared hosting cannot easily ship this, and the gap reproduces exactly the inequality the proposal is designed to address.

Cache fragmentation degrades performance. CDNs must vary on the negotiation header, multiplying cache entries and reducing hit rates. The performance cost is real, uneven across hosting providers, and falls hardest on sites with the least infrastructure.

Element-level granularity is impossible. Header-level negotiation produces page-level alternates. A document cannot say "this paragraph yes, this paragraph no" via headers, which means the opt-out half cannot be expressed at all.

The author loses visibility. A developer editing HTML in an IDE has no view of the negotiated alternate. The decoupling reproduces the drift problem of parallel endpoints with worse tooling and no opt-out story.

## Microdata, JSON-LD, and Schema.org Extensions

Existing structured-data formats — microdata, RDFa, JSON-LD with Schema.org vocabularies — were considered as the standardized-metadata alternative.

The vocabularies describe facts, not directives. Schema.org expresses what content *is* (a Product, an Article, a Person, an Event). It has no native shape for "the agent should generate code using these rules" or "withhold this region from training." Extending the vocabulary to cover authorial intent over agent consumption is the wrong layer of standardization — the directive belongs at the platform level, not the data-vocabulary level.

JSON-LD inherits the `<script>` overloading problem. JSON-LD typically lives inside `<script type="application/ld+json">` blocks and inherits every problem of that approach.

The opt-out shape has no Schema.org analog. There is no `withholdFromAgents` property in the vocabulary, and the working group is the wrong venue to add one. The opt-out half belongs in HTML, not in a structured-data extension.

The two layers are complementary, not substitutive. Authors will use both: Schema.org for "what this content describes," `<ai>` and `<noai>` for "how the agent should treat this content." The proposal does not preclude structured-data annotations; it occupies a different layer of the stack.

## Robots Meta Tags (`noai`, `noimageai`)

Page-level robots meta tags — including the `noai`, `noimageai`, and `noml` directives publishers shipped in 2023 and 2024 — were considered and are explicitly complementary to the proposal, not substitutive.

The granularity argument applies again. Robots meta tags are page-level. The proposal's opt-out half is element-level. A single document routinely contains both content the author is fine sharing with agents and content they are not, and the boundary falls below the page.

There is no opt-in companion. Robots-style directives are exclusion-only. The opt-in half of the proposal — declaring agent-targeted content that does not exist in the rendered document — has no robots-meta analog and cannot be added to the robots vocabulary without breaking the directive's existing semantics.

The two coexist. A site can ship page-level robots directives for crawl control and element-level `<noai>` for granular consent. They occupy different scopes and make different declarations. The proposal does not deprecate or replace robots meta tags; it covers the granularity gap below them.

## Userland Custom Elements

A pure-userland custom-element solution — for example, a third-party `<x-ai-context>` element registered via the Custom Elements API — was considered as the lightest-weight zero-platform-change alternative. It fails on every dimension that matters.

There are no parser semantics. Custom elements parse their contents as normal HTML; raw-text mode is unavailable to userland. The Markdown payload either escapes incorrectly or requires double-encoding.

There is no UA stylesheet. Authors must ship CSS to hide the element; the default rendering is "render contents as HTML." Failing to ship that CSS produces visible text where there should be none.

There is no platform-level DOM API. No dedicated interface, no integrated query path for browser-internal agent surfaces, no integration with assistive technology, no integration with developer tools.

There is no normative weight. A custom element registered by an author is indistinguishable from a `<div>` with a class name. Courts, regulators, and platform-policy frameworks cannot reference a class-name convention as a standardized consent signal — which collapses the entire opt-out value.

The polyfill regression is the worst part. A userland approach guarantees ecosystem fragmentation: every framework ships its own variant, every CMS adds its own integration, every documentation tool reinvents the wheel. The result is the current pre-standardization state, formalized as a permanent condition rather than a transitional one.

## Unfenced `<ai>` text

Emitting the dedented text with no fence, no label, and no other delimiter was considered. It fails because the author's text is then indistinguishable from extracted page text. A heading, a list, or a code fence inside `<ai>` parses as part of the surrounding Markdown. A consumer cannot find the boundary of the author-to-agent block, and the block does not survive as one literal span. Co-location without a delimiter drops the block as a unit.

The algorithm emits a backtick fence with the info string `ai`. The fence length is one integer for the view, one more than the longest backtick run in the emitted view, and at least 3. The author's text, after dedent, sits between those fences. The emitted view cannot contain that fence except where the algorithm writes it, so the algorithm does not escape the emitted text.

## A blockquote or `[!AI]` callout

Marking the block as a blockquote, or as a GitHub alert such as `> [!AI]`, was considered. It fails on four grounds.

A blockquote rewrites the author's text. Every line gains a `>` prefix, and the author's own blockquotes and greater-than signs collide with that prefix. The ai fence wraps the dedented text and leaves the text intact.

`[!AI]` is a GitHub Flavored Markdown alert. It is not [CommonMark](https://spec.commonmark.org/0.31.2/). User-agent conformance does not depend on GitHub Flavored Markdown. Page text can contain the same alert syntax, so the label is forgeable. The ai fence is one more than the longest backtick run in the emitted view, which a `>` prefix cannot match.

A callout reads as importance. The marker in this design is a provenance label. It marks author-to-agent text and confers no elevated trust. Agents apply their own trust and permission policies to the text inside it.

## An HTML comment marker

Wrapping the text in an HTML comment, such as `<!-- ai -->` before it and `<!-- /ai -->` after it, was considered. It fails because the view is a Markdown string, and an HTML comment is a different syntax embedded in that string. CommonMark treats some HTML as blocks with their own termination rules, and those rules can swallow the following lines. Many consumers strip comments before they interpret the string, which drops the marker.

Page text can contain `<!--` and `-->`. The marker is forgeable. A comment has no length that can be chosen to exceed every occurrence in the page. The backtick fence has that length. The algorithm does not escape the emitted text, because the fence is already one more than the longest backtick run in that view.

## A structured side channel

Returning the blocks beside the string — a list of ranges, a parallel DOM, or a typed record with a separate field for `<ai>` text — was considered. It fails because `getAgentReadableView()` returns one string, and Read Summary shows that string. A second return value is a different result for a different caller. The string and the side channel can diverge, and a consumer that only has the string loses the placement.

The point of the walk is that the instruction sits in the passage, where the author wrote it. A side channel pulls the instruction out of that passage. The fence keeps it in the passage and marks the span.

## Distillation

The structural argument that runs through every alternative is the same. The contract `<ai>` and `<noai>` declare is between *the author* and *a different consumer than the human reader*, expressed at *element granularity*, with *different parse semantics*, and carrying *normative weight that legal, regulatory, and platform-policy frameworks can reference*. No combination of attributes, meta directives, parallel endpoints, headers, vocabularies, robots tags, or userland custom elements satisfies all five conditions, and no two alternatives in combination satisfy them either. The element form is not a preference; it is the only shape the platform has that fits.

The same standard applies to the mark in the string. Unfenced text loses the literal span. A blockquote or `[!AI]` callout rewrites the text or depends on GitHub Flavored Markdown. An HTML comment is forgeable and lives in a different syntax. A structured side channel splits the single string Read Summary shows. The ai fence keeps the dedented text in the passage, at a backtick length one more than the longest backtick run in the emitted view, with the info string `ai`. That label confers no elevated trust.
