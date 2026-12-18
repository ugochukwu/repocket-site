---
title: Stack adapter
summary: Every command an agent runs against Repocket-site's code — build, test, lint, the CI-mirror quality gate, running the site, and the UI render check.
updated: 2026-12-18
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
bead at a time, so until every page has moved the site has two kinds of page:

- **On the page template:** the main page `index.html`, `privacy.html`, `support.html`,
  `impressum.html` and the press kit `press.html`, and their German twins `de/index.html` (served
  at `/de/`), `de/privacy.html`, `de/support.html`, `de/impressum.html` and `de/press.html`. They
  link `/assets/site.css` and carry no `<style>`, and no `<script>` except the press kit's few
  lines for its Copy button (shown only where the clipboard can be written). Each language has its own URL (English at `/<page>`,
  German at `/de/<page>`, `<html lang="de">`), so they carry no `data-l` spans and no language
  script: the nav's language switch links the twin, and each page has a self canonical and the
  same hreflang trio (`en`, `de`, `x-default` on the English URL). The main page's canonicals are
  `https://getrepocket.com/` and `https://getrepocket.com/de/`.
- **Self-contained:** every other page, with its own inline `<style>` (and `<script>` where it
  has one), as described below.

- `assets/site.css`: the shared stylesheet. It holds the Direction C tokens (master's
  `index.html` `:root` names and values, light and dark, plus the stage's own tokens), the
  `@font-face` rules for `assets/fonts`, the type scale, the stage with its curved edge, the
  header, the nav, prose, tiles, category tiles, the category glyph, the coming-soon note and
  close, and the footer. Its last part is the main page's own: the hero with the open ring
  (`assets/ring-open.svg`) framing the month's total and the category split, the field of category
  tiles, one card per idea (what's left, Stats, the widget, a cover, the bank login, the price),
  the questions and the Coming soon section. After it comes the press kit's own part: its stage
  with the tagline, the one-line description and the app icon, the facts, the downloads and the
  press contact. Changing it changes every page on the template, so render all of them.
- `docs/templates/page.html`: the page template, a full page a new page starts as a copy of. Its
  comments say what to fill in and what stays. It is linted like every page, and it renders at
  `http://localhost:8000/docs/templates/page.html` (`robots.txt` keeps `/docs/` out of search).
  A change to its header, nav, footer or coming-soon close is made in every page on the template
  in the same change.

- `index.html`, `privacy.html`, `support.html`, `press.html`, `impressum.html`: the five pages the
  site ships, plus the German twins of the main page, the legal pages, support and the press kit
  under `de/`.
  All five (and their twins) are on the page template. Every page on the template has the footer
  links Privacy, Support, Impressum and Press kit, in that order (German Datenschutz, Support,
  Impressum, Pressematerial); How to goes before Press kit once its bead adds it. Each German
  twin's brand, Price and coming-soon links point at the German main page (`/de/`, `/de/#price`,
  `/de/#soon`).
- `how-to/index.html`, `how-to/everyday.html`, `how-to/people.html`: the How to hub and its two
  guides, served at `/how-to/`. Self-contained (inline `<style>`, no `<script>` at all) and
  English only (German deferred, owner 2026-10-13), so they carry no `data-l` spans and no
  language switcher. Every other page links the hub from its nav and footer, and `support.html`
  from the top of its English block, with an English-only `data-l="en"` link, the way the
  English-only bank chips were added, so the German view is unchanged.
- `assets/illustrations/`: retired (D5 in the [decisions log](../design/decisions.md),
  2026-12-18): no new page uses them, and app screens drawn in the navy tokens take their place.
  Only the How to pages still show them, until bead repocket-site-tlt.7 redoes those pages (the
  press kit no longer carries them). They are the brand illustrations, as WebP derived from
  the app repo's `docs/marketing/header/` renders (riffs 1, 2 and 3, riff 5 "people pockets" at
  3:2, and the en-US payday wheel poster), resized and saved with `cwebp -q 85` (the poster at
  `-q 90`).
- The app icon (see [Terminology](../guide/terminology.md)), derived from the 1024 px Default
  rendition exported from the app repo's `Template/App/AppIcon.icon` with Icon Composer's `ictool`
  (masked, transparent corners; bead repocket-site-tlt.3 says how):
  `assets/app-icon.webp` (216 px, `cwebp -q 90 -alpha_q 100`) for every header, footer and
  coming-soon close image; `assets/favicon-32.png` and `assets/favicon-16.png` for the favicon
  links; and `assets/apple-touch-icon.png` (180 px), flattened onto `icon.json`'s navy background
  gradient because iOS paints transparent corners black. Resample with premultiplied alpha.
  `assets/ring-open.svg` is the open ring, the Arc, Ahead and Coin layers with `icon.json`'s paths
  and fills, shown by the link preview. `assets/mark-on-light.svg` is the mugo mark in the
  "BY MUGO WORKS" lockups, not the app icon.
- `assets/og.png`: the 1200×630 link preview that every page's `og:image` and `twitter:image`
  meta tags point at, rendered from `docs/og/og.html` (see **Generated artifacts**).
