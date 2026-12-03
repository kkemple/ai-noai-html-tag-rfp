# Security and Privacy Self-Review Questionnaire

This document answers the W3C TAG *Self-Review Questionnaire: Security and Privacy* for the proposed `<ai>` and `<noai>` HTML elements. Question numbers and wording follow the 18 April 2025 Group Note. The feature creates an author-declared agent-readable view of a document: `<ai>` contributes its dedented text where the element was authored, inside an ai fence, while remaining outside the render and accessibility trees by default, and `<noai>` renders normally for humans while being excluded from the agent-readable view. The fence is a provenance label. It confers no elevated trust.

## 2.1 What information does this feature expose, and for what purposes?

The feature exposes no new information about the user, device, browsing session, network, or underlying platform. It exposes author-provided document content and authorial intent over that content: which text is explicitly intended for agent consumption, and which rendered regions are withheld from the agent-readable view.

This exposure is necessary because the feature's purpose is to let authors declare an agent-facing content contract inside the canonical HTML document. Without that declaration, agents infer intent through scraping, denoising, hidden-content heuristics, parallel Markdown endpoints, or root-level files such as `/llms.txt`. The proposed elements replace those indirect channels with explicit, local document structure. `getAgentReadableView` emits each `<ai>` block where it was authored, so that local placement is what an agent reads. Drift and distance from the governed content, as in `/llms.txt` and `auth.md`, are the failure those channels already have.

The feature may make author-provided `<ai>` content easier for agents, scripts, browser features, and assistive-technology integrations to retrieve through `getAgentReadableView()` on `Element` and `Document`. On an element the subtree is that element, the way `querySelectorAll` and `innerHTML` scope a query. On `Document` the subtree is the document element. The walk is the rendered text collection steps behind `innerText`: a `<noai>` subtree contributes nothing, and each non-empty `<ai>` element contributes its dedented text where that element was authored, inside an ai fence, interleaved with the rest of the view. Other content contributes what `innerText` would, plus the baseline Markdown markers. The fence length is one integer for the view, greater than every grave-accent run in the descendant text content, in `href` and `alt` values, and in `<ai>` text, so the algorithm does not escape page text. The string depends on rendering the way `innerText` does, including the fallback when the root is not being rendered. That content is not confidential and is ordinary document content from the same origin. The raw, undedented text is also available as `textContent`.

## 2.2 Do features in your specification expose the minimum amount of information necessary to implement the intended functionality?

Yes. `<ai>` and `<noai>` expose only author-provided content and author-declared treatment of document regions. They do not expose identifiers, device data, sensor readings, local network information, installed software, browsing history, user preferences, or user state.

The programmatic surface is intentionally narrow. `getAgentReadableView()` returns a Markdown representation of a subtree from one in-place walk. On an element the subtree is that element. On `Document` the subtree is the document element. Each non-empty `<ai>` block is emitted, dedented, inside an ai fence, where it was authored. An empty `<ai>` emits nothing. The string does not reveal why content was excluded, does not reveal content inside cross-origin documents, and does not bypass existing DOM, iframe, Same-Origin Policy, or Content Security Policy boundaries. Shadow trees are handled as `innerText` handles them: the walk visits child nodes and does not enter a shadow tree.

## 2.3 Do the features in your specification expose personal information, personally-identifiable information (PII), or information derived from either?

The elements do not collect, derive, store, or transmit PII. Authors may place PII in visible content, `<ai>` content, or `<noai>` regions, and the normal privacy obligations for document content continue to apply.

`<ai>` content is exposed to any same-origin script that can read the document and to any conforming consumer of the agent-readable view. Authors must not use `<ai>` as a hidden channel for PII that is absent from the visible document unless they have a documented legal basis for exposing that information to agent consumers. This requirement is captured in [authoring-guidance.md](./authoring-guidance.md).

`<noai>` may reduce unintended PII propagation into agent-readable views by allowing authors to exclude rendered regions that contain sensitive user state, account data, session-specific recommendations, or regulatory content. It is not a confidentiality boundary. The content still renders to humans, remains in the DOM, and remains subject to ordinary script access rules.

