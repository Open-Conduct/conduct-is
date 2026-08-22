# Conduct.is

This folder is the complete static website for **conduct.is**.

There is no framework, package manager, or build process. The files in this folder are the files Cloudflare Pages publishes.

## Where to edit

- `index.html` — homepage content
- `questions/index.html` — common questions
- `protections/index.html` — protections
- `privacy/index.html` — privacy notice
- `accessibility/index.html` — accessibility statement
- `assets/site.css` — all visual styles and responsive layouts
- `404.html` — page-not-found screen

The remaining files provide icons, social-sharing artwork, search metadata, redirects, security headers, and machine-readable descriptions.

## Preview locally

Double-click `index.html`. Internal links and visual assets use relative paths so the site can be reviewed directly from this folder.

## Publish with Cloudflare Pages

Connect the GitHub repository containing this folder to Cloudflare Pages.

- Framework preset: None
- Build command: leave blank
- Build output directory: `.`
- Repository root: leave blank

Pushing changes to the GitHub repository updates the site through Cloudflare Pages.

## Licensing

The repository uses CC BY 4.0 for original writing and explanatory material,
Apache 2.0 for website code, and reserved rights for project names and brand
assets. See [LICENSE.md](LICENSE.md) for the exact scope.

## Editing safely

An AI assistant can edit these files directly. Ask it to preserve:

- the existing page paths;
- relative links between pages and assets;
- canonical URLs beginning with `https://conduct.is`;
- accessibility structure and keyboard behavior;
- `_headers`, `_redirects`, `robots.txt`, `sitemap.xml`, and `.well-known/security.txt`.

No files from the older shared development project need to be copied here after this repository becomes the source of truth.

