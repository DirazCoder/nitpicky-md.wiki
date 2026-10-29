# Getting started

## Install

```
npm install nitpicky-md
```

ESM-only, Node 20+. The library entry is browser-safe (no Node builtins —
this is enforced in CI); only the CLI touches `node:fs`.

## Your first parse

```js
import { parse, render } from 'nitpicky-md'

const doc = parse('# hello', { dialect: 'gfm' })
render('# hello') // '<h1>hello</h1>\n'
```

`parse` returns the AST — a `document` node. Every node carries three things
beyond its children:

- `type` — e.g. `heading`, `emphasis`, `table-row`
- `rule` — the producing rule, e.g. `atx-heading` vs `setext-heading` — this
  is the hook that provenance is built on
- `span: { start, end }` — exact source positions (`offset`, 1-based `line`,
  1-based `column` in code points)

Escapes, entities, and link reference definitions stay as distinct nodes
instead of being folded away, so positions can point at them.

## Your first diagnostics

```js
import { analyze } from 'nitpicky-md'

const { diagnostics } = analyze('#Heading\n', { dialect: 'gfm' })
// [{ code: 'atx-missing-space', severity: 'error',
//    message: 'heading needs a space between the #s and the text',
//    fix: { start: 1, end: 1, replacement: ' ' } }]
```

See [[Diagnostics]] for all ten rules.

## Ask "why"

```js
import { explain, formatExplanation } from 'nitpicky-md'

const explanation = explain(md, { line: 3, column: 14 })
console.log(formatExplanation(explanation))
```

Prints the deepest node covering that position, the path to it, the rule +
spec section that produced it, and the alternatives the parser rejected
there. See [[Explain]].

## Or just use the CLI

```
nitpicky-md analyze README.md --gfm
nitpicky-md explain README.md:41:1
nitpicky-md check docs/ --targets commonmark,gfm --fail-on-diff
```

All commands: [[CLI]].

## Notes on positions

- `line` and `column` match what your editor's cursor reports (1-based, tabs
  count as one column)
- `offset` points into the **normalized** document: `\r\n` and lone `\r`
  become `\n`, NUL becomes U+FFFD. Line/column numbers still match the
  original file — only byte offsets shift on CRLF inputs