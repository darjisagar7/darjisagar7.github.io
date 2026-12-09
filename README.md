# Sagar Darji — portfolio and blog (multi-page version)

Split from the structured single-page version in `../structured/` on 2026-12-09.
Content is unchanged — same roles, numbers, links and 4 blog posts, taken from
the CV-approved structured site (Software Developer III at J.P. Morgan Personal
Investing, London, since June 2026; all four CV roles; DJSCE education;
publications/awards; real LinkedIn/GitHub/email links; no phone number;
no interview-preparation content). The original single-file export
(`../portfolio-and-blog.html`) and the `../structured/` folder are untouched.

## What changed vs structured/

The structured version was one `index.html` that switched between views with
JavaScript and rendered blog posts from a `POSTS` array in `assets/js/main.js`.
This version is separate real HTML pages with plain `<a href>` links — no
JavaScript, no view-switching, no `main.js` at all.

## Layout

```
darjisagar7.github.io/
  index.html                  ← home: hero, At a glance, tech strip, writing teaser (first 2 posts), contact teaser
  experience.html             ← 01 Experience, all 4 roles
  expertise.html              ← 02 Expertise, all 4 items
  background.html             ← 03 Background, education / publications / awards
  writing.html                ← 04 Writing, list of all 4 posts
  contact.html                ← 05 Contact, email + GitHub / LinkedIn
  posts/qldb-to-dynamodb.html         ← full article
  posts/go-for-java-engineers.html    ← full article
  posts/system-design-tradeoffs.html  ← full article
  posts/operating-services-aws.html   ← full article
  assets/css/style.css        ← all site styles (same Raj Parekh style as structured/)
  posts/*.md                  ← the 4 blog posts as editable Markdown source
  README.md                   ← this file
```

## Editing a post

Posts are now real HTML pages, so there is no manual `main.js` sync step
any more. Edit the post HTML directly in `posts/<slug>.html` — that is what
the live site serves. The `posts/*.md` files are kept as editable Markdown
source; if you edit a `.md` file, regenerate / update the matching `.html`
page to match, or just edit the `.html` and treat the `.md` as the draft.

## Deploy to GitHub Pages (darjisagar7.github.io)

Work on a branch, test locally, then merge to `main` — `main` is what goes live.

```bash
git clone https://github.com/darjisagar7/darjisagar7.github.io.git
cd darjisagar7.github.io
git checkout -b multi-page-portfolio
# copy the contents of this folder into the repo root, replacing index.html
cp -r ~/workspace/your_files/portfolio-and-blog/multi-page/* .
# test locally first (see below), then:
git add index.html experience.html expertise.html background.html writing.html contact.html posts assets README.md
git commit -m "Replace portfolio with multi-page structured site from CV"
git push origin multi-page-portfolio
# open a pull request to main, merge, wait 1–2 minutes, check darjisagar7.github.io
```

The repo's existing Jekyll files (`_posts/`, `_layouts/`, `_config.yml`)
can stay for now — this site is plain static HTML/CSS and does not need
Jekyll. Remove them only if you decide to drop Jekyll entirely.

## Test locally

```bash
cd darjisagar7.github.io
python3 -m http.server 8000
# open http://localhost:8000 — check home, Experience, Expertise, Background,
# Writing, Contact, and each of the 4 post pages; follow every link
```

Verified 2026-12-09 by serving this folder locally: `/`, `/experience.html`,
`/expertise.html`, `/background.html`, `/writing.html`, `/contact.html` and all
4 post pages plus `/assets/css/style.css` all returned 200, no page contains
an inline `<style>` or `<script>` block, and every internal link points to a
file that exists.
