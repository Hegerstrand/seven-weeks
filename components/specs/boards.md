# Boards - all sheets, one spec

Consolidated Markdown spec for every board / table-insert sheet in `game/components/`. This
file replaces the separate per-sheet spec files (`board-person-170x141mm-A4-portrait.md`,
`standing-281x34mm-A4-landscape.md`, `the-development-127x104mm-A4-landscape.md`,
`the-project.md`, `the-team.md`, `the-zone.md`, `shit-happens.md`), which are now redirect
stubs pointing here. See the
[board-game-component-specs skill](../../../.github/skills/board-game-component-specs/SKILL.md)
for the editing workflow (md first, then SVG) and `board-game-boards` for the geometry canon
(piece-size canon, print margins, colour canon, table layout) this file doesn't restate.

`shit-happens` is included here rather than with the cards: despite the name, its two sheets
are a physical table insert (part of the shared table layout, narrowed A4 to match THE TEAM/
THE ZONE row widths) - not a playing card.

## Index

| Section | Source SVG(s) |
|---|---|
| [Person board (Specimen board)](#person-board-specimen-board) | `../board-person-170x141mm-A4-portrait.svg` |
| [THE DEVELOPMENT (the Zone, week 3 payoff)](#the-development-the-zone-week-3-payoff-both-faces-one-page) | `../the-development-127x104mm-A4-landscape.svg` |
| [THE PROJECT](#the-project-a3-landscape) | `../the-project-FRONT-A3-landscape.svg`, `../the-project-BACK-A3-landscape.svg` |
| [THE TEAM](#the-team-a4-landscape) | `../the-team-FRONT-A4-landscape.svg`, `../the-team-BACK-A4-landscape.svg` |
| [THE ZONE](#the-zone-a4-landscape) | `../the-zone-FRONT-A4-landscape.svg`, `../the-zone-BACK-A4-landscape.svg` |
| [SHIT HAPPENS (table insert)](#shit-happens-narrowed-a4) | `../shit-happens-FRONT-A4-portrait.svg`, `../shit-happens-BACK-A4-portrait.svg` |

---

# Person board (Specimen board)

Source: `../board-person-170x141mm-A4-portrait.svg`
Page: 297x210mm landscape · board itself is 244x142mm, placed left via `<g
transform="translate(6,14)">`; a 37x142mm THE WEEK checklist panel sits on its right edge
(page x 254-291, inside the print margin).

One per player, print once each. Habitus row (5 seats, true 44x36mm matching the printed
part-cards), **left to right in the week they start to count (2026-10-26): skill, education (week 1), upbringing, instinct (week 2), values (week 3)**, then Skills / Zone Start / Flex / Hero / Need (44x36mm each, under the seat above;
Hero sits under instinct because instinct is the Pressure Response part, Zone Start under education
because education gives a starting skill),
then Motivation as a full-width row and Capital as a full-width row of its own underneath (frame 244x186, six 30 mm
Capital wells, 30 mm Flex well, for the 28 mm markers).

**Text sizes were raised after the 2026-09-25 playtest ("still too small"):** seat captions 3.2,
Zone Start / Flex / Need / Hero / Skills 3.0-3.2 (labels 3.2, `WEEK n` tags 2.6), Capital and
Motivation labels 3.4 with scale numbers 3.2 and captions 2.9, THE WEEK panel body 2.6 with 3.0
bold step names (panel now 37x150). The Size column in the tables below shows the older values -
read them as minimums.

## Grouping

| `<g id>` (in `<defs>`) | Contents | Background (hex) |
|---|---|---|
| `sh-base` / `sh-legs` / `sh-torso` / `sh-head` / `sh-item` | outline icon glyphs (square/triangle/pentagon/hexagon/diamond) | fill `#F2EDE0` (`.ic`) |
| `sh-torso-red` / `sh-legs-red` | filled variants of the same shapes, used where the seat is "live"/highlighted (Hero = filled Legs triangle) | fill `#905151` |
| board panel (ungrouped) | outer border rect, "SPECIMEN" title, italic aside, rule | - |
| HABITUS row | 5 seats (upbringing, instinct, values, education, skill), each with dashed tinted seat, icon (no pips), mono caps label (UPBRINGING / INSTINCT / VALUES / EDUCATION / SKILL) and a "→ outcome" caption (skill "→ Zone column", education "→ Zone row", upbringing "→ Motivation", instinct "→ Hero", values "→ Need"); the body-part words are no longer printed | seats `.hab` fill `#F0E3D1`, dashed border |
| Row A (Flex / Hero / Need / Zone Start / Skills) | 5 boxes, one per habitus column, each 44x36 | Flex, Zone Start & Skills: no fill (`.w` outline); Flex also has a dashed r15 well (30 mm) with the marker's owed face printed in it; Hero & Need: `.seat` dashed, fill `#F0E3D1` |
| Row B (Motivation) | one full-width box (232 x 24, y 112-136), 5-square scale left, caption right | Motivation `#C7CFB5` |
| Row C (Capital) | one full-width box (232 x 40, y 140-180), label and caption left, six r15 (30 mm) circle wells at x 65, 96, 127, 158, 189, 220, y 160, numbered 0-5 | Capital `#D9D3C4` |
| THE WEEK panel (page space, outside the board group) | outer border rect, mono title, rule, seven numbered steps (PLAN / SHIT HAPPENS / ADAPT / EVENTS HAPPEN / THE WEEK RUNS / CLOSE / MOTIVATION), each a bold step name over 2-5 lines of rule text, then a WHEN block and a PAID AT ONCE block (Workshop, Take One, Own It, the gift move Motivation now; everything else at step 7), no footer. Box is as tall as the SPECIMEN (186 mm). Text is rulebook 6.1 "The week at a glance" - change one, change both | - |

## Text

| Text | Class / font | Size | Colour | Background chip (hex) |
|---|---|---|---|---|
| "SPECIMEN" | `.m` mono | 5.4 | `#000000` | - |
| "the figure is the record - nothing here is written" | `.s` italic serif | 3.2 | `#000000` | - |
| "HABITUS" | `.m.q` mono | 3 | `#000000` | - |
| Habitus labels (UPBRINGING/INSTINCT/VALUES/EDUCATION/SKILL) | `.m` mono | 3.2 | `#000000` | - |
| Habitus italic captions (upbringing/instinct/values/education/skill) | `.s.q` italic serif | 2.8 | `#000000` | - |
| Habitus outcome captions (→ Motivation, → Zone row, → Events, → pressure, → Zone column) | `.s.q` serif | 3.2 | `#000000` | - |
| "the shape on each seat tells you which part-card belongs there" | `.s.q` italic serif | 2.8 | `#000000` | - |
| "ZONE START" + 4-line italic note ("Mark where your education [hexagon] row meets your skill [diamond] column, at setup."), left-aligned at x 151, inline glyphs `sh-head` (scale .8) and `sh-item` (scale .55) placed right after the words they stand for; each text segment has a fixed `textLength` so the glyphs stay next to their word whatever font renders | `.m.q` mono / `.s.q` italic serif | 3.2 / 3.2 | `#000000` | - |
| "FLEX" marker well text (on arcs, scaled 1.05) | `.m` mono | 2.2 arcs / 3.8 centre | `#000000` | `#C7CFB5` chip behind "FLEX"; top arc "A DAY OWED", bottom arc "FLIP TO REPAY"; dashed well r15 (30 mm) for the 28 mm marker |
| "NEED" + rule text ("Every week: if your values' condition is met, +1 Motivation") | `.m` mono / `.s` serif | 2.6 / 1.9 | `#000000` | - |
| "HERO" + rule text | `.m` mono / `.s` serif | 3.2 / 3 | `#000000` | - |
| "SKILLS" (above the box) + 5x5 grid filling the box; 5 Item diamonds below it, 5 Head hexagons right of it | `.m.q` mono | 3.0 | `#000000` | - |
| "CAPITAL" + "WEEK 2" + scale numbers 0-5 + caption | `.m` mono / `.m.q` mono | 2.8 / 2 / 2.7 | `#000000` | panel `#D9D3C4` |
| "one marker - slide it. Starts 0, only grows if witnessed." | `.s.q` italic serif | 2.1 | `#000000` | - |
| "MOTIVATION" + caption (the squares carry no numbers) | `.m` mono / `.s.q` serif | 2.8 / 2.9 | `#000000` | panel `#C7CFB5` |
| "tokens - one per circle. Starts 3, -1 per week; 0 means they quit." | `.s.q` italic serif | 2.1 | `#000000` | - |

## Illustration

Icon glyphs (base/legs/torso/head/item shapes) are defined once and placed with `<use>` above
each habitus seat and again (in red-filled form) on the Need/Hero seats to show which habitus
part each row reads. **Paint order per seat:** tinted/dashed seat rect first, then icon (if
any), then label, then captions - so the icon never gets obscured by later chips. The Flex
seat additionally carries a dashed ring (`stroke-dasharray "2 1.3"`) as a "marker goes here"
glyph, separate from the seat's own dashed border. Capital and Motivation are the only two
elements that span the full width (232mm) rather than matching a single
44mm column - **their wells are different shapes on purpose** (2026-09-25 playtest: players
couldn't tell a token track from a marker track; shapes swapped 2026-10-07 so tokens sit in
squares like the physical cubes). Capital is **one marker that slides**, like the Ledger, so its
six wells are circles (r 15mm, 30 mm, for the 28 mm marker) with no joining line, stroke `#6E6249`
(matching the "grows slowly" tone). Motivation is **a stack of cubes**, so its five wells
are rounded squares (8.4mm, `rx` 1), stroke `#2A2620`. The adapt-token wells on board 2 use the
same square (10mm, `rx` 1).

**The SKILLS box (Row A, first column, under the skill seat) is where a character's squares live** (rulebook §8): the
whole 44x36mm box is the 5x5 grid (cells 8.8mm x 7.2mm, lines `.h` inside the `.w` outline). The
"SKILLS" label sits above the box (y 68.3). The icons are outside it: Item diamonds (columns,
scale .55, y 108.6) below the bottom edge and Head hexagons (rows, scale .7, x 3, in the left margin) beside the
left edge, same dot counts as THE ZONE. A counter of about 5mm sits in a cell, so there are no
printed wells. Counters have two faces (coloured = placed this week). No names on the sheet: read
them off THE ZONE.

## Layout diagram
```mermaid
graph TD
  A["page background #FFFFFF"] --> B["board panel: SPECIMEN header + rule"]
  B --> C["HABITUS row: 5 seats (Base, Legs, Torso, Head, Item)"]
  C --> D["Row A: Flex / Hero / Need / Zone Start / Skills"]
  D --> E["Row B: Motivation #C7CFB5 | Capital #D9D3C4"]
```

---

# Standing strip - DELETED

> **Deleted (2026-10-10).** Standing is no longer a separate strip: it is the fourth row printed on
> THE TEAM (see the THE TEAM section). Delete `../standing-281x34mm-A4-landscape.svg`. The notes
> below are legacy and describe the removed strip.

Source: `../standing-281x34mm-A4-landscape.svg`
Page: 333x210mm landscape · strip itself is 317x34mm (widened from 281 to match THE TEAM's
widened Standing slot)

The Standing row lives on a separate physical strip, not on THE TEAM board itself: cut the
panel, glue it to one 2mm greyboard piece, and drop it into THE TEAM board's dashed slot at the
start of week 2. It used to be double-faced (covered until week 4); Standing now opens with the
rest of the Ledger, and THE TEAM itself is face down until then, so the covered face went.

## Grouping

| `<g id>` | Contents | Background (hex) |
|---|---|---|
| header (ungrouped) | sheet title banner + rule | - |
| `face-a` | "THE ROW": Standing band, 6-circle track + numbered scale, flip-ring, footnote, "Authorized Voice" + description + citation | `#D9D3C4` |
| cut instructions (ungrouped) | dashed cut line + 2 lines of glue/assembly instructions (drop in at week 2, coin on the highest Capital) | - |

## Text

| Text | Class / font | Size | Colour | Background chip (hex) |
|---|---|---|---|---|
| "STANDING · PRINT AT 100%" | `.m` mono | 3.2 | `#000000` | - |
| "THE ROW" | `.m` mono | 4.2 | `#000000` | - |
| "this is the strip you drop into its slot at the start of week 2" | `.s` italic serif | 3.6 | `#000000` | - |
| "Standing" | `.s` serif | 6 | `#000000` | - |
| "grown by nobody" | `.s` italic serif | 3.4 | `#000000` | - |
| scale labels 0-5 | `.m` mono | 3.8 | `#000000` | - |
| "NOT GROWN - IT MIRRORS THE HIGHEST CAPITAL AT THE TABLE" | `.m` mono | 2.8 | `#000000` | `#D9D3C4` chip behind "Capital" |
| "Authorized Voice" | `.s` serif | 5 | `#000000` | - |
| "Once a week: cancel an / Event outright." | `.s` italic serif | 3.4 | `#000000` | - |
| "BOURDIEU 1991" | `.m.q` mono | 2.6 | `#000000` | - |
| Cut/glue instructions (2 lines) | `.s` serif (bold spans) | 4 | `#000000` | - |

## Illustration

Face A and Face B are each drawn inside their own `<g transform="translate(...)">` so their
**local** coordinates match Standing-slot geometry exactly (six circle centres at
x = 96,116,136,156,176,196, matching the wells this strip must line up with when seated). Paint
order per face: panel fill + border, title, subtitle, scale number labels, then the 6 outline
circles, then the red flip-ring (`stroke:#905151;stroke-width:.8`) over the 5th circle (Standing 4), then a
footnote bracket path, then the description/citation on the right. The cut line uses the
`.cut` dashed class (`#4A5259`, `stroke-dasharray:3 2`) to visually distinguish "cut here" from
every other dashed use (`.slot`/`.seat`/`.hab`, all `#2A2620`).

## Layout diagram

```mermaid
graph TD
  A["page background #FFFFFF"] --> B["sheet header + rule"]
  B --> C["FACE A: Standing band #D9D3C4 + track + flip-ring + Authorized Voice"]
  C --> E["dashed cut line"]
  E --> F["glue/assembly instructions"]
```

---

# THE DEVELOPMENT (the Zone, week 3 payoff, both faces, one page)

Source: `../the-development-127x104mm-A4-landscape.svg`
Page: 297x210mm landscape · panel itself is 127x104mm

Split off THE ZONE on purpose: Learn and Teach open in week 2, but the Ledger's Capability/Capital
payoff is only read from week 3. Sits face-down beside THE ZONE until week 3, then turns over - same
week the Specimen panel on each person board starts being read.

## Grouping

| `<g id>` | Contents | Background (hex) |
|---|---|---|
| header (ungrouped) | sheet title banner + rule | - |
| `board-4b-front` | "HOW YOU COVER" panel (LEARN/TEACH rules + ZPD note) + "THE LEDGER READS THIS" panel (Capability full-line rule, Shared Practice stack rule, Cross-Trained 2nd-column rule, one-line citation) | Cross-Trained (top) and Capability strips `#D3B1B1`; Shared Practice strip `#F7D7A1` |
| `board-4b-back` | "THE PAYOFF/ TURN ME OVER START OF WEEK 3" + 3-line teaser paragraph | none, plain `.r` outline |
| cut instructions (ungrouped) | dashed cut line + 3 lines of glue/assembly instructions | - |

## Text

| Text | Class / font | Size | Colour | Background chip (hex) |
|---|---|---|---|---|
| "BOARD 4b · THE ZONE, CONTINUED · BOTH FACES ON THIS PAGE · PRINT AT 100%" | `.m` mono | 3.2 | `#000000` | - |
| "FRONT · THE PAYOFF" | `.m` mono | 3.2 | `#000000` | - |
| "HOW YOU COVER" | `.m` mono | 5 | `#000000` | - |
| "LEARN" / rule text | `.m` mono / `.s` serif | 3.4 | `#000000` | - |
| "TEACH" / rule text | `.m` mono / `.s` serif | 3.4 | `#000000` | - |
| ZPD footnote (Vygotsky) | `.s.q` italic serif | 2.5 | `#000000` | - |
| "THE LEDGER READS THIS" | `.m` mono | 4.6 | `#000000` | - |
| "CAPABILITY +1 · CROSS-TRAINED" (top row; rows 1 and 2 share one `#D3B1B1` panel, 112 x 18.5, split by a .25 hairline at y 92.75) | `.m` mono | 3.4 | `#000000` | panel `#D3B1B1` |
| "your SPECIMEN covers a 2nd column, the first time" | `.s` serif | 3.2 | `#000000` | - |
| "CAPABILITY +1 · A FULL LINE" | `.m` mono | 3.4 | `#000000` | panel `#D3B1B1` |
| "every square of a row or column of THE ZONE tiled" | `.s` serif | 3.2 | `#000000` | - |
| "SHARED PRACTICE +1 · TWO FLIPS" / "every 2nd tile that flips to stacked" | `.m` mono / `.s` serif | 3.4 / 3.2 | `#000000` | strip `#F7D7A1` |
| tile icons, 4 mm (6 mm glyph at scale .6667), one set per row, text starts at x 48 | one-person tile `#D3B1B1` (two in row 1, five in a line in row 2); stacked tile `#F7D7A1` (two in row 3) | - | - | - |
| "BOTH" + "mark your SPECIMEN, then put down or flip a tile on THE ZONE." | `.m` mono / `.s` serif | 3.2 / 3.4 | `#000000` | - |
| 3-line citation block (Bourdieu/Vygotsky/Marx) | `.m.q` mono | 2.5 | `#000000` | - |
| "BACK · UNTIL WEEK 3" | `.m` mono | 3.2 | `#000000` | - |
| "TURN ME OVER" / "START OF WEEK 3" | `.m.q` mono | 4.2 / 3.4 | `#000000` | - |
| "The Zone has more to it than the grid." + 2 detail lines | `.s` serif | 4.6 / 3.4 | `#000000` | - |
| cut/glue instructions (3 lines) | `.s` serif (bold spans) | 4 | `#000000` | - |

## Illustration

Front and back panels are each `<g transform="translate(0,N)">` wrappers so both sit on one A4
sheet with a shared cut line between them. The "THE LEDGER READS THIS" panel draws its two
category strips as **filled rects first** (`#D3B1B1`, `#F7D7A1`, both `rx 1.5`), then the label
+ body text on top - the same pattern as THE TEAM's row bands, deliberately, since this panel
is restating what the Ledger will do with what's covered here. The cut line uses `.cut`
(`#4A5259`, dashed `3 2`), distinct from every content-area dashed use.

## Layout diagram

```mermaid
graph TD
  A["page background #FFFFFF"] --> B["sheet header + rule"]
  B --> C["FRONT: HOW YOU COVER panel"]
  C --> D["FRONT: THE LEDGER READS THIS panel (Capability #D3B1B1, Shared Practice #F7D7A1)"]
  D --> E["BACK: turn-over teaser panel"]
  E --> F["dashed cut line"]
  F --> G["glue/assembly instructions"]
```

---

# THE PROJECT (A3 landscape)

## Sheets

| Face | Source SVG | Page |
|---|---|---|
| FRONT | `../the-project-FRONT-A3-landscape.svg` | 420x297mm landscape (true A3) |
| BACK | `../the-project-BACK-A3-landscape.svg` | 420x297mm landscape (true A3) |

Glued front-to-back onto one piece of cardboard, same paper size and orientation so the pair
flips about the long edge without mirroring. BACK is what the table sees before the game
starts (Week 1's reveal); FRONT is Week 1's live board: THE CLOCK (deadline ladder), the tower
plinth, the Project card seat, six Features, and THE WEEK's six card slots (five weekdays +
Overtime). Card slots are 65x90mm to hold a 63x88mm card. White ground, line art only.

## FRONT

### Grouping

| Logical group / `<g id>` | Contents | Background (hex) |
|---|---|---|
| page background | full-page rect | `#FFFFFF` |
| header | "THE PROJECT" title + "THE PROJECT · WEEK 1" + rule line | - |
| THE CLOCK | label, 2-line italic note, 8 stacked week-countdown boxes (7 WEEKS LEFT ... DEADLINE) | - |
| tower plinth | hexagon polygon + "PLINTH" label | - |
| project card seat | 90x90 dashed slot + "PROJECT CARD" label | - |
| `feature-A` .. `feature-F` | one row each: letter, complexity diamond, complexity text, Work-cost circles, cost badge, unlock/gate note | A/E: none; B/C: none; D/F rows use red-tinted border `#905151` |
| THE WEEK | section rule + "THE WEEK" title | - |
| week slots | 6 dashed card slots (Mon-Fri + Overtime), Overtime outlined in `#905151` | - |
| Overtime sidebar | Get the project done faster - We're sure its not going to bite you in the ass later! | `#C7CFB5` chip behind "COSTS 1 MOTIVATION" |
| table-placement guide | 3 coloured edge lines | - |

### Text

| Text | Class / font | Size | Colour | Background chip (hex) |
|---|---|---|---|---|
| "THE PROJECT" | `.m` mono | 7 | `#000000` | - |
| "THE PROJECT · WEEK 1" | `.m.q` mono | 3.8 | `#000000` | - |
| "THE CLOCK" | `.m` mono | 6 | `#000000` | - |
| "Counts down to the deadline - whatever isn't banked doesn't count." | `.s` italic serif | 3.4 | `#000000` | - |
| "7 WEEKS LEFT" ... "DEADLINE" (8 boxes) | `.m` mono | 3.4 | `#000000` | boxes are `.w` outline only; DEADLINE box outlined `#905151` |
| "PLINTH" / "stack banked / features here" | `.m q` / `.s` italic | 4.4 / 3.8 | `#000000` | - |
| "PROJECT CARD" / "names the six features" | `.m q` / `.s` italic | 5 / 4 | `#000000` | - |
| "FEATURES" / "COMPLEXITY" (column headers) | `.m` mono | 4 / 3.6 | `#000000` | - |
| Feature letter (A-F) | `.m` mono | 9 | `#000000` | - |
| Complexity word (LOW/MEDIUM/HIGH · gate) | `.m` or `.m.q` mono | 3.8 | `#000000` (red border on gated rows) | - |
| Complexity aside ("Plan is wasted here", etc.) | `.s` italic serif | 3.8 | `#000000` | - |
| Work-cost number (in dark circle) | `.m` mono | 5.5 | `#F2EDE0` on `#5C4830` circle | - |
| "UNLOCKS D" / "UNLOCKS F" | `.m` mono | 5 | `#000000` | - |
| "THE WEEK" | `.m` mono | 7 | `#000000` | - |
| Weekday labels (MONDAY...OVERTIME) | `.m` mono | 4.4 | `#000000` | - |
| "ORDER DOES NOT MATTER" | `.m.q` mono | 5.5 | `#000000` | - |
| Overtime sidebar notes (incl. italic joke aside, "we're sure it's not going to bite you in the ass later!") | `.m`/`.m.q`/`.s` mono/serif | 2.8-3 | `#000000` | `#C7CFB5` behind "COSTS 1 MOTIVATION" |

### Illustration

**Feature rows (A-F):** each is a `<g id="feature-X">` painted in this order - row border
rect, letter, complexity diamond (dashed outline polygon), complexity label + aside, 1-4 (Work Cost minus one: A3 B5 C5 D4 E3 F2 since 2026-10-26, A4 B5 C5 D4 E3 F3 before)
translucent "capacity" circles (`fill:#8B6F47;fill-opacity:.35`, 14 mm pitch from x 278), the Work-cost circle (solid
`#5C4830`) with its number on top, and an optional "UNLOCKS" label. Rows D and F use a
heavier red-tinted border (`#905151`, stroke-width .8) to mark them as gated/blocked; their
complexity label drops the `.q` fill so it reads plain black instead of grey.

**THE CLOCK** is 8 stacked `.w`-outlined boxes (52x9mm, rx 1.2) top to bottom counting 7 to 1
weeks left, then DEADLINE with a red-tinted outline.

**The plinth** is a flattened hexagon (`polygon`) with a 3-line label centred inside it.

**The project seat** is a dashed 90x90 rect (`.slot` class) - deliberately wider than the
65x90 weekday slots because the Project card (88x88) never shuffles with the other decks.

**Paint order overall:** page background -> header -> THE CLOCK -> plinth -> project seat ->
FEATURES header -> feature-A through feature-F (top to bottom) -> THE WEEK rule
-> six week slots -> Overtime sidebar notes -> table-placement guide (always last).

### Layout diagram

```mermaid
graph TD
  A["page background #FFFFFF"] --> B["header: THE PROJECT + rule"]
  B --> C["THE CLOCK ladder (8 boxes)"]
  B --> D["tower plinth (hexagon)"]
  B --> E["project card seat (dashed 90x90)"]
  B --> F["feature-A"] --> G["feature-B"] --> H["feature-C"] --> I["feature-D (gated, red border)"] --> J["feature-E"] --> K["feature-F (gated, red border)"]
  K --> L["THE WEEK rule + title"]
  L --> M["6 week slots (Mon-Fri + Overtime)"]
  M --> N["Overtime sidebar notes"]
  N --> O["table-placement guide"]
```

## BACK

This sheet has no named `<g id>` groups - every element is placed directly on the page in
document order. Treat these as the logical groups for editing purposes.

### Grouping

| Logical group | Contents | Background (hex) |
|---|---|---|
| page background | full-page rect | `#FFFFFF` |
| header | "Turn me over after setup" | - |
| title | "THE FINAL TALLY" + italic "count the Tower, then add it up" | - |
| first check | full-width band: any missing feature means a Team Score of 0 | `#D9D3C4` |
| ADD | 4 rows (features x 12, Ledger coins + Adaptability tokens, Motivation of everyone left, Habits x 12), each with a white answer box | rows `#F2EDE0` |
| TAKE OFF | 3 rows (quit or fired x 40, unrepaid Flex x 2, low-band Ledger tracks x 5), each with an answer box, then the TEAM SCORE total box | rows `#D9D3C4`, total `#FFFFFF` |
| THE RESULT | 2 x 2 boxes bottom left: PROJECT FAILURE (score 0), HEROIC SUCCESS (under 100), SUSTAINABLE PERFORMANCE (100 to 159), SUSTAINABLE HIGH PERFORMANCE (160 or more) | bands `#D9D3C4`, `#F7D7A1`, `#EFE4D3`, `#B5C7CF` |
| footnote | two italic lines: five players 100 and 160; other counts 5 x starting characters + 75 and + 135 | - |
| card stacks | "SET OUT THESE STACKS" label + 2 dashed placeholders (PROJECT CARDS 90x90mm, ACTION CARDS 65x90mm) with italic captions | dashed `.h` outline only |
| table-placement guide | 3 coloured edge lines (teal, ochre, brown) | - |

### Text

| Text | Class / font | Size | Colour | Background chip (hex) |
|---|---|---|---|---|
| "TURN ME OVER AFTER SETUP" | `.m.q` mono | 6 | `#000000` | - |
| "THE FINAL TALLY" | `.m` mono | 16 | `#000000` | - |
| row labels (e.g. "Features on the Tower") | `.s` serif | 5.6 | `#000000` | row tint |
| row notes (e.g. "Six features, 12 each. Up to 72.") | `.s` italic serif | 4 | `#000000` | row tint |
| "THE RESULT" | `.m` mono | 6 | `#000000` | - |
| tier names, ranges ("UNDER 100", "100 TO 159", "160 OR MORE") | `.m` mono | 5 / 7.4 | `#000000` | tier band |
| tier taglines ("The team held together.") | `.s` serif | 4.8 | `#000000` | - |
| "SET OUT THESE STACKS" | `.m.q` mono | 6 | `#000000` | - |
| "PROJECT CARDS" / "pick one at setup, the rest wait here" | `.m q` / `.s q` italic | 5 / 3.6 | `#000000` | - |
| "ACTION CARDS" / "this week's five cards, the rest wait for later" | `.m q` / `.s q` italic | 5 / 3.6 | `#000000` | - |

### Illustration

Flat tinted rows with white answer boxes, no icons. The tally spans x 24-396 and ends at y 154;
a light rule at y=164 separates it from THE RESULT (2 x 2 boxes, x 24-200, y 180-288) on the left and
the card stacks on the right. A vertical light divider (`stroke-width .4`) at x=212, y=180-290, splits the
two. The set-up text that used to sit here (ON THE TABLE, CARDS IN PLAY, WEEK 1 / THE PROJECT, THE ONE
IDEA) moved to the back of THE ZONE, which is now the introduction. **Card stacks:**
two dashed placeholders (`class="h"`, `stroke-width .5`, `stroke-dasharray "3 2"`) sized to the
same true drop-in tolerance used elsewhere in this game (card size + 2mm each dimension) -
PROJECT CARDS at x=228 y=200 width=90 height=90 (holds the 88x88mm Project card), ACTION CARDS
at x=328 y=200 width=65 height=90 (holds a 63x88mm Activity/Event card), a 10mm gap between them,
both bottoms at y=290 (2mm inside the pageHeight-5=292 safe margin). These replace what used to
be a "HOW A WEEK RUNS" mechanics recap - that content was fully duplicate of FRONT's THE WEEK
section and the leaflet, so it was dropped to make room for showing players where to physically
stage the decks before Week 1 starts. Each placeholder carries a mono label near the top
(y=box_top+14) and a 2-line italic caption near the bottom (y=box_top+76 / +81). The
table-placement guide is three plain coloured lines in the bottom-left/right corners (`#3F5B66`,
`#9C7A32`, `#6E6249`, each `stroke-width 1`) - these must match the colour of the touching edge on
whichever board sits next to this one on the table; do not recolour one side without its neighbour.

### Layout diagram

```mermaid
graph TD
  A["page background #FFFFFF"] --> B["header banner + rule"]
  B --> C["THE FINAL TALLY title + first-check band"]
  C --> D["ADD (left) and TAKE OFF + TEAM SCORE (right)"]
  D --> E["light rule, THE RESULT 2x2 (left) | card stacks (right), split by vertical divider"]
  E --> F["card stacks (right): PROJECT CARDS + ACTION CARDS dashed placeholders"]
  F --> G["table-placement guide (3 coloured edge lines)"]
```

---

# THE TEAM (A4 landscape)

## Sheets

| Face | Source SVG | Page |
|---|---|---|
| FRONT | `../the-team-FRONT-A4-landscape.svg` | 297x210mm landscape (true A4) |
| BACK | `../the-team-BACK-A4-landscape.svg` | 297x210mm landscape (true A4) |

FRONT is the master colour source for the whole game - see the colour canon in
`board-game-boards` and `board-game-cards`. One coin per row; walk it as the track moves; at
the ring, turn it over - that's a permanent **HABIT**. Standing is the fourth row, printed on the
board. Adaptability is not a row: it is a pool of tokens on SHIT HAPPENS. BACK is Week 1's reveal, glued to the reverse.

## FRONT

### Grouping

| `<g id>` | Contents | Background (hex) |
|---|---|---|
| header (ungrouped) | "THE TEAM" title, italic tagline, "THE TEAM · FROM END OF WEEK 1", rule, legend box + 2-line legend, "START" (over circle 1) / "FLIP → HABIT" (over circle 4) / "HABIT and who named it" | legend box: `.r` outline only |
| `trust` | title, subtitle, 6-circle coin track numbered 0-5, red flip-ring at circle 4, 'TEACH DOES NOTHING' footnote under circles 0-1, "Psychological Safety" + citation | `#D3CEDF` |
| `capability` | title, subtitle, 6-circle track numbered 0-5, flip-ring, 'FIRST WORK DOES NOTHING' footnote under circles 0-1, "Who Knows What" + citation | `#D3B1B1` |
| `shared-practice` | title, subtitle, 6-circle track numbered 0-5, flip-ring, 'PLAN DOES NOTHING' footnote under circles 0-1, "Shared Repertoire" + citation | `#F7D7A1` |
| `standing` | title, subtitle ("grown by nobody" / "starts on 0"), 6-circle track numbered 0-5 at the same centres as the other rows, red flip-ring at circle 4, bracket + "NOT GROWN - IT MIRRORS THE HIGHEST CAPITAL AT THE TABLE", "FLIP AT 4" label above the ring, "Authorized Voice" + description + citation. Absolute at y 157-185, no `translate`. A footer line says Adaptability is a pool on SHIT HAPPENS | `#D9D3C4` (Capital Bone) |

Row tint follows the same People/Environment/Management categories the Event-card tints derive
from: Trust = People, Capability = Environment, Shared Practice = Management. Standing uses the
Capital Bone `#D9D3C4`. Adaptability has no row (it is a pool, and has no Habit) - see the colour canon in
`board-game-boards`/`board-game-cards`.

### Text

| Text | Class / font | Size | Colour | Background chip (hex) |
|---|---|---|---|---|
| "THE TEAM" | `.m` mono | 7 | `#000000` | - |
| "It was never only the project." | `.s` italic serif | 4.4 | `#000000` | - |
| "THE TEAM · FROM END OF WEEK 1" | `.m.q` mono | 3.8 | `#000000` | - |
| Legend 2 lines (One coin per row...) | `.s` italic serif | 3.8 | `#000000` | - |
| "START" | `.m` mono | 4.2 | `#000000` | - |
| "FLIP → HABIT" | `.m` mono | 4.2 | `#000000` | - |
| "HABIT - PRINTED ON THE EVENT CARDS" | `.m` mono | 3 | `#000000` | - |
| Row title (Trust/Capability/Shared Practice/Standing) | `.s` serif | 6 | `#000000` | - |
| Row subtitle ("grown by ...") | `.s` italic serif | 3.4 | `#000000` | - |
| Track numbers 0-5 (inside each of the 6 circles, all four rows) | `.m q` mono | 6 | `#000000` | - |
| Row footnote caption under circles 0-1 (e.g. "TEACH DOES NOTHING", "FIRST WORK DOES NOTHING", "PLAN DOES NOTHING") | `.m` mono | 2.6-2.8 | `#000000` | - |
| Row habit name (e.g. "Psychological Safety") | `.s` serif | 5 | `#000000` | - |
| Row citation (e.g. "EDMONDSON 1999") | `.m.q` mono | 2.6 | `#000000` | - |
| "Standing" | `.s` serif | 6 | `#000000` | - |
| "grown by nobody" / "starts on 0" | `.s` italic serif | 3.4 | `#000000` | - |
| "NOT GROWN - IT MIRRORS THE HIGHEST CAPITAL AT THE TABLE" | `.m` mono | 2.8 | `#000000` | - |
| "FLIP AT 4" | `.m` mono | 2.6 | `#000000` | - |
| "Authorized Voice" / "Once a week: cancel a Customer Event outright." / "BOURDIEU 1991" | `.s` 5 / `.s` italic 3.4 / `.m.q` 2.6 | - | `#000000` | - |
| "Adaptability is not a track here..." footer | `.s` italic serif | 3.8 | `#000000` | - |

### Illustration

Each Ledger row is a `<g id="...">` (no transform now): the four bands are 34 mm tall at y 40, 78, 116 and 154 (a 38 mm pitch, 4 mm gaps).
Paint order **inside each row**: tinted band rect, title, subtitle, then the 6 outline circles
(`.w`, r=15, a 30 mm well for the 28 mm coin - was r=9 / 18 mm for a 17 mm coin, centres at x = 73, 105, 137, 169, 201, 233, at band top + 17), then a 0-5 track number
centred inside each circle (`.m q` mono, 6), then a red-outlined **flip ring** (r=16,
`stroke:#905151;stroke-width:.8`) drawn on top of circle 4 to mark where a coin turns over,
then the Habit name + citation at x 252 on the right side of the row (long names and citations wrap to two lines; width 37 mm). The footnote
("AT 0-1:" + caption, mono 2.8) moved into the left column under the row subtitle, because the wells now fill the band; the red bracket under circles 0-1 is gone. Trust, Capability and Shared Practice each used
to carry a **second** footnote bracket under circles 4-5 (the 'after the ring' state) -
removed, since a single footnote per row reads cleaner and Adaptability never had one to match.

**Row order top to bottom:** Trust (`#D3CEDF`) → Capability (`#D3B1B1`) → Shared Practice
(`#F7D7A1`) → Standing (`#D9D3C4`, absolute at y 154, solid, printed on the board). This top-to-bottom order **is** the colour canon other components derive from -
do not reorder rows without updating every card/board that reads it.

### Layout diagram

```mermaid
graph TD
  A["page background #FFFFFF"] --> B["header + legend + FLIP-HABIT key"]
  B --> C["trust band #D3CEDF"]
  C --> D["capability band #D3B1B1"]
  D --> E["shared-practice band #F7D7A1"]
  E --> F["standing band #D9D3C4"]
  F --> H["table-placement guide"]
```

## BACK

Content authored at 471x297 inside `<g transform="scale(0.70700636943)">` to fit true A4
landscape.

### Grouping

| Logical group | Contents | Background (hex) |
|---|---|---|
| page background | full-page rect (inside scale wrapper) | `#FFFFFF` |
| header | "TURN ME OVER AT THE END OF WEEK 1" + rule | - |
| week title | "End of week 1" + "THE TEAM" + heavy rule | - |
| the one idea / cards added | label + pitch line; second label + card list, same row | - |
| what opens (left column) | label + 3-line paragraph on the Ledger | - |
| catch up before you play (right column) | label + 2 short paragraphs, separated from left by a vertical divider | - |
| footer aside | italic closing line | - |
| table-placement guide | 3 coloured edge lines (`#6E7A54`, `#9C7A32`, `#905151`) | - |

### Text

| Text | Class / font | Size | Colour | Background chip (hex) |
|---|---|---|---|---|
| "TURN ME OVER AT THE END OF WEEK 1" | `.m.q` mono | 6 | `#000000` | - |
| "END OF WEEK 1" | `.m` mono | 26 | `#000000` | - |
| "The team" | `.s` serif | 42 | `#000000` | - |
| "THE ONE IDEA" | `.m.q` mono | 6 | `#000000` | - |
| "It was never only the project." | `.s` serif | 20 | `#000000` | - |
| "CARDS ADDED" | `.m.q` mono | 6 | `#000000` | - |
| "DEMO · LEARN · TEACH · REFLECT" | `.m` mono | 9 | `#000000` | - |
| "WHAT OPENS" | `.m.q` mono | 6 | `#000000` | - |
| "The Ledger: Trust, Capability, Shared Practice, Standing..." (3 lines) | `.s` serif | 8 | `#000000` | - |
| "Adaptability is a pool of tokens on SHIT HAPPENS." | `.s` serif | 8 | `#000000` | - |
| "Also read now: each character's Capital." | `.s` serif | 8 | `#000000` | - |
| "CATCH UP BEFORE YOU PLAY" | `.m` mono | 6 | `#000000` | - |
| "Move Trust up 1 if the team played an Engagement in week 1" (2 lines) | `.s` serif | 8 | `#000000` | - |
| "Everything else starts where it always was, at 1..." (2 lines) | `.s` serif | 8 | `#000000` | - |
| "It was counting all along." | `.s` italic serif | 9 | `#000000` | - |

### Illustration

Same scale-wrapper pattern as SHIT HAPPENS BACK: **all coordinates are in the pre-scale 471x297
space; never edit the outer page-space numbers directly.** A vertical `.h` divider
(`stroke-width .4`) at x=237.1 splits WHAT OPENS (left) from CATCH UP BEFORE YOU PLAY (right).
Two `.h` rules mark section breaks (`stroke-width 1.2` under the title, `.5` under THE ONE
IDEA). The table-placement guide has **three** segments here (unlike SHIT HAPPENS's two),
because this board's reverse touches three different neighbours along its edges.

### Layout diagram

```mermaid
graph TD
  A["scale(0.707) wrapper"] --> B["page background #FFFFFF"]
  B --> C["header + rule"]
  C --> D["END OF WEEK 1 / The team title + heavy rule"]
  D --> E["THE ONE IDEA + CARDS ADDED (same row)"]
  E --> F["vertical divider"]
  F --> G["WHAT OPENS (left)"]
  F --> H["CATCH UP BEFORE YOU PLAY (right)"]
  G --> I["footer italic line"]
  H --> I
  I --> J["table-placement guide (3 coloured lines)"]
```

---

# THE ZONE (A4 landscape)

## Sheets

| Face | Source SVG | Page |
|---|---|---|
| FRONT | `../the-zone-FRONT-A4-landscape.svg` | 297x210mm landscape (true A4) |
| BACK | `../the-zone-BACK-A4-landscape.svg` | 297x210mm landscape (true A4) |

One shared board for the whole table: a 5x5 grid, rows = education (Head), columns = skill (Item),
20mm squares. It is the team's picture of the same squares each character marks on their own
SKILLS grid (the SPECIMEN, person board): whenever someone Learns or is Taught they mark their
sheet, **then put down or flip a Zone tile** (rulebook §8). The only printing in the squares is a
small one-word **competence** (what that education does with that skill, as something you can learn
to do); the 25 **Zone tiles** are the pieces (spec below). FRONT is week-1 content only - Learn/Teach payoff
lives on THE DEVELOPMENT from week 3.
Unlike THE PROJECT, SHIT HAPPENS and THE TEAM, THE ZONE never flips during play - BACK exists
only so the board glues to cardboard like the others and can carry the table-placement guide;
it is never meant to be read at the table.

## FRONT

### Grouping

| `<g id>` (in `<defs>`) | Contents | Background (hex) |
|---|---|---|
| `sh-head` | hexagon icon glyph (Head shape) | fill `#F2EDE0` (`.ic`) |
| `sh-item` | diamond icon glyph (Item shape) | fill `#F2EDE0` (`.ic`) |
| `p1`-`p5` | pip-count glyphs (1-5 dots), used inside the shape icons | fill `#2A2620` (`.pip`) |
| header (ungrouped) | "THE ZONE" title, italic subtitle, "THE ZONE · FROM WEEK 1" note, rule | - |
| column headers | skill names (LAPTOP...CALENDAR) + "SKILL" label + 5 Item-diamond icons with pip counts | - |
| row headers | "EDUCATION" (rotated -90°), 5 Head-hexagon icons with pip counts, row names | - |
| the 5x5 grid | 25 cells (`.cell` class), thick outer border; whole block inside `<g transform="translate(-16,0)">` | cells: no fill, outline only |
| competence names | 25 one-word labels (`.s.q` italic), one per cell, centred, baseline 3 mm above the cell's bottom edge (see Text table); inside the same translate group, after the border | - |
| grid legend | two 6mm sample tiles (`tile-one`: one dot, fill `#D3B1B1`; `tile-stack`: two overlapping dots, fill `#F7D7A1`) at x 15, y 145 / 152, each with an italic caption ("One of you covers this square." / "Flipped: two or more of you do (stacked).") | - |
| THE DEVELOPMENT placeholder | dashed 119x104 box + "THE DEVELOPMENT GOES HERE · FROM WEEK 3" + 2-line note | none, dashed `.r` border |
| footer | rule + "WHAT YOU CAN DO" label + 4 explanatory lines + Bourdieu closing note | - |
| table-placement guide | 2 coloured edge lines (`#6E7A54`, `#3F5B66`) | - |

### Text

| Text | Class / font | Size | Colour | Background chip (hex) |
|---|---|---|---|---|
| "THE ZONE" | `.m` mono | 7 | `#000000` | - |
| "what you can reach from what you already have" | `.s` italic serif | 4.4 | `#000000` | - |
| "THE ZONE · FROM WEEK 1" | `.m.q` mono | 3.8 | `#000000` | - |
| Skill column names (LAPTOP, COFFEE CUP, CLIPBOARD, WRENCH, CALENDAR) | `.m.q` mono | 2.1 | `#4A5259` | - |
| "SKILL" | `.m.q` mono | 2.8 | `#4A5259` | - |
| "EDUCATION" (rotated) | `.m.q` mono | 2.8 | `#4A5259` | - |
| Row names (Technical, Social, Commercial, Analytical, Organisational) | `.s` serif | 3.4 | `#000000` | - |
| Competence names, one per cell (table below) | `.s.q` italic serif | 2.5 | `#4A5259` | - |
| Grid legend captions (2 lines) | `.s.q` italic serif | 3.4 | `#4A5259` | - |
| "THE DEVELOPMENT GOES HERE · FROM WEEK 3" | `.m.q` mono | 3.2 | `#4A5259` | - |
| THE DEVELOPMENT placeholder 2-line note | `.s.q` italic serif | 3.4 | `#4A5259` | - |
| "WHAT YOU CAN DO" | `.m` mono | 4.4 | `#000000` | - |
| 4 explanatory lines | `.s` serif (mixed italic/normal spans) | 3.8-3.4 | `#000000` | - |
| Bourdieu closing note (embodied capital) | `.s` serif | 3 | `#000000` | - |

### Illustration

Icon glyphs are defined once in `<defs>` and reused via `<use>` at each row/column position,
scaled `.6`/`.72` - **never redraw an icon inline**. The diamonds and hexagons and their dot
counts must stay identical to the ones around the SKILLS grid on the person board
(`board-person-170x141mm-A4-portrait.svg`). Paint order: 25 outline-only cells first, then one
thick-stroke (`stroke-width .8`) 100x100 border rect drawn **on top** of the cell grid. The THE
DEVELOPMENT placeholder is a **dashed** outline rect (`stroke-dasharray "3 2"`), distinguishing
"content lives elsewhere, arriving later" from the solid-outline grid it sits beside. The practice
names that used to sit in each cell were removed (2026-10-08) because no rule used them. They are
back (2026-10-29) as one-word **competences**: each is something you can learn to do, so Learn and
Teach can name the square ("I'll teach you Diagnosing"). They are deliberately discreet - small,
grey, italic, at the bottom of the cell - and sit under the 18.5 mm tile, so a covered square
shows the tile, not the word. Each word follows the skill's use (Laptop = desk work, Coffee cup =
conversation, Clipboard = checking, Wrench = hands-on, Calendar = timing) and the education's field.

| Education ↓ / Skill → | LAPTOP | COFFEE CUP | CLIPBOARD | WRENCH | CALENDAR |
|---|---|---|---|---|---|
| Technical | Modelling | Briefing | Inspecting | Repairing | Servicing |
| Social | Corresponding | Listening | Facilitating | Mediating | Convening |
| Commercial | Marketing | Negotiating | Contracting | Remedying | Campaigning |
| Analytical | Calculating | Questioning | Auditing | Diagnosing | Forecasting |
| Organisational | Budgeting | Aligning | Standardising | Unblocking | Scheduling |

The labels are on THE ZONE only; the SKILLS grid on the person board stays unlabelled.

### Zone tiles (25 loose pieces)

One tile per square, 25 in all, so a square can never run out. Two faces, told apart by shape
*and* colour (never colour alone):

| Face | Meaning | Mark | Colour |
|---|---|---|---|
| One-person | exactly one character covers the square | one filled dot | `#D3B1B1` (Capability) |
| Stacked | two or more characters cover it | two overlapping dots | `#F7D7A1` (Shared Practice) |

Face colours are the Ledger colours (board 3) of the track each face feeds: tiles filling a row or
column pay Capability, every second flip to stacked pays Shared Practice.

Put down one-person face up; flip to stacked when a second character covers the square; never
flipped back. **If printed in 3D:** 18.5mm square (1.5mm clear in each 20mm Zone square), 2mm
thick, printed **flat on the bed, no supports**, faces as embossed 0.6mm dots or a two-colour
swap; 0.3mm tolerance on the edge so a tile can be lifted out. If cut from board: glue one
of each face to opposite sides of 2mm greyboard.

**Print sheet:** `../markers-coins-clock-capital-zone-A4-landscape.svg`, the Zone block at the bottom of the page, with both faces. Left
block = one-person face, right block = stacked face; each is a 5x5 block of identical 18.5mm
squares with **no gaps**, 92.5mm square (left at x 41, right at x 163.5, both at y 102). Cut
the sheet in half at the dashed line (x 148.5), glue one block to each side of one greyboard
sheet so the two blocks sit exactly over each other, then cut along the tick marks outside each
block: one cut per shared border. Each tile has a 1mm-inset outline so a slightly off cut does
not read as a missing edge. The sheet footer repeats the rule: green = a full row or column
(either face) pays +1 Capability, amber = every second flip to stacked pays +1 Shared Practice, checked
only when a tile goes down or flips.

### Layout diagram

```mermaid
graph TD
  A["page background #FFFFFF"] --> B["header + rule"]
  B --> C["column headers: skill names + Item-diamond icons"]
  B --> D["row headers: EDUCATION + Head-hexagon icons + names"]
  C --> E["5x5 grid: 25 outline cells"]
  D --> E
  E --> F["thick 100x100 outer border (drawn after cells)"]
  F --> F2["25 competence names, one per cell"]
  F2 --> G["grid legend (two sample tiles)"]
  G --> H["THE DEVELOPMENT dashed placeholder"]
  H --> I["WHAT YOU CAN DO footer lines"]
  I --> J["table-placement guide"]
```

## BACK

### Grouping

| Logical group | Contents | Background (hex) |
|---|---|---|
| page background | full-page rect | `#FFFFFF` |
| header | "HIGH-PERFORMANCE TEAM" + "THE ZONE - START HERE" + rule | - |
| left column | THE ONE IDEA ("A week is five days, and you choose them."), THE GAME, HOW IT ENDS; two light rules | - |
| right column | SET UP, IN FIVE STEPS: deal and build (upbringing, instinct, values, education, skill), take your tiles and mark the start square, pick a Project card, turn THE ZONE and THE PROJECT over, play week 1 (lay five cards, resolve them, bank, check your NEED, take the grind); a light vertical divider at x 146 | - |
| every board starts on its back | full-width band: each back says when to turn it over; THE ZONE and THE PROJECT now, THE TEAM in week 2, SHIT HAPPENS and THE DEVELOPMENT in week 3 | `#F2EDE0` |
| table-placement guide | 2 coloured edge lines (`#6E7A54`, `#3F5B66`) | - |

### Text

| Text | Class / font | Size | Colour | Background chip (hex) |
|---|---|---|---|---|
| "HIGH-PERFORMANCE TEAM" | `.m` mono | 7 | `#000000` | - |
| "THE ONE IDEA", "THE GAME", "HOW IT ENDS", "SET UP, IN FIVE STEPS" | `.m.q` mono | 4.4 | `#000000` | - |
| "A week is five days, and you choose them." | `.s` serif | 11 | `#000000` | - |
| body lines and steps | `.s` serif | 5 | `#000000` | - |
| step numbers 1-5 | `.m` mono | 6 | `#000000` | - |
| "EVERY BOARD STARTS ON ITS BACK" | `.m` mono | 4.2 | `#000000` | `#F2EDE0` band |

### Illustration

Text only, no icons. Every board starts the game on its back, and this is the one the table reads
first; it is turned over with THE PROJECT once set-up is done. Character parts are named by what
they are (upbringing, instinct, values, education, skill), not by body part. Content spans x 12-285
and ends at y 196, inside the print margin. The table-placement guide sits on two edges only
(right edge + bottom edge).

### Layout diagram

```mermaid
graph TD
  A["page background #FFFFFF"] --> B["banner + rule"]
  B --> C["left: THE ONE IDEA, THE GAME, HOW IT ENDS"]
  B --> D["right: SET UP, IN FIVE STEPS"]
  C --> E["EVERY BOARD STARTS ON ITS BACK band"]
  D --> E
  E --> F["table-placement guide (2 coloured lines)"]
```

---

# SHIT HAPPENS (narrowed A4)

## Sheets

| Face | Source SVG | Page |
|---|---|---|
| FRONT | `../shit-happens-FRONT-A4-portrait.svg` | 174x297mm portrait |
| BACK | `../shit-happens-BACK-A4-portrait.svg` | 174x297mm portrait |

Narrowed from true A4 (210mm) so the table's two rows keep matching widths now that THE TEAM
is true A4 landscape (420 (THE PROJECT) + 174 (SHIT HAPPENS) = 594mm = 297 + 297 (THE TEAM and
THE ZONE) - see `_check-table-layout.svg`). FRONT holds SHIT HAPPENS (2 Event draw slots),
ADAPT (the pool + the HERO lane) and CLOSE THE WEEK (4 numbered steps); only the two Event
slots are real card-sized (58mm), everything else is informational and resized to fit the
narrower page. BACK is Week 2's reveal, glued to the reverse.

## FRONT

### Grouping

| `<g id>` / logical group | Contents | Background (hex) |
|---|---|---|
| page background | full-page rect | `#FFFFFF` |
| header | "SHIT HAPPENS" title + "SHIT HAPPENS · FROM WEEK 3" + rule | - |
| SHIT HAPPENS box | red-bordered panel, instruction line, 2 landing-zone slots, resolved-vs-stacks note | box border `#905151`; slot fill `#905151` (card silhouette, white label text) |
| `pool` | ADAPTABILITY label + 6-well token panel (3 + 3 squares) + 5 caption lines at 3.2 under the panel (x 12, y 212.6-230.2: Start with 3. Up to 6. / Earned: Workshop, Reflect, Demo. / Spent: pay an Event's number. / Tokens stay until spent. / New tokens count from next week.). Panel x 11-65, 54 mm tall, wells 12 mm | `#B5C7CF` |
| `habit-lane` | HABIT lane (x 121-163, 54 mm tall, y 153-207; the pool and HERO lanes match): label "TEAM REFLEXIVITY" (the "WEST 1996" citation moved to the how-it-works panel), one coin well r15 (30 mm, for the 28 mm coin) with a red ring r16, centred y 177, and **three token boxes** (11 mm squares at y 194.5, the adapt token; the rulebook calls them wells) carrying a symbol each, not a word: a target (objectives), a route (strategy) and a cycle arrow (process). Two or three caption lines run under all three lanes: "REFLECT: put its token in a well instead of the pool, if the week gave evidence. One token per well.", then the three symbols with "a feature was banked", "you adapted to 2 Events", "an Event hit a track, or a Hero played", and "Three boxes filled: the coin turns over for good. Name one change for next week." | `#B5C7CF` |
| `lane-1` | HERO lane (x 68-118): label, cost chip, dashed 44x36mm HERO-tile slot + shape glyph | `#F0E3D1` |
| CLOSE THE WEEK box | compact (y 247-291): title 5.4, "TOP TO BOTTOM" note, rule, 4 one-line numbered steps at 4.2 and "FULL DETAIL ON THE SPECIMEN BOARD". The full explanation lives on the SPECIMEN board | - |
| Team Reflexivity block | full-width panel under the three lanes (y 209-247, `#DCE5E8`), with the "WEST 1996" citation at the right of its heading: "REFLEXIVITY: LOOK BACK, THEN CHANGE", two lines on Reflect ("Reflect on last week. Evidence for a symbol?" / "Put a token in its box above, and one in the pool."), then three rows at 3.4 with the symbols (target = Objectives: a feature was banked last week; route = Strategy: you adapted to 2 Events last week; cycle = Process: an Event cost the team Trust, Capability or Shared Practice, or a Hero played) and an italic footer ("All three boxes filled: the coin turns over. Name one change.") | `#DCE5E8` |
| table-placement guide | 2 coloured edge lines (`#905151`, `#6E6249`) | - |

### Text

| Text | Class / font | Size | Colour | Background chip (hex) |
|---|---|---|---|---|
| "SHIT HAPPENS" | `.m` mono | 7 | `#000000` | - |
| "SHIT HAPPENS · FROM WEEK 3" | `.m.q` mono | 3.6 | `#000000` | - |
| "Draw two Event cards, face up." | `.s` serif | 5 | `#000000` | - |
| "EVENT 1" / "EVENT 2" | `.m` mono | 5 | `#FFFFFF` | on `#905151` slot fill |
| "If you adapt, the card is resolved and discarded." | `.s` serif | 4 | `#000000` | - |
| "If not, the card stays and the SHIT stacks." | `.s` serif | 4 | `#000000` | - |
| "ADAPT" | `.m` mono | 7 | `#000000` | - |
| "Deal with both Events now..." | `.s` serif | 4.2 | `#000000` | - |
| "ADAPTABILITY" | `.m.q` mono | 3.4 | `#000000` | panel `#B5C7CF` |
| "The team's adapt tokens, up to 6." / "Cancel an Event: pay its number." / "Tokens stay until spent." (3 lines) | `.s` serif | 2.8 | `#000000` | - |
| "HERO · CANCELS IT" | `.m.q` mono | 3.4 | `#000000` | panel `#F0E3D1` |
| "Free, but require" / "motivation on 3 or higher" (inside the dashed box, centred, second line bold on a `#C7CFB5` chip) | `.s` serif | 3.6 | `#000000` | `#C7CFB5` |
| "CLOSE THE WEEK" | `.m` mono | 7 | `#000000` | - |
| "TOP TO BOTTOM" | `.m.q` mono | 3.6 | `#000000` | - |
| Step 1-4 headline + detail lines | `.s` serif (bold lead-in) | 5.4 / 4.4 | `#000000` | step 3 headline sits on `#C7CFB5` chip |
| "+1 BACK IF THEIR NEED WAS MET" | `.m.q` mono | 3.4 | `#000000` | - |

### Illustration

**SHIT HAPPENS box** border tinted `#905151` (heavier stroke, .9) to flag it as the "threat"
panel. The two Event slots are drawn as **solid** `#905151`-filled rounded rects (not just
dashed outlines like other card slots) with white label text centred on top - paint order is
slot fill, then label, so the fill never covers the text. The resolved-vs-stacks note sits
below the slots (y=123/127, font 4 - smaller than the box's other body text, since the full
sentence at 5pt didn't fit the ~6mm gap below the slots); the box grew 3mm (99→102mm tall) to
fit it, closing the old 4mm gap above ADAPT down to 1mm rather than pushing ADAPT or CLOSE THE
WEEK down (both already sit close to the page's bottom margin).

**`lane-1`'s HERO slot is now true-size.** It used to be a 20mm dashed circle - far smaller
than the physical HERO tile (44x36mm, `cards-need-hero-44x36mm-A4-landscape.svg`) that actually
gets placed there during play. It's now a dashed **44x36mm** rounded rect, centred in the lane
(x=99 y=163, matching the tile's own footprint plus no extra tolerance since it only needs to
show placement, not a drop-in fit), with the small red triangle (Legs) glyph centred inside it. Fitting
the true-size slot meant dropping the "Gives / +2 Capital to you / +1 Motivation to team mate /
Maximum once per game" lines - **not just "Gives"** - because that whole payout, plus the
Motivation threshold, is already printed verbatim on the physical HERO tile itself (see its own
spec: "NEEDS 3 MOTIVATION OR HIGHER", "+2 CAPITAL TO YOU, +1 MOTIVATION TO A TEAM MATE"), and
there wasn't room for both the correctly-sized slot and a second copy of the same text. The
"Needs your Legs, and 3+ Motivation." cost line stays, since it's useful **before** a tile is
placed (deciding whether Hero is even worth going for), unlike the payout line which only
matters once you're already holding the tile and reading it directly.

**`pool` group:** a solid `#B5C7CF` panel first, then its `.w`-outline border, then 6
outline-only squares (3 on top, 3 below) for the shared adapt-token pile (cap 6), then
the caption text. This is the one place the pool physically lives. CLOSE THE WEEK step 2 also
reminds players to add Adaptability tokens.

**`lane-1` group:** solid `#F0E3D1` panel + border, then a dashed ring (`stroke-dasharray "2
1.5"`) with a small red diamond glyph centred inside it (`transform="translate(121,174)"`),
then a cost-chip rect, then the gain lines each with their own small tinted background chip
(`#D9D3C4` for Capital, `#C7CFB5` for Motivation) drawn before the text.

**CLOSE THE WEEK steps:** each step number sits in a small outline circle (`r=5`) to its left;
step headlines that reference a resource get a coloured background chip drawn first. Step 3's
body line now reads "Check Torso vs Events, then add up - empty means they leave." - folded the
habitus/Event-category check (rulebook \u00a76.1/"Resolve the week's Motivation as one number")
into the existing line rather than adding a fourth line, since the box already sits 1mm off the
page's bottom safe margin with no room to grow. Followed by a small red pentagon-ish glyph and
a mono caption for the week-3 rule addition.

### Layout diagram

```mermaid
graph TD
  A["page background #FFFFFF"] --> B["header + rule"]
  B --> C["SHIT HAPPENS box (red border) + 2 solid-red Event slots"]
  C --> D["ADAPT box: pool panel #B5C7CF + lane-1 panel #F0E3D1"]
  D --> E["CLOSE THE WEEK box: steps 1-4"]
  E --> F["table-placement guide"]
```

## BACK

Content is authored at 297x420 and wrapped in `<g transform="scale(0.70707070707)">` to fit the
narrowed 174mm page without re-authoring every coordinate.

### Grouping

| Logical group | Contents | Background (hex) |
|---|---|---|
| page background | full-page rect (inside the scale wrapper) | `#FFFFFF` |
| header | "TURN ME OVER AT THE START OF WEEK 3" + rule | - |
| week title | "WEEK 3" + "Reality" + heavy rule | - |
| the one idea | label + 2-line pitch ("Your plan was made / in ignorance."), compressed | - |
| event cards stack | "SET OUT THIS STACK" label + 1 dashed placeholder (EVENT CARDS, true 65x90mm drop-in) with italic caption | dashed `.h` outline only |
| footer aside | light rule + italic closing line | - |
| table-placement guide | 2 coloured edge lines (`#905151`, `#6E6249`) | - |

### Text

| Text | Class / font | Size | Colour | Background chip (hex) |
|---|---|---|---|---|
| "TURN ME OVER AT THE START OF WEEK 3" | `.m.q` mono | 6 | `#000000` | - |
| "WEEK 2" | `.m` mono | 26 | `#000000` | - |
| "Reality" | `.s` serif | 42 | `#000000` | - |
| "THE ONE IDEA" | `.m.q` mono | 6 | `#000000` | - |
| "Your plan was made" / "in ignorance." | `.s` serif | 20 | `#000000` | - |
| "SET OUT THIS STACK" | `.m.q` mono | 6 | `#000000` | - |
| "EVENT CARDS" | `.m q` mono | 7 | `#000000` | - |
| "draw two here every week," / "reshuffle when it runs out" | `.s q` italic serif | 5.1 | `#000000` | - |
| "Nothing changed except when you find out." | `.s` italic serif | 9 | `#000000` | - |

### Illustration

Everything sits inside one `<g transform="scale(0.70707070707)">` so the authored coordinate
space stays 297x420 regardless of the narrowed page - **never edit page-space coordinates
directly; edit inside the scale wrapper.** One `.h` rule under the title block (`stroke-width
1.2`), one lighter one under THE ONE IDEA (`stroke-width .5`, compressed to y=212 to free room
below), ending at x=230.36 (the scaled content width, not the raw 297). The table-placement guide
sits **outside** implicitly at the pre-scale coordinate frame's edges (x=11.15, spanning to
y=411.5) so it lines up with the FRONT face's own guide lines when both are printed at true size.

**Event cards stack:** the old "WHAT OPENS" (Shit Happens/Adapt/resolve walkthrough) and "CARDS
ADDED: NOTHING NEW" sections were fully duplicate of the FRONT's SHIT HAPPENS/ADAPT boxes and the
leaflet's PULSE step-list, so both were dropped to make room for a placeholder showing players
where to physically stage the Event deck. Because this face is authored in a pre-scale 297x420
space that gets shrunk by `scale(0.70707070707)` to fit the true 174mm page, a box's authored
width/height must be the TRUE mm size divided by 0.70707 (i.e. multiplied by ~1.4142) to print at
the correct true size - a true 65x90mm drop-in (63x88mm Event card + the same 2mm tolerance used
for every other card seat) needs authored `width=92 height=127`. Placed at x=81 y=244 (bottom
y=371, well inside the pre-scale bottom guide at y=411.5), roughly centred in the content column
(x=24-230). Dashed `.h` outline (`stroke-width .5`, `stroke-dasharray "3 2"`), mono label
"EVENT CARDS" near the top (y=264) and a 2-line italic caption near the bottom (y=349/357).

### Layout diagram

```mermaid
graph TD
  A["scale(0.707) wrapper"] --> B["page background #FFFFFF"]
  B --> C["header + rule"]
  C --> D["WEEK 3 / Reality title + heavy rule"]
  D --> E["THE ONE IDEA (compressed)"]
  E --> F["SET OUT THIS STACK: EVENT CARDS dashed placeholder (true 65x90mm)"]
  F --> H["footer rule + closing italic line"]
  H --> I["table-placement guide (2 coloured lines)"]
```
