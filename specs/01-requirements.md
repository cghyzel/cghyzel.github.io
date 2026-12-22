# 01 — Requirements

Written in EARS form. Each requirement has a stable ID; `manual-checks.md` has one check per ID.
Do not renumber or reuse IDs. To retire one, delete it and add a new ID; the decisions log in `03-tasks.md`
says what changed and why. Requirements are listed in ID order within each section, so gaps in the numbers are
retired IDs.

Keywords: **THE SITE SHALL** (always), **WHEN** (event), **WHILE** (state), **IF … THEN** (unwanted case).

## Content
- **R-04** THE SITE SHALL feature 每日成语 (meiri-chengyu) as a project, linking to
  https://cghyzel.github.io/meiri-chengyu/ and https://github.com/cghyzel/meiri-chengyu.
- **R-05** THE SITE SHALL have a Writing section listing blog posts, each with title, where it was published,
  year, and a link to the post.
- **R-09** THE SITE SHALL link every external page with a link that opens in the same tab (no forced new tabs).
- **R-30** THE SITE SHALL show my name at the top of the main column, with no job-title line.
- **R-31** THE SITE SHALL show a short bio of at most 40 words below the name.
- **R-33** THE SITE SHALL have a Timeline section of career phases (not one entry per employer); each entry has a year range, a bold phase name and at most two sentences, with optional links.
- **R-34** THE SITE SHALL list timeline entries oldest first.
- **R-50** WHERE a project has a demo clip, THE SITE SHALL show it as an animated image at the top of its card, with
  alt text describing what the clip shows; WHILE the visitor prefers reduced motion, a still image instead.
- **R-51** THE SITE SHALL have a projects page at `/projects.html` listing every project, newest first; each card shows a
  title, a one-sentence description, the main technologies, and links to its live site (if any) and its source.
- **R-52** The homepage SHALL have a Projects section showing the four newest projects, newest first, with the same
  cards as the projects page and a link to it.
- **R-54** THE SITE SHALL show each project's publish date on its card in ISO 8601 form (`YYYY-MM-DD`): the day
  it launched (its site first went live, or, if it says its own launch date, that day; its repo going public if it
  has no site); cards are ordered by this date, newest first.
- **R-38** Every page SHALL show the same footer: contact buttons, each with an icon and a text label, for LinkedIn
  (`linkedin.com/in/cghyzel`) and GitHub (`github.com/cghyzel`), then © and a Source link. No email address anywhere
  on the site. No Contact section.

## Layout & responsiveness
- **R-13** WHILE the viewport is 375px wide, THE SITE SHALL show all content without horizontal scrolling.
- **R-29** THE SITE SHALL show project cards in a responsive grid: one column on phones, two or more when there is room.
- **R-46** THE SITE SHALL keep the content column at most 720px wide (centred on phones; beside the sidebar on wide screens).
- **R-53** WHILE the viewport is at least 900px wide, each page SHALL show a left sidebar that stays in view while the
  page scrolls, holding my name (linking to the homepage) and three page links, Home, Projects and Resume, with the
  current page marked; below 900px, the same as a top bar. No links to sections within a page.

## Theme
- **R-14** THE SITE SHALL use the meiri-chengyu palette and typography (values in `02-design.md`).
- **R-15** WHILE the system prefers a dark colour scheme, THE SITE SHALL use the dark palette.

## Accessibility
- **R-16** THE SITE SHALL use semantic landmarks: one `header`, one `main`, one `footer`, a `nav`, and a heading for each section.
- **R-17** THE SITE SHALL show a visible focus outline on every link when it is focused with the keyboard.
- **R-18** THE SITE SHALL keep body text contrast at WCAG AA (4.5:1) or better in both themes.
- **R-19** THE SITE SHALL give every image a text alternative, or mark it decorative.
- **R-20** THE SITE SHALL work with JavaScript turned off.

## Metadata
- **R-21** THE SITE SHALL set `lang`, a page title, a meta description and a viewport tag.
- **R-22** THE SITE SHALL set Open Graph title, description, URL and type so shared links preview well.
- **R-23** THE SITE SHALL have a favicon.
- **R-55** Every page SHALL name its canonical URL, and THE SITE SHALL have a `robots.txt` pointing to a `sitemap.xml`
  that leads search engines to every page and live project under this domain.

## Hosting
- **R-24** THE SITE SHALL be served by GitHub Pages from the `main` branch root of `cghyzel/cghyzel.github.io`, with no build step.
- **R-25** WHEN the homepage is published, THE SITE SHALL not break existing project sites under the same domain
  (e.g. `/meiri-chengyu/`).

## Resume page
- **R-40** THE SITE SHALL have a separate resume page at `/resume.html` using the same layout, palette and type as the homepage.
- **R-43** The resume page SHALL show no email address, phone number or street address; contact is LinkedIn and GitHub links.
- **R-44** WHEN the resume page is printed, THE SITE SHALL hide the sidebar and footer buttons and print black text on white.
- **R-49** The resume page SHALL list, in this order: experience (newest first; company, title, dates, bullet points;
  no locations, but a note when a company was acquired), education, writing, and skills. Content comes only from my
  LinkedIn profile, my 2024 resume, or what I state directly; where sources disagree, I pick. Nothing is invented.
  No certifications unless confirmed current.
