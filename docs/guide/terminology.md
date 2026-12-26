---
title: Terminology
summary: Repocket's binding domain language for code, docs, ADRs, bead titles, and PR text.
updated: 2026-12-26
status: living
---

# Terminology

Repocket's domain language. These terms are **binding**: use them exactly, in code
(variables, types, functions, files), documentation, ADRs, commit messages, bead titles, and PR
text. General industry terms (URL, HTML, CSS, HTTP, GitHub Pages, Lighthouse) are not defined
here.

**The site takes the app's words.** Michel chose this on 2026-12-18 (D2 in the
[decisions log](../design/decisions.md)). For every word the site uses, this doc follows the app
repo's `docs/guide/terminology.md` (2026-12-17). Where the two disagree, the app's doc wins and
this one is corrected. Three things come from elsewhere:

- The price and the tagline come from master's `index.html` (the price card and the `h1`).
- German words come from the app's `TRANSLATION.md` or the `data-l="de"` copy master's
  `index.html` carried until the main page moved to `/de/` (bead repocket-site-tlt.4), and are
  never written fresh. Many of the app's German words are still marked provisional there.
    - German pages quote the app's menu and button names exactly as the app shows them, in
      English ("Settings › Import a statement"), for as long as the app has no German. The
      iPhone's own settings stay "iOS-Einstellungen".
- Site-only terms (the site payload, How to, the press kit, the page names) are this repo's own.

