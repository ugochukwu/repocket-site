---
title: Design decisions
summary: The site's design decisions log, one entry per ruling, appended as each decision is made.
updated: 2026-12-26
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

## Main page: the Coming-soon cards become the pill (2026-12-18)

- **Chosen:** the four drawn Coming-soon cards (Plan your month, Insights, Tags, Repocket for
  iPad) leave the page's top. The hero's coming-soon note and the nav's "What's coming" link a
  compact Coming soon section on the stage's navy, where the page closes, which names the four
  in words only.
- **Why:** Direction C as approved (D1): "the four Coming-soon cards shrink to the pill"; the
  bead asks for the pill to link a coming-soon section or page.
- **Rejected:** keeping the four drawn cards on the main page.
- **Values:** the note reads "Coming soon: Repocket 1.3 and iPad" (German "Bald da: Repocket 1.3
  und iPad"); the section keeps `id="soon"`, which every page's "What's coming" links.
- **Canvas:** artboards DirectionC and DirectionCPhone; the board's note on C.

## Main page: the board's cuts stand, the ways to log stay (2026-12-18)

- **Chosen:** the sections Direction C does not draw stay off the main page: the "Went over? It
  just tells you." headline (the Eating out tile shows "€40.40 over"), master's first Categorise
  lede ("Every category shows what you’ve spent this month. Tap one to see the expenses behind
  the number."), the bank chips, the moves drawing and "Repocket never moves money", the three
  bank-login details, the price slip and both tier lists, and the closing line "Plan the month. Log in
  seconds." The ways to log come back as one line on the widget card: "You can also log from the
  Log widget, the Lock Screen, Control Centre or the Action button, all free." The questions and
  the maker note stay.
- **Why:** Michel, asked how the cut sections should go: cut them, but keep the ways to log. The
  detail moves to the guides and the posts (the board's note on C).
- **Rejected:** keeping every section of the earlier page; cutting the ways to log as well.
- **Values:** the ways-to-log line is master's keypad hint, English and German, unchanged.
- **Canvas:** artboard DirectionC; bead repocket-site-tlt.4.

## Main page: the lede names the app, a card title says budget (2026-12-18)

- **Chosen:** the hero lede opens again with "Repocket is a simple, easy budget planner and
  expense tracker." (German "Repocket ist ein einfacher Budgetplaner und Ausgabentracker."), and
  the what's-left card reads "Give a category a budget. Know what's left." (German "Gib einer
  Kategorie ein Budget. Wissen, was übrig ist.").
- **Why:** Michel, for the SEO goal on the main page: the board's shorter lede left no body
  sentence naming the app as a budget planner and expense tracker, and no heading said budget.
- **Rejected:** the board's lede without its first sentence, and the card title "Know what's
  left before you spend."
- **Values:** none.
- **Canvas:** artboard DirectionC; bead repocket-site-tlt.4's SEO notes.

## Main page: the Stats card leads with a statement (2026-12-18)

- **Chosen:** the Stats card's title reads "Your months, side by side." (German "Deine Monate,
  nebeneinander.").
- **Why:** the solution-first ruling (Michel's ruling 5) bans question openers; the board's
  "More than November? Now you'll know." is one. Copy call by the orchestrator under that ruling.
- **Rejected:** "More than November? Now you'll know."
- **Values:** none.
- **Canvas:** artboard DirectionC.

## Main page: the Saving up tile stays, marked coming soon (2026-12-18)

- **Chosen:** the Holiday tile keeps "Saving up €80 a month" and carries a small coming-soon
  marker, the note's marigold dot and "Coming soon" (German "Bald da").
- **Why:** Michel: Saving up is not in the App Store yet, but the tile stays. The marker keeps the
  page true to the rule that only shipping features appear outside the coming-soon note and
  section.
- **Rejected:** dropping the tile, or showing Saving up as shipping.
- **Values:** marker dot `--marigold`, as on the coming-soon note.
- **Canvas:** artboard DirectionC.

## Main page: the German lines without a source are approved (2026-12-18)

- **Chosen:** the 13 German lines of `/de/` that had no source in master's German copy, the app's
  `TRANSLATION.md` or this repo's terminology are approved as proposed: the meta and JSON-LD
  description (with "Kein Bank-Login", the bank-login exception in German), the hero's caption and
  text alternative, "Urlaub" for Holiday, "80 € im Monat ansparen", "Neue Kategorie" for "Your
  next category", "10 gratis, mit Repocket Unlocked so viele, wie du brauchst", "übrig" and
  "drüber" on the tiles, "bis zum Ausgleichen" on the cover card, the text alternatives of the
  Stats, widget and cover drawings, and "Okt · Nov · Dez".
- **Why:** Michel approved them all.
- **Rejected:** not recorded.
- **Values:** the lines as they stand in `de/index.html`.
- **Canvas:** none; bead repocket-site-tlt.4.

## Main page: the Coming soon cards get their drawings back (2026-12-18)

- **Chosen:** each of the four Coming soon cards opens on its drawing from the pre-Direction-C
  page (master 6be283e): the plan ring "€2,850 planned" with Bills, 10 more and €150 available;
  Insights with "Spent €3,010.96", the split bar, "This week €1,047.00" and the day bars; "Add to
  Lisbon" with 2 ticked; and Repocket for iPad's December list beside the open Car. They sit in a
  darker inset panel on the navy band, drawn in the dark token values and the figures font, above
  each card's title and text, which are unchanged. The plan ring turns in as it scrolls into view
  and stays still under reduced motion. Four columns from 1321px wide, two from 681px, one below.
- **Why:** Michel asked for the Coming soon section to carry visuals like the old page; bead
  repocket-site-tlt.4 had dropped them without a ruling. Michel approved the four German text
  alternatives, written from master's German words, and the expense notes "Azulejo tiles" and
  "Pingo Doce" stay as they are on `/de/`: they are the person's own notes.
- **Rejected:** the text-only cards.
- **Values:** the panel `#0A1B35`, its inner cards `#162A4B`, ink `#EAF2FF`, and the dark paints.
- **Canvas:** none; master 6be283e's `#soon`, bead repocket-site-tlt.16.

## Main page: the categories' lede says you choose (2026-12-18)

- **Chosen:** the field of colour's lede reads "Each category gets its own colour and an icon to
  match its name, and you can pick another colour or icon whenever you like." (German "Jede
  Kategorie bekommt eine eigene Farbe und ein Symbol passend zu ihrem Namen, und du kannst
  jederzeit eine andere Farbe oder ein anderes Symbol wählen."). The heading above it already says "Categorise your spending." (German
  "Ordne deine Ausgaben in Kategorien."), so the lede does not repeat it.
- **Why:** Michel asked for the lede to say you categorise your spending and can personalise a
  category's colour and icon if you choose to. True to the app: every category gets a paint
  automatically and the palette row picks another (the app's R-DS-30, in the store's 1.1); its
  icon is worked out from its name, and the category menu's Icon item picks another (the app's
  D-125, both release 1.2). Michel ruled the lede describes icons as 1.2 has them, and approved
  the German line and "Symbol" for icon.
- **Rejected:** "You name the categories, and Repocket gives each one its own colour so you can
  spot it without reading."; a colour-only pick, true to the store's 1.1.
- **Values:** none.
- **Canvas:** none; bead repocket-site-tlt.16.

## Press kit: the board's top, without the Screens tile (2026-12-18)

- **Chosen:** the press kit follows the board's Press artboard: the tagline, the one-line
  description with a Copy button, the app icon, the four facts, and the downloads App icon (the
  1024 Default export and the four layers), Fact sheet and copy, and Everything (one ZIP). Under
  them sit the press contact and the coming-soon close. The Screens tile is left out until
  Repocket 1.3 captures exist; the payday video, the illustrations, the 1.0 screens and the
  pocket icon files leave the kit. The nav is the one every page on the template has (How to,
  Blog, Price, Privacy, the language switch; Blog joined it with the blog, bead
  repocket-site-tlt.9), not the board's Guides, Blog and Press: the press kit is linked from the
  footer.
- **Why:** bead repocket-site-tlt.6. The board's note on the press kit says the Screens tile
  promises light and dark, English and German captures, which wait for 1.3; shipping the 1.0
  screens would show the retired app.
- **Rejected:** the 1.0 screens under the Screens tile; a Dark icon download (the board shows
  only the Default icon).
- **Values:** German name "Pressematerial". The ZIP is committed as
  `assets/press/repocket-press-kit.zip`.
- **Canvas:** artboard Press; the board's press note.

## Main page: a fifth Coming soon card, Set aside (2026-12-19)

- **Chosen:** a fifth card in the Coming soon section, after Repocket for iPad: Set aside for
  bills that come every few months (German "Zurücklegen"). Its drawing is the bill ARD, €55.08
  every 3 months, with its strip of one piece a month (the first ticked, the second due, the third
  still to come), €18.36 of €55.08 set aside, and the row with the circle that ticks today's
  €18.36. Its text closes on "Never be caught by surprise again." From 1321px the list is six
  columns, the first two cards three wide and the last three two wide; from 681px two columns
  with the fifth card across both; one column below.
- **Why:** Michel asked for the card (bead repocket-site-tlt.17), ruled that Set aside ships
  with 1.3, so the card sits under the section's "Repocket 1.3" heading, and approved the never
  line as an exception to the rule that copy never states what is missing. The words follow the
  app (R-RECURRING-69 to 76, D-165): Set aside names an amount and a bill, never where the money
  goes.
- **Rejected:** placing Set aside as a 1.2 feature apart from 1.3 (1.2 does not reach the store
  on its own).
- **Values:** the site's German lines (Zurücklegen, "Alle 3 Monate", "Heute zurücklegen", the
  text and its never line "Nie wieder böse überrascht.") were approved by Michel on 2026-12-19;
  the words stay drafts in the app's `TRANSLATION.md`.
- **Canvas:** none; bead repocket-site-tlt.17.

## 1.3 shipped: Coming soon becomes What's new, pages close with the App Store badge (2026-12-23)

- **Chosen:** supersedes ruling 6 ("Copy: posts and guides end with the coming-soon close") and
  the entries that follow from it: the Coming-soon cards becoming the pill, the Saving up tile's
  coming-soon marker, and the five Coming soon cards. Repocket 1.3 reached the App Store on
  2026-12-23, with Repocket for iPad. The hero's pill reads "What's new in Repocket 1.3" (German
  "Neu in Repocket 1.3") beside the App Store badge, and the nav's link reads "What's new"
  (German "Neu in 1.3"). The Coming soon section becomes the What's new section, "What's new in
  Repocket 1.3." (German "Neu in Repocket 1.3."), with its five cards and their drawings, no
  kicker, and a lede that says what Repocket does now. The Holiday tile loses its marker. Every
  page on the page template, the main page, posts and guides included, ends with the store close:
  "Repocket 1.3 is on the App Store, for iPhone and iPad." and the App Store badge. On the main
  page it follows the What's new section, at the page's full width on the ground, outside the
  navy band. The meta, og, twitter and JSON-LD descriptions of the main page end on "New in
  Repocket 1.3: Plan your month, Insights, Tags and Repocket for iPad." The main page's Stats
  card says Insights, the app's name for the tab since 1.3. The section keeps its classes under the new names `.new-*` and the anchor
  `#new`; the close is `.store-close`.
- **Why:** Michel, 2026-12-23: "move from coming soon, to what's new". Ruling 6 held only until
  1.3 shipped. The App Store badge goes where the board put the main call to action, the hero's
  pill, and where master's pages put it before, at the close.
- **Rejected:** keeping the coming-soon wording with a store link; the badge in the nav (the
  nav has carried no store button since 1.0).
- **Values:** badge `#FF5C39` on navy with white text, as the close's former action.
- **Canvas:** none; bead repocket-site-tlt.20.

## Price: Repocket Unlocked has a launch price (2026-12-23)

- **Chosen:** Repocket Unlocked is €8.99 in the store from 1.3, and €14.99 from 1 February 2027,
  which Michel schedules in App Store Connect. The main page's price card's art reads "€8.99
  once" (German "8,99 € einmal") with the line "€8.99 at launch, €14.99 from 1 February 2027."
  (German "8,99 € zum Start, ab 1. Februar 2027 14,99 €."), and the press kit's price tile and
  fact sheet name both prices the same way.
- **Why:** Michel, 2026-12-23: go with a launch offer, rising on 1 February.
- **Rejected:** €14.99 struck through beside €8.99, and any "was" price: €14.99 was never
  charged, and a crossed-out reference price is a risk under German price law.
- **Values:** none.
- **Follow-up:** after 1 February 2027 the launch lines come off the main page, the press kit
  and the fact sheet (and the ZIP is rebuilt), and the price reads €14.99 once.
- **Canvas:** none; bead repocket-site-tlt.20.

## Copy: the main page may paint the future, one place names Revolut, Siri on English pages (2026-12-24)

- **Chosen:** three exceptions to "Describe only what Repocket is and does", written into
  [Terminology](../guide/terminology.md). The main page and the post on where Repocket is heading
  may paint the future, as what Michel wants to build. Copy says "a bank statement" (German "ein
  Kontoauszug"), and Revolut is named only in the main page's Questions answer on bank statements
  (`#statements`, which the To sort card links) and the support page's statement answer, which
  may say "currently" and "being worked on". English pages may name logging with Siri ("Log a
  spend in Repocket"); their German twins leave it out until the German phrase is tested.
- **Why:** Michel, 2026-12-24, relayed from the app repo's session: "The website may make an
  exception to the rule of only stating what it does. Painting a picture of the future is part of
  what this landing page should do." "Don't specifically mention Revolut statements everywhere.
  Rather say a bank statement and then find a spot to say we currently only support Revolut
  statements, other bank statements are being worked on." "For Siri make an exception. Keep it in
  the copy of the language we've tested and leave it out of the one we haven't."
- **Rejected:** a main page that describes only what 1.3 does (bead repocket-site-tlt.26's first
  screen); naming Revolut's statement wherever import comes up; Siri on both twins or on neither
  (bead repocket-site-tlt.26).
- **Values:** the To sort drawing's sample card reads "Debit Mastercard". The German Questions
  answer and the sentence "Weitere Banken sind in Arbeit." are written fresh, pending Michel, and
  come with bead repocket-site-tlt.30.
- **Canvas:** none; bead repocket-site-tlt.29.

## Blog: Keep reading links the three posts that follow (2026-12-24)

- **Chosen:** each post's Keep reading links the three posts that follow it in publish order,
  wrapping round to the first post after the newest, in that order, so every post is linked from
  exactly three others. Each card is the linked post's H1 on that post's paint, one paint per
  post. A new post takes the next place in the order, and the three posts before it change their
  Keep reading to match.
- **Why:** Michel's rule (owner, 2026-12-24), written into the stack adapter first by bead
  repocket-site-tlt.23.
- **Rejected:** Keep reading linking every other post, newest first, as it did with four posts.
- **Values:** publish order and paints: `simple-expense-tracker-iphone.html` sky,
  `easy-budget-planner-app.html` olive, `track-expenses-without-bank.html` lagoon,
  `budget-multiple-bank-accounts.html` plum, `where-repocket-is-heading.html` berry. The first
  links the second, third and fourth; the second the third, fourth and fifth; the third the
  fourth, fifth and first; the fourth the fifth, first and second; the fifth the first, second and
  third. This holds for the English posts; the German posts keep linking each other as before
  until the German post exists (bead repocket-site-tlt.30).
- **Canvas:** none; bead repocket-site-tlt.29.

## Languages: a page may change in one language alone (2026-12-26)

- **Chosen:** English stays at `/<page>` and German at `/de/<page>`, and a page may exist or
  change in one language alone, written into [Terminology](../guide/terminology.md) under "Voice
  constraints". Both languages keep to its word list and voice, and neither says anything untrue
  about what the app does.
- **Why:** Michel, 2026-12-26, relayed from the app repo's session, in answer to whether set 4
  goes live in English first: "Remove this rule about every page in English and German need to be
  together. They don't."
- **Rejected:** every page changing in English and German together (the rule of 2026-12-18 in
  "Languages: English and German at separate URLs" above); an exception for set 4 only.
- **Values:** hreflang and the language switch point only at pages that exist; a page without a
  twin switches to the other language's index for that part of the site
  (`blog/where-repocket-is-heading.html` switches to `/de/blog/`).
- **Canvas:** none.

## Main page: set 4 (2026-12-26)

- **Chosen:** set 4 for the English main page: logging and Your expenses first (To sort, the
  wider card, and the widget; then export and the bank login), the maker tile and the look-ahead
  before the plan, then the plan, Questions in one column and the price; in the hero, the App
  Store badge and the look-ahead note under it clear Safari's bar on an iPhone. The German main
  page follows in bead repocket-site-tlt.30.
- **Why:** Michel, 2026-12-24: "What's the middle ground between set 1 and 3 that brings the
  vision a bit earlier?"; 2026-12-26, relayed from the app repo's session: "Deploy".
- **Rejected:** sets 1, 2 and 3 (bead repocket-site-tlt.29's other sets on the landing page
  canvas); set 2b, paused before any edit.
- **Values:** the hero rule, on a phone in portrait up to 560px (`.badge-on-first-screen`): the
  ring is `min(clamp(280px,77vw,440px), max(218px,(100svh - 488px) * 1.05))` wide; the hero's top
  padding, the copy's gap, the gap under the kicker and the gap between the badge and the note are
  8px, and the gaps above the ring and above the badge 6px. Safari's bar starts 16pt below 100svh (iOS 27.3: 100svh is 695 on a 393 by 852
  iPhone 14 Pro and 699 on a 390 by 844 iPhone 17e). In Chrome at 393x695 the ring is 218px and
  the look-ahead note ends at 688.5 (it was 709.5 with a 240px floor and 470px); at 390x699, 222px
  and 691.4 (was 709.4). Both end above 100svh, over 22pt clear of the bar.
- **Canvas:** the landing page canvas, set 4's page; bead repocket-site-tlt.29.
