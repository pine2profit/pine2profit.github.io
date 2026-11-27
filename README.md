<img src="https://github.com/pine2profit/pine2profit/raw/refs/heads/main/assets/icon.svg" height="45px" align="right">

# pine2profit.github.io

> The production deployment of **[pine2profit](https://github.com/pine2profit/pine2profit)** on GitHub Pages: **https://pine2profit.github.io**

This repository holds the static export of the pine2profit site and the `data/` folder the agent writes. GitHub Pages serves it as is: the site reads everything with plain `GET` requests from `data/` by relative paths, so the files here are the same files that run locally under `npx pine2profit <dir>`. Nothing runs on the server side — no API, no build step on Pages.

## Pages

| URL | what it shows |
|---|---|
| `https://pine2profit.github.io/` | the list of scripts — cards with `kind · subcategory`, verdict, 12 months via alerts, paper journal, expected per month; filters and sorting live in the query string, so a view can be sent as a link |
| `https://pine2profit.github.io/run/?id=<id>` | one script — header, verdict, the author's Pine source, the agent's report with chart references, the chart with trades and the P&L line |
| `https://pine2profit.github.io/data/<file>` | the raw data files, exactly as the agent wrote them |

## Layout

```
index.html, 404.html, run/, _next/   the static export of the pine2profit site
.nojekyll                            makes Pages serve the _next/ folder as is
data/                                the agent's output, committed next to the build:
  index_1.jsonl                        the list, one JSON line per script; index_2.jsonl, … continue it
  <id>_messages.json                   the report text for one script
  <id>_candles.json                    bars, trades and equity for the chart
  <id>_pinescript.json                 the author's script and the trade rule (optional)
```

`<id>` is a slug matching `[a-z0-9-]+`. A later index line with the same `id` replaces the earlier one, so an update is an append to the last `index_N.jsonl`, never a rewrite. Dollars are integers on a notional $10,000 account. The full contract with JSON examples: `npx pine2profit --help`.

## Publishing new data

Pages runs no checks, so the folder is validated locally before it is pushed.

1. Run the agent against a project folder with the preview running: `npx pine2profit ./project` (http://localhost:60050).
2. Validate: `npx pine2profit ./project --check` — exit code `0`, no errors. A folder with a single error would not start locally either.
3. Copy `project/data/` into `data/` here, commit and push. Pages serves the same relative paths as the local server, so what was checked locally is what goes live.

## Updating the site

A new export of [pine2profit](https://github.com/pine2profit/pine2profit) replaces `index.html`, `404.html`, `run/` and `_next/`; `data/` and `.nojekyll` stay in place.
