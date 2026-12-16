# SIGMOD Archive

Copies of ACM SIGMOD's historical publications, served at
**https://archive.sigmod.org/**, deployed over SSH by `.github/workflows/deploy-archive-sigmod.yml` on every push to `main`.
The interview video and audio live on the server in `/media/distinguished_profiles/<slug>.mp4|.mp3` (not in this repo; uploaded with rsync over SSH); the deploy never touches `/media/`.
The old GitHub Pages workflow (`pages.yml`) is kept but disabled.

| Path | What |
|---|---|
| `/publications/discs/` | SIGMOD Digital Symposium Collection (DiSC), 1999–2011: all 13 volumes |
| `/publications/anthology/` | The ACM SIGMOD Anthology: contents of volumes 1–6, images and the volume 6 pages |
| `/publications/dblp/` | The DBLP pages from the Anthology discs (1999 snapshot) |
| `/publications/interview/`, `/publications/interviews/` | Distinguished Profiles in Databases: one list page and one page per interview (89, by Marianne Winslett and H. V. Jagadish), all generated from `src/_data/profiles.json` (kept in newest-first order: recording year, then SIGMOD Record publication), with photos, posters and transcript PDFs. Video (MP4) and audio (MP3) play from `https://archive.sigmod.org/media/distinguished_profiles/<slug>.mp4|.mp3` |
| `/publications/digital-review/` | The SIGMOD Digital Review (H. V. Jagadish, editor): 1999–2000 pages and the 2006 reviews, copied from the Wayback Machine (newest capture of each page, up to September 2014). PHP pages were saved under static names; the query form and logins do not work |

The site uses the [www.sigmod.org](https://github.com/sigmod-org/www.sigmod.org) look (Eleventy, same CSS,
same footer) with a simpler header. The overview pages are Markdown in `src/`; the copied pages are in
`src/static/` and are published byte for byte, except that their links are relative, so the site works at
`/archive/` today and at its own domain later.

The copies came from www-old.sigmod.org (DiSC, Anthology) and the Wayback Machine (DBLP pages) in
November 2026. Links inside them that were already broken on the old site are left as they are.
Old www.sigmod.org addresses (`/publications/discs/…`, `/publications/anthology/…`, `/publications/dblp/…`,
`/publications/interview/…`, `/publications/interviews/…`)
are forwarded here by the www.sigmod.org 404 page.

## Build locally

```
npm ci
npm run serve        # http://localhost:8084/
PATH_PREFIX=/archive/ npm run build   # as published on GitHub Pages
```

## Moving to a custom domain

Add a `CNAME` file in `src/static/` (for example `archive.sigmod.org`), set the domain in the repository's
Pages settings, change `PATH_PREFIX` in the workflow to `/`, and update `url` in `src/_data/site.js`
and the forwarding address in www.sigmod.org's `src/404.njk`.
