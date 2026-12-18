---
title: "ADR-0001: One shared stylesheet and a copied page template"
summary: Every page links assets/site.css and starts as a copy of docs/templates/page.html; no generator, no build step, no client-side includes.
updated: 2026-12-18
status: accepted
related: [assets/site.css, docs/templates/page.html, docs/design/decisions.md, docs/adapters/stack.md]
---

# ADR-0001: One shared stylesheet and a copied page template

- **Status:** Accepted (Michel confirms at PR review; bead repocket-site-tlt.2 is `requires-adr`)
- **Date:** 2026-12-18

## Context

Michel chose one shared stylesheet and page template over self-contained pages (D3 in the
[decisions log](../design/decisions.md)). Until now every page has carried its own inline
`<style>`, and the pages have drifted apart: `index.html` holds the full token set, light and
dark, while `privacy.html`, `support.html` and `impressum.html` each carry a four-colour copy and
no dark mode.

Epic repocket-site-tlt brings about 20 pages, each with a German twin under `/de/`: the main
page, the legal pages, the How to hub and its guides, the blog and its posts, and the press kit.
All of them follow Direction C, "Navy stage", from the approved
[board](../design/site-1-3/board/README.md).

The constraints:

- GitHub Pages serves branch `master` as it is. There is no build step, and the only toolchain is
  Node for `html-validate` and Python 3 for the repo's scripts.
- `.nojekyll` is required, because the docs' frontmatter would otherwise be built by Jekyll.
- Pages are hand-authored. The last page generator, `docs/design/site-1-1/build_repo.py`, went
  stale (it asserts an old `h1`) and must not be run.
- Every page must read fully without JavaScript and be crawlable, because SEO is the epic's goal.
- Fonts stay self-hosted from `assets/fonts`.

## Options considered

### A. One shared stylesheet, plus a page template that is copied by hand

`assets/site.css` holds the tokens and every shared component. `docs/templates/page.html` is a
full, valid page that a new page starts as a copy of. The header, nav, footer and coming-soon
close are repeated in each page's HTML.

- Pros:
    - Nothing changes in how the site is built or served. What is in the repo is what Pages
      serves, and a reviewer reads the real page in the diff.
    - Each page can still be hand-tuned, the way the site has always been made.
    - No new tool or dependency. Removing a page's inline CSS makes the pages smaller, and the
      browser caches the one stylesheet across pages.
- Cons:
    - The header, nav and footer are copied into every page: about 20 pages, each with a German
      twin. A change to the nav, or a new section link, touches every page in one change, and a
      missed page drifts silently.
    - Nothing yet checks that a page still matches the template.

### B. A small generator script that writes the pages from templates

A Python script (standard library only) fills one layout with each page's content and writes
the finished HTML into the repo. The output is committed, because Pages serves files as they are.
CI runs the script with `--check` and fails when a page is out of date, the way
`scripts/gen-doc-index --check` already guards the docs index.

- Pros:
    - The header, nav and footer exist once, so a nav change is one edit.
    - Drift cannot merge: CI catches a hand edit to generated output or a forgotten run.
    - The repo already trusts the same pattern for `docs/README.md`.
- Cons:
    - Every page exists twice, as its source and as its committed output, and an agent must edit
      the source, never the output. That rule is easy to break, and the last generator here went
      stale and is now dead code.
    - A page drawn by hand (the main page, guides with their drawn app screens) fits a template
      language badly; most of its markup would sit in the source unchanged.
    - It adds a tool with its own conventions and failure modes to a site that has none.

### C. Jekyll layouts and includes, built by GitHub Pages

Remove `.nojekyll` and let Pages build the site with Jekyll: one `_layouts/page.html`, includes
for the header and footer, and pages as Markdown or HTML with frontmatter.

- Pros:
    - The layout exists once, and Pages builds it with no workflow to maintain.
- Cons:
    - The docs' frontmatter is why `.nojekyll` exists. They would need excluding in
      `_config.yml`, and anything Jekyll treats specially (underscored paths, Liquid in content)
      becomes a new trap.
    - A local preview needs Ruby and the `github-pages` gem, a second toolchain beside Node and
      Python, and `python3 -m http.server` no longer shows what ships.
    - The served pages no longer exist in the repo, so a reviewer and `html-validate` see the
      sources, not the result.

