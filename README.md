# Grounded 2 Buggy Egg, Unlock and Saddle Finder

A static, single-page tool for Grounded 2 players: where a buggy's egg is,
how to unlock it, its saddle recipe, hatch time, and what it does, with a
reverse lookup for which buggies need a given saddle ingredient.

## Data

6 buggies parsed from `source.html` (Bloxodes Grounded 2 wiki, "Buggies"
page, fetched 2026-12-18, HTTP 200), matching the page's own counter
("0 / 6") and `schema.org` `numberOfItems: 6`.

Fields parsed by label from the page's embedded JSON (`cardFields` /
`fieldLabels`): `name`, `eggLocation`, `howToUnlock` (source field `unlock`),
`saddleRecipe`, `hatchTime`, `whatItDoes` (source field `abilities`). None of
the six fields were truncated with "Read more" in this source; every field
is the full embedded-JSON string, not the visible card text.

Single source; verify in game before relying on any number.

This is an unofficial fan tool, not affiliated with the Grounded 2 developers.
No game assets or logos are used.

## Files

- `index.html` / `data.js` — the product, served as static files.
- `test.js` — known-answer tests (`node test.js`).
- `../parse.py`, `../parsed.json` — the parser that produced `data.js`, kept
  outside `product/` for audit.

## Running

```
cd product
node test.js
python3 -m http.server 8000   # then open http://127.0.0.1:8000/
```
