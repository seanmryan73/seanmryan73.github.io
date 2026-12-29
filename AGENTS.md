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
- **Keep figures accurate** — every value a figure shows comes from the app's real source, and a caption says when it shows only a sample. See `figures/computer-monitor/README.md` (the landing page) (both the landing page and the unlisted `cv-kjyo8maj/` page). `figures/vchanger/` is no longer shown on any page (2026-12-29: its app, BS-VChanger-Rust, is archived).
- **Every page has a meta CSP** — it refuses scripts and frames. `index.html` loads images only from this site and `img.shields.io`; `privacy.html` and `terms.html` (since 2026-12-05) only from this site. A new page copies the policy, and a new image host or other external resource must be added to it or the browser blocks it.
- **Privacy and Terms cover every app on the site** (since 2026-12-29: TillyTally, BS-ComputerMonitor, and the retired TikTok Auto, kept for its TikTok registration). A new app card adds its section, stating only what its code does.
- **Do not delete TikTok verification files** — `tiktokQ6MewTAmWH90sVhOtPO4AgCS6DJKBMjj.txt` must stay at repo root; TikTok may re-verify at any time.
- **Footer must link to Terms and Privacy** — required by TikTok app review guidelines.
- **No personal email in footers** — the footer Contact link goes to this repo's GitHub Issues (2026-12-05, vault `About-Screen-Standards.md`). The privacy and terms pages' own Contact sections still give the email until Sean decides on a project address: privacy questions shouldn't go to a public issue tracker, and the TikTok repo is private.
- **Download help panel** — `index.html` explains the SmartScreen, browser and UAC prompts for the unsigned exes. Update or remove it when an app becomes code-signed.
- **Shared style.css** — changes affect all four pages (index, privacy, terms, `cv-kjyo8maj/`). Test them all after any CSS edit.
- **`cv-kjyo8maj/` is Sean's unlisted job-hunting page** (2026-12-10), shared by link only. Keep its `noindex` robots meta, never link to it from another page, a sitemap or `robots.txt` (a `Disallow` line would advertise it), and use `../` for its links to the site's files. Sean asks for updates to it; there is no schedule.
- **`zj-jvp5eglo/` is "Zosafina", an unlisted job-search page Sean keeps for a family member** (2026-12-10), shared by link only, with the same unlisted rules as `cv-kjyo8maj/`. It has its own `style.css` (the shared one is not loaded) and is exempt from the Terms/Privacy footer rule, which is for the app pages. Search: Bloomington-Normal, IL only; full-time; $19/hour or $40,000/year and up (a range that only reaches $19 at its top is flagged); classroom and early childhood program jobs, plus jobs outside child care that need a bachelor's degree and use an early childhood background (added 2026-12-10; no IT focus). Group the outside-child-care jobs by area, Normal first, then Bloomington. The page's criteria box and chips hold the background the search is for; keep personal details out of this file, since this repo is public. Job boards show no posted dates, so each card says when it was checked; drop a card whose posting can no longer be found. On "update the search": re-search, replace the openings, change both "updated" dates, keep the "check it is still open" note, and link only URLs found in the search. The page's "What this search looks for" box states the criteria: change it with them. Unit 5 (`jobs.redroverk12.com/org/4823`) and District 87 (`applitrack.com/district87/...`) render their listings with JavaScript, so a plain fetch sees none: read them with headless Chrome `--dump-dom --virtual-time-budget=15000`. In Unit 5's text dump each job's Full/Part Time label comes just *before* its title.

## Working rules

- Prefer minimal, targeted edits.
- Changes go in as PRs that Sean reviews and merges himself; merging to main deploys GitHub Pages automatically (no CI needed).
- **Deploy leaves out agent notes** — `pages.yml` copies the site into `_site/` without `AGENTS.md` and `CLAUDE.md`, so these notes stay in the repo but are not served on the site. A new top-level notes file needs adding to that exclude list.
- When adding a new app card to index.html, follow the `.app-card` pattern already in the file.

## After this session

Run **`/wrapup`** (`c:\_repos\Obsidian\Notes\Claude\Skills\wrapup\SKILL.md`). It is the procedure; this section only adds to it. This repo's project note: `Projects/BagPipes-Site Claude Context.md`.

Repo-specific additions:

- **Apps currently listed** — keep in sync with index.html
