# 03 — Tasks

Work top to bottom. A task is done when its checks in `manual-checks.md` pass and it's ticked here.

## v1 — built 2026-12-09
- [x] T-01 Spec: `00-vision.md`, `01-requirements.md`, `02-design.md`, this file, `manual-checks.md`
- [x] T-02 `index.html`: sidebar, About, Timeline, Projects, Writing, footer — R-04, R-05, R-29 – R-34, R-38, R-52 – R-54
- [x] T-03 `resume.html`: experience, education, writing, skills — R-40, R-43, R-49
- [x] T-04 Head: lang, title, description, viewport, Open Graph on both pages — R-21, R-22
- [x] T-05 `style.css`: palette, type, sidebar layout, components, focus, print — R-13 – R-18, R-29, R-44, R-46
- [x] T-06 `favicon.svg`, `.nojekyll`, `.gitignore`, `README.md` — R-23, R-24
- [x] T-07 Walk `manual-checks.md`: 1280px, 768px, 375px, light and dark, print

## Publish — live 2026-12-09 at https://cghyzel.github.io/
- [x] T-08 Create public repo `cghyzel/cghyzel.github.io`, push `main`, enable Pages from `main` / root — R-24
- [x] T-09 Check the live site and that `/meiri-chengyu/` still loads — R-25

## Later
- [ ] T-10 Add the other portfolio projects — R-51 (Touch Grass Town added 2026-12-10, S&P 500 Filings 2026-12-11, Simple Monthly Budget 2026-12-11, Discord Chat Summary 2026-12-12, Layoff Layover 2026-12-22)
- [x] T-11 Recheck the PyDeequ download figure (12.0M/month on pypistats.org, 2026-12-22; the resume says "more than 10 million")

## Decisions log
The decisions behind v1, as they stand. Earlier versions of these choices are in the git history from v1 on.

| Area | Decision | Why |
|------|----------|-----|
| Stack | Plain HTML and CSS, no build step, no JavaScript, no analytics | Two small pages that change rarely; editable in GitHub's web editor; no cookies. |
| Stack | Spec lives in `specs/`, same format as meiri-chengyu | Every decision written down and reviewable. |
| Stack | Requirement IDs are never reused; a retired rule is deleted and replaced with a new ID | The spec shows only live rules; gaps in the numbers are retired IDs. |
| Look | meiri-chengyu palette; links in seal red (`#9e2a2b` light, `#e07a76` dark) | Projects read as one person's work; dark `--seal` is too dim for small text. |
| Look | Bold system sans headings, mono metadata, KaiTi only for Chinese text; no web fonts | Clean and fast. |
| Look | Layout inspired by taniarascia.com: sidebar, timeline, card grid, pills | Owner's pick after comparing example portfolios. Patterns only; see "Inspiration" in `02-design.md`. |
| Layout | Sidebar holds the name plus Home, Projects and Resume links; no links to sections within a page (R-53, was R-48) | Page links belong with the name; Projects added 2026-12-11 with the projects page. |
| Layout | Sidebar and main are pinned to their grid cells | Fix after launch: in Chrome, an extension injecting an element into `<body>` pushed the text one screen down. |
| Layout | Same footer on every page: LinkedIn and GitHub buttons, © and Source (R-38) | Owner's request. |
| Privacy | No email, phone number or street address anywhere on the site (R-38, R-43); the 2024 resume's contact details are not used | Avoids spam; LinkedIn lets people reach the owner. |
| Homepage | No job-title line under the name; bio: "I help engineering teams adopt AI and measure its impact at LinearB. Before that, Starburst and AWS, where I started PyDeequ. Husband, dad, polyglot, and engineer. Christian. Go Dawgs!" (R-30, R-31) | Owner's choice; work sentences added 2026-12-22 so searches and visitors see the work. |
| Homepage | Timeline is three career phases, oldest first (R-33, R-34): UGA; professional services from Big Data Consultant to ML Engineer; solutions architecture and customer success at Starburst and LinearB, with both LinearB titles | Owner's structure: the arc, not one entry per employer. Wording matches the resume. |
| Homepage | Feature 每日成语 as the first project; template card for more (R-04) | Other projects come later (T-10). |
| Homepage | Project cards newest first; Touch Grass Town leads | Added 2026-12-10; 每日成语 stays featured (R-04) but is no longer first. |
| Homepage | Project cards get a looping GIF clip, with a still for reduced motion (R-50) | GIFs need no JavaScript or video controls; cropped 400×340 copies keep each under 1 MB. The full-height clips are in each game's README. |
| Homepage | Projects page lists every project; the homepage shows only the four newest (R-51, R-52; replace R-03) | Keeps the homepage short as projects pile up. Cards are copied by hand between the two pages (no build step). |
| Search | Descriptive homepage `<title>` without a job title (R-21, R-30); canonical URLs, `robots.txt` and a sitemap index (R-55) | Only 每日成语 was in Google. One index means one submission in Search Console; projects with many pages keep their own sitemap. |
| Homepage | Cards show the publish date as `YYYY-MM-DD` instead of the year (R-54; replaces R-28) | Several projects launch in the same year, so a full date orders them and shows how recent they are. The date is the first GitHub Pages deploy, in Pacific time; 每日成语 uses its own launch day, 2026-12-09 (puzzle #1), not its 2026-12-08 deploy. |
| Writing | Three AWS posts, linked straight to aws.amazon.com, newest first; same list on both pages (R-05) | Clean, permanent URLs. Blog and year from each post's byline (PyDeequ post: Big Data Blog, 2020, not the 2024 resume's 2019). |
| Resume | Separate `resume.html` with the same look (R-40) | Owner's request. |
| Resume | Content only from LinkedIn, the 2024 resume, or what the owner states directly; nothing invented (R-49) | A resume must be accurate. |
| Resume | No locations; Sqrrl marked "Acquired by AWS" (R-49) | Owner's choice. |
| Resume | Titles: LinearB "Senior Solutions Architect" (from Mar 2026) and "Senior Customer Success Manager and Tech Lead" (Sep 2024 to Mar 2026), each with its own bullets, both shown so dates hold up in a background check; Starburst's two titles on one line; Teradata "Big Data Consultant"; Sqrrl and AWS titles from the 2024 resume | Owner's choices; LinearB matches the homepage. |
| Resume | LinearB bullets give no revenue figures, customer names or churn details | Current employer: its business numbers stay private. |
| Resume | Metrics kept: Starburst NPS above 65 and $5M ARR expansion; PyDeequ "more than 10 million downloads a month" (12.0M on pypistats.org, 2026-12-22; rounded down so it stays true) | Owner's choice. The 2024 resume's "AAR" read as ARR. |
| Resume | Awards: LinearB Customer Dedication Award (2026); Starburst TAM of the Year (2023) | Stated by the owner. Worded differently so they don't read as a template. |
| Resume | No certifications | AWS certifications expire after three years; list them only once confirmed current. |
| Resume | Skills: Languages (Python, Java, SQL, Bash, Rust); nine Areas, current focus first, ending with Mentorship | Trimmed from 15 to keep it readable; AI and Spec-Driven Development are backed by a LinearB bullet. |
| Resume | Print styles fit two pages; PDFs are printed on demand and kept out of git (`.gitignore`) | A committed PDF would go stale with every edit. |

## Open questions
- Custom domain later? (Would add a `CNAME` file; not needed for v1.)
