# Christian film library

A standalone static catalogue of Christian short films. Open index.html in a browser. No build step, API key, account or video storage is required. No videos are hosted here; every film plays from its original upload.

## What is in here

- `index.html`: the catalogue. All 79 films sit in one data array inside the page, with search, filters, categories and the in-site player.
- `films/`: one page per film, with its description, content note and watch links.
- `assets/`: the thumbnail for each film.
- `privacy.html`: the privacy and cookies notice.
- `catalogue.json`, `films.js`, `films-extra.js`, `films-extra-2.js`: the earlier four-film data files, kept for history. `index.html` no longer reads them.

## Where it runs

Live on Cloudflare Pages at https://film-library-playback-test.pages.dev/ and published from this repo by GitHub Pages at https://suhek7.github.io/christian-film-library/. The repository and website are public with owner approval. This repo is separate from the career site.

## Status

The 79-film catalogue, the per-film pages and the thumbnails were recovered from the live Cloudflare deployment on 11 December 2026 and committed here, so this repo now matches what is actually serving. Film availability changes over time.