### D. A build in GitHub Actions that publishes the output

A static site generator (Eleventy, Astro or a custom script) runs in a workflow, and Pages
serves the workflow's artifact instead of the branch.

- Pros:
    - Layouts, partials and asset fingerprinting, with the full power of the tool.
- Cons:
    - It changes how the site is published, not only how pages are written. A broken workflow
      stops publishing, and what is on `master` is no longer what is served.
    - It adds npm dependencies and a framework to keep current, which is the most moving parts of
      any option.

### E. Client-side includes

Each page holds placeholders, and a script fetches the header and footer, or defines them as
custom elements.

- Pros:
    - The header and footer exist once, with no build.
- Cons:
    - The nav and footer are missing without JavaScript and arrive late with it: the header jumps
      in after first paint, and crawlers may not see the links. Both work against the epic's SEO
      goal and the site's Lighthouse targets.

### F. A shared stylesheet only, with no template

Share the CSS and let each page write its own markup.

- Pros:
    - The least process.
- Cons:
    - Each page invents its own header markup, and the class names the stylesheet expects drift.
      It leaves half of D3, the page template, undone.

## Decision

**Option A.** Every page links `/assets/site.css` and starts as a copy of
`docs/templates/page.html`. No page adds a `<style>` block except for drawings that belong to
that page alone.

Option A keeps the site's one strength: the repo is the site. It adds no tool, matches how the
pages are made (by hand, often by an agent reading the real page), and it fits the board, where
each page is drawn rather than filled in. The cost is the repeated header, nav and footer. It is
paid in one sweep per nav change, which the project's rule for cross-cutting changes already
requires ("sweep every call site"). Option B is the strongest alternative, and it is the
fallback if drift becomes real; see the consequences below.

The rules:

- **Stylesheet:** `assets/site.css` is the only place for tokens and shared components. Token
  names and values are master's `index.html` `:root`, unchanged, in light and dark, plus the
  stage's own tokens, which do not flip in dark mode. Fonts are declared in it with URLs relative
  to the stylesheet, so they resolve from a page at any depth.
- **Template:** `docs/templates/page.html` holds the stage (the header, with the brand lockup and
  the nav Guides, Blog, Price and Privacy, and the language switch to the page's `/de/` twin), the
  page's title, a prose column, the coming-soon close and the footer. It is linted like every
  page, and `robots.txt` already keeps `/docs/` out of search.
- **Paths:** pages link assets and each other with root-absolute paths (`/assets/site.css`,
  `/privacy.html`), so a copy works unchanged at `/blog/` or `/de/blog/`. The site is served at
  the root of `getrepocket.com` (the `CNAME`), and the local server serves the repo root.
- **Links that exist:** a page leaves out a nav link, the language switch or an hreflang pair
  until the page it points at exists.
- **Moving a page:** a page moves onto the template in its own bead. `privacy.html` moves in
  bead repocket-site-tlt.2, with its content unchanged; the other pages follow in their beads
  (repocket-site-tlt.4 for the main page, repocket-site-tlt.5 for privacy, support and impressum
  in English and German).

## Consequences

- A change to the header, nav, footer or coming-soon close is made in the template and in every
  page in the same change. Reviewers check that the sweep is complete.
- Until each page moves, the site carries two looks: pages on the template, and pages with their
  own inline CSS. The stack adapter lists which is which.
- `index.html` keeps its own inline CSS until bead repocket-site-tlt.4 rebuilds it on the
  stylesheet. Its tokens are the stylesheet's, so the move renames nothing.
- A page on the template gains dark mode, which the legal pages never had.
- Follow-up worth filing: a standard-library check in `npm run lint` that compares each page's
  header and footer with the template's (ignoring the marked slots), so drift fails CI. If that
  check proves too loose, or nav changes become frequent, revisit Option B in a new ADR.

## References

- Bead repocket-site-tlt.2, epic repocket-site-tlt.
- [Design decisions](../design/decisions.md), D1 (Direction C) and D3 (this choice).
- [Stack adapter](../adapters/stack.md), Build & language.
