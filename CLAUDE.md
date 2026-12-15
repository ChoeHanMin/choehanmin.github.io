# choehanmin.github.io

Personal site + portfolio for 최한민 (Choi Hanmin). Plain static HTML, no
build step — GitHub Pages serves straight from `main`.

## Site map

- `index.html` — root landing page (dark "Soodal Games" terminal-style
  theme). Has its own **curated** activity list under `#log` ("COMMIT LOG"),
  styled as fake git commits. This is a highlights reel, not the full
  history — it does not have to list every single activity.
- `portfolio/index.html` — light resume-style page (navy `#1F2A44` / gold
  `#B8862F` theme) linked from the root page and from the "Projects /
  Activities / Volunteer" nav. Has the **full** Activities and Volunteer
  timelines (`<div class="trow">` rows inside `.timeline` sections).
- `portfolio/portfolio.pdf` — downloadable PDF version of the same resume
  content as `portfolio/index.html`. It's a real generated PDF, not an
  export of the HTML — see `scripts/generate_portfolio_pdf.py`.
- `photos/`, `portfolio/photos/`, `portfolio/shots/`, `images/` — static
  images referenced by the two index.html files.

## Do not touch the design of choihanmin.com

Per explicit standing instruction from the user: do not change the visual
design/layout/CSS of `index.html` or `portfolio/index.html` (the
choihanmin.com site) unless the user explicitly asks for a design change
in that message. Routine work here — adding specs, reordering entries,
fixing counts, regenerating the PDF — is **content-only**: edit the data
(timeline rows, lists, text) using the existing markup/classes, never the
styling, colors, spacing, or structure around it. The navy `#1F2A44` /
gold `#B8862F` palette is intentionally shared between this site and the
`ChoeHanMin/ChoeHanMin` GitHub profile README (treat it as the signature
color scheme) — that's expected, not a bug to "fix" by making them look
different. This applies to the generated `portfolio.pdf` too — it's
*meant* to look different from `portfolio/index.html` (plain drawn
document vs. full web page, see below); don't try to make the PDF's
layout visually match the HTML page unless explicitly asked.

Separately: per explicit standing instruction, work in this chat thread
is scoped to GitHub content (this repo + the `ChoeHanMin/ChoeHanMin`
profile README) — not other properties, and never choihanmin.com's
design as above. Every "스펙 추가" request means walking through **all
four** sync targets in the next section, every time, including actually
regenerating `portfolio.pdf` (not just confirming the link URLs are
already correct) — the three buttons/links that open it
("VIEW FULL RESUME" / "이력서 PDF" / "Full résumé (PDF)") only show the
latest content once that file itself has been regenerated and
cache-busted (see step 2).

## Adding a new activity / spec / credential

When asked to add a new "스펙" (activity, award, certification, etc.),
update all three of these, in chronological order relative to existing
entries (newest first, by start date):

1. **`portfolio/index.html`** — add a `<div class="trow">` row to the
   right `.timeline` (`#activities` or `#volunteer`). Bump the stat number
   in `.stats-5` (e.g. `21<span>개</span>` → `22<span>개</span>`) if it's
   an activity/volunteer entry, and the "21건 이상" text isn't present
   there but is echoed in the PDF's 핵심 강점 section (see below).
