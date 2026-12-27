---
title: Stack adapter
summary: Every command an agent runs against Repocket-site's code — build, test, lint, the CI-mirror quality gate, running the site, and the UI render check.
updated: 2026-12-26
status: living
---

# Stack adapter

Every command an agent runs against this project's code lives here. Core kit files
(CLAUDE.md, the subagents, the skills) reference the section names below and never hardcode
commands — so swapping the stack means editing this one file.

## Build & language

Plain HTML/CSS/JS static site, no build step, no framework, no bundler — the site is exactly
the files served. Source lives at the **repository root** (not under a `site/` subfolder): the
brief's own README says "Copy the contents of `site/` to the repo root, including the dotfile
`.nojekyll`." GitHub Pages serves branch `master`, path `/`, at the custom domain in `CNAME`
(`getrepocket.com`), so the site sits at the domain's root and root-absolute paths
(`/assets/site.css`) resolve.

Pages share one stylesheet and start from one page template
([ADR-0001](../adr/2026-12-18-shared-stylesheet-and-page-template.md)). Pages move onto them one
bead at a time, so until every page has moved the site has two kinds of page, plus the 1.0
guides' old URLs:

- **On the page template:** the main page `index.html`, `privacy.html`, `support.html`,
  `impressum.html`, the press kit `press.html`, the How to hub `how-to/index.html` and its guide
  `how-to/set-up-budget-categories.html`, the blog `blog/index.html` and its posts
  `blog/simple-expense-tracker-iphone.html`, `blog/easy-budget-planner-app.html`,
  `blog/track-expenses-without-bank.html`, `blog/budget-multiple-bank-accounts.html` and
  `blog/where-repocket-is-heading.html`, and the German twins that exist, `de/index.html` (served at
  `/de/`), `de/privacy.html`, `de/support.html`, `de/impressum.html`, `de/press.html`,
  `de/how-to/index.html`, `de/how-to/set-up-budget-categories.html`, `de/blog/index.html`,
  `de/blog/haushaltsbuch-app-iphone.html`, `de/blog/einfache-budget-app.html`,
  `de/blog/haushaltsbuch-app-ohne-bankverbindung.html` and `de/blog/umschlagmethode-digital.html`.
  They link `/assets/site.css` and carry no
  `<style>` and no JavaScript except the press kit's few lines for its Copy button (shown only
  where the clipboard can be written); the main page and the posts carry JSON-LD in a
  `<script type="application/ld+json">`. Each language has its own URL (English at `/<page>`,
  German at `/de/<page>`, `<html lang="de">`), so they carry no `data-l` spans and no language
  script: the nav's language switch links the twin, and each page has a self canonical and the
  same hreflang trio (`en`, `de`, `x-default` on the English URL). A page may exist in one
  language alone (owner, 2026-12-26, see [Terminology](../guide/terminology.md)): its hreflang
  then names only itself (`en` and `x-default` on an English page), and its language switch links
  the other language's index for that part of the site, as the English post
  `blog/where-repocket-is-heading.html` links `/de/blog/`. The main page's canonicals are
  `https://getrepocket.com/` and `https://getrepocket.com/de/`, and the hub's
  `https://getrepocket.com/how-to/` and `https://getrepocket.com/de/how-to/`.
- **Self-contained:** `404.html` and `join/index.html`, each with its own inline `<style>` (and
  `404.html` its `<script>`), as described below. The 1.0 guides' old URLs
  (`how-to/everyday.html`, `how-to/people.html`) are neither: short pages that link
  `/assets/site.css` and send visitors on, described below.

