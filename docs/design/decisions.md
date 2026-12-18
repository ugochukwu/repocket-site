---
title: Design decisions
summary: The site's design decisions log, one entry per ruling, appended as each decision is made.
updated: 2026-12-18
status: living
related: [docs/design/site-1-3/board/README.md, docs/guide/terminology.md]
---

# Design decisions

One entry per decision, appended as it is made, in the format of the mugo-product skill's review
method. When this file and the pages disagree, ask Michel before changing either.

The 2026-12-18 entries come from epic repocket-site-tlt: its notes, Michel's answers to D1, D2,
D3 and D5, and the board's "Brief, rulings and decisions" artboard. D6 (a 1024 icon export) was
closed the same day: the exports were made in all six iOS renditions (see bead
repocket-site-tlt.3). D7 (approved frames for the Log sheet with a cover and for Settle up) is
still open.

## Main page: Direction C, Navy stage (2026-12-18)

- **Chosen:** Direction C, "Navy stage", for the main page and for the look across the blog, the
  guides and the press kit (D1). The real icon's arc frames the hero, the categories become a
  field of colour, and cover, bank login and price stay as one card each.
- **Why:** Michel, D1: Direction C. The board recommended it as "the boldest brand moment, the
  shortest page, and the most colour"; the detail moves to the guides and the blog.
- **Rejected:** Direction A, "Try it first" (the working keypad as the hero and one sticky phone
  through five moments: the most hands-on, but a long page that leans on scroll-driven motion).
  Direction B, "A month on one page" (sections as days in one month: the clearest story for
  "Plan the month", but the dates must stay believable and it is the longest to draw and keep
  current).
- **Values:** stage navy `#0A2853` with `#E9EFF7` ground; coral `#FF5C39` for the one action;
  dark mode keeps the stage at `#0A2853`, drops the ground to `#0A1B35` and the tiles to
  `#162A4B`. Fonts Outfit and Recursive, self-hosted from `assets/fonts`.
- **Canvas:** "Repocket site · new direction board", artboards DirectionC and DirectionCPhone,
  in [`site-1-3/board/`](site-1-3/board/README.md).

## Main page: the Try it keypad is dropped (2026-12-18)

- **Chosen:** the Try it keypad leaves the main page, as Direction C draws it.
- **Why:** Michel took the recommended answer, "Drop it", when asked what happens to the keypad
  under Direction C.
- **Rejected:** keeping the keypad somewhere on the main page.
- **Values:** none.
- **Canvas:** artboard DirectionC; the trade is named in the board's note on C.

## Words: the site takes the app's words (2026-12-18)

- **Chosen:** the site uses the app's words: category, cover, Settle up (any day, never "settle
  day"), Repocket Unlocked. The terminology doc is changed first (D2).
- **Why:** Michel took the recommended answer, "App's words". The app calls a pocket a category
  (the app's D-94), and the site's doc still said pocket and banned category.
- **Rejected:** keeping the site's own words (pocket, the settle day).
- **Values:** [Terminology](../guide/terminology.md), as updated by bead repocket-site-tlt.1.
- **Canvas:** artboard Main, D2.

## Pages: one shared stylesheet and page template (2026-12-18)

- **Chosen:** one shared stylesheet and one page template for every page, recorded in an ADR
  (D3, bead repocket-site-tlt.2).
- **Why:** Michel took the recommended answer, "One shared sheet". About 20 pages in two
  languages each carrying their own inline CSS are too many to keep self-contained.
- **Rejected:** keeping every page self-contained with its own inline `<style>`.
- **Values:** [ADR-0001](../adr/2026-12-18-shared-stylesheet-and-page-template.md): `assets/site.css`
  and the page template `docs/templates/page.html`.
- **Canvas:** artboard Main, D3.

## Imagery: the five illustrations are retired (2026-12-18)

- **Chosen:** retire the five indigo and lilac illustrations, the payday wheel among them. App
  screens drawn in the navy tokens carry the pages (D5).
- **Why:** Michel took the recommended answer, "Retire them". They are the old look, and one
  tells the payday story.
- **Rejected:** redrawing them in navy.
- **Values:** app screens are drawn in each page's HTML and tokens from the approved redesign
  frames until 1.3 captures exist.
- **Canvas:** artboard Main, D5.

## Structure: /blog/ for posts, /how-to/ for guides (2026-12-18)

- **Chosen:** `/blog/` holds the posts written from the SEO content plan; `/how-to/` holds short
  product guides. Posts link the guides.
- **Why:** Michel's ruling 1 on the board; not recorded in more words.
- **Rejected:** not recorded.
- **Values:** none.
- **Canvas:** artboard Main, ruling 1; artboards PostEN, PostDE and Guide.

## Languages: English and German at separate URLs (2026-12-18)

- **Chosen:** English and German ship together, each page at its own URL (German under
  `/de/...`), with hreflang on every page. Every page gets a `/de/` twin, and the hidden German
  text in each page goes.
- **Why:** Michel's ruling 3 on the board. D4 ("German for every page") was not asked: it was
  treated as covered by ruling 3, since hreflang needs pairs.
- **Rejected:** today's single page per URL with both languages inline as `data-l` spans.
- **Values:** none.
- **Canvas:** artboard Main, ruling 3 and D4; artboard PostDE.

## Copy: negation search phrases only in a post's title, meta and URL (2026-12-18)

- **Chosen:** a bank-connection search phrase ("budget app without bank sync", "Haushaltsbuch
  App ohne Bankverbindung") may sit in a post's title, meta description and URL only. The body
  describes what is there.
- **Why:** Michel's ruling 4. Corrected the same day: the exception covers bank-connection
  phrases only. "No subscription" and "ohne Abo" stay banned, because sharing will be a
  subscription (app commit 64f56d1); comparison posts say one purchase.
- **Rejected:** not recorded.
- **Values:** bd memory never-state-absence-or-language holds the rule and its exceptions.
- **Canvas:** artboard Main, ruling 4.

## Copy: headlines lead with the solution (2026-12-18)

- **Chosen:** headlines lead with the solution: no question openers like "Paid with the wrong
  card?", and no payday framing. Settle up is any day. The search phrase may sit in the meta and
  the body.
- **Why:** Michel's ruling 5; Settle up being any day follows the app's decision of 2026-12-16
  (the app's D-182).
- **Rejected:** question headlines and the settle day story.
- **Values:** none.
- **Canvas:** artboard Main, ruling 5.

## Copy: posts and guides end with the coming-soon close (2026-12-18)

- **Chosen:** every post and guide closes with the main page's 1.3 coming-soon note, linking the
  main page and the related guide. No App Store buttons or links until 1.3 ships.
- **Why:** Michel's ruling 6; not recorded in more words.
- **Rejected:** an App Store button at the close.
- **Values:** the note reads "Coming soon: Repocket 1.3 and iPad" (German "Bald da: Repocket 1.3
  und iPad").
- **Canvas:** artboard Main, ruling 6; artboards PostEN, PostDE and Guide.
