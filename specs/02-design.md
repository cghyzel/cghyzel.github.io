# 02 — Design

## Stack
Plain HTML + CSS, served as-is by GitHub Pages (R-24). Chosen over Astro or Jekyll because the site is three small pages,
changes rarely, and should be editable from the GitHub web editor with nothing to install. `.nojekyll` turns off
GitHub's Jekyll processing so files are served exactly as committed. No JavaScript (R-20), no web fonts.

## Inspiration
Layout patterns are inspired by [taniarascia.com](https://www.taniarascia.com/): a sidebar on desktop, a timeline
with monospace years, small pill links beside headings, a project-card grid with a year and a link row, and
monospace metadata. These are common patterns; the rest is ours.

Deliberately **not** taken: her magenta accent and colours (we use the meiri-chengyu palette), her fonts (we use
system fonts), emoji icons, her wording ("Hey, I'm…", "digital garden", "Shelves", "Series"), her section set.

## Files
```
index.html        the homepage
projects.html     every project (R-51)
resume.html       the resume page (R-40)
style.css         all styles
favicon.svg       monogram favicon (R-23)
.gitignore        ignores *.pdf (resume PDFs are printed on demand)
.nojekyll         serve files as-is
robots.txt        allows all crawlers; points to sitemap.xml (R-55)
sitemap.xml       index of the sitemaps below and in project repos (R-55)
sitemap-pages.xml this site's pages and one-page projects (R-55)
google1c2a97b813082d48.html  Google Search Console ownership check; keep it, or Search Console loses access
images/           project clips: <name>.gif and a still <name>.png per project (R-50)
README.md         how to edit
specs/            this spec
```

## Homepage structure
```
body.layout                      grid: 240px sidebar + main at >= 900px; stacked below (R-53)
  header.sidebar                 brand (favicon + name) → index.html; nav: Home · Projects · Resume (R-53)
  main                           max-width 720px (R-46)
    section#about                h1 name, bio (R-30, R-31)
    section#timeline             ol.timeline > li: .when + phase (R-33, R-34)
    section#projects             heading + pill "All projects" → projects.html; ul.cards: the four newest cards,
                                 copied from projects.html (R-52, R-54, R-29, R-50)
    section#writing              ul.posts > li: title + .meta (R-05)
    footer.site-footer           ul.social: LinkedIn, GitHub buttons (R-38); © year · Source
```

## Projects page structure (R-51, R-04, R-53)
```
body.layout
  header.sidebar                 same as the homepage; Projects marked current (R-53)
  main
    section#projects             h1 Projects, p.bio one-line intro,
                                 ul.cards: every project, newest first; card titles are h2 here (h3 on the homepage),
                                 then p.more: pill "All repositories on GitHub" after the list
    footer.site-footer           same as the homepage (R-38)
```
No build step, so the homepage's four cards are copies of the first four here: add a project here, then copy it to
the top of the homepage list and remove the homepage's fifth card.

## Resume page structure (R-40, R-43, R-44, R-49, R-53)
```
body.layout
  header.sidebar                 same as the homepage; Resume marked current (R-53)
  main.resume
    header                       h1 name; .meta links: LinkedIn · GitHub (R-43)
    section#experience           .job per company: h3 company (+ .meta "Acquired by AWS" for Sqrrl); .role per title: h4 + .when dates; ul.bullets
    section#education            .job: University of Georgia, degree, years, honours, activities
    section#writing              same ul.posts as the homepage
    section#skills               h3 Languages + ul.chips.skills; h3 Areas + ul.chips.skills
    footer.site-footer           same as the homepage (R-38)
```
Print (`@media print`, R-44): sidebar and footer hidden; `--paper`/`--card` white, `--ink` black, links black and not
underlined; 10pt body, 22pt name, 15/12/10.5pt headings, 14×16mm margins so it fits two pages; headings stay with
what follows and a bullet is never split across pages.

## Palette (from meiri-chengyu `src/style.css`, R-14)
| Token     | Light     | Dark      | Use                              |
|-----------|-----------|-----------|----------------------------------|
| `--paper` | `#f7f2e8` | `#1b1916` | page background                  |
| `--ink`   | `#231f1a` | `#eee6d8` | body text, headings              |
| `--muted` | `#6b635a` | `#a59b8d` | secondary text, metadata         |
| `--seal`  | `#7a1f1f` | `#c0504d` | borders, rules, brand mark       |
| `--line`  | `#d9cfbf` | `#3a352e` | rules and borders                |
| `--card`  | `#fffdf8` | `#24211d` | card and sidebar background      |
| `--link`  | `#9e2a2b` | `#e07a76` | links and focus outline          |

Dark values switch on `prefers-color-scheme: dark` (R-15). `--link` is a seal-red tone readable as small text
(≈ 6.7:1 light, ≈ 5.4:1 on the dark card); dark `--seal` itself is only ≈ 3.7:1, so it's used for borders, not text (R-18).

## Typography
- Body and headings: `system-ui, -apple-system, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif`, 16px/1.65.
- Headings bold (700); h1 ≈ 2.6rem, h2 ≈ 1.35rem.
- Metadata (years, outlet · year, chips): `--mono` = `ui-monospace, "Cascadia Mono", "SF Mono", Consolas, monospace`, ≈ .8rem, `--muted`.
- Chinese text (`.kai`, e.g. 每日成语): `"KaiTi", "STKaiti", "Kaiti SC", "AR PL UKai CN", "Noto Serif SC", serif`.

## Components
- **Sidebar** (`.sidebar`): ≥ 900px the sidebar and `main` are pinned to grid row 1, columns 1 and 2, so elements that
  browser extensions inject into `<body>` can't push `main` down a screen. It's sticky full-height with a 1px `--line` right border and `--card` background;
  the brand (links to `index.html`), a `--line` rule, then Home, Projects and Resume as a vertical list; the current page
  (`aria-current="page"`) is bold `--link` on a `--paper` background (R-53). Below 900px it's a top bar with a 2px
  `--seal` bottom border and the three links inline.
- **Links**: `--link`, weight 600, underline 1px offset 3px. Card titles, post titles, the brand and footer links have no
  underline until hover.
- **Pill** (`.pill`): small rounded bordered link beside a section heading, .8rem.
- **Timeline** (`.timeline`): career phases, oldest first (R-33, R-34); grid `8.5rem 1fr`; `.when` in `--mono` `--muted`; stacks on phones.
- **Card** (`.card`): `--card` bg, 1px `--line` border, 8px radius; publish date (`time.date`, `YYYY-MM-DD`, mono, R-54), title link, one line, chips, link row
  (`Play · Source`). Hover/focus-within border `--seal`. Grid `repeat(auto-fill, minmax(220px, 1fr))` (R-29).
  Optional clip on top (`picture.shot`, R-50): flush with the card's top edge, `--line` rule under it. The `<img>` is a
  400×340 GIF (`loading=lazy`); a `<source media="(prefers-reduced-motion: reduce)">` swaps in the `.png` still.
  No JavaScript, so it can't pause; the still is the reduced-motion answer.
- **Post** (`.post`): bold title link, `.meta` mono under it.
- **Footer buttons** (`.social`, R-38): LinkedIn, GitHub. Rounded `--card` buttons with a `--line` border,
  an 18px inline SVG icon (`aria-hidden`, `currentColor`) and a text label; hover border `--seal`, text `--link`.
  Icons are simple drawn glyphs ("in" square, `< >` brackets), not brand logo files.
- **Footer** (`.site-footer`): on the homepage, the footer buttons then muted © and Source links with `--line` dividers,
  as in meiri-chengyu. The same footer on every page (R-38).
- **Resume entries** (`.job`, `.role`, `ul.bullets`): company `h3`, with a `.meta` note on the right only for an acquisition (no locations, R-49); each title an
  `h4` with dates in `.when` on the right; disc bullets. Skills are bordered chips (`.skills`).
- **Focus**: `a:focus-visible { outline: 3px solid var(--link); outline-offset: 2px; }` (R-17).

## Placeholders
All content is filled in. The only `TODO` is the commented-out project card template in `projects.html`; any new
placeholder goes in square brackets with a `<!-- TODO: … -->` comment, so `grep -n "TODO" *.html` lists what's left.

## How to add things
- **Timeline entry:** copy one `<li>` in `#timeline`; entries are career phases, oldest at the top.
- **Project:** copy the commented `<li class="card">` template in `projects.html` to the top of the list, then copy
  that card to the top of the homepage's `#projects` and delete the homepage's fifth card (R-52).
- **Post:** copy one `<li class="post">` in `#writing` — in **both** `index.html` and `resume.html` (no build step to share it).
- **Resume role:** copy a `.role` (same company) or a whole `.job` (new company) in `resume.html`, newest first.
