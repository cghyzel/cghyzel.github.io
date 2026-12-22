# cghyzel.github.io

Personal homepage and resume, served by GitHub Pages from the root of `main`. Plain HTML and CSS: no build step,
no JavaScript. Edit a file, commit, and the site updates in a minute or two.

## Files
- `index.html` — the homepage: About, Timeline, the four newest projects, Writing.
- `projects.html` — every project, newest first.
- `resume.html` — the resume: Experience, Education, Writing, Skills. Content comes only from LinkedIn, the 2024
  resume, or what Chris states directly; nothing invented (R-49).
- `style.css` — all styles, including the print layout (palette shared with [每日成语](https://github.com/cghyzel/meiri-chengyu);
  layout inspired by [taniarascia.com](https://www.taniarascia.com/)).
- `favicon.svg` — tab icon.
- `robots.txt`, `sitemap.xml`, `sitemap-pages.xml` — tell search engines what to read.
- `images/` — project clips for the cards (a `.gif` and a still `.png` per project).
- `specs/` — vision, requirements, design, tasks and the decisions log.

All three pages share the sidebar (name, Home, Projects, Resume) and the footer (LinkedIn and GitHub buttons, © and Source).
There's no build step to share them, so **edit the sidebar and footer in every page**.

## Editing
- **Timeline entry** (`index.html`): copy an `<li>` in `#timeline`; phases, oldest first.
- **Project:** copy the commented `<li class="card">` template to the top of the list in `projects.html`. Then copy
  the finished card to the top of `#projects` in `index.html` and delete the homepage's fifth card, so the homepage
  keeps the four newest (R-52).
  If it has a live site, add its URL to `sitemap-pages.xml` (or its own sitemap to `sitemap.xml`).
- **Post:** copy a `<li class="post">` in `#writing` in **both** `index.html` and `resume.html`.
- **Resume role:** in `resume.html`, copy a `.role` (same company) or a whole `.job` (new company), newest first.
- **Skills:** the Languages and Areas lists at the end of `resume.html`.
- **What's left to fill in:** `grep -n "TODO" *.html`.

No email, phone number or street address goes anywhere on the site (R-38, R-43).

## Project clips
Each card can have a short looping clip on top (R-50). Record the game at a phone-sized 400px-wide viewport, then
crop to 400×340 and convert with ffmpeg, keeping it under 1 MB:

```sh
ffmpeg -ss <start> -i clip.webm -vf "fps=6,crop=400:340:0:<top>,split[a][b];[a]palettegen=max_colors=48:stats_mode=diff[p];[b][p]paletteuse=dither=none:diff_mode=rectangle" -loop 0 images/<name>.gif
```

Save one representative frame as `images/<name>.png`: it's shown instead when the visitor has reduced motion on.
Write alt text that says what the clip shows.

## Resume PDF
Open `resume.html` in a browser and print it (Ctrl+P → Save as PDF). The print styles hide the sidebar and footer
and fit it on two pages. PDFs aren't kept in the repo (`.gitignore`), so print a fresh one whenever you need it.

Before publishing a change, run through [`specs/manual-checks.md`](specs/manual-checks.md).