2. **`portfolio/portfolio.pdf`** — this is a binary file, so it must be
   regenerated rather than hand-edited:
   - Edit the matching Python list at the bottom of
     `scripts/generate_portfolio_pdf.py` (`ACTIVITIES`, `VOLUNTEER`,
     `PROJECTS`, or `AWARDS`), and bump `STATS` / the "21건 이상" mentions
     inside `STRENGTHS` if the activity count changed.
   - Run: `pip install pymupdf fonttools` (first time only), then
     `python3 scripts/generate_portfolio_pdf.py` — writes
     `scripts/portfolio_generated.pdf` (gitignored scratch output).
   - Render it to PNG and actually look at it before shipping:
     ```python
     import pymupdf
     doc = pymupdf.open("scripts/portfolio_generated.pdf")
     for i, p in enumerate(doc):
         p.get_pixmap(dpi=150).save(f"/tmp/preview_p{i+1}.png")
     ```
     Read the PNGs (all pages) to confirm the new row landed in the right
     place and nothing overflowed a page oddly.
   - Once it looks right: `cp scripts/portfolio_generated.pdf
     portfolio/portfolio.pdf`.
   - **Every** link to this file — the three `href="portfolio.pdf"` spots
     in `portfolio/index.html` and the three `.../portfolio/portfolio.pdf`
     links in the `ChoeHanMin/ChoeHanMin` README (step 4 below) — carries
     a `?v=YYYYMMDD` cache-busting query param. Bump it to today's date
     every time `portfolio.pdf` is regenerated (even if the filename
     itself doesn't change), so browsers/CDNs don't keep serving a stale
     cached copy — this has confused the user before ("아직도 과거 포폴이
     떠" even though the file on disk was already current).
3. **`index.html`** (root) — **always** add a matching entry to the
   `#log` commit list (`.commit` div, with a made-up short git-style hash
   like the existing ones, `.commit-msg`, and `.commit-meta`), per
   explicit standing instruction from the user (don't skip this one even
   though the list reads as a curated highlights reel — every new spec
   gets an entry here too). Its `.stats` "15+" 대내외 활동 number is an
   independent, intentionally-smaller highlight count — don't feel
   obligated to keep it in lockstep with the portfolio page's total.
4. **`ChoeHanMin/ChoeHanMin` GitHub profile README** (a *separate* repo,
   `github.com/ChoeHanMin/ChoeHanMin` — lowercase `choehanmin/choehanmin`
   on disk; `add_repo`/clone it if not already attached this session) —
   per explicit standing instruction from the user, every spec addition
   must also be reflected here, in **both** the Korean and English
   sections, not just one:
   - If it's an award/certification: add a bullet to the
     `<details>🏅 Awards & Certifications` list (Korean only — there's no
     separate English awards list).
   - If it's an activity/volunteer entry that changes the activity count:
     bump **every** occurrence of the old count to the new one —
     grep for the old number, don't rely on memory of where it appears.
     As of this writing that's: the `readme-typing-svg` `lines=` query
     param (line ~7), the `ACTIVITIES` shields.io badge (`🏆 Highlights`),
     `assets/terminal.svg` **and** `assets/terminal-light.svg` (count is
     baked into the SVG text itself, not just alt text), `assets/
     timeline.svg`/`timeline-light.svg` (same), the Collaborations
     paragraph (Korean, "N건 이상"), and the English Summary paragraph
     near the bottom ("N+ activities"). The organizations count
     ("ORGANIZATIONS" badge / "N+ organizations" / "N+ 조직") is a
     *separate* number from activities — only bump it if the portfolio
     PDF's own "N건이 넘는 조직" text changed too (check
     `scripts/generate_portfolio_pdf.py`'s `PAGE2_BODY` in the other
     repo), and keep both numbers equal to each other if the PDF does.
   - If it's the user's newest/most-recent ongoing activity: update the
     "🚀 Currently:" line near the top.
   - If a brand-new organization is involved: add a badge to the
     `<details>🏢 Trusted By` list too.
   - The "📄 VIEW FULL RESUME" / "이력서 PDF" link already points at
     `https://choehanmin.github.io/portfolio/portfolio.pdf` — once step 2
     above regenerates that file, this link is automatically current; no
     separate edit needed here, just don't forget step 2.
   - This repo pushes straight to its own `main` too (see
     `choehanmin/choehanmin`'s own git remote) — no PR, same as this repo.

All four targets above are updated together, every time, with no
exceptions, per explicit standing instruction from the user — don't ask
whether to touch all of them, just do it. Commit changed files in each
repo together with one descriptive commit message per repo and push
straight to `main` (see Git workflow below) without asking for
confirmation first.

## Related accounts

- Public contact address for Soodal Games (game inquiries, bug reports,
  privacy policies, admin notifications) is `soodalgames.official@gmail.com`.
  The user no longer uses their former Google account for contact; use this
  address everywhere a contact or owner email is shown. It is a
  different Google account from the user's primary email
  (`1228hanmin@gmail.com`, see userEmail context). Relevant when dealing
  with Google Play Console / Search Console site-ownership verification
  for this site.

## Git workflow for this repo

- Push directly to `main` — this is a single-owner personal site with no
  review process, and direct-to-main pushes have been explicitly
  authorized. No PR needed unless the user asks for one.
- The sandbox may also have a `claude/...`-named branch checked out from
  earlier session scaffolding; that's incidental — just push the actual
  work to `origin main`.

## PDF generation notes (`scripts/generate_portfolio_pdf.py`)

- Built directly on PyMuPDF (`pymupdf`) drawing primitives (rects, lines,
  text) rather than reportlab, because reportlab's `TTFont` cannot load
  the Noto CJK **OTF/CFF** fonts and PyMuPDF's own CFF-subsetting path
  (`doc.subset_fonts()`) is broken for this font — it silently fails to
  shrink the file, or (if fontTools pre-subsets a CFF/OTF font first)
  PyMuPDF mis-renders the subsetted glyphs as garbage. Both problems went
  away by switching to a real TrueType (glyf-outline) Korean font,
  **NanumGothic** (`scripts/fonts/NanumGothic-{Regular,Bold}.ttf`,
  committed in full, ~2MB each) instead of a CFF/OTF one.
- The script re-subsets those two fonts on every run (via
  `fontTools.subset`, see `setup_fonts()`/`_collect_used_chars()`) down to
  only the glyphs the current content actually needs, so the output stays
  ~200–300KB instead of multiple MB. This means it's safe to just edit the
  Python content lists and rerun — no manual font-subsetting step needed,
  and it stays correct even when new content introduces Korean syllables
  that weren't used before.
- Colors/column widths/table styling were reverse-engineered from the
  original hand-made `portfolio.pdf` (via `page.get_drawings()` /
  `get_text("dict")` in PyMuPDF) to match `portfolio/index.html`'s navy/
  gold theme. Page size is A4 (595.3 × 841.9pt), left/right margin 50pt.