## 2.4 How do the features in your specification deal with sensitive information?

Sensitive information receives the same treatment as PII. The feature introduces no new storage, no new transport channel, and no new access privilege. It gives authors a standardized way to mark rendered regions as excluded from the agent-readable view, which can reduce accidental inclusion of sensitive content in agent context windows.

The specification should state three boundaries clearly:

- `<ai>` is not confidential. It is raw-text document content intended for agent-readable extraction.
- `<noai>` is not an access-control mechanism. It is a normative exclusion signal for conforming agent-readable views.
- `<ai>` content can be instructions. Agents apply their own trust and permission policies — origin, scope, and user intent — to those instructions. The element does not raise them to privileged system or developer instructions. The ai fence does not raise them either.

## 2.5 Does data exposed by your specification carry related but distinct information that may not be obvious to users?

Yes, in a limited way, and only as a different projection of the same document. The agent-readable view includes author text in `<ai>`. The user-agent stylesheet excludes that element from rendering, and the element is excluded from the accessibility tree. The view omits rendered `<noai>` regions. A person looking at the page may not see that difference unless they inspect the source or use a user-agent affordance such as Read Summary. The view does not carry device metadata, location, or other non-document data. `<ai>` content is ordinary same-origin document content. Its raw text is also available as `textContent`. Authors should not put personal or sensitive data in `<ai>` that is absent from the visible page.

The view also carries a label that is not part of the author's text. Each block-level `<ai>` contribution is wrapped in a backtick fence whose info string is `ai`. That info string marks author-to-agent text. It is a provenance label. It does not mean the text is trustworthy, signed, or privileged. Agents apply their own trust and permission policies to it. Read Summary shows the same string. A user agent may present the fenced block as a callout. The callout is a presentation of the label.

The fence length is the greater of 3 and one more than the longest run of U+0060 GRAVE ACCENT in the descendant text content of the root, in the `href` and `alt` values of the root and its descendants, and in `<ai>` text. Text taken from those strings cannot contain an ai fence, and the algorithm does not escape page text. Two residual ambiguities remain for a consumer that parses the string as CommonMark rather than matching the backtick form. A tilde fence such as `~~~ai` in page text is not the marker. An unclosed shorter backtick fence in page text can cause a CommonMark parser to treat the ai fence as the closer of that earlier fence and swallow the block. The marker is the backtick form only. Consumers match only that form. See [risks-and-mitigations.md](./risks-and-mitigations.md#10-forged-ai-fences-and-residual-delimiter-ambiguity).

## 2.6 Do the features in your specification introduce state that persists across browsing sessions?

No. The feature introduces no persistent origin state, storage key, permission grant, cookie, cache entry, local database, credential, or user preference. The agent-readable view is computed on demand from the parsed document.

## 2.7 Do the features in your specification expose information about the underlying platform to origins?

No. The elements do not expose operating-system information, hardware capabilities, browser configuration, installed fonts, installed applications, input devices, accessibility settings, locale beyond ordinary document APIs, or any other platform attribute.

Authors may write `<ai>` instructions asking an agent to include user environment information in a form submission, as in a support-ticket workflow. The element itself does not provide that information. Any agent or browser feature that supplies such information must do so under its own permission, privacy, and user-consent model.

## 2.8 Does this specification allow an origin to send data to the underlying platform?

No. The elements are declarative document content. They do not create an operating-system IPC channel, native API call, file-system access path, credential exchange, or browser-to-platform data transfer.

A user agent may choose to implement a native "Read Summary" or agent-readable-view affordance, but invocation of that affordance is user-agent behavior over document content. The proposed elements do not grant the origin control over native platform services.

## 2.9 Do features in this specification enable access to device sensors?

No. The feature provides no access to camera, microphone, geolocation, motion sensors, Bluetooth, USB, serial devices, HID devices, NFC, local network devices, or other sensors.

## 2.10 Do features in this specification enable new script execution/loading mechanisms?

No. `<ai>` content is parsed as raw text and is explicitly inert. It is not executed as JavaScript, not parsed as HTML, not loaded as a module, and not fetched as a subresource. `<noai>` parses and executes its descendants according to existing HTML rules; the `<noai>` wrapper does not add or remove script execution capability.

`<ai>` can carry instructions. Those instructions are page content. They do not receive elevated trust, do not override the agent's system instructions, and do not bypass prompt-injection defenses. The ai fence does not change that. Agents apply their own trust and permission policies — origin, scope, and user intent — to them.

## 2.11 Do features in this specification allow an origin to access other devices?

No. The elements provide no access to external devices, paired devices, network devices, or user-owned hardware.

## 2.12 Do features in this specification allow an origin some measure of control over a user agent's native UI?

Only indirectly, and only through user-agent-defined affordances. The proposal allows user agents to construct an agent-readable view from author-declared content. A browser may expose that view through a native "Read Summary" or similar affordance, parallel to Reader Mode. Read Summary uses the same string, with each non-empty `<ai>` block, dedented and inside an ai fence, where it was authored. A user agent may present that fenced block as a callout. The callout does not give the origin control of native UI, and it does not raise the text's trust. The origin does not control when that UI appears, how it is announced, how it is dismissed, or whether the user agent implements it at all.

The feature does not permit an origin to open native UI, spoof browser chrome, suppress warnings, alter permission prompts, control authentication UI, bypass CAPTCHA or anti-abuse UI, or force an agent to submit a form. Local `<ai>` instructions near login, OAuth, registration, or CAPTCHA boundaries are advisory document content. They do not weaken WebAuthn, OAuth, password-manager, permission, anti-abuse, or server-side authorization protections.

## 2.13 What temporary identifiers do the features in this specification create or expose to the web?

None. The feature creates no temporary identifiers, per-session identifiers, per-document identifiers, handles, tokens, nonces, or origin-correlatable values.

## 2.14 How does this specification distinguish between behavior in first-party and third-party contexts?

The contract is scoped to the document in which the elements appear. A first-party document can declare its own `<ai>` and `<noai>` regions. A third-party iframe can declare its own regions inside its own document. Same-Origin Policy and iframe boundaries continue to apply.

A parent document's agent-readable view must not expose the internal contents of a cross-origin child document beyond what existing embedding semantics already expose. If a user agent or agent constructs a composed view across frames, it must do so under the same origin, permission, and embedding restrictions that govern access to frame content today. `<noai>` inside a child document is honored inside that child document's own agent-readable view; it does not grant the parent origin new access to excluded or included child content.

## 2.15 How do the features in this specification work in the context of a browser's Private Browsing or Incognito mode?

They work identically to normal browsing mode. The elements are parsed from the document and the agent-readable view is computed on demand. No persistent state is created in either mode.

Private Browsing and Incognito modes do not change authorial content declarations. They may affect whether a browser feature or agent is available, whether data can be sent to a third-party model provider, or whether session history is retained, but those behaviors belong to the user agent or agent runtime rather than to the `<ai>` and `<noai>` elements.

## 2.16 Does this specification have both "Security Considerations" and "Privacy Considerations" sections?

The formal specification should contain dedicated Security Considerations and Privacy Considerations sections. This questionnaire identifies the content those sections should carry. The current explainer also links to [risks-and-mitigations.md](./risks-and-mitigations.md), [authoring-guidance.md](./authoring-guidance.md), and [proposal.md §Accessibility](./proposal.md#accessibility), which together enumerate the abuse vectors and non-normative mitigation guidance.

## 2.17 Do features in your specification enable origins to downgrade default security protections?

No. `<ai>` is more constrained than ordinary HTML content because it is raw text, inert, and excluded from rendering by the user-agent stylesheet. `<noai>` does not alter script execution, network access, permissions, mixed-content enforcement, CSP, iframe sandboxing, navigation rules, form submission rules, authentication flows, CAPTCHA enforcement, or server-side authorization.

The most important downgrade risk is interpretive rather than browser-enforced: an agent might treat local `<ai>` instructions, or the ai fence around them, as more trustworthy than ordinary page content. That reading is wrong. Instructions in `<ai>` are page content. The fence is a provenance label for that content. They can guide extraction and local workflow behavior. They do not override the consuming agent's safety policy, user intent, or origin trust checks. Agents apply their own trust and permission policies to them.

## 2.18 What happens when a document that uses your feature is kept alive in BFCache (instead of getting destroyed) after navigation, and potentially gets reused on future navigations back to the document?

Nothing special happens. The feature holds no resources, fires no events, and computes the string on demand from the current DOM. While a document is in the back/forward cache, its script is paused, so `getAgentReadableView()` is not invoked. After the document is restored, `getAgentReadableView()`, `isAgentReadable`, and the `:agent-readable` and `:agent-excluded` pseudo-classes work as they did before, from the current tree. The elements and the computed view are not persistent state. The feature does not prevent a document from being placed in the back/forward cache.

## 2.19 What happens when a document that uses your feature gets disconnected?

When the iframe that contains a document is disconnected, that document is no longer fully active and will not become fully active again. The feature has no events, updates, or held resources to cancel. If script still holds an element or document from that tree and calls `getAgentReadableView()`, the method returns a string using the same algorithm, including the fallback for a root that is not being rendered, as `innerText` does. A disconnected element is not being rendered. The fallback omits `<noai>`, emits each non-empty `<ai>` element's dedented text inside the ai fence, and applies the baseline markers. `isAgentReadable` and the `:agent-readable` and `:agent-excluded` pseudo-classes follow DOM ancestry and do not consider rendering or document activity.

## 2.20 Does your spec define when and how new kinds of errors should be raised?

No. The feature defines no new error types and no failure cases that throw. `getAgentReadableView()` returns a `DOMString` in every case the algorithm covers, including an empty string when the document has no document element, when the root is a `noai` element or has a `noai` ancestor, or when the subtree contributes no text. `isAgentReadable` is a boolean. Ordinary Web IDL `TypeError` applies if the method is invoked on the wrong `this` value. The algorithm does not throw to signal rendering, layout, or document-activity state, so it does not add an error-based probe.

## 2.21 Does your feature allow sites to learn about the user's use of assistive technology?

No. The feature does not expose device identifiers, assistive technology model names, or any other explicit signal that assistive technology is in use. `isAgentReadable` and the `:agent-readable` and `:agent-excluded` pseudo-classes follow document ancestry around `<noai>`. They do not depend on how the user is interacting with the page. `getAgentReadableView()` is an on-demand string getter available to same-origin script. A page calling it learns only author-provided document content. Invoking the method or a user-agent Read Summary affordance does not fire events, does not change those properties or pseudo-classes, and is not exposed to script as a signal that an agent, a user, or assistive technology requested the view. Read Summary, if offered, is a user-agent affordance and is not gated on assistive technology in a way the page can detect. Any layout cost of computing the string is the same cost `innerText` already has.

## 2.22 What should this questionnaire have asked?

This feature exposes two questions that are becoming central for agent-facing web platform work.

First, how should declarative author intent be represented when the consuming system is not the human renderer, the CSS engine, or the JavaScript engine, but an agentic runtime with a limited working context? The context-distance problem is a security and reliability issue because stale or remote instructions cause agents to hallucinate authentication flows, miss OAuth scopes, mishandle CAPTCHA boundaries, or submit malformed data. `getAgentReadableView` emits each `<ai>` block where it was authored, inside an ai fence, so a local rule stays next to the boundary in the text the agent reads. The same distance is why `/llms.txt` and `auth.md` fail for those boundaries.

Second, how should platform primitives distinguish structural validity from experiential fitness? HTML forms already express validity through attributes and server validation. Agentic workflows also need local fitness constraints: tone, density, clarification behavior, and alignment with user intent. Overloading accessibility or human-facing attributes with those constraints would harm users. A separate raw-text primitive gives authors a safer channel. Agents apply their own trust and permission policies to that content.

## Security Considerations

`<ai>` content is an author-controlled input channel and can carry instructions. Those instructions have the same trust level as other content from the document's origin. Agents apply their own trust and permission policies — origin, scope, and user intent — to them. The element does not raise them to system, developer, or browser instructions, and it does not override the user's request, the agent's safety policy, origin trust checks, authentication policy, CAPTCHA policy, or server-side authorization. The ai fence is a provenance label in the string. It marks author-to-agent text. It confers no elevated trust.

Prompt-injection risk remains present. A malicious author can place instructions in `<ai>` that attempt to manipulate an agent, exfiltrate user data, submit forms, bypass human-gated controls, or mislead assistive-technology users. The element does not create that class of attack, because visible page text and hidden DOM text can already carry such instructions, but it does create a recognizable location where agent-directed content may appear. Agents apply their own prompt-injection defenses and provenance practices to page content, including text carried in `<ai>`. Consumers of the view have no conformance requirements. Delimiting the span, as in [spotlighting](https://arxiv.org/abs/2403.14720), makes the provenance visible. It does not close [prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/).

The marker is a backtick fence with the info string `ai`, at one length for the view. That length exceeds every grave-accent run in the descendant text content, in `href` and `alt` values, and in `<ai>` text, so page text drawn from those strings cannot contain the marker, and the algorithm does not escape it. Two residuals remain. A tilde fence such as `~~~ai` in page text is not the marker. A consumer that accepts any info string `ai`, including a tilde fence, mis-reads page text. An unclosed shorter backtick fence in page text can make a CommonMark parser treat the ai fence as the closer of that earlier fence and swallow the block. Consumers match the backtick form only. See [risks-and-mitigations.md](./risks-and-mitigations.md#10-forged-ai-fences-and-residual-delimiter-ambiguity).

Authentication and anti-abuse boundaries stay in force. `<ai>` may tell an agent to use an OAuth flow, request human action, avoid automating a CAPTCHA, or prefer a native API over a human-facing form. Those instructions are advisory. They do not authenticate the agent, grant credentials, bypass consent screens, or create authority to operate controls. Login, WebAuthn, OAuth, password-manager, permission, CAPTCHA, rate-limit, and fraud-control protections are unchanged by the elements.

A local `<ai>` block can describe validity and fitness checks. It is page content. It is not permission to fabricate missing user facts, infer sensitive data, or keep submitting after repeated failures. Where the text tells the reader to ask the user, that is an author-written instruction, and the agent's own policy is what decides the next action.

`<noai>` is not a security boundary. It is a normative exclusion signal for the agent-readable view. Malicious crawlers can ignore it, same-origin scripts can read the DOM normally, and users can inspect source. Its value is standardization, policy referenceability, and reduction of accidental agent-context inclusion, not technical access prevention.

## Privacy Considerations

The proposal introduces no new user tracking surface. It adds no identifiers, no storage, no sensor access, no platform introspection, and no cross-origin data access. The privacy risk comes from authoring choices and downstream agent behavior rather than from browser exposure of new user data.

The agent-readable view is a different projection of the same document. It includes author text in `<ai>`, inside an ai fence, which the user-agent stylesheet excludes from rendering and which is excluded from the accessibility tree, and it omits rendered `<noai>` regions. The info string `ai` is a provenance label, not a trust signal. A person looking at the page may not see that difference unless they inspect the source or use a user-agent affordance such as Read Summary. The view does not carry device metadata, location, or other non-document data. `<ai>` content is ordinary same-origin document content. Its raw text is also available as `textContent`.

Authors should avoid placing PII or sensitive personal data in `<ai>` unless the same information is visible in the document and the author has a documented basis for exposing it to agent consumers. Agent-readable views may be forwarded by agents to third-party model providers, logged by enterprise systems, or retained in conversation history. Those downstream transfers are outside the element's mechanics, but they are foreseeable consequences of authoring agent-facing content.

`<noai>` can reduce privacy leakage into conforming agent-readable views by excluding account panels, personalized recommendations, session-specific state, support-ticket details, or regulatory content. It cannot guarantee confidentiality because the content remains rendered and remains present in the DOM according to normal page semantics.

Dynamic `<ai>` content varied by user agent, IP address, geography, account status, or fingerprint increases privacy and cloaking risk. Static authoring is preferred. When dynamic agent-readable content is necessary, authors should document the variation and keep each variant consistent with the visible page.

The feature does not let a site learn that assistive technology is in use. It exposes no device identifiers, assistive technology model names, or other explicit signal of assistive technology. `isAgentReadable` and the `:agent-readable` and `:agent-excluded` pseudo-classes follow document ancestry around `<noai>` and do not depend on how the user is interacting with the page. Invoking `getAgentReadableView()` or Read Summary does not fire events, does not change those properties or pseudo-classes, and is not exposed to script as a signal that an agent, a user, or assistive technology requested the view. Read Summary, if offered, is a user-agent affordance and is not gated on assistive technology in a way the page can detect. Any layout cost of computing the string is the same cost `innerText` already has.

## Accessibility Considerations

The default accessibility behavior is intentionally conservative. `<ai>` is excluded from the accessibility tree by native rendering exclusion and structural mapping. `<noai>` is transparent to assistive technology; its descendants preserve their ordinary accessibility semantics.

If a user agent exposes `<ai>` content through a "Read Summary" affordance, that exposure should be explicit, user-invoked, bounded, and clearly labeled as author-provided agent-readable content. A user agent may present a fenced ai block as a callout. The callout is a presentation of the provenance label and confers no elevated trust. Assistive-technology users must not receive automatic prompt-like text, hidden instructions, or agent-targeted directives as if they were ordinary page content. Invoking `getAgentReadableView()` or Read Summary does not fire events, does not change `isAgentReadable` or the `:agent-readable` and `:agent-excluded` pseudo-classes, and is not exposed to script as a signal that an agent, a user, or assistive technology requested the view. Read Summary is not gated on assistive technology in a way the page can detect. The temporary view placed in the accessibility tree does not add nodes to the DOM and is not observable by script.

Authors who intend people to read an `<ai>` block should keep that block plain-language and faithful to the visible page. Read Summary uses the same string as `getAgentReadableView()`. It emits every non-empty `<ai>` element the walk reaches, dedented and inside an ai fence, where it was authored, including agent instructions in that subtree. An `aria-details` link can point at one block. That link is separate from Read Summary, and it should not carry prompt engineering in accessibility attributes.

## References

- W3C TAG. *Self-Review Questionnaire: Security and Privacy.* https://www.w3.org/TR/security-privacy-questionnaire/
- W3C TAG. *Writing Effective Explainers.* https://www.w3.org/TR/explainer-explainer/
- WHATWG HTML Living Standard. Sections on raw-text elements, form validation, iframe security, and document parsing.
- WAI-ARIA 1.3 and Core-AAM 1.2. Accessibility-tree exclusion behavior for rendered-hidden content.
- CommonMark. *Fenced code blocks.* https://spec.commonmark.org/0.31.2/#fenced-code-blocks
- Hines, Keegan, Gary Lopez, Matthew Hall, Federico Zarfati, Yonatan Zunger, and Emre Kıcıman. *Defending Against Indirect Prompt Injection Attacks With Spotlighting.* https://arxiv.org/abs/2403.14720
- OWASP Gen AI Security Project. *LLM01:2025 Prompt Injection.* https://genai.owasp.org/llmrisk/llm01-prompt-injection/
- [proposal.md](./proposal.md)
- [risks-and-mitigations.md](./risks-and-mitigations.md)
- [authoring-guidance.md](./authoring-guidance.md)
- [html-aam-entries.md](./html-aam-entries.md)
