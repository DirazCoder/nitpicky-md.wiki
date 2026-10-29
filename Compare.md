# Compare

`compare()` runs the same document through multiple engines and reports
**structural** differences — normalized token trees, never string diffs —
mapped to source ranges.

```js
import { compare, gfmProfile } from 'nitpicky-md'

const report = compare(md, [gfmProfile, myEngine])
```

Why you'd care: `www.example.com` is plain text in CommonMark and a link in
GFM; `~~strike~~` only exists in GFM. If your docs render differently on
another site, this finds *where*.

## Engines are injected

```js
const myEngine = {
  name: 'markdown-it',
  render: (md) => require('markdown-it')().render(md),
}
```

`{ name, render(md) => html }` — anything you construct from whatever parser
you already have installed. We ship `commonmarkProfile` and `gfmProfile`
(ourselves). The library never imports another markdown package — that's
the zero-dependency trade-off, and it's why the CLI loads engines from
*your* node_modules at runtime.

Divergences carry source ranges whenever one side is one of our profiles;
when both sides are injected engines, ranges are absent — we won't guess.

## What the normalizer forgives (and doesn't)

Because renderers legitimately disagree, it forgives: tag case, comments,
attribute order, boolean-attribute spelling, void-tag spelling
(`<br />` = `<br>`), entity encoding (`&amp;` = `&#38;`), whitespace-only
text between tags, trimmed text edges outside pre-ish elements, adjacent
text nodes, GFM table alignment spellings.

It does **not** forgive percent-encoding differences in `href`/`src` —
`ä` vs `%C3%A4` counts as a divergence. That's information, not noise.

The rules are validated the hard way: our commonmark profile vs markdown-it
and vs commonmark.js over all 652 spec examples produce **zero**
divergences. If two spec-passing engines don't normalize to identical
trees, a normalization rule is wrong.

## CI mode

```
nitpicky-md check docs/ --targets commonmark,gfm,markdown-it --fail-on-diff
```

Exit 1 on any divergence — see [[CLI]].