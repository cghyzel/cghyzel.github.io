# Manual checks

No build means no test runner: these are checked by hand before each publish. One check per requirement.
`[x]` pass · `[~]` structure passes, content still a placeholder · `[ ]` not checked yet.
Last run: 2026-12-22, Layoff Layover card added: R-13, R-19, R-51, R-52, R-54 rechecked; 2026-12-12, Discord Chat Summary card added: R-51, R-52, R-54 rechecked; 2026-12-11, R-54 publish dates checked; projects page added: R-04, R-38, R-51–R-53 rechecked, plus R-13, R-16, R-21–R-23 and R-29 on `projects.html` (headless Edge at 1280px and 375px); R-50 on 2026-12-10; other rows from 2026-12-09 (local preview at 1280px, 768px, 375px; dark palette applied by hand). Checks are in ID order; gaps are retired IDs (see the decisions log).
Open `index.html` in a browser (light theme, desktop width) unless the check says otherwise.

| ID   | Check | Pass |
|------|-------|------|
| R-04 | On `projects.html`, the 每日成语 card links to `cghyzel.github.io/meiri-chengyu/` and `github.com/cghyzel/meiri-chengyu`. | [x] |
| R-05 | Every post has title, outlet, year, link. | [x] |
| R-09 | No link has `target="_blank"` (`grep target= index.html` is empty). | [x] |
| R-13 | At 375px wide there is no horizontal scrollbar (`document.documentElement.scrollWidth <= 375`). | [x] |
| R-14 | Colours and fonts match the tables in `02-design.md`. | [x] |
| R-15 | With the dark palette, background is `#1b1916` and text `#eee6d8`. | [x] |
| R-16 | One `header`, `main`, `footer`; a `nav`; every section has a heading. | [x] |
| R-17 | Tabbing through the page shows an outline on each focused link. | [x] |
| R-18 | Ink, muted and link text are ≥ 4.5:1 on paper and card in both themes (lowest: light muted/paper 5.29). | [x] |
| R-19 | Every `img` has `alt` (the sidebar logo is `alt=""`, decorative). | [x] |
| R-20 | No `<script>` tags; page works the same with JS off. | [x] |
| R-21 | `<html lang>`, `<title>`, meta description, meta viewport present. | [x] |
| R-22 | `og:title`, `og:description`, `og:url`, `og:type` present. | [x] |
| R-23 | Favicon shows in the tab. | [x] |
| R-24 | Repo has `index.html` at the root of `main`; Pages source is `main` / root; no workflow. | [x] |
| R-25 | After publishing, `https://cghyzel.github.io/meiri-chengyu/` still loads. | [x] |
| R-29 | Cards: one column at 375px, two or more at 768px and 1280px. | [x] |
| R-30 | Name is the first thing in the main column; no job-title line on the page, in `<title>` or `og:title`. | [x] |
| R-31 | Bio under the name is 40 words or fewer. | [x] |
| R-33 | Timeline has three phases (UGA; professional services to ML engineering; solutions architecture), each with years, a bold name and ≤ 2 sentences; on phones the year sits above the text. | [x] |
| R-34 | Timeline starts with 2011–2015 and ends with `2021–now`. | [x] |
| R-38 | Every page ends with the same footer: LinkedIn and GitHub buttons (icon + label, icons `aria-hidden`), then © and Source; no email anywhere (`grep -i mailto *.html` is empty). | [x] |
| R-40 | `resume.html` exists and looks like the homepage (sidebar, palette, fonts). | [x] |
| R-43 | `grep -i "mailto\|@\|phone" resume.html` finds no contact details. | [x] |
| R-44 | Print `resume.html` (Edge headless `--print-to-pdf`, US Letter): no sidebar or footer, black on white, two pages, no section heading left at the bottom of a page. | [x] |
| R-46 | At 1280px the main column is ≤ 720px, beside the sidebar; at 375px it fills the width with 16px padding. Still true after `document.body.prepend(document.createElement('div'))` (what browser extensions do). | [x] |
| R-49 | Resume sections in order (experience newest first, education, writing, skills); no locations, Sqrrl marked "Acquired by AWS"; every line traceable to LinkedIn, the 2024 resume or the owner's own words; no certifications. | [x] |
| R-50 | Each card with a clip shows it flush at the top, with alt text; with reduced motion emulated, the `.png` still shows instead (`currentSrc`). Each clip is under 1 MB. | [x] |
| R-51 | `projects.html` lists every project, newest first by year; every card has title, one-line description, tech chips, and source link (live link if it has one). | [x] |
| R-52 | The homepage Projects section has the first four cards of `projects.html` (or all, if fewer), identical and in the same order, and an "All projects" link to `projects.html`. | [x] |
| R-53 | Every page: sidebar (top bar on phones) has the name, then Home, Projects and Resume links; the current page's link is highlighted (`aria-current="page"`); no section links; no Resume button in the footer. | [x] |
| R-54 | Every card shows a `YYYY-MM-DD` date in a `<time datetime>` with the same value; dates match the first GitHub Pages deploy (Pacific time), except 每日成语 at 2026-12-09, its puzzle #1 (`LAUNCH_DATE`), and Discord Chat Summary (no site) at 2026-12-12, the day its repo went public; cards are newest first on both pages. | [x] |
| R-55 | Each page has one `<link rel="canonical">` with its live URL; `/robots.txt` and `/sitemap.xml` load after publishing, and every URL they lead to loads. | [ ] |