- `assets/screens/<locale>/` holds the landing page's phone screens: real 1.0.1 captures from the
  app repo's App Store screenshot pipeline, `docs/marketing/screenshots/appstore/set-2/<locale>/sources/`
  (`home`, `log`, `widget-large`, `all-square`), resized to about 2x the drawn phone's rendered
  width (640x1392, the widget 560x587) and saved with `cwebp -q 85`. English shows `en-US` (US
  dollars, the same captures the 1.0 press kit carried, except `log`, retaken
  from the same `testMarketingLogScreenshot` flow at $45.50 on Wed, Sep 2 so it matches beat 1);
  German shows `en-GB` (British pounds, the travel pocket named Travel) until German captures exist.
- `assets/screens/how-to/` holds the How to guides' phone screens in the same format: an en-US
  1320x2868 capture resized to 640x1392 and saved with `cwebp -q 85`. Each file is a fixed
  **screen slot** the page points at, so replacing a screen is dropping the converted capture in
  at the same path; the HTML and its alt text describe the screen each slot holds. All eight slots
  hold real 1.0.1 captures. Three come from the app repo's
  `docs/marketing/screenshots/appstore/set-2/en-US/sources/` (`everyday-log`, `everyday-to-settle`
  and `all-square`). Five come from app repo bead repocket-0bpt's
  `docs/marketing/screenshots/howto/` (its README there says how they were captured):

  | Slot | Page and step | Its capture in `docs/marketing/screenshots/howto/` |
  |------|---------------|------------------------------|
  | `everyday-starter-pockets.webp` | everyday, step 1 | `everyday-starter-pockets.png`: the first cover on the starter pockets, with the line "Name pockets after envelopes, or the people you hold money for." |
  | `everyday-pair.webp` | everyday, step 5 | `everyday-pair.png`: the pair screen for Vacation covered Groceries, $45.50, with the notes "Farmers market" and "Weekend grocery run" and the Mark settled button |
  | `people-picker.webp` | people, panel 1 | `people-picker.png`: the Paid from picker over Ama, Leo, Maya, My money, Nia and Sam |
  | `people-log.webp` | people, panel 3 | `people-log.png`: the Log sheet on Cover: $250.00, Paid from My money, Covering for Nia |
  | `people-to-settle.webp` | people, panel 4 | `people-to-settle-flat.png` (the owner's pick, 2026-10-13): To settle with three flat cards, one reading "My money covered Nia", $250.00 |

  The capture set also holds `people-to-settle.png`, the grouped alternate for that slot (Nia's
  $250.00 listed under a "Back to My money" header, no "My money covered Nia" card). Swapping it
  in is the one WebP plus three edits in `how-to/people.html`: that panel's alt text, its body
  copy (which quotes "My money covered Nia"), and the `at-settle` row and clip below, which are
  measured against the flat capture's rows.

  To swap one: `sips -z 1392 640 <capture>.png --out /tmp/slot.png && cwebp -q 85 -metadata none
  /tmp/slot.png -o assets/screens/how-to/<slot>.webp`, then render the page. The people panels
  show only a window of each screen, and the screen shrinks with the panel (about 490 to 650 px
  tall between 375 and 1440 wide) while the corner chip's bottom edge stays 39 px down. So each screen panel
  pins the first row that matters a fixed distance below the chip, `--at: calc(-<row>% + 42px)`
  (46px for To settle's Nia card), and clips the screen just above that row with `--clip`,
  set on the `at-picker`, `at-log` and `at-settle` classes in `how-to/people.html`. The rows are
  percentages of the capture's height: the Paid from field (22.2%, clip 21.6%), the Cover toggle
  (16.53%, clip 15%) and the top of the "My money covered Nia" card (41%, clip 40.45%, in the gap
  under the Ama card, so none of the $375.00 total shows). With those values the chip sits over
  the dark frame, clear of every word, at 375, 700, 820, 981, 1024, 1100, 1180, 1280 and 1440. A
  new capture with a different layout needs its row and clip measured again and checked at those
  widths.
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
  out of the kit until Repocket 1.3 captures exist (light and dark, English and German); the
  1.0 screens, the payday wheel video, the illustrations and the pocket icon files were retired
  from the kit (bead repocket-site-tlt.6). The GitHub releases `press-kit-2026-10-12` and
  `press-kit-2026-10-14` still carry the 1.0 kit, and no page links them.
- `sitemap.xml` lists the linked pages: `index.html` (as `https://getrepocket.com/`),
  `privacy.html`, `support.html`, `impressum.html`, and the press kit `press.html` and
  `de/press.html`; `robots.txt` points crawlers at it. The other German twins under `de/` are not
  in it yet: bead repocket-site-tlt.13 adds them with their language alternates. The How to hub
  and guides stay out of it, and no linked page links to them, until they are redone; a page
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
  browser. For a static site whose only motion is CSS (the main page's hero ring and category
  split) and the press kit's Copy button, the running page IS the test. There is no headless test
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

- Trigger paths: `*.html`, `de/*.html`, `how-to/*.html`, `docs/templates/*.html`, `assets/**`.
- Harness: start the local server above, then use the browser preview tool
  (`preview_start`/`navigate`/`computer` screenshot) to load the changed page(s) at both a
  mobile width (375px) and a desktop width (1280px). For pages with a `/de/` twin (the main page,
  privacy, support, impressum and the press kit), render the English page and its twin, light and
  dark, and follow the language switch both ways. Take a screenshot of each changed page at each
  width, as evidence.
- The main page has no script. Its hero ring turns in and the category split grows on load, in
  CSS, and both stay still under `prefers-reduced-motion`: emulate reduced motion in DevTools and
  confirm the page is fully rendered with no animation. Its questions are `<details>`: open each.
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
