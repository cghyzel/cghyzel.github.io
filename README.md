# cghyzel.github.io

Personal homepage and resume, served by GitHub Pages from the root of `main`. Plain HTML and CSS: no build step,
no JavaScript. Edit a file, commit, and the site updates in a minute or two.

## Files
- `index.html` — the homepage: About, Timeline, Projects, Writing.
- `resume.html` — the resume: Experience, Education, Writing, Skills. Content comes only from LinkedIn, the 2024
  resume, or what Chris states directly; nothing invented (R-49).
- `style.css` — all styles, including the print layout (palette shared with [每日成语](https://github.com/cghyzel/meiri-chengyu);
  layout inspired by [taniarascia.com](https://www.taniarascia.com/)).
- `favicon.svg` — tab icon.
- `specs/` — vision, requirements, design, tasks and the decisions log.

Both pages share the sidebar (name, Home, Resume) and the footer (LinkedIn and GitHub buttons, © and Source).
There's no build step to share them, so **edit the sidebar and footer in both files**.

## Editing
- **Timeline entry** (`index.html`): copy an `<li>` in `#timeline`; phases, oldest first.
- **Project** (`index.html`): copy the commented `<li class="card">` template in `#projects`.
- **Post:** copy a `<li class="post">` in `#writing` in **both** `index.html` and `resume.html`.
- **Resume role:** in `resume.html`, copy a `.role` (same company) or a whole `.job` (new company), newest first.
- **Skills:** the Languages and Areas lists at the end of `resume.html`.
- **What's left to fill in:** `grep -n "TODO" *.html`.

No email, phone number or street address goes anywhere on the site (R-38, R-43).

## Resume PDF
Open `resume.html` in a browser and print it (Ctrl+P → Save as PDF). The print styles hide the sidebar and footer
and fit it on two pages. PDFs aren't kept in the repo (`.gitignore`), so print a fresh one whenever you need it.

Before publishing a change, run through [`specs/manual-checks.md`](specs/manual-checks.md).
