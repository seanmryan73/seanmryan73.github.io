# BagPipes-Site — Agent Context

Static portfolio site hosted at seanmryan73.github.io. Lists all published BagPipes apps. Also provides the public website URL, privacy policy, and terms of service required for TikTok API registration. Plain HTML/CSS, no build step, no JavaScript.

> **Agent context. Do this first, whichever AI tool you are.** Before any other work, open every file
> listed under *Read at session start* with your file-read tool. They are **not** loaded automatically.
> If one cannot be read, tell the user instead of carrying on without it.

## Read at session start

- `c:\_repos\Obsidian\Notes\Claude\Reference\Core-Rules.md`
- `c:\_repos\Obsidian\Notes\Claude\Reference\Core-Rules-Web.md`
- `c:\_repos\Obsidian\Notes\Claude\Projects\BagPipes-Site Claude Context.md`

Before creating a source file or script, or setting a version, read `Reference/Author-Version-Standards.md` (under `c:\_repos\Obsidian\Notes\Claude\`).

## Critical constraints

- **No build step** — files are served as-is from GitHub Pages. Do not add npm, webpack, TypeScript, or any bundler.
- **No JavaScript** — portfolio site is plain HTML/CSS only. Do not add JS.
- **Keep figures accurate** — every value a figure shows comes from the app's real source, and a caption says when it shows only a sample. See `figures/vchanger/README.md`.
- **Every page has a meta CSP** — it refuses scripts and frames. `index.html` loads images only from this site and `img.shields.io`; `privacy.html` and `terms.html` (since 2026-12-05) only from this site. A new page copies the policy, and a new image host or other external resource must be added to it or the browser blocks it.
- **Do not delete TikTok verification files** — `tiktokQ6MewTAmWH90sVhOtPO4AgCS6DJKBMjj.txt` must stay at repo root; TikTok may re-verify at any time.
- **Footer must link to Terms and Privacy** — required by TikTok app review guidelines.
- **Shared style.css** — changes affect all three pages (index, privacy, terms). Test all three after any CSS edit.

## Working rules

- Prefer minimal, targeted edits.
- Push to main — GitHub Pages deploys automatically (no CI needed).
- When adding a new app card to index.html, follow the `.app-card` pattern already in the file.

## After this session

Run **`/wrapup`** (`c:\_repos\Obsidian\Notes\Claude\Skills\wrapup\SKILL.md`). It is the procedure; this section only adds to it. This repo's project note: `Projects/BagPipes-Site Claude Context.md`.

Repo-specific additions:

- **Apps currently listed** — keep in sync with index.html
