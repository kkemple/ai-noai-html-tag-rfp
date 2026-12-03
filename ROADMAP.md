# Roadmap

This roadmap covers the 12-month trajectory from public proposal through standards incubation, browser prototyping, and ecosystem adoption. The project operates on two parallel tracks — standards and implementation — because neither succeeds alone.

## Phase 1: Community and Standards Foundation (Months 1–3)

**Goal:** Establish the proposal in the public standards conversation and build the contributor base needed for incubation.

- [x] Publish the explainer package in a public GitHub repository.
- [ ] File a WICG proposal under the HTML category.
- [ ] File W3C TAG design review request.
- [ ] File Mozilla standards-position request.
- [ ] File WebKit standards-position request.
- [ ] Cross-link all standards filings.
- [ ] Engage AAIF working groups on integration with MCP, AGENTS.md, and agentic infrastructure.
- [ ] Collect structured feedback from documentation sites, publishers, CMS vendors, and agent vendors.
- [ ] Recruit accessibility reviewers, especially AT users and AT vendor engineers.
- [x] Establish a public feedback channel (GitHub Discussions or community forum).

**Exit criteria:** WICG issue open with substantive engagement. TAG review filed. At least two standards-position requests filed. Contributor base extends beyond one maintainer.

## Phase 2: Specification and Prototyping (Months 4–6)

**Goal:** Refine the specification from community feedback, produce a reference polyfill, and begin web-platform-tests.

- [ ] Incorporate TAG, WICG, and standards-position feedback into explainer and specification.
- [ ] Open WHATWG HTML issue once WICG discussion stabilizes the shape.
- [ ] Develop a reference polyfill demonstrating parser behavior, `getAgentReadableView` on `Element` and `Document`, and user-agent stylesheet defaults. The polyfill can follow the same rendered-text rules as `innerText`, and it also emits each non-empty `<ai>` block's dedented text inside an ai fence, omits `<noai>` subtrees, and applies the baseline Markdown markers. An empty `<ai>` emits nothing. An `<ai>` in a heading is unfenced.
- [ ] Publish initial web-platform-tests covering parser behavior, serialization, nesting, the `innerText` relationship including the not-being-rendered fallback, `<ai>` dedent, the ai fence (one length per view, one more than the longest backtick run in the emitted view, including a form-control `value`, a `pre` fence, and on the fallback path template contents; the ai fence is longer than any `pre` fence), an empty `<ai>` emitting nothing, an `<ai>` in a heading emitted unfenced, baseline Markdown markers, form-control stubs, Shadow DOM behavior matching `innerText`, an empty string when the root is `<noai>` or inside `<noai>`, and `isAgentReadable`.
- [ ] Publish web-platform-tests for a disconnected element and for any other root that is not being rendered: `getAgentReadableView()` uses the `innerText` fallback, omits `<noai>`, emits each non-empty `<ai>` inside the same ai fence, and applies the baseline markers. The fence length is one more than the longest backtick run in that emitted view, including template contents. An empty `<ai>` emits nothing. An `<ai>` in a heading is unfenced.
- [ ] Publish web-platform-tests that `getAgentReadableView()` does not throw, including a document with no document element, a root that is `<noai>` or inside `<noai>`, and a subtree that contributes no text.
- [ ] Publish web-platform-tests that invoking `getAgentReadableView()` fires no events and does not change `isAgentReadable` or the `:agent-readable` and `:agent-excluded` pseudo-classes.
- [ ] Produce CMS integration guides (WordPress, Next.js, Astro, Hugo) showing co-located `<ai>` and `<noai>` authoring.
- [ ] Document editorial review for keeping `<ai>` content consistent with the visible page.
- [ ] Document integration patterns with MCP tool outputs and AGENTS.md directives.
- [ ] Publish developer-facing tutorials and examples.

**Exit criteria:** Specification draft incorporates one full round of cross-venue feedback. Polyfill is functional and public. At least 20 web-platform-tests passing. One CMS integration guide published.

## Phase 3: Implementation and Evidence (Months 7–9)

**Goal:** Produce browser-level implementation evidence and begin measuring the proposal's claims.

- [ ] Identify an implementation partner for browser prototyping (Chromium behind a flag).
- [ ] Create ChromeStatus entry and send Intent to Prototype.
- [ ] Build flagged browser prototype covering parsing, DOM interfaces, construction algorithm, and UA stylesheet.
- [ ] Expand web-platform-tests to full conformance coverage.
- [ ] Launch a developer testing program with documentation sites, publishers, and enterprise application teams.
- [ ] Measure drift reduction compared with `/llms.txt` and parallel Markdown endpoints.
- [ ] Measure context-token savings from `<noai>` exclusion.
- [ ] Measure task-success improvement when `<ai>` instructions sit near authentication and form boundaries.
- [ ] Test accessibility behavior when summaries are surfaced through user-agent affordances.
- [ ] Validate agent-vendor integration: do agents apply their own trust and permission policies (origin, scope, user intent) to `<ai>` instructions?

**Exit criteria:** Browser prototype exists behind a flag. Developer testing program active with at least five participating sites. Quantitative evidence on drift, token savings, or task success collected.

## Phase 4: Adoption and Iteration (Months 10–12)

**Goal:** Iterate the specification from implementation evidence, build toward cross-vendor alignment, and prepare for broader adoption.

- [ ] Prepare and launch an Origin Trial if the API surface is stable.
- [ ] Iterate specification text from origin-trial and developer-testing evidence.
- [ ] Address all open TAG, Mozilla, and WebKit standards-position feedback.
- [ ] Prepare WHATWG HTML pull request if implementation interest from a second browser engine exists.
- [ ] Develop DevTools inspection plan for `<ai>`, `<noai>`, and the agent-readable view.
- [ ] Draft MDN documentation.
- [ ] Publish ecosystem adoption metrics: number of sites, CMS integrations, agent-vendor support.
- [ ] Conduct a formal security review of prompt-injection, cloaking, and PII exposure vectors against real-world usage data.
- [ ] Plan next-phase work: plain-language accessibility companion, WAI-Adapt coordination, AOM integration.

**Exit criteria:** Specification incorporates implementation evidence. At least one additional browser vendor has engaged substantively. Documentation plan exists. Clear path to Intent to Ship or continued incubation.

## Relationship to AAIF Projects

This proposal is complementary to existing AAIF infrastructure:

- **AGENTS.md** provides site-level agent orientation. `<ai>` and `<noai>` provide element-level agent contracts within individual pages, and the agent-readable view keeps each `<ai>` block next to the content it governs. The two operate at different granularities and reinforce each other.
- **MCP** defines tool interfaces for agent capabilities. `<ai>` defines the content contract between the web document and the agent. MCP tools that read web pages benefit directly from a standardized agent-readable view.
- **Agent frameworks (goose, etc.)** consume web content through scraping and heuristic extraction. A native agent-readable surface reduces extraction error, context waste, and drift for every agent that reads the web.

The proposal does not compete with any AAIF project. It fills the gap between site-level protocols and page-level content that no existing project addresses.
