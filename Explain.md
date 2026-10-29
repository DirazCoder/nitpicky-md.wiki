# Explain

`explain()` answers *why is this text what it is*. Point it at a position
and it returns the deepest node covering it, the path from the document
root, the rule + spec section that produced it, and — the interesting part —
the alternatives the parser **rejected** at that exact spot, with reasons
and spec citations.

```js
import { explain, formatExplanation } from 'nitpicky-md'

const explanation = explain(md, { line: 3, column: 14 })
// or: explain(md, 26) for an offset
console.log(formatExplanation(explanation))
```

Example output:

```
3:14 (offset 26)
  plain text; from §6 Inlines; not link: the (...) part did not parse as destination + title
  path: document > paragraph > text
  rule: text (§6, https://spec.commonmark.org/0.31.2/#inlines)
  tried link: rejected -- the (...) part did not parse as destination + title (CommonMark 0.31.2 §6.6)
  tried atx-heading: rejected -- no # characters start the line (CommonMark 0.31.2 §4.2)
```

## How it works

Every AST node records the `rule` that produced it. `explain` pairs that
with the decision trace: while parsing, the parser records each accepted and
rejected construct attempt with the reason and spec section. The worked
cases (nested links, the three-rule emphasis cases, lazy continuation,
setext vs thematic break) are tested in `tests/explain/explain-cases.spec.ts`
in the repo.

## The raw trace

```js
parseFull(md, { trace: true }).internals.trace
```

The decision stream `explain` is built on: `{ construct, phase, verdict,
reason?, start?, end?, spec? }` per accepted/rejected attempt. Off by
default — when off, the parser runs the identical code path with no recorder
and allocates no event objects, and the AST is byte-identical either way
(both tested). When on, it adds roughly 1% parse time.