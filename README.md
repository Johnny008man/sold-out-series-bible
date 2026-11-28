# SOLD OUT — 30-episode short-drama series bible

A complete production bible for a 30-episode vertical short drama (1 minute per
episode), built as a product-integration vehicle for [infinall.ai](https://infinall.ai).
Workplace comeback story with a slow-burn romance subplot and a light mystery thread.

## What is in here

| File | What it is |
| --- | --- |
| `SOLD-OUT-series-bible.md` | The bible: logline, characters, locations, episode DNA, product-integration rules, all 30 episode beats, CTA ladder, production plan |
| `index.html` | Reader page that renders the bible in the browser, with a download button |
| `assets/page.css` | Styling for the reader page |
| `assets/template.html` | HTML template the reader page is generated from |

## Read it

Fastest path: open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

The top bar has a **Download .md** button that saves `SOLD-OUT-series-bible.md`.
To read the source directly, open [`SOLD-OUT-series-bible.md`](SOLD-OUT-series-bible.md).

## Edit it

The bible lives in two places, so a text change is made twice:

- `SOLD-OUT-series-bible.md` — the source text, and the file the download button serves.
- `index.html` — a hand-built page with the same content inlined as HTML, so it
  opens straight from disk with no server or JavaScript.

`assets/template.html` is the page shell `index.html` was built from, and
`assets/page.css` is the styling.

## Notes

All brands in the drama are fictional; only infinall.ai is the real product
placement. Episode timings assume roughly 57 seconds of story plus a 3 second
end card.