The first pass of this doc (2026-10-13) was drawn from the launch design handoff. Its words for
the app (pocket, debt, the settle day, a ledger for what's left to settle) are retired below.

## Product identity

- **Repocket**: the product name; an iPhone app, "a simple, easy budget planner and expense
  tracker" (German "ein einfacher Budgetplaner und Ausgabentracker"). Tagline: "Plan the month.
  Track every expense." (German "Den Monat planen. Jede Ausgabe festhalten."). Not "Re-pocket",
  not "RePocket", not "repocket.app" as a name (that is the domain; the app is Repocket).
- **Price**: Repocket is free with 10 categories. **Repocket Unlocked** is the one-time
  purchase that adds the rest. It has a launch price (Michel, 2026-12-23): €8.99 in the store
  from 1.3, and €14.99 from 1 February 2027 (German "8,99 € zum Start, ab 1. Februar 2027
  14,99 €"). Copy shows the launch price with the later price named as a plain statement, never
  a crossed-out or "was" price: €14.99 was never charged. The price card's art reads "€8.99
  once" (German "8,99 € einmal"). After 1 February 2027 the launch lines come off and the price
  reads €14.99 once again. English and German
  copy both price it in euros. Copy says "Repocket Unlocked" for the product and "the unlock" in
  a sentence ("you buy the unlock once"); German says "Repocket Unlocked" and "die
  Freischaltung". It is one purchase: never "Pro", "Premium" or "subscription".
- **Release names**: copy names what ships today without a version. **Repocket 1.3** names the
  release that reached the App Store on 2026-12-23, and **Repocket for iPad** (German "Repocket
  fürs iPad") the iPad app, which came with it. Plan your month, Insights, tags, Set aside and
  iPad shipped in 1.3; the main page's What's new section names them as new in 1.3, and the
  rest of the site describes them as shipping features. Set aside is a 1.2 feature in the app's
  docs, but 1.2 never reached the store on its own, so the site names it with 1.3 (Michel,
  2026-12-19). Sharing a category is not in the store build: copy never names it as available.

## App words

The words the site uses for what the app does, as the app says them. German is given where the
app or master's copy has it.

- **Category** (German "Kategorie", plural "Kategorien"): a named place money goes, such as
  Groceries, Holiday, Kids or Home. A person names their categories, and the app gives each one
  its own colour. The app's code calls it a pocket (D-94); the site never does. **Pocket** may
  appear only in listing and search copy, where people already search with it: a bank's own
  product name ("C24 Pockets"), or a post's target search phrase. The same holds for
  **envelope**, which the app keeps for marketing and research: "Envelopes in a drawer" names a
  way people budget, never a category. The app's other search-only terms follow the same rule:
  **pot**, **vault**, **Space** and **Unterkonto** appear only in listing and search copy, such as
  a bank's product name ("Monzo Pots", "Revolut Vaults", "Starling Spaces") or a post's target
  search phrase, never for a category. Never "bucket", "account" or "wallet" for a category.
- **Expense** (German "Ausgabe"): one spend a person logs, with an amount, a category and a day.
  The site's copy says expense ("Track every expense"); the app's own copy says "spend" ("Log a
  spend"). Never "transaction".
- **Log** (German "eintragen"): to record an expense, or a cover, in the app: "log what you
  spend", "Log a cover". The **Log widget** is the free widget with a button to log. Never "add",
  "capture" or "record" for the primary action.
- **Budget** (German "Budget"): a category's spending amount for the month, which caps what it
  spends. "Give each category a budget." The screen that lists them is **Budgets**. A category's
  amount is never "a plan".
- **Saving up** (German "Ansparen"; the amount is "Ansparbetrag"): the other kind of a
  category's amount, which puts money toward a goal. "A budget or a Saving up amount". Not Set
  aside, which belongs to a bill.
- **Plan** (German "Plan", plural "Pläne"): the month's plan, everything a person sets out for
  one month: income, bills, each category's budget or Saving up amount, and what is left to plan.
  "Plan the month", **Plan your month** (German "Plane deinen Monat", from 1.3). Plan always means the
  whole month's, never one category's amount.
- **Income** (German "Einnahmen"): what comes in each month, part of the month's plan. Not
  "salary", "pay" or "payday".
- **Bill** / **Bills** (German "Fixkosten"): a planned spend inside its category that comes round
  on its due days, such as rent or a phone contract. Never "subscription" for a bill, and never
  "standing order" (a bill moves no money). Fixkosten is plural only, so German copy names bills
  in the plural ("Fixkosten, die alle paar Monate fällig werden") and never "Rechnung" for one.
- **Set aside** (German "Zurücklegen", from 1.3 on the site): a bill that comes every few months (every
  3 months, every 6 months, every year) can carry it. Its switch is **Set aside monthly** (German
  "Monatlich zurücklegen"); Repocket then names the amount to set aside for that bill each month
  (ARD, €55.08 every 3 months: €18.36 a month), and the person ticks it off (German "Als
  zurückgelegt markieren"). What is set aside so far reads "Set aside, €18.36 of €55.08" (German
  "Zurückgelegt: 18,36 € von 55,08 €"). **Already set aside** (German "Schon zurückgelegt") is
  only the editor's label over its three answers when Set aside is switched on part way through,
  never the running figure. Set aside names an amount and a bill only: copy never says where the
  money goes, and Repocket never moves it. Distinct from Saving up (German "Ansparen"), a
  category's amount toward a goal. Set aside is "zurücklegen", never "sparen" or "ansparen".
  Never "installment", "round" or "share" for a month's part of a bill (German never "Rate" or
  "Runde"), and never "plan" for it. The site's German was approved by Michel on 2026-12-19; the
  words stay drafts in the app's `TRANSLATION.md`.
- **Cover** / **covered**: when one category pays for an expense another category should have
  paid. "Holiday covered Groceries for €45.50": the category that paid comes first. A logged one
  is "a cover" ("Log a cover"). German copy says "Einspringen" for covers (master's price card)
  and names which category paid ("welche Kategorie gezahlt hat"; the app's Log sheet reads "von
  Savings"). Never "borrow", "loan", "IOU" or "owe".
- **To settle**: what is still open between categories after covers: "€165.50 to settle", "what's
  left to settle".
- **Move back** / **moved back**: the move a person makes at their bank to return money to the
  category that covered: "a short list of what to move back". Repocket never moves money; the
  person moves it and ticks it in the app.
- **Settle** (German "ausgleichen"): to make the moves that bring two categories square.
- **Square** (German "ausgeglichen"): the state after settling, with nothing left between two
  categories: "Everything is square." ("Alles ausgeglichen.").
- **Settle up** (German "Ausgleichen"): the screen where a person ticks off the moves that bring
  their categories square. It is any day the person chooses, never a date (the app's D-182,
  2026-12-16). Copy says "Settle up" for the screen and "when you settle up" in a sentence. Never
  "settle day", "settle date", "Ausgleichstag", "once a month" or payday framing.
- **Cycle** (German "Zyklus"): the span from one cycle start to the next. The cycle start is the
  day a month's cycle starts, which a person picks in the app's Settings row "Cycle starts"
  (German "Zyklus beginnt"); the app once called it the settle day, and it is no longer a date a
  person sees as one (the app's D-155 and D-182). Site copy names it only as that setting: "when
  your cycle starts" (German "wann dein Zyklus beginnt", from the app's `cycleStartCopy`).
  Everywhere else copy names the month ("this month", "November"), never the cycle. Never "settle
  day" or "Ausgleichstag" for it.
- **Overview**: the app's first tab and its screen since 1.2 (the app called it Home before).
- **Insights**: the app's tab for where the month's money went, from 1.3 (the store's 1.1 called
  it Stats; the site no longer says Stats). This week and this month are free; earlier months,
  the year and comparing months come with Repocket Unlocked. Not "analytics".
- **Tag** (German "Tag", plural "Tags", from 1.3): a word a person puts on an expense to group
  expenses across categories, such as a trip. An expense has one category and any number of tags.
  Not "label", "hashtag" or "subcategory".
- **Icon** (German "Symbol", approved by Michel on 2026-12-18): the symbol inside a category's
  glyph. Repocket picks it to match the category's name, and a person can pick another from the
  category's menu (the app's category symbol, D-125, from release 1.2, which the app's copy calls
  an icon). Copy describes it as 1.2 has it (Michel, 2026-12-18). Not "emoji", "avatar" or
  "logo". Not the app icon, which names the Repocket icon itself.
- **Widget**: a Home Screen widget, in the app's words. Copy today: "A widget shows this month's
  total and your biggest categories, with a button to log the next expense."
- **To sort**: the app's list of payments waiting for a person to say what each one was for. The
  app shows it in English only, so German copy quotes it, „To sort“, and both twins keep "To" and
  "sort" on one line. A payment waits there when the person's own Shortcuts automation runs "Log a
  Spend" without a Category, when they log with Siri, and when they leave a statement row to sort
  on import. A tap on a payment, then on a category, sorts it: a plain expense, or a cover when
  another category paid. Copy says "waits in To sort", "a tap on a category says what each one
  was for" and "leave to sort"; it never names the screen To sort opens from (the app's code says
  Home, this doc says Overview).
- **Payment** (German "Zahlung", a draft in the app's `TRANSLATION.md`): the app's word for what
  waits in To sort, such as an Apple Pay payment. Copy says payment for what a Shortcuts
  automation logs, and expense for what the person leaves to sort on import; a tap on a category
  makes either an expense in that category, or a cover.
- **Shortcuts automation** (German "eine eigene Automation in der App „Kurzbefehle“"): a
  personal automation the person sets up in Apple's Shortcuts app (German „Kurzbefehle“). With
  Apple's Transaction trigger (German "Transaktion") and Repocket's "Log a Spend" action, it logs
  the Apple Pay payments the person makes in shops. It is the person's own: copy says "with a
  Shortcuts automation of your own" (German "mit deiner eigenen Automation"). Never "automatic" or
  "automatisch" for it, even though Apple's help says an automation runs automatically; never
  "sync", "link" or "connection" for a bank.
- **Apple Pay**: Apple's name, the same in both languages. Copy says "the Apple Pay payments you
  make in shops" (German "die Zahlungen, die du im Laden mit Apple Pay machst"), because Apple's
  Transaction trigger runs when a card is tapped.
- **Shortcuts actions and Siri**: the app's Shortcuts actions have English names only, quoted in
  English on both twins: "Log a Spend", "Log a Spend from a Category", "Log", "Hide amounts" and
  "Show amounts". The Siri phrase is "Log a spend in Repocket"; Siri asks for the amount and the
  category that paid, and the expense waits in To sort. Copy never says it goes straight into a
  category. The app's German Siri phrase is an unreviewed draft: never quote it. The build ships
  English phrases only, and nobody has checked that Siri set to German understands them, so
  English pages may name logging with Siri and their German twins leave it out (the Siri
  exception under "Describe only what Repocket is and does", owner, 2026-12-24).
- **Action button** (German "Aktionstaste", Apple's German): runs Repocket's Log control, which
  opens the Log sheet. **Control Centre** is German "Kontrollzentrum", Apple's German.
- **Statement import**: Settings › Import a statement reads a Revolut CSV statement (German
  "CSV-Kontoauszug von Revolut"), the only bank file the app reads. Copy says "a bank statement"
  (German "ein Kontoauszug") and names Revolut's statement only in the main page's Questions
  answer on bank statements (`#statements`) and the support page's statement answer, which also
  say other banks are being worked on (the statements exception under "Describe only what
  Repocket is and does", owner, 2026-12-24). The English pages say so today; the German main
  page's answer and the German support page's sentence come with bead repocket-site-tlt.30. Copy
  names no other bank's file.

The app's code and docs keep their own domain terms (pocket, entry, borrow, return, debt). Use
them only when quoting the app repo, never in site copy:

| App code term | What the site says |
|---------------|--------------------|
| pocket | category |
| entry | expense, or a cover or a move back |
| borrow | cover, covered |
| return | move back, moved back |
| debt, "X owes Y" | "Y covered X" |
| owed (a total) | to settle |
| unlock | Repocket Unlocked, the unlock |
| Settle day (`SettleDay*`) | Settle up |

## Proposed words: where Repocket is heading

In use on the main page's look-ahead and in the post "Where I'm taking Repocket" (beads
repocket-site-tlt.29 and repocket-site-tlt.27). These name Michel's intention for Repocket. Copy
uses them only in a post signed by Michel and in the main page's look-ahead, in the first person
as his direction ("I'm putting together"), never as something that exists, under the exception
to "Describe only what Repocket is and does" below that he granted on 2026-12-24. The German
words are written fresh, pending Michel, with bead repocket-site-tlt.30, not taken from the app.

- **Recipe** (German "Rezept", plural "Rezepte"): a short, ready-made way to use Repocket for one
  job, such as "Sunday, what's left" (German „Sonntag, was übrig ist“), a weekly look at what's
  left, which Repocket cannot answer to a shortcut in 1.3, so copy names it only as something
  Michel is putting together, never as something that exists. Michel's word (the app repo's
  `docs/product/ideas.md`, 24 Dec 2026, "ready-made templates and recipes"). Not "template" in
  copy, which this repo uses for the page template.
- **Community** (German "Community"): the people who use Repocket their own way and share the
  recipes they make. Never social-network framing (feed, follow, discover).

## Voice constraints (binding on all site copy)

- English lives at `/<page>` and German at `/de/<page>` (since 2026-12-18, see the
  [decisions log](../design/decisions.md)). A page may exist or change in one language alone
  (owner, 2026-12-26: "Remove this rule about every page in English and German need to be
  together. They don't."). hreflang and the language switch point only at a twin that exists;
  where there is none, the switch goes to the other language's index for that part of the site
  (the post `blog/where-repocket-is-heading.html` switches to `/de/blog/`). Both languages keep
  to this word list and the voice, and neither says anything untrue about what the app does.
  Every page on the page template has moved: the main page, privacy, support, impressum, the How
  to pages, the press kit and the blog.
- German amounts use a comma (`14,99 €`), never a dot. German dates follow the design file's
  format (e.g. `Sa 5 Sep`, `Fr 28 Aug`), never a locale-mixed variant.
- No hype, no superlatives ("best", "amazing", "revolutionary", "ultimate", "powerful"), no
  emoji, no trailing dots (…).
- No em dashes and no en dashes anywhere in committed copy. Use commas, parentheses, colons,
  or separate sentences.
- Say what Repocket is: "a simple, easy budget planner and expense tracker" (the direction set
  2026-12-18 on epic repocket-site-tlt).
- Headlines lead with the solution: no question openers ("Paid with the wrong card?") and no
  payday framing (owner, 2026-12-18).
- Describe only what Repocket is and does. Copy never states what it lacks, what is missing, or
  what is "not yet" or "for now" (owner rule, 2026-10-05). It does not mention which languages
  the app offers. The exceptions:
    - statements of data practice in `privacy.html`, kept where they are legally meaningful;
    - "no bank login" in the main page's meta description and JSON-LD (owner, 2026-11-30);
    - a post whose target search is a bank-connection negation ("budget app without bank sync",
      "Haushaltsbuch App ohne Bankverbindung") may carry that phrase in its title, meta
      description and URL only, and its JSON-LD headline and description may mirror them; its
      H1, kicker, body, index card and Keep reading card describe what is there (owner,
      2026-12-18 and 2026-12-19);
    - the Set aside card in the main page's What's new section closes on "Never be caught by
      surprise again." (owner, 2026-12-19), and its German twin;
    - the main page and the post on where Repocket is heading may also paint the future (owner,
      2026-12-24: "The website may make an exception to the rule of only stating what it does.
      Painting a picture of the future is part of what this landing page should do."). The working
      rule for it, which is not the owner's wording: the future is written in Michel's voice, in
      the first person as a direction ("I'm taking", "I'm building Repocket to", "I want"), never
      with dates, releases or "coming soon", and never as something that already exists; it is
      easy to tell apart from what the app does today, and a drawing of something not built looks
      like a sketch of an idea, not a screenshot; it stays away from the price card and every
      purchase line;
    - the main page's Questions answer on bank statements (`#statements`) and the support page's
      statement answer, and their German twins (which come with bead repocket-site-tlt.30), may
      say "currently" and "being worked on" (owner,
      2026-12-24: "Don't specifically mention Revolut statements everywhere. Rather say a bank
      statement and then find a spot to say we currently only support Revolut statements, other
      bank statements are being worked on.");
    - English pages may name logging with Siri ("Log a spend in Repocket"), and their German twins
      leave it out until the German phrase is tested (owner, 2026-12-24: "For Siri make an
      exception. Keep it in the copy of the language we've tested and leave it out of the one we
      haven't.").

  Never "no subscription" or "ohne Abo" anywhere new: sharing will be a subscription, so copy
  says Repocket Unlocked is one purchase.

## This repo's own structural vocabulary

- **Site payload**: the HTML pages at the repo root (`index.html`, `privacy.html`,
  `support.html`, `press.html`, `impressum.html`, `404.html`), their German twins under `de/`,
  the How to pages under `how-to/`, the blog under `blog/`, `join/index.html`,
  `assets/`, the root `favicon.ico`, `robots.txt`, `sitemap.xml`, `CNAME`, `.well-known/` and
  `.nojekyll`: the actual thing GitHub Pages serves. Not "the build" (there is no
  build step) or "the deploy" (that is what Pages does with the payload).
- **How to**: the guide section at `/how-to/` (German `/de/how-to/`), short product guides in
  English and German, linked from the nav and footer of every page on the page template. The **hub** (`how-to/index.html`,
  "Repocket, step by step.") links each **guide**; the first is the **categories guide**
  (`how-to/set-up-budget-categories.html`, "Set up your budget categories in a minute."). The
  1.0 **everyday guide** (`how-to/everyday.html`) and **people guide** (`how-to/people.html`) are
  retired: their URLs are short pages that send visitors on, the everyday guide's to the
  categories guide and the people guide's to the hub until its successor exists (bead
  repocket-site-tlt.8). Written "How to" in copy (two words, no hyphen), German "Anleitungen"
  (one guide is "Anleitung"); `how-to` only in paths.
- **Blog** and **post**: the blog at `/blog/` (German `/de/blog/`, also "Blog") holds the posts
  written from the SEO content plan, linked from the nav of every page on the page template; a post links the guide it
  relates to (owner, 2026-12-18) and the main page. German "Beitrag" for a post. The first post
  is `blog/simple-expense-tracker-iphone.html`; its German twin has a German slug,
  `de/blog/haushaltsbuch-app-iphone.html` (owner, 2026-12-19). The second is
  `blog/easy-budget-planner-app.html`, its twin `de/blog/einfache-budget-app.html`. The third
  is `blog/track-expenses-without-bank.html`, its twin
  `de/blog/haushaltsbuch-app-ohne-bankverbindung.html`. The fourth is
  `blog/budget-multiple-bank-accounts.html`, its twin `de/blog/umschlagmethode-digital.html`. The
  fifth is `blog/where-repocket-is-heading.html`, whose twin comes with bead
  repocket-site-tlt.30. **Keep reading** (German "Weiterlesen") is the section under a post that
  links the three posts that follow it in publish order, wrapping round to the first post after
  the newest (owner, 2026-12-24); the German posts keep linking each other as before until the
  German post exists.
- **Press kit** (German "Pressematerial", the name master's former `data-l="de"` copy gave it):
  `press.html`, its German twin `de/press.html`, and the files under `assets/press/`. Redone in
  Direction C (bead repocket-site-tlt.6), it is linked from the footer of every page on the page
  template and is in the sitemap again.
- **What's new note**: the pill in the main page's hero, beside the App Store badge, that reads
  "What's new in Repocket 1.3" (German "Neu in Repocket 1.3") and links the **What's new
  section** (`#new`), the navy band that comes before the main page's store close: "What's new
  in Repocket 1.3." (German "Neu in Repocket 1.3."), with its five cards. The nav's link to it
  reads "What's new" (German "Neu in 1.3"). Classes `.newnote`, `.newlink` and `.new-*`. They
  replaced the coming-soon note and the Coming soon section when 1.3 shipped (Michel,
  2026-12-23).
- **Look-ahead**: the main page's part in Michel's voice on where he is taking Repocket, under
  the exception to "Describe only what Repocket is and does" above; what he wants is drawn as a
  **sketch**, line art on paper, never as the app draws what is built (`.look-ahead`, `.sketch-*`).
  The **look-ahead note** is the pill in the main page's hero, before the What's new note and in
  its style, that reads "Where I'm taking Repocket" and links the look-ahead
  (`.look-ahead-note`, `#look-ahead`).
- **Maker tile**: the tile "Hi, I'm Michel." with Michel's photo (`.maker`); on the English main
  page it stands right before the look-ahead, in a section of its own (`.maker-row`), on the
  German page beside Fragen.
- **Store close**: the card at the end of every page on the page template, the main page, posts
  and guides included (`.store-close`): the app icon, "Repocket 1.3 is on the App Store, for
  iPhone and iPad." with "Free with 10 categories. Repocket Unlocked is one purchase." (German
  "Repocket 1.3 ist im App Store, fürs iPhone und iPad." with "Repocket ist gratis mit 10
  Kategorien, und Repocket Unlocked ist ein Kauf, der für immer dir gehört."), and the App Store
  badge. On the main page it follows the What's new section, at the page's full width on the
  ground, outside the navy band. It replaced the **coming-soon close** (retired 2026-12-23),
  which the 2026-12-18 ADR still names.
- **Shared stylesheet**: `assets/site.css`, the one stylesheet every page on the page template
  links. It holds the tokens (master's `index.html` `:root`, light and dark), the fonts, the type
  scale and every shared component. See
  [ADR-0001](../adr/2026-12-18-shared-stylesheet-and-page-template.md).
- **Page template**: `docs/templates/page.html`, the page a new page starts as a copy of: the
  stage, a prose column, the store close and the footer. Its comments mark each **slot**,
  the parts a page fills in; everything else stays as the template has it.
- **Stage**: the navy band that opens every page in Direction C ("Navy stage"), holding the
  header and the page's title (on the main page, the hero). It keeps its navy in light and dark
  and ends in the **curved edge**, the shallow curve where it meets the ground below. Not "hero
  band" or "banner".
- **Tile**: a rounded card on the ground (white in light, `#162A4B` in dark) that holds one idea,
  such as the cover, bank login and price cards on Direction C's main page.
- **Paint**: a category's colour. The app has ten; the site's tokens carry six of them (olive,
  lagoon, plum, sky, berry, blueberry), each with a light and a dark value. Set on an element
  with a `.p-*` class. Not "theme colour" or "accent".
- **Category tile**: a tile filled with a category's paint, showing its name and amount, as in
  Direction C's field of colour.
- **Category glyph**: a category's small mark, a colour bar over a dashed inner card, drawn in
  its paint (`.glyph`). Not "pocket icon".
- **Screen slot**: retired. A fixed image path a 1.0 page showed a phone screen from, so a new
  capture replaced the file and nothing else. No page has one today: Direction C draws the app's
  screens in HTML with the tokens, and `assets/screens/` is gone (bead repocket-site-vfo).
- **Design handoff**: the frozen brief and its `site/` reference copy under
  [`docs/design/2026-09-09-repocket-launch/`](../design/2026-09-09-repocket-launch/). This is
  the definition of done for the launch bead.
- **Board**: an approved design board checked in under `docs/design/`, such as
  [`docs/design/site-1-3/board/`](../design/site-1-3/board/README.md) (Direction C, 2026-12-18).
  Its `.dc.html` artboards are references for the implementation beads, never shipped pages.
- **App icon** (the **ring icon**): the app's icon, "the ring that runs ahead" (app commit 54ca7836a, 12 Dec 2026):
  a coral arc running round from a gold coin, two light ahead dashes, and three bars, on a navy
  tile. Its parts are the icon's **layers**, named as in the app's `icon.json`: Arc, Ahead,
  Coin and Bars. The **open ring** is the icon without the Bars layer and without its tile
  (`assets/ring-open.svg`), drawn large as decoration on the stage and the link preview. The
  site shows the icon as `assets/app-icon.webp` (headers, footers, the store close), the
  favicons `assets/favicon-32.png`, `assets/favicon-16.png` and the root `favicon.ico`, and
  `assets/apple-touch-icon.png`.
  It replaced the **pocket mark** (the retired `assets/mark.svg`), which no page shows. Not
  "logo". The mugo mark (`assets/mark-on-light.svg`) is mugo works' own, not the app icon.
- **Lockup**: a fixed composition of a mark plus text that must stay grouped as one unit:
  never split across a wrap, never re-ordered, never restyled so the pieces read as two
  independent elements. Two lockups ship on this site today, both in the header of
  `index.html` and of the page template: the **brand lockup** (`.brand-lockup`) pairs the Repocket brand link with the
  "BY MUGO WORKS" endorsement as a single header group, and the **mugo works endorsement
  lockup** inside it (`.mugo` plus its `.mugo-label`) keeps the mugo mark and its label
  together. Name any future mark+text composition `*-lockup` (e.g. `.footer-lockup`) so the
  grouping constraint is visible from the class name. Never "logo group", "brand block", or
  "badge" for these compositions.
- **App Store badge**: the `.store` pill link reading "Download on the App Store" / "Im App
  Store laden", in the stage's coral. It links the storefront-neutral listing
  `https://apps.apple.com/app/id6809761332`, so every visitor lands on their own country's store.
  Since 1.3 shipped (2026-12-23) it stands in the main page's hero, beside the What's new note,
  and in the store close at the end of every page on the page template. The nav carries no
  badge. The main page's JSON-LD keeps the same URL as its `downloadUrl`, and `join/` keeps its
  own install buttons.
- **Placeholder**: a value in the shipped copy that resolves to something real later; one is
  known today:
    - `hello@getrepocket.com`: the contact address on privacy, support, and press. Ensure the
      inbox is configured before publishing.

## Deprecated: do not use

The site's bans follow the app's "Banned in app copy" list where it applies to the site.

| Banned term | Use instead |
|-------------|-------------|
| pocket (for a category, outside listing and search copy) | category |
| envelope, bucket, account, wallet (for a category) | category |
| pot, vault, Space, Unterkonto (for a category, outside listing and search copy) | category |
| transaction (for an expense) | expense; in the app's code, entry. Apple's own names, the Shortcuts trigger "Transaction" (German "Transaktion") and the Wallet app, appear only where a step quotes Apple's screens |
| loan, IOU (for a cover) | cover, covered |
| borrow, borrowed, owe, owes, owed, owing, debt, lent (in copy, alt text and meta) | cover, covered, to settle, move back |
| balance (for anything Repocket shows) | to settle, budget, or what's left |
| plan (for one category's amount) | budget, Saving up amount |
| settle day, settle date, Ausgleichstag, "once a month", payday (for Settle up) | Settle up, when you settle up, Ausgleichen |
| salary, pay, payday (for income) | income |
| Pro, Premium, subscription (for the unlock) | Repocket Unlocked, the unlock |
| "no subscription", "ohne Abo" | Repocket Unlocked is one purchase |
| a ledger for what's left to settle (as what the app is) | a simple, easy budget planner and expense tracker |
| Re-pocket, RePocket, repocket.app (as the product name) | Repocket |
| feed / follow / discover (any social-network framing) | none of these apply |
