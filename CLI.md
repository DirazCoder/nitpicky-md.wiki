# CLI

```
nitpicky-md render <file.md> [--gfm]          # html
nitpicky-md ast <file.md> [--gfm]             # AST as json
nitpicky-md explain <file.md>:<line>:<col>    # why did this parse this way
nitpicky-md analyze <file.md> [--gfm]         # near-miss diagnostics
nitpicky-md check <dir> --targets commonmark,gfm,markdown-it --fail-on-diff
```

`nitpicky` is installed as an alias of `nitpicky-md`.

## check

```
--targets commonmark,gfm,markdown-it,marked,...
--fail-on-diff    exit 1 if any divergence is found
```

`commonmark` and `gfm` are ours, built in. Anything else loads from **your**
project's node_modules at runtime (`npm i -D markdown-it`) — the
zero-dependency trade-off made explicit. Missing engines error clearly.

Example output:

```
docs/README.md: nitpicky/commonmark vs nitpicky/gfm [4..19): autolink vs text
```

## Exit codes

- `0` — clean
- `1` — divergence (`--fail-on-diff`) or error-severity diagnostics (`analyze`)
- `2` — usage/environment errors