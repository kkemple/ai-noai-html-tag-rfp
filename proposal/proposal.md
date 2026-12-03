# Native HTML Primitives for the Agentic Web (`<ai>` and `<noai>`)

Since mid-2025, documentation sites have routinely shipped a second, agent-readable surface because HTML has no way for an author to say which content is for an agent and which is not. This document is the engineering-facing specification draft: the IDL, the construction algorithm, and the conformance classes. The problem statement is in the explainer: [Introduction](./explainer.md#introduction).

## Two Primitives, One Authorial Contract

`<ai>` and `<noai>` are a pair, in the same shape as `<script>` and `<noscript>`. The narrative for the pair and the three-tier contract is in the explainer: [Proposed Solution](./explainer.md#proposed-solution).

- `<ai>` is metadata content, flow content, and phrasing content, as `<script>` is. Its contents are raw text, authored as CommonMark, excluded from the render tree, and emitted in the agent-readable view where the element was authored, inside an ai fence. The user agent does not parse that Markdown.
- `<noai>` is flow content. Its contents render normally and are excluded from the agent-readable view, together with their descendants. The creator chooses that scope.
- Outside both, content is neutral. The agent-readable view includes it by the algorithm below, the same way [`innerText`](https://html.spec.whatwg.org/multipage/dom.html#the-innertext-idl-attribute) includes it, with the baseline Markdown markers.

## Context Distance and Native Placement

Agents executing workflows routinely encounter human-centric security boundaries: login forms, multi-step registration screens, passwordless handoffs, OAuth consent pages, and CAPTCHAs. When the correct path is an API call, OAuth flow, device-code exchange, or human handoff, the agent needs deterministic instructions at the moment the boundary is encountered.

Domain-level parallel protocols — `auth.md`, `AGENTS.md`, `/llms.txt`, AI-specific documentation endpoints — put that instruction far from the interaction target. The agent often loads the root-level file at the beginning of a long workflow, then traverses pages, parses DOMs, calls tools, runs planning loops, and interacts with the user before it reaches the relevant form. The greater the token distance between the instruction and the required interaction, the more likely the model is to lose the specific constraint: an OAuth scope, a callback URL rule, an instruction not to automate a CAPTCHA, or the requirement to switch from DOM interaction to a native API.

The failure is editorial drift and context distance. The web platform should not require a new Markdown file for every sub-domain of agent interaction when the consuming architecture works best with local constraints. Element-level primitives solve the placement problem by co-locating the directive with the UX it governs. The agent-readable view emits that directive where it was authored, interleaved with the extracted content around it. The agent reads the instruction beside the barrier, in the same passage of text.

## Why an Element, and Not an Attribute

The element-versus-attribute question collapsed `<popup>` into the `popover` attribute in 2022 and is the first question this proposal must answer. The answer differs because the consumer differs.

`popover` was a render concern — same human reader, different presentation — so an attribute on existing elements was sufficient. Agent context is a different consumer entirely, with its own parsing model: raw text rather than a DOM subtree, ignored by the render tree, surfaced through a separate query path. That is precisely the structural condition that justified `<script>` and `<style>` as elements rather than attributes — different consumer, different parse mode, dedicated element. The precedent is direct.

The `<noai>` partner reinforces the element shape: an attribute could mark a single node, but wrapping a complete region of the DOM — a navigation, an interactive widget, a gallery — requires a container. Attributes do not contain.

## The Parser Contract

`<ai>` is tokenized as raw text, in the RAWTEXT state used for `<style>`: the contents are not child DOM nodes, so Markdown characters such as `<`, `>`, and `&` do not form tags. The user-agent stylesheet applies `ai { display: none !important; }`. `<noai>` parses and renders normally; a conforming agent-readable view omits its subtree. The narrative is in the explainer: [The Parser Contract](./explainer.md#the-parser-contract).

## The Programmatic Surface

JavaScript, browser features, extensions, assistive technologies, and server-side processors obtain the agent-readable view through one algorithm. On an element the scope is that element's subtree, as with `querySelectorAll` and `innerHTML`. On `Document` the scope is the document element. The string is one document-order walk: each `<ai>` block is emitted where the author wrote it, inside an ai fence, interleaved with the rest of the view, and each `<noai>` subtree is omitted. Co-location in that string is the point of the pair. The narrative is in the explainer: [The Programmatic Surface](./explainer.md#the-programmatic-surface).

The output is defined by the algorithm below, the same way `innerText` is defined by HTML's [get the text steps](https://html.spec.whatwg.org/multipage/dom.html#get-the-text-steps) and [rendered text collection steps](https://html.spec.whatwg.org/multipage/dom.html#rendered-text-collection-steps). It depends on rendering in the same situations `innerText` does. A non-CSS user agent, and a root that is not [being rendered](https://html.spec.whatwg.org/multipage/rendering.html#being-rendered), including a disconnected element, follow `innerText`'s fallback. `getAgentReadableView()` does not throw.

`<ai>` and `<noai>` use `HTMLElement`, as `<section>`, `<nav>`, and `<noscript>` do. There is no `HTMLAIElement`. `<ai>` exposes no element-specific attributes. Its raw text is `textContent`. Callers find elements with existing selectors, such as `querySelectorAll('ai')`. `ShadowRoot` does not include the mixin below.

### Web IDL

```webidl
interface mixin AgentReadableView {
  DOMString getAgentReadableView();
};
Element includes AgentReadableView;
Document includes AgentReadableView;
partial interface Element {
  readonly attribute boolean isAgentReadable;
};
```

### The `ai` element

Categories:

- Metadata content.
- Flow content.
- Phrasing content.

Contexts in which this element can be used:

- Where metadata content is expected.
- Where phrasing content is expected.

Content model:

- Text.

Authors write the text as [CommonMark 0.31.2](https://spec.commonmark.org/0.31.2/). That citation is informative. Writing CommonMark is authoring guidance. The text is not parsed as HTML. The algorithm emits that text where the element was authored, inside the ai fence: a backtick [fenced code block](https://spec.commonmark.org/0.31.2/#fenced-code-blocks) whose info string is `ai`. A user agent does not parse that text, or the fence, as CommonMark or as GitHub Flavored Markdown, and user-agent conformance does not depend on either.

Tag omission in text/html:

- Neither tag is omissible.

Content attributes:

- Global attributes.

DOM interface:

- Uses `HTMLElement`.

### The `noai` element

Categories:

- Flow content.

Contexts in which this element can be used:

- Where flow content is expected.

Content model:

- Flow content.

Tag omission in text/html:

- Neither tag is omissible.

Content attributes:

- Global attributes.

DOM interface:

- Uses `HTMLElement`.

A `<noai>` element and its descendants contribute nothing to the agent-readable view. The creator chooses the scope, including primary content and an entire document body. If the root of `getAgentReadableView()` is a `noai` element, or has a `noai` ancestor, the method returns the empty string.

Characters that look like `<noai>` inside `<ai>` are raw text. They are not elements.

### `getAgentReadableView()`

The method returns the Markdown string for its subtree. It does not throw.

A **text item** is a string, a positive integer called a **required line break count**, or an **ai placeholder**. A required line break count is the integer HTML's get the text steps use to record line breaks that collapse to their maximum when adjacent. An ai placeholder holds a string: the dedented text of an `<ai>` element, not yet fenced.

To **join** a list of text items:

1. Remove any items that are the empty string.
2. Remove any runs of consecutive required line break count items at the start or end of the list.
3. Replace each remaining run of consecutive required line break count items with a string of U+000A LF code points whose length is the maximum value in the run.
4. Return the concatenation of the string items.

Join runs after ai placeholders have been replaced with strings.

To **stringify** a list of text items: copy the list, replace each ai placeholder with the string it holds, and join.

The `getAgentReadableView()` method steps are:

1. Let *root* be this.
2. If *root* is a `Document`, then:
   1. If *root*'s document element is null, then return the empty string.
   2. Set *root* to *root*'s document element.
3. If *root* is a `noai` element, or *root* has a `noai` ancestor element, then return the empty string.
4. If *root* is not [being rendered](https://html.spec.whatwg.org/multipage/rendering.html#being-rendered), or the user agent is a non-CSS user agent, then let *items* be the result of running the fallback agent-readable text steps given *root*. Otherwise, let *items* be the result of running the rendered agent-readable text steps given *root*.
5. Let *fence length* be the ai fence length of *items*.
6. Render the ai placeholders in *items* given *fence length*.
7. Return the result of joining *items*.

To compute the **ai fence length** of a list of text items *items*:

1. Let *measured* be the result of stringifying *items*.
2. Let *maximum* be 0.
3. For each run of one or more consecutive U+0060 GRAVE ACCENT code points in *measured*, if the number of code points in the run is greater than *maximum*, then set *maximum* to that number.
4. Return the greater of 3 and *maximum* + 1.

That return value is one integer for the whole view. It is the greater of 3 and one more than the longest backtick run in the emitted view. Stringify is the view with each `<ai>` block still unfenced: every string the walk emits, including markers, form-control stubs, link `href` values, alt text, and `pre` fences, together with every placeholder's text. The **ai fence** is a string of that many U+0060 GRAVE ACCENT code points. It is longer than every backtick run in *measured*. The rendered view contains an ai fence only where this algorithm writes one, and the algorithm does not escape the emitted text.

A backtick run inside `<ai>` counts, because the placeholder's text is part of *measured*. Dedent runs before that text is recorded, so a CommonMark code fence the author writes inside `<ai>` is shorter than the ai fence. A `pre` element's own fence is a string the walk emits, so the ai fence is longer than any `pre` fence. A form-control stub is an emitted string, and on the fallback path the strings from a `template` element's contents are emitted strings. A backtick run in either is part of *measured*.

An element *node* is in a **single-line marker context** for an element *root* if *node* has an ancestor element *ancestor* such that *ancestor* is an [inclusive descendant](https://dom.spec.whatwg.org/#concept-tree-inclusive-descendant) of *root* and *ancestor* is one of the following: an `h1`, `h2`, `h3`, `h4`, `h5`, or `h6` element; an `a` element that has an `href` attribute; or a `th` or `td` element.

To **fence** a string *text* with an integer *fence length*:

1. Let *fence* be a string of *fence length* U+0060 GRAVE ACCENT code points.
2. Return the concatenation of *fence*, the string "`ai`", U+000A LF, *text*, U+000A LF, and *fence*.

The info string is exactly `ai`. There is no U+0020 SPACE between *fence* and `ai`.

To **render ai placeholders** in a list of text items *items*, given an integer *fence length*: for each ai placeholder in *items*, replace that placeholder with the result of fencing the string it holds with *fence length*.

To **record an `ai` element** *node*, given an element *root*:

1. Let *text* be the result of dedenting the [descendant text content](https://dom.spec.whatwg.org/#concept-descendant-text-content) of *node*.
2. If *text* is the empty string, then return an empty list.
3. If *node* is in a single-line marker context for *root*, then:
   1. Replace every run of ASCII whitespace in *text* with a single U+0020 SPACE, and remove leading and trailing ASCII whitespace.
   2. Return a list containing *text*.
4. Return a list containing 2 (a required line break count), an ai placeholder holding *text*, and 2.

The placeholder sits between required line break counts of 2. After it is rendered, joining uses the maximum of a run of required line break counts, and it drops a run at the start or end of the list, so the fenced block is blank-line separated. An `<ai>` element whose dedented text is empty contributes nothing, including inside a single-line marker context.

An `<ai>` element is not being rendered, because the user-agent stylesheet sets `display: none`. Step 4 therefore takes the fallback when the method is invoked on an `<ai>` element. The fallback records that element's dedented text as an ai placeholder when the text is non-empty, and step 6 fences every placeholder in the view with one length. The rendered collection records a placeholder on the same condition when the element's computed `visibility` is `visible` and every ancestor element is being rendered. In a single-line marker context both paths record the text unfenced and whitespace-collapsed onto that line. An `<ai>` element under an ancestor that is not being rendered contributes nothing on the rendered path.

`getAgentReadableView()` returns a `DOMString` in every case these steps cover, including the empty string when the document has no document element, when *root* is a `noai` element or has a `noai` ancestor, or when the subtree contributes no text. It does not throw. A root that is not being rendered takes the fallback in step 4, as `innerText` does, when step 3 has not returned. A disconnected element is not being rendered. Invoking the method on a disconnected element that is not a `noai` element and has no `noai` ancestor takes that fallback. The fallback omits each `<noai>` subtree, records each non-empty `<ai>` element's dedented text as a placeholder (unfenced in a single-line marker context), and applies the baseline markers. Step 6 then fences the placeholders. Ordinary Web IDL `TypeError` applies when the method is invoked on the wrong `this` value. The steps do not throw to signal rendering, layout, or document activity.

Invoking `getAgentReadableView()`, and invoking Read Summary, must not fire events, must not change `isAgentReadable` or the `:agent-readable` and `:agent-excluded` pseudo-classes, and must not be exposed to script as a signal that an agent, a user, or assistive technology requested the view. Read Summary must not be offered only to assistive technology users in a way the page can detect. The temporary view Read Summary places in the accessibility tree does not add nodes to the DOM and is not observable by script. Read Summary shows the string these steps return. A user agent may present a fenced ai block in that string as a callout.

The **rendered agent-readable text steps**, given an element *element*, are:

1. Return the result of running the agent-readable text collection steps given *element* and *element*.

The **fallback agent-readable text steps**, given an element *element*, are:

1. Return the result of running the fallback agent-readable text collection steps given *element* and *element*.

### Rendered collection

The **agent-readable text collection steps**, given a node *node* and an element *root*, walk *node*'s [child nodes](https://dom.spec.whatwg.org/#concept-tree-child) in tree order. They do not walk a shadow tree, and they do not replace those children with flat-tree children. They are the rendered text collection steps, with the modifications in this section. Recursive calls pass the same *root*. A block-level `<ai>` element is an ai placeholder in the returned list. The method fences those placeholders after the walk.

1. If *node* is a `noai` element, then return an empty list.
2. If *node* is an `ai` element, then:
   1. If *node*'s computed value of `visibility` is not `visible`, then return an empty list.
   2. If *node* has an ancestor element that is not being rendered, then return an empty list.
   3. Return the result of recording *node* given *root*.
3. Let *items* be a new empty list.
4. For each child node *child* of *node*, in tree order:
   1. Let *current* be the result of running these steps given *child* and *root*.
   2. Append each item in *current* to *items*.
5. If *node* is an element, and *node*'s computed value of `visibility` is not `visible`, then return *items*.
6. If *node* is not being rendered, then return *items*. For this step, `select`, `optgroup`, and `option` act as the rendered text collection steps require when their computed `display` is not `none`.
7. If *node* is an element with a row in the baseline marker table, and the row applies to *node*, then return the result of the baseline marker steps given *node*, the rendered path, and *root*.
8. If *node* is a `Text` node, then return the list of strings the rendered text collection steps produce for *node* from its CSS text boxes, including that algorithm's white-space processing and `text-transform` rules.
9. If *node* is a `br` element, then append a string containing a single U+000A LF code point to *items*.
10. If *node*'s computed value of `display` is `table-cell`, and *node*'s CSS box is not the last `table-cell` box of its enclosing `table-row` box, then append a string containing a single U+0009 TAB code point to *items*.
11. If *node*'s computed value of `display` is `table-row`, and *node*'s CSS box is not the last `table-row` box of the nearest ancestor `table` box, then append a string containing a single U+000A LF code point to *items*.
12. If *node* is a `p` element, then append 2 (a required line break count) at the beginning and end of *items*.
13. If *node*'s used value of `display` is block-level or `table-caption`, then append 1 (a required line break count) at the beginning and end of *items*.
14. Return *items*.

Step 2 is the exception for `<ai>`'s own `display: none`. An ancestor that is not being rendered still contributes nothing for that `<ai>` element on this path, as `innerText` contributes nothing for a descendant of a node that is not being rendered. Invoking the method on that `<ai>` element takes the fallback, because the element itself is not being rendered, and the fallback records the dedented text as an ai placeholder when that text is non-empty. Every other node that `innerText` skips is skipped here for the same reason, including `display: none`, the `hidden` attribute, `script`, `style`, `template`, `noscript` when it is not being rendered, and any other node that is not being rendered. A light-DOM child of a shadow host that is not assigned to a slot is not being rendered, so step 6 returns without its text when the host is being rendered.

### Fallback collection

The **fallback agent-readable text collection steps**, given a node *node* and an element *root*, are used when step 4 selects the fallback. Step 4 selects the fallback when the root is not being rendered, including a disconnected element, or when the user agent is a non-CSS user agent. They follow `innerText`'s fallback: descendant text is included whether or not it would be rendered, it is not CSS white-space processed, and shadow trees are not entered. `<noai>` still contributes nothing. `<ai>` still contributes an ai placeholder holding its dedented text, or unfenced text in a single-line marker context, and nothing when the dedented text is empty. The baseline marker table still applies. `script`, `style`, `noscript`, template contents, and nodes that are not being rendered therefore contribute their text on this path, which is the fallback `innerText` already has. Recursive calls pass the same *root*. The method fences every placeholder after either walk, with one length taken from the emitted view.

1. If *node* is a `noai` element, then return an empty list.
2. If *node* is an `ai` element, then return the result of recording *node* given *root*.
3. If *node* is a `template` element, then let *children* be the children of *node*'s template contents. Otherwise let *children* be the child nodes of *node*.
4. Let *items* be a new empty list.
5. For each node *child* in *children*, in tree order, append the items from running these steps given *child* and *root* to *items*.
6. If *node* is an element with a row in the baseline marker table, and the row applies to *node*, then return the result of the baseline marker steps given *node*, the fallback path, and *root*.
7. If *node* is a `Text` node, then return a list containing *node*'s data.
8. If *node* is a `br` element, then return a list containing a string of one U+000A LF code point.
9. Return *items*.

### Dedent

To **dedent** a string *input*:

1. Let *source* be *input* with every U+000D CR U+000A LF sequence, and every remaining U+000D CR, replaced by a U+000A LF.
2. Let *lines* be the list of strings from splitting *source* on U+000A LF, not including the separators.
3. A line is a **blank line** if every code point in it is U+0009 TAB or U+0020 SPACE. The empty string is a blank line.
4. While *lines* is not empty and its first item is a blank line, remove that item.
5. While *lines* is not empty and its last item is a blank line, remove that item.
6. If *lines* is empty, then return the empty string.
7. Let *prefix* be the longest string of U+0009 TAB and U+0020 SPACE code points that is a prefix of every line in *lines* that is not a blank line. Blank lines do not affect *prefix*.
8. For each line in *lines*, if the line begins with *prefix*, remove that prefix; otherwise remove the longest prefix of *prefix* that the line begins with.
9. Return the concatenation of the lines in *lines*, separated by U+000A LF, with no trailing LF added.

Dedent removes the shared source indent and the blank lines that come from opening and closing the tag. It does not collapse spaces inside a line, and it does not remove blank lines that sit between non-blank lines. Dedent runs before the text is recorded, and fencing does not process that string further. In a single-line marker context the record steps whitespace-collapse the returned string and do not fence it. A backtick run in the text counts toward the ai fence length, because that text is part of the emitted view the length is taken from, so a CommonMark code fence the author writes inside `<ai>` is shorter than the ai fence.

### Baseline marker table

The table is the closed set of Markdown markers for elements other than `<ai>`. An element with no row contributes what `innerText` would contribute, through the collection steps above. Adding a marker means adding a row. The `table` row is a pipe table in the form the table steps below specify. User-agent conformance does not depend on CommonMark or on GitHub Flavored Markdown.

The **baseline marker steps**, given an element *element*, a path (*rendered* or *fallback*), and an element *root*, produce a list of text items. Where a step collects an element's **inline text**, it runs the path's collection steps on each child, given that child and *root*, joins the result, replaces every run of ASCII whitespace with a single U+0020 SPACE, and removes leading and trailing ASCII whitespace. An `<ai>` element in a single-line marker context is a string in that inline text, not an ai placeholder. Where a step collects an element's **block items**, it runs the path's collection steps on each child, given that child and *root*, and concatenates those lists. It does not join them. A single-line marker collapses whitespace in its inline text, so the `<ai>` text there is unfenced and part of the line. An `<ai>` element that is a sibling of the marked element stays an ai placeholder between them, and the method fences it with the rest of the view.

| Element | Contribution |
| --- | --- |
| `h1`–`h6` | One block line: *n* U+0023 NUMBER SIGN characters, a U+0020 SPACE, and the element's inline text, where *n* is the heading rank. The space is omitted when the inline text is empty. |
| `li` | A list item, as specified below. |
| `a` with an `href` attribute | `[` + inline text + `](` + the `href` attribute value + `)`. |
| `pre` | A fenced block around the element's block items. The fence is part of the emitted view, so the ai fence is longer than it. |
| `table` | A pipe table, as specified below. |
| `img` | The value of the `alt` attribute. |
| `input`, `textarea`, `select`, `button` | A stub of the control's type and label, as specified below. |

A row applies to an element when the element is of that kind and the row's extra condition holds. The `a` row applies only when the element has an `href` attribute. The `input` row does not apply when the element's type is `hidden` (ASCII case-insensitive); a hidden input returns an empty list. An `img` with no `alt` attribute returns an empty list. An `img` whose `alt` is the empty string contributes the empty string.

For `h1`–`h6`, return a list containing 1, the marker string, and 1. For `pre` and `li`, return the list those steps specify. For `table`, return a list containing 1, the marker string, and 1, unless the caption's block items contain an ai placeholder, in which case those items and a string of one U+000A LF precede the marker string in that list. For `a`, `img`, and a form control, return a list containing the marker string, unless the path is *rendered* and the element's used `display` is block-level or `table-caption`, in which case return a list containing 1, the marker string, and 1.

**List items.** If the `li` element's parent is an `ol` element, the marker is the item's number, a U+002E FULL STOP, and a U+0020 SPACE. Otherwise the marker is U+002D HYPHEN-MINUS and a U+0020 SPACE. Let *inner* be the element's block items. When *inner* contains no ai placeholder, the item string is the marker followed by the result of joining *inner*, and the result is a list containing 1, that string, and 1. When *inner* contains an ai placeholder, the result is a list containing 1, the marker, the items of *inner*, and 1. The number is computed in tree order among the `li` children of that `ol`:

1. Let *start* be 1. If the `ol` has a `start` attribute that parses as an integer, *start* is that integer. Otherwise, if the `ol` has the `reversed` attribute, *start* is the number of `li` children.
2. Let the running number be *start*.
3. For each `li` child in tree order, if that child has a `value` attribute that parses as an integer, set the running number to that integer. That running number is the child's number. If the `ol` has the `reversed` attribute, subtract 1 from the running number afterward; otherwise add 1.

**Links.** In the inline text of an `a`, replace each U+005C REVERSE SOLIDUS with two reverse solidi, and replace each U+005D RIGHT SQUARE BRACKET with a reverse solidus followed by a right square bracket. The `href` value is the attribute's value.

**Fences.** Let *inner* be the element's block items. Let *measured* be the result of joining *inner* when *inner* contains no ai placeholder, and the result of stringifying *inner* otherwise. The fence is a run of U+0060 GRAVE ACCENT. Its length is 3, or one more than the longest run of grave accents in *measured* when that run is longer than two. When *inner* contains no ai placeholder and *measured* is non-empty, the marker string is the fence, a LF, *measured*, a LF, and the fence, and the result is a list containing 1, that string, and 1. When *measured* is empty, the marker string is the fence, a LF, and the fence, and the result is a list containing 1, that string, and 1. When *inner* contains an ai placeholder, the result is a list containing 1, the fence, a string of one U+000A LF, the items of *inner*, a string of one U+000A LF, the fence, and 1. This length is the `pre` element's own fence, computed from that element's block items. The fence is a string the walk emits. The ai fence is longer than any `pre` fence, because the ai fence length is one more than the longest backtick run in the emitted view and this fence is one of those runs.

**Tables.** Let *rows* be the `tr` descendants of the `table`, in tree order, omitting a `tr` that the collection steps would skip. If *rows* is empty, return an empty list. If the table has a `thead`, the header rows are the `tr` children of that `thead`, and the body rows are the other rows. Otherwise the first row is the only header row, and the rest are body rows. A cell is a `th` or `td` child of the row, in tree order. Each cell contributes one column. The cell string is the cell's inline text, with each U+007C VERTICAL LINE replaced by a reverse solidus followed by a vertical line.

A row string is U+007C, then for each cell a SPACE, the cell string, a SPACE, and U+007C. The column count is the largest number of cells in any row. Missing cells contribute the empty string. After the header row strings, emit one separator row whose cells are three U+002D HYPHEN-MINUS characters. The marker string is the header row strings, the separator, and the body row strings, separated by LF. If the table has a `caption` element and the caption's block items contain no ai placeholder, the caption's joined block items and a LF precede that string. If the caption's block items contain an ai placeholder, those items stay in the result, as the return rule for `table` specifies.

**Form controls.** The stub is a phrase from the next table, followed by ` labeled ` and the label string when the label string is non-empty.

| Control | Phrase |
| --- | --- |
| `textarea` | a multiline text field |
| `select` | a select field |
| `button` | a button |
| `input` type `text`, missing, or any other type not listed here | a text field |
| `input` type `search` | a search field |
| `input` type `email` | an email field |
| `input` type `password` | a password field |
| `input` type `url` | a URL field |
| `input` type `tel` | a telephone field |
| `input` type `number` | a number field |
| `input` type `range` | a range field |
| `input` type `color` | a color field |
| `input` type `date` | a date field |
| `input` type `month` | a month field |
| `input` type `week` | a week field |
| `input` type `time` | a time field |
| `input` type `datetime-local` | a local date and time field |
| `input` type `checkbox` | a checkbox |
| `input` type `radio` | a radio button |
| `input` type `file` | a file field |
| `input` type `submit` | a submit button |
| `input` type `reset` | a reset button |
| `input` type `button` | a button |
| `input` type `image` | an image button |

The label string is computed as follows. Collapse ASCII whitespace to a single space and trim ends.

- A `button` element's label string is its descendant text content, collapsed.
- An `input` of type `submit` uses its `value` attribute when that value is non-empty, and otherwise `Submit`. Type `reset` uses `value`, or `Reset`. Type `button` uses `value`, or the empty string. Type `image` uses `alt` when that value is non-empty, and otherwise `value`.
- Any other control's label string is the descendant text content of the label elements in its list of labels, in tree order, with the control's own descendant text content removed, collapsed. Several labels are joined with a single space.

The label element is not in this table, so its own text is also contributed by the ordinary collection steps. A sibling label and its control therefore both appear: the label's text, and a stub that names that label.

### `isAgentReadable`

The `isAgentReadable` getter steps are:

1. If this is a `noai` element, then return false.
2. If this has a `noai` ancestor element, then return false.
3. Return true.

The property follows DOM ancestry. It does not consider rendering, and it does not cross a shadow boundary. A `script` element that is not inside `<noai>` returns true, including when the rendered walk contributes nothing for it. `getAgentReadableView()` returns the empty string on an element whose `isAgentReadable` is false, and on a `noai` element.

### The `:agent-readable` and `:agent-excluded` pseudo-classes

This specification defines when these pseudo-classes match an element, in the same way the HTML Living Standard defines `:defined` and `:open`.

The `:agent-readable` pseudo-class must match any element that is not a `noai` element and that has no `noai` ancestor element.

The `:agent-excluded` pseudo-class must match any `noai` element and any element that has a `noai` ancestor element.

The match follows DOM ancestry, the same ancestry as the `isAgentReadable` getter. It does not consider rendering, and it does not cross a shadow boundary. An element matches `:agent-readable` when `isAgentReadable` is true, and `:agent-excluded` when `isAgentReadable` is false.

### Shadow trees

The collection steps visit child nodes. A shadow host's `getAgentReadableView()` does not include the shadow tree's elements. On a host that is being rendered, a light-DOM child that is being rendered contributes, and a light-DOM child that is not being rendered contributes nothing. A child not assigned to a slot is not being rendered. Assigned light-DOM children stay in their light-DOM position in the string; the steps do not move them to the slot.

An element inside a shadow tree has the method. Its subtree is that element. `ShadowRoot` does not have `getAgentReadableView()` or `isAgentReadable`.

`<noai>` ancestry stops at a shadow root. A `<noai>` element in the light DOM does not make elements inside a shadow tree agent-excluded. A `<noai>` element inside the shadow tree does.

On the fallback path the host's result is its light-DOM descendant text, with the same `<noai>`, `<ai>`, and marker modifications, which is `innerText`'s fallback for an element that is not being rendered.

### Conformance

This section names the conformance classes for this specification. User agents are not free to ignore non-conformant documents; the processing model applies to implementations regardless of the input.

**Documents and authors.** A conforming document uses `<ai>` and `<noai>` only in the contexts this specification allows and gives each element a content model this specification allows. Authors produce conforming documents. The elements impose no further authoring requirement. Faithful representation, what an author places inside `<noai>`, and the prose inside `<ai>`, including its use of CommonMark, are authoring guidance, not conformance criteria.

**User agents.** A conforming user agent must implement the IDL in this section on `Element` and `Document`, must parse `<ai>` with the RAWTEXT state and a case-insensitive `</ai>` end tag, must include `ai { display: none !important; }` in the user-agent stylesheet and must not give `<noai>` a user-agent display rule, must implement `isAgentReadable` and the `:agent-readable` and `:agent-excluded` pseudo-classes, and must implement `getAgentReadableView()` with the algorithm in this section, including the fallback for a non-CSS user agent and for a root that is not being rendered, including a disconnected element. The method returns a `DOMString` and does not throw. Invoking the method or Read Summary must not fire events, must not change `isAgentReadable` or the pseudo-classes, and must not be exposed to script as a signal that an agent, a user, or assistive technology requested the view. Read Summary must not be offered only to assistive technology users in a way the page can detect. The temporary view Read Summary places in the accessibility tree does not add nodes to the DOM and is not observable by script. `<ai>` and `<noai>` use `HTMLElement`. User-agent conformance does not depend on CommonMark or on GitHub Flavored Markdown. A conforming user agent does not parse `<ai>` text as either.

**Other producers of the view.** An extension, a server-side tool, a polyfill, or any other producer that claims to produce the agent-readable view must produce the string the algorithm produces for that document. A producer that does not apply CSS is a non-CSS user agent and uses the fallback steps. A producer that renders the document uses the rendered steps. The two strings can differ, as `innerText` can differ, and each matches the algorithm for that kind of producer. This class does not require the IDL, the parser, or the user-agent stylesheet.

**Consumers.** Agents, assistive technologies, and other readers of the string have no conformance requirements. The algorithm governs the string. It does not govern how a consumer interprets `<ai>` text, which trust policy it applies, or whether it honors `<noai>` outside this string. The ai fence is a provenance label. It marks author-to-agent text and confers no elevated trust. The marker is the backtick fence with the info string `ai`.

### Parsing, stylesheet, and serialization

The HTML tokenizer switches to the RAWTEXT state on an `<ai>` start tag, the state used for `<style>`, and switches back on a case-insensitive `</ai>` end tag.

The user-agent stylesheet declares `ai { display: none !important; }`. No user-agent display rule applies to `<noai>`.

Mutations inside `<ai>` and `<noai>` subtrees are observed as mutations elsewhere in the document are observed. The algorithm runs when `getAgentReadableView()` is called. A caller that wants notification of changes registers a `MutationObserver` on the relevant subtree.

The HTML fragment serialization algorithm preserves `<ai>` and `<noai>`. The raw text of `<ai>` is serialized verbatim. `<noai>` is serialized by the ordinary rules for its children. Serialization is the HTML source. It is not the agent-readable view, and it does not dedent `<ai>` text.

## Validity, Fitness, and Agentic Self-Correction

Structured agent output has to satisfy two different constraints. Structural validity asks whether the output can exist: required fields, input types, regex patterns, length bounds, schema rules, and server-side acceptance. Experiential fitness asks whether the output is the right output for the user and the situation: tone, density, explanation style, ordering, omission of irrelevant emotion, and alignment with prior user context.

HTML already gives authors strong vocabulary for validity. Form controls can declare `required`, `pattern`, `minlength`, `maxlength`, `type`, and other constraints that an agent can inspect before it acts. HTML does not give authors comparable vocabulary for fitness. There is no native attribute for "use a formal tone," "summarize in exactly three bullets," "prioritize clarity over density," or "ask the user for clarification before submitting if the request is underspecified." Overloading `title`, `placeholder`, `aria-description`, or other human-facing attributes with paragraph-length prompt engineering corrupts the accessibility surface and misuses attributes designed for brief human guidance.

`<ai>` closes that gap without changing form validation. The form remains responsible for validity. The co-located `<ai>` block carries experiential constraints and self-correction rules that the agent can read immediately before composing or submitting data. The agent can compare its intended output against both the native form constraints and the adjacent authorial instructions before execution, producing a closed-loop correction path inside the same document context rather than a one-shot guess followed by opaque generic error states.

## Examples

The OAuth documentation example is in the explainer: [Example](./explainer.md#example).

A form-centered example shows the validity and fitness split explicitly:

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

The form attributes define what the submitted payload must structurally satisfy. The `<ai>` block defines how the agent should shape the summary before submission and when it should stop to request clarification. The agent-readable view of this section, under the user-agent stylesheet with no author CSS, is below. The `<ai>` text is dedented and placed inside an ai fence. The fence length is 3: the longest backtick run in the emitted view is one, in the code span around `description`. The `<noai>` regions are absent, including the banner, the CAPTCHA, and the submit button. Navigation remains. The labels are inline and the controls are inline, so each label's text and that control's stub share a line, separated by collapsed source whitespace. The fenced block is blank-line separated from the navigation and from the form line. The rendered human interface is unchanged.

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

## Authorial Consent and the Protection Question

`<noai>` is the element-level opt-out: a region rendered for people and withheld from the agent-readable view. Bad-actor crawlers can ignore it, just as they can ignore `robots.txt` and `data-nosnippet`. The signal is a standardized reference for policy and law, not a technical lock. The full argument is in the explainer: [Authorial Consent and the Protection Question](./explainer.md#authorial-consent-and-the-protection-question).

## Accessibility

The default accessibility behavior of `<ai>` and `<noai>` follows existing render-tree and mapping precedent. CORE-AAM 1.2 §3.3 and ARIA 1.3 §4.4.2 specify that elements with `display: none` are excluded from the accessibility tree across all platform mappings (MSAA/IA2, UIA, AX API, AT-SPI, Android Accessibility). The user-agent stylesheet rule `ai { display: none !important; }`, combined with the structural exclusion specified for the element itself, deterministically removes `<ai>` content from the accessibility tree. `<noai>` parses normally; its children are exposed to assistive technology with their native semantics unchanged, and the element itself does not contribute to the accessibility tree.

The HTML Accessibility API Mappings entries for both elements follow the precedent established by `<script>`, `<style>`, `<template>`, and `<noscript>`: no corresponding role, no ARIA attributes permitted on `<ai>`, no role-mapping for `<noai>`. ARIA in HTML lists `<ai>` in the "No corresponding role" table; `<noai>` accepts any ARIA role valid on a generic flow-content container, with transparent default semantics. The proposed entries are documented in [html-aam-entries.md](./html-aam-entries.md).

### Author-Controlled Surfacing

An author may associate an `<ai>` block with a visible element via `aria-details`, per ARIA 1.3 §5.2.7.3, which permits assistive technology to expose the text content of a `display: none` subtree referenced by `aria-details`, `aria-labelledby`, or `aria-describedby`. Current support is uneven (NVDA and JAWS implement it; VoiceOver partial). The proposal documents this as a permitted authoring pattern, not as the primary surfacing mechanism.

### User-Agent "Read Summary" Affordance

The primary surfacing path is a user-agent affordance — a browser-level "Read Summary" entry point. It calls `getAgentReadableView` on the subtree it targets and shows that same string. Scoping is the same as for any other caller: like `querySelectorAll` and `innerHTML`, an element names its subtree and `Document` names the document element. The view emits every `<ai>` element the walk reaches where it was authored, inside an ai fence, interleaved with the rest of the view. The temporary view is placed in the accessibility tree at the time of invocation. It does not add nodes to the DOM and is not observable by script. Any conformant assistive technology consuming the platform accessibility API exposes the summary without requiring vendor-specific implementation. Invoking the method or Read Summary must not fire events, must not change `isAgentReadable` or the `:agent-readable` and `:agent-excluded` pseudo-classes, and must not be exposed to script as a signal that an agent, a user, or assistive technology requested the view. Read Summary must not be offered only to assistive technology users in a way the page can detect. The pattern parallels existing browser Reader Mode features (Safari Reader, Firefox Reader View, Edge Immersive Reader, Chrome Reading Mode). Read Summary shows the algorithm's output. A user agent may present a fenced ai block in that string as a callout. Reader Mode is a heuristic. The user agent is responsible for entering and leaving the summary view, announcing boundaries, and providing a return path to the full document.

### WCAG 2.2 Conformance

The proposal claims WCAG 2.2 Level AA conformance for the platform feature itself; conformance of authored content remains the author's responsibility. Specific success criteria implicated:

- **1.3.1 Info and Relationships (Level A).** Satisfied by default. `<ai>` does not present visual information requiring programmatic relationship; `<noai>` preserves all native semantics of its children.
- **1.1.1 Non-text Content (Level A).** `<noai>` wrapping a `<canvas>`, `<img>`, or other non-text element does not relieve any text-alternative obligation. The wrapped element's accessibility semantics are preserved regardless of `<noai>` parentage.
- **2.4.5 Multiple Ways, 2.4.6 Headings and Labels, 3.3.2 Labels or Instructions.** `<noai>` may wrap content these criteria cover. The creator chooses that scope. Authoring guidance discourages wrapping primary navigation, other wayfinding, form labels, and headings, because agent-mediated users lose a way through the page. See [authoring-guidance.md](./authoring-guidance.md#scope-of-noai).
- **4.1.2 Name, Role, Value (Level A).** Satisfied. Neither element is a UI component.
- **4.1.3 Status Messages (Level AA).** `<ai>` is not a live region; `aria-live` on `<ai>` has no effect because contents are outside the accessibility tree. `aria-live` regions inside `<noai>` continue to fire announcements normally.

### Cognitive Accessibility

The proposal does not claim cognitive accessibility as a primary use case. The content style optimal for agent consumption (terse, instruction-heavy, structured) diverges from the content style required for users with cognitive and learning disabilities (plain language, narrative coherence, common vocabulary, predictable structure). A single `<ai>` block cannot serve both audiences without an explicit subtype distinction. The proposal acknowledges plain-language summaries as a documented user need (W3C COGA, *Making Content Usable for People with Cognitive and Learning Disabilities*, https://www.w3.org/TR/coga-usable/) and as a candidate technique for satisfying WCAG 3.1.5 (Reading Level), but defers the plain-language case to a future companion proposal coordinated with WAI-Adapt (https://www.w3.org/WAI/adapt/).

### Risks and Mitigations

The accessibility surface introduces specific abuse vectors: `<ai>`/visible content cloaking, `<noai>` withholding AT-essential content from agent-mediated users, prompt-injection targeting AT users, ARIA-interaction edge cases, user-agent stylesheet failure modes, and differential `<ai>` content by user-agent fingerprint. The full enumeration of vectors and mitigations is documented in [risks-and-mitigations.md](./risks-and-mitigations.md). Authoring patterns and anti-patterns are documented in [authoring-guidance.md](./authoring-guidance.md).

### Cross-Specification Coordination

Implementation requires coordinated updates to: HTML Living Standard (element definitions, parsing model, `getAgentReadableView` on `Element` and `Document`, `isAgentReadable`, and the `:agent-readable` and `:agent-excluded` pseudo-classes, defined the way HTML defines `:defined` and `:open`), HTML-AAM 1.0 (entries for both elements), ARIA in HTML (table entries), and optionally the Accessibility Object Model (a `readableSummary` extension if the user-agent affordance is specified at the AOM level rather than as a UA-internal feature). CORE-AAM 1.2 and WAI-ARIA 1.3 require no amendment. Read Summary is a user-agent affordance over `getAgentReadableView()`. It does not depend on the Accessibility Object Model.

## What the Pair Enables

A complete agent-readable view of any document, constructible by the consuming agent without scraping, without denoising, without a parallel endpoint, and without overriding the author's stated intent. The author writes one document. The browser renders it for humans. The agent constructs its view from the same source by one in-place walk: each `<ai>` block is emitted where it was authored, inside an ai fence, and each `<noai>` subtree is skipped.
