# Diagnostics

`analyze()` reports places where your markdown *almost* did something. The
diagnostics come from the parser's own rejected decisions — the same code
that decided your `**` doesn't close anything knows it almost did. Nothing
re-scans the document with regexes.

```js
const { document, diagnostics } = analyze(md, { dialect: 'gfm' })
```

Each diagnostic has: a stable `code`, `severity` (`error`/`warn`/`info`), a
`message`, a `span`, and — where the fix is mechanical — a
`fix: { start, end, replacement }` edit in normalized-document offsets.

## The rules

- **`link-reference-undefined` (error)** — double-bracket link shapes where
  the inner bracket never resolves and renders literally: `[[label]](url)`,
  `[text][missing]`
- **`emphasis-unclosed` (warn)** — `**`/`__` opener with no closer;
  `**bold*` leaves a stray `*`
- **`fence-unclosed` (error)** — fenced code block that runs to the end of
  its container
- **`fence-close-wrong-char` (error)** — closing fence uses a different
  character than the opening one (a `///` line closes nothing)
- **`atx-missing-space` (error)** — `#Heading`: 1–6 hashes glued to text.
  Only fires outside paragraphs, so `#fragment` URL lines in prose are left
  alone
- **`table-delimiter-malformed` (error)** — pipe-and-dash row that fails
  the delimiter grammar, e.g. `| --- | : --- |`
- **`table-cell-count-mismatch` (error)** — delimiter row cell count differs
  from the header row
- **`raw-html-malformed` (warn)** — `<tag ...` that fails the raw HTML
  grammar and renders literally; TypeScript generics in prose are excluded
- **`link-inline-malformed` (error)** — `](...)` found but no complete
  destination/title/`)` follows: `[text](unfinished`
- **`list-interrupt-needs-start-1` (info)** — `2. item` right after a
  paragraph: ordered lists can only interrupt starting at 1, so the item
  stays part of the paragraph

## What was left out on purpose

Some plausible rules would fire on intentional text:

- lone backticks (quotes far more often than broken code spans)
- bare `[bracket]` references — `dp[i][j]`, `[NB ...]`; only double-bracket
  shapes fire
- single-`~` strikethrough — `~10x` and `~/.config` are literals
- short closing fences — READMEs legitimately document nested fences

A diagnostic you learn to ignore is worse than no diagnostic. Precision
beats recall here.