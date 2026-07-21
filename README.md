# Heather's Bookshelf

Heather's personal reading shelf — romantasy, thrillers, fantasy series, and
everything else she's read and rated — searchable by genre with buy links.
Forked from [The Founder's Bookshelf](../founder-bookshelf), same
zero-dependency static-site engine: no build step, no backend, no API keys.

## Files

| File | What it is |
|---|---|
| `index.html` | Page structure, including the add-a-book modal |
| `styles.css` | All styling (rose/plum theme, distinct from the founder site's amber) |
| `data.js` | Her library (`HEATHER_BOOKS`) — 94 books built from her Goodreads export (2026-07-21). Edit this file to add/change books permanently |
| `app.js` | All logic: search/sort/filter, buy links, photo OCR, Open Library lookups, localStorage |

## What's different from The Founder's Bookshelf

- No "mentions" ranking (that only made sense for the founder-canon framing).
  Default sort here is **Highest rated** (her own Goodreads star ratings), plus
  a **★5 favorites** filter and **Recently read**.
- The add-book form asks for **her rating (0–5)** instead of a mentions count,
  and "your take" instead of "why a founder should read it."
- Everything else — photo-cover OCR add, Goodreads CSV import, Amazon/Audible/
  Goodreads buy links, affiliate-tag setting — works identically. Separate
  localStorage keys (`heathershelf.*`) so this site's data never mixes with
  the founder site's, even if both run on the same machine/browser.

## Features

- **Search** by title, author, or genre; **filter** by genre; **sort** by
  highest rated, ★5 favorites, recently read, title, or author.
- **Buy links** — Amazon + Audible search links per book, plus a direct
  Goodreads search link. Enter an Amazon Associates tag under "Affiliate
  settings" and every link gains `&tag=yourtag-20` (stored in the browser).
- **📷 Add a book from a photo** — same on-device OCR flow as the founder site.
- **Import Goodreads CSV** — ingests the export from goodreads.com → My Books →
  Import/Export (read + currently-reading shelves; to-read, did-not-finish,
  and duplicates are skipped).
- **Read badges & ratings** — `yearRead` shows "Read 2025/2026"; `reading: true`
  shows "📖 Reading now"; `rating: 1–5` shows pink stars.
- **Export library** downloads the full list as JSON.

## Run locally

```sh
python3 -m http.server 5299 -d "/Users/Matt/Desktop/heathers-bookshelf"
```

then open http://localhost:5299. (Registered as `heathers-bookshelf` in the
Family Calendar project's `.claude/launch.json`, port 5299 — the founder site
uses 5199.)

## Deploy

Same as the founder site: push to its own GitHub repo, import into Vercel
(framework preset **Other**, no build command, output dir root). Keep it a
separate repo/deployment from founder-bookshelf so the two stay independent.

## Notes

- Covers and metadata come from [Open Library](https://openlibrary.org) (free, no key).
- 4 books have no cover anywhere on Open Library yet and show a styled
  title/author fallback card instead: *Light Wielder*, *In the Veins of the
  Drowning*, *Heir of Illusion*, *Child of Shivay* (all small/indie/very-new
  releases).
- Her Goodreads to-read shelf and did-not-finish books were intentionally left
  off — this site is "what I've read," not a wishlist.
