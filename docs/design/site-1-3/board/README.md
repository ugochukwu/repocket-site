---
title: Site board, new direction (2026-12-18)
summary: "The approved design board for the site's new direction: three main-page directions (C approved), and Direction C applied to a blog post, a guide, the press kit and the icon."
updated: 2026-12-18
status: living
related: [docs/design/decisions.md, docs/guide/terminology.md]
---

# Site board, new direction (2026-12-18)

The board "Repocket site · new direction board" that Michel approved on 2026-12-18, for epic
repocket-site-tlt. Michel chose Direction C ("Navy stage") for the main page and for the look
across the blog, the guides and the press kit (D1). The rulings are in the
[decisions log](../../decisions.md). The board was made as a design artifact, linked in the epic's notes, and its files are copied
here unchanged.

## Artboards

| File | Artboard | Status |
|------|----------|--------|
| `Main.dc.html` | Brief, rulings and decisions | The brief: who each page is for, Michel's rulings 1 to 7 and decisions D1 to D7. Not a design. |
| `DirectionA.dc.html` | Direction A · Try it first | Not chosen. |
| `DirectionB.dc.html` | Direction B · A month on one page | Not chosen. |
| `DirectionC.dc.html` | Direction C · Navy stage | Approved (D1), the main page at desktop width. |
| `DirectionCPhone.dc.html` | Direction C · phone hero | Approved with C, the main page's hero on a phone. |
| `PostEN.dc.html` | Blog post template · EN · idea 1 | Approved with C, the look of a post in English. |
| `PostDE.dc.html` | Blog post · DE · idea 3 · phone | Approved with C, a German post on a phone. |
| `Guide.dc.html` | How-to guide · category-first | Approved with C, the look of a guide. |
| `Press.dc.html` | Press kit · top | Approved with C, the top of the press kit. |
| `Brand.dc.html` | Icon on the site | Approved with C, the ring icon in tabs, headers and the link preview, beside the retired pocket mark. |

`canvas.json` places the artboards and holds the board's notes: one note per direction, the dark
mode values for C, and the gaps for the guide (D7) and the press kit (D6). D6 closed the same
day: 1024 px exports of the icon in its six iOS renditions were made (see bead
repocket-site-tlt.3); they are not part of the board.

Approved means the look and layout. Words follow [Terminology](../../../guide/terminology.md);
where an artboard's copy differs from it (for example "Stats" for what 1.3 calls Insights), the
terminology doc wins. An artboard shows only a page's top or a template, so each implementation
bead names the content its page carries.

## Reading the files

The `.dc.html` files are design references, never shipped pages. `npm run lint` and
`scripts/check-placeholders` skip them, as they skip everything under `docs/design/`.

- Each artboard loads `./support.js`, the design tool's runtime. It is not part of the board and
  is not in this folder, so a file opened straight from here may not render as it did on the
  canvas.
- The artboards load Google Fonts. Pages never do: fonts stay self-hosted from `assets/fonts`
  (Outfit, Recursive, Bricolage Grotesque, Space Mono).
- Links on the artboards (`href="#"`) are placeholders.

## Images: the `/_blob/` URLs

Every `<img src="/_blob/...">` points to an asset stored with the design artifact, not to a file
in this repo, so those images do not load here. Use the repo copies each implementation bead
names. The mapping below comes from the artifact's upload records. The artifact store re-encodes
uploads, so a blob's bytes do not match the file it came from.

| Blob | What it is | Where the board uses it |
|------|------------|-------------------------|
| `/_blob/3a0a11445b17433c6cc16733858e0b44` | The app's `AppIcon@3x.png` (288 px), from app repo `Template/RepocketDesign/Sources/Resources/AppIcon.xcassets/AppIcon.imageset/` | Every artboard: the ring icon in headers, tabs and tiles. |
| `/_blob/f4af1ef54cb8fc14fb702204af696e88` | `mark-open.svg`: the arc, the ahead dashes and the coin, with no bars | Drawn large as decoration on Direction C, the posts and the link preview on `Brand.dc.html`. |
| `/_blob/4f60e21843a24a301e78595102d96160` | `mark-full.svg`: the same layers with the bars | Uploaded, not used by any artboard. |
| `/_blob/ac9fc893b715104f31fc6987b8fc499c` | The retired pocket mark, master's `assets/mark.svg` | `Brand.dc.html` only, as what the ring replaces. |
| `/_blob/89348feba8f376d4d30304e6141511e1` | The app's `ring-Dark.png` | Uploaded, no longer used by any artboard. |

`mark-full.svg` and `mark-open.svg` in this folder are the icon's layers composed from the app
repo's `Template/App/AppIcon.icon/icon.json` (app commit 54ca7836a): `mark-full.svg` with the
bars layer (`bars.svg` in the icon), `mark-open.svg` without it.
