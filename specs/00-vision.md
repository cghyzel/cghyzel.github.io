# 00 — Vision: cghyzel.github.io

## Problem
My work is spread out: side projects on GitHub (some with live sites), blog posts on other sites, a LinkedIn
profile and a resume. Nobody can see it in one place, and a GitHub profile alone doesn't say what I care about
or which projects are worth a look.

## Idea
A single, quiet homepage at **https://cghyzel.github.io** that introduces me in a few lines and links out to
everything else: a handful of featured projects, my writing and ways to reach me. It shares its look
with 每日成语 (meiri-chengyu), so my projects feel like they belong to the same person.

## Who it's for
- Recruiters and hiring managers deciding whether to talk to me.
- Engineers who found a project or post and want to see what else I've done.
- Me: a place to point people to instead of explaining it each time.

## Goals
1. **One page:** who I am, what I've built, what I've written, how to reach me.
2. **Zero build:** plain HTML and CSS served as-is by GitHub Pages. No framework, no package manager, no CI.
3. **Easy to edit by hand:** adding a project or post means copying one block of HTML.
4. **Consistent look:** same palette and typography as meiri-chengyu, light and dark.
5. **Decisions written down:** every behaviour is a numbered requirement (`01-requirements.md`) with a manual
   check (`manual-checks.md`); every choice is logged in `03-tasks.md`.

## Non-goals (v1)
- Hosting blog posts on this site (posts stay where they're published; this page links to them).
- Analytics, cookies, tracking scripts.
- A contact form or any server-side code.
- A JavaScript framework or static-site generator.
- ~~Multiple pages beyond the homepage.~~ Changed 2026-12-09: a separate resume page (`resume.html`) is in scope;
  nothing else beyond the homepage.