- `assets/site.css`: the shared stylesheet. It holds the Direction C tokens (master's
  `index.html` `:root` names and values, light and dark, plus the stage's own tokens), the
  `@font-face` rules for `assets/fonts`, the type scale, the stage with its curved edge, the
  header, the nav, prose, tiles, category tiles, the category glyph, the What's new note, the App Store
  badge, the store close, and the footer. Its last part is the main page's own: the hero with the open ring
  (`assets/ring-open.svg`) framing the month's total and the category split. The English page
  (set 4, bead repocket-site-tlt.29) adds the look-ahead note under the App Store badge, both
  ending above Safari's bar on a phone (`.badge-on-first-screen`), and runs in parts, in this
  order: logging (To sort, the wider card, and the widget), your expenses as yours (export and the
  bank login), the maker tile in a section of its own, the look-ahead (Michel's opening and two
  sketches on paper), the plan (the field of category tiles, what's left, Insights and a cover),
  the questions in one column and the price on its own row. The German page keeps the field of
  category tiles, one card per idea (what's left, Insights, the widget, a cover, the bank login,
  the price) and the questions beside the maker tile until its set 4 comes with bead
  repocket-site-tlt.30. Both end with the What's new section, whose five cards each open on a
  drawing (the plan ring, Insights, a tag, the iPad split view, a bill with Set aside) in the dark
  token values. After it come the How to
  pages' own classes: the guide's step dots on the stage, one tile per step with its screen drawn
  in the tokens (the starter names, the amount and the category tapped, a budget, what's left),
  and the hub's guide card; then the press kit's own part: its stage with the tagline, the
  one-line description and the app icon, the facts, the downloads and the press contact. Last
  come the blog's classes: the post's stage title with the open ring, the post's body beside "In
  this post" and its guide card, the drawings on tiles (the amount and the category tapped, the
  category list, what's left), the ways to log, and the index's post card, whose sketch for
  "Where I’m taking Repocket" sits on a paper of its own (`.sketch-paper`); then a post's budgets
  drawing (each category's row with what's left or over and its bar in the category's paint) and
  Keep reading, the cards linking the three posts that follow. Changing it changes every page on the
  template, so render all of them.
- `docs/templates/page.html`: the page template, a full page a new page starts as a copy of. Its
  comments say what to fill in and what stays. It is linted like every page, and it renders at
  `http://localhost:8000/docs/templates/page.html` (`robots.txt` keeps `/docs/` out of search).
  A change to its header, nav, footer or store close is made in every page on the template
  in the same change.

- `index.html`, `privacy.html`, `support.html`, `press.html`, `impressum.html`: the main page,
  the legal pages, support and the press kit, with their German twins under `de/`, all on the
  page template; the How to pages and the blog below are too. Every page on the template has the
  nav links How to, Blog, Price and Privacy, then the language switch (German Anleitungen, Blog,
  Preis, Datenschutz), and the footer
  links Privacy, Support, Impressum, How to and Press kit, in that order (German Datenschutz,
  Support, Impressum, Anleitungen, Pressematerial). Each German twin's brand and Price
  links point at the German main page (`/de/`, `/de/#price`), and the German main page's What's
  new links at `/de/#new`. Every store close links the App Store badge's listing.
- `how-to/index.html` (served at `/how-to/`) and `how-to/set-up-budget-categories.html`: the How
  to hub and its first guide, "Set up your budget categories in a minute.", on the page template
  with German twins under `de/how-to/`, as Direction C's guide artboard
  (`docs/design/site-1-3/board/Guide.dc.html`). The guide's screens are drawn in its HTML with
  the tokens, not captured. Every page on the template links the hub from its nav and its footer
  (German "Anleitungen"). The hub lists only guides that exist; the guides for covers, Settle up
  and money held for someone else come with bead repocket-site-tlt.8.
- `blog/index.html` (served at `/blog/`) and `blog/simple-expense-tracker-iphone.html`: the blog
  and its first post, "A simple expense tracker for iPhone: log each expense in seconds", on the
  page template with German twins under `de/blog/` (the post's twin is
  `de/blog/haushaltsbuch-app-iphone.html`, a German slug (owner, 2026-12-19), titled "Einfache
  Haushaltsbuch-App fürs iPhone: Ausgaben eintragen, Budgets im Blick"), as Direction C's post
  artboards (`docs/design/site-1-3/board/PostEN.dc.html` and `PostDE.dc.html`). A post carries
  `BlogPosting` JSON-LD and `og:type` `article`, draws its screens in HTML with the tokens, links
  the main page and its guide, and ends with the store close; under the post and its aside,
  Keep reading (German "Weiterlesen") links the three posts that follow it in publish order,
  the order this list numbers them, wrapping round to the first post after the newest, so every
  post is linked from exactly three others (owner, 2026-12-24): the first links the second,
  third and fourth, the fourth links the fifth, first and second, and the fifth links the first,
  second and third, in that order. Each card is the linked post's H1 on that post's paint, one
  paint per post (first sky, second olive, third lagoon, fourth plum, fifth berry), the same on
  every post. A new post takes the next place in the order, and the three posts before it change
  their Keep reading to match. This holds for the English posts; the German posts keep linking
  each other as before until the German post exists, bead repocket-site-tlt.30. The second post
  is `blog/easy-budget-planner-app.html`, "An easy budget planner: give each category a budget",
  with its German twin on a German slug,
  `de/blog/einfache-budget-app.html` ("Einfache Budget-App: Gib jeder Kategorie ein Budget").
  The third is `blog/track-expenses-without-bank.html`, "Track every expense by hand, in a few
  seconds", its twin `de/blog/haushaltsbuch-app-ohne-bankverbindung.html` ("Jede Ausgabe von
  Hand, in ein paar Sekunden"); its target search is a bank-connection phrase, which only its
  title, meta description, URL and JSON-LD carry (owner, 2026-12-19; see
  [Terminology](../guide/terminology.md)).
  The fourth is `blog/budget-multiple-bank-accounts.html`, "Budgeting with Monzo Pots or several
  bank accounts: a category for each", its twin `de/blog/umschlagmethode-digital.html`
  ("Umschlagmethode digital: eine Kategorie für jedes Konto"): a category for each bank account
  a person budgets with; bank product names such as Monzo Pots or N26 Spaces name the bank's
  product, never a category (see [Terminology](../guide/terminology.md)).
  The fifth is `blog/where-repocket-is-heading.html`, "Where I’m taking Repocket", Michel's post
  on where he is taking Repocket, under the exception that lets it paint the future (see
  [Terminology](../guide/terminology.md)). It is in English only until its German twin comes
  with bead repocket-site-tlt.30, so it carries no `de` alternate and its language switch links
  `/de/blog/`; the blog index's card for it draws the main page look-ahead's first sketch.
  Every page on the template links the blog from its nav (German "Blog"). The index lists only
  posts that exist, newest first.
- `how-to/everyday.html` and `how-to/people.html`: the 1.0 guides' old URLs, kept so links to
  them still land. Each is a short page with a meta refresh, a canonical to its successor and a
  visible link (GitHub Pages has no server redirects): `everyday.html` goes to
  `/how-to/set-up-budget-categories.html`, `people.html` to the hub until its successor exists
  (bead repocket-site-tlt.8). They carry no nav, are English only and stay out of the sitemap.
- `404.html` and `join/index.html`: self-contained (inline `<style>`), `noindex` and out of the
  sitemap. `404.html` is GitHub Pages' not-found page; its script sends any `/join/<anything>`
  URL to `/join/`. `join/index.html` is the page a shared-category invite link opens when the
  app is too old to open it ("Update Repocket to join"). Neither is on the page template: their
  footers link only the main page, Privacy, Support and Impressum, and their headers carry no
  nav links.
- `assets/illustrations/` and `assets/screens/` are gone (bead repocket-site-vfo, 2026-12-19):
  the brand illustrations were retired (D5 in the [decisions log](../design/decisions.md)), and
  no page showed them or the 1.0 phone screens once the main page, the How to pages and the
  press kit moved to Direction C: the pages draw the app's screens in HTML with the tokens, and
  the press kit carries no screens. Their last versions are in master's history at 59a4c6b.
- The app icon (see [Terminology](../guide/terminology.md)), derived from the 1024 px Default
  rendition exported from the app repo's `Template/App/AppIcon.icon` with Icon Composer's `ictool`
  (masked, transparent corners; bead repocket-site-tlt.3 says how):
  `assets/app-icon.webp` (216 px, `cwebp -q 90 -alpha_q 100`) for every header, footer and
  store close image; `assets/favicon-32.png` and `assets/favicon-16.png` for the favicon
  links; `favicon.ico` at the root (16, 32 and 48 px PNG frames, Pillow's ICO writer) for
  browsers that ask for `/favicon.ico` without reading the links, and no page links it; and
  `assets/apple-touch-icon.png` (180 px), flattened onto `icon.json`'s navy background
  gradient because iOS paints transparent corners black. Resample with premultiplied alpha.
  `assets/ring-open.svg` is the open ring, the Arc, Ahead and Coin layers with `icon.json`'s paths
  and fills, shown by the link preview. `assets/mark-on-light.svg` is the mugo mark in the
  "BY MUGO WORKS" lockups, not the app icon.
- `assets/og.png`: the 1200×630 link preview that every page's `og:image` and `twitter:image`
  meta tags point at, rendered from `docs/og/og.html` (see **Generated artifacts**).
- `assets/press/` holds the press kit files that `press.html` and `de/press.html` link, the
  same files from both: `README.txt`, `fact-sheet.txt` and `copy.txt`; under `brand/` the app
  icon as the 1024 px Default export (`repocket-app-icon-1024.png`, see the app icon below, run
  through `oxipng -o 4 --strip safe`) and its four layers as SVG
  (`repocket-app-icon-layer-{coin,bars,ahead,arc}.svg`: each the app repo's
  `Template/App/AppIcon.icon/Assets/<layer>.svg` with the fill `icon.json` gives that layer; the
  Bars gradient spans the three bars together, so it is set in user space from y 436 to 588);
  and `repocket-press-kit.zip`, everything in one download. The press kit's stage shows the icon
  as `assets/app-icon-480.webp` (the same export, `cwebp -q 90 -alpha_q 100 -resize 480 480`).
  The ZIP holds `README.txt`, `facts/` (the fact sheet and copy) and `brand/` (the icon and its
  layers) in a folder `repocket-press-kit/`. Rebuild it whenever one of those files changes:
  copy them into a scratch folder in that layout and run `zip -X -r repocket-press-kit.zip
  repocket-press-kit` there, then replace `assets/press/repocket-press-kit.zip` and check it with
  `unzip -l`. Without the videos it is small enough to commit (about 1.4 MB). Screens are left
  out of the kit until Repocket 1.3 captures are made (light and dark, English and German); the
  1.0 screens, the payday wheel video, the illustrations and the pocket icon files were retired
  from the kit (bead repocket-site-tlt.6). The GitHub releases `press-kit-2026-10-12` and
  `press-kit-2026-10-14`, which carried the 1.0 kit, were deleted with their tags on 2026-12-19.
- `sitemap.xml` lists the linked pages: `index.html` (as `https://getrepocket.com/`),
  `privacy.html`, `support.html`, `impressum.html`, the How to hub (as
  `https://getrepocket.com/how-to/`) and its guide, the German hub and guide under
  `de/how-to/`, the press kit `press.html` and `de/press.html`, and the blog (as
  `https://getrepocket.com/blog/`) and its posts with the German twins that exist under `de/blog/`;
  `robots.txt` points crawlers at it. The other German twins under `de/` are not in it yet: bead
  repocket-site-tlt.13 adds them with every page's language alternates. A page left out of the
  links is left out of it; a page
  linked again means an entry added back. Each
  `<lastmod>` is the date of the last commit that touched that page,
  `git log -1 --format=%ad --date=short -- <page>`, refreshed from `git log` whenever the
  sitemap is next updated.
- `.nojekyll` — **required** at the repo root. GitHub Pages' legacy build type runs Jekyll by
  default, and this repo's docs (`docs/**/*.md`) carry `---` frontmatter that Jekyll would
  otherwise try to build into pages. `.nojekyll` disables that processing entirely so Pages
  serves every file as-is.
- `CNAME`: the custom domain, `getrepocket.com`.

The one toolchain dependency is Node, used only to run `html-validate` in the lint step via
`npx` — pinned as a `devDependency` in `package.json` so `npm ci` gives every agent and CI run
the same version. `npm run lint` also shells out to `scripts/check-placeholders` (Python 3, no
third-party dependencies) before `html-validate` runs. There is no `npm run build`; deployment
ships the repo root as-is once GitHub Pages picks up the push to `master`.

## Dev self-verify

The cheapest real checks a dev-implementer runs before handing off. One command per line,
cheapest first.

- lint: `npm run lint` — runs `scripts/check-placeholders` (fails if any tracked `*.html`
  carries a bracket-style placeholder like `[CONTACT EMAIL]` or a bare `href="#"`; the App
  Store badges link the live listing and are not placeholders, see
  [`docs/guide/terminology.md`](../guide/terminology.md); a
  landing-page brand self-link `<a class="brand" href="#">` is a same-page top-of-page
  scroll on `index.html` and is not flagged) and then `html-validate` over every tracked
  `*.html` file (excluding the frozen design prototypes under `docs/design/**/*.dc.html`
  and QA render-evidence HTML under `docs/qa-screenshots/**/`). The `no-implicit-button-type`
  and `no-inline-style` rules are disabled in `.htmlvalidate.json` because the shipped site
  has used `<button>` outside a form (the main page's retired language switcher and keypad) and a small number of
  spot-tweak inline styles that the design brief locks in; both rules would flag on
  design-locked markup that cannot change.
- render: serve the site locally (see **Run the app** below) and load the changed page(s) in a
  browser. For a static site whose only motion is CSS (the main page's hero ring, category split
  and What's new plan ring) and the press kit's Copy button, the running page IS the test. There is no headless test
  runner yet.

## Quality gate (the CI mirror)

`.github/workflows/ci.yml` runs on every push and pull request. QA reproduces the same commands
locally before trusting the check, per the kit's usual practice:

- docs index: `python3 scripts/gen-doc-index --check`
- html lint: `npm ci && npm run lint`

### Fallbacks

- `npx` needs network access to fetch `html-validate` on a first run in a clean environment;
  `npm ci` (run first, per the gate above) avoids that by installing from the committed
  lockfile instead. If npm/network is genuinely unavailable, fall back to `tidy -q -e *.html`
  (present on macOS by default) and say explicitly in the report that the stricter
  `html-validate` gate was skipped.

## Run the app

`python3 -m http.server 8000` from the repo root, then open `http://localhost:8000`.

## UI render check

- Trigger paths: `*.html`, `de/*.html`, `how-to/*.html`, `de/how-to/*.html`, `blog/*.html`,
  `de/blog/*.html`,
  `docs/templates/*.html`, `assets/**`.
- Harness: start the local server above, then use the browser preview tool
  (`preview_start`/`navigate`/`computer` screenshot) to load the changed page(s) at both a
  mobile width (375px) and a desktop width (1280px). For pages with a `/de/` twin (the main page,
  privacy, support, impressum, the How to hub and guide, the press kit, and the blog and its
  posts), render the English page and its twin, light and dark, and follow the language switch
  both ways. Take a screenshot of each changed page at each width, as evidence.
- The main page has no JavaScript (only its JSON-LD). Its hero ring turns in and the category
  split grows on load, in CSS, and the What's new section's plan ring turns in as it scrolls into view (a scroll-driven
  CSS animation, where the browser supports one). All three stay still under
  `prefers-reduced-motion`: emulate reduced motion in DevTools and confirm the page is fully
  rendered with no animation. Its questions are `<details>`: open each.
- The press kit (`press.html`, `de/press.html`) has a few lines of script for its Copy button,
  which copies the one-line description and reads "Copied" ("Kopiert") for two seconds; without
  the clipboard the button stays hidden. Use it on both twins, and follow every download link.
- Lighthouse: Performance ≥ 95, Accessibility ≥ 95, no console errors (per the design brief's
  acceptance criteria). Run Lighthouse against the local server; attach the score screenshot.
- No JS unit tests exist yet; if a page grows real interactive logic beyond the two
  animations (a form handler, additional stateful UI), add a test harness and record it here
  in the same change.

## Generated artifacts

- **Docs index** — the generated list in `docs/README.md` is built from each doc's frontmatter.
  Regenerate with `scripts/gen-doc-index` after adding or renaming a doc under `docs/`.
- **Link preview**: `assets/og.png` is a screenshot of `docs/og/og.html`, the board's link
  preview (`Brand.dc.html`) at full size: the navy stage, the open ring at the right, the app
  icon and wordmark, "Plan the month. Track every expense." in Outfit 700 with "expense." in the
  stage accent, and getrepocket.com. Edit the HTML, then run `scripts/render-og` (Python
  Playwright with its own Chromium, or the installed Google Chrome when that is missing; it fails
  if a font or image does not load) to rewrite `assets/og.png` at 1200×630, run
  `oxipng -o 4 --strip safe assets/og.png`, and look at the result before committing. A new
  `og.png` bumps the `?v=` on every page's `og:image` and `twitter:image` (and the page
  template's), so link previews fetch it again.
