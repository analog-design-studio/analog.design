# analog.design

A static site. No build step, no framework — just HTML files in folders.
GitHub Pages serves this repo at https://analog.design; whatever is on `main`
is what's live.

## Layout

```
CNAME                   tells GitHub Pages the site lives at analog.design
.nojekyll               (already in the repo) tells GitHub Pages to publish the files as they are
index.html              the home page: one scrolling page with a branded section per app
404.html                sends other spellings of an address (/lodge, /WAY/) to the right folder
favicon.svg             browser-tab icon: the "a" from the studio logo
logo.svg                the analog design studio logo, bottom-left on every product page (links home)
golfa/                  (hidden for now: see "golfa.. is hidden" below)
  index.html            product page: description → #privacy → #terms
  assets/golfer.svg     the golfer, used as golfa's logo in the home page footer
  assets/golfer-white.svg  the golfer in white: large in golfa's section on the home page, then shrinking into its logo
  assets/golfa-logo.svg full logo in green (not used now that the golfa page is green)
  assets/golfa-logo-white.svg  full logo in white, on the golfa page
  assets/golfa-wordmark-white.svg  the same logo without its golfer, in golfa's section on the home page
  privacy/index.html    redirect → /golfa/#privacy
roam/
  index.html            product page: description → #features → #support → #privacy → #terms
  sphere.svg            the sphere, on the roam page and in roam's section on the home page (where it becomes the wordmark's "o")
  sphere-shape.png      the sphere as a one-colour shape, for the home page footer
  wordmark.svg          the horizontal mark at the top of the roam page
  wordmark-open.svg     the same mark without its sphere, in roam's section on the home page
  icon.png              app icon (used as the page's favicon)
  phones/               three iPhone pictures for the home page (roam 1.3)
  privacy/index.html    redirect → /roam/#privacy
  support/index.html    redirect → /roam/#support
way/
  index.html            product page: description → #support → #privacy → #terms
  mark.svg              the colour-wheel mark: top of the WAY page, the footer, and the wheel that rolls into the corner of WAY's home page section
  mark-offwhite.svg     the same mark in off-white, for dark backgrounds (not used yet)
  pattern.svg           the wheels in offset rows, tiled behind the whole WAY page
  phones/               ten iPhone pictures for the home page (WAY 1.2)
hew/
  index.html            product page: description → #support → #privacy → #terms
  icon.svg              the app icon (charcoal "Hew" bottom left on orange), used as the tab icon
  icon-shape.svg        the icon as a one-colour shape, for the home page footer
  mark.svg              the charcoal wordmark alone as a picture (not used: "Hew" is set as text)
  phone.png             the iPhone that peeks down from the top of the Hew page (Hew 1.1)
  phones/               seven iPhone pictures for the home page (Hew 1.1)
LODGE/
  index.html            product page: description → #support → #privacy → #terms
  icon.png              the app icon (antlers on brown), used as the LODGE page's tab icon
  horns-white.svg       the antlers alone in off-white: on the LODGE page, and lifting off the buck into the logo in LODGE's home page section
  horns.svg             the antlers alone in dark brown: LODGE's logo in the home page footer and its tile in the closing grid
  buck.webp             the buck that opens LODGE's section on the home page, cut out of his photograph
  phones/               seven iPhone pictures for the home page (LODGE v1.21)
Summed/
  index.html            product page: description → #support → #privacy → #terms
  icon.png              the app icon ("S."), on the Summed page, its home page section, and as the tab icon
  s-shape.png           the S. as a one-colour shape, for the home page footer
  fonts/                Cardo Regular and Bold (Latin only) for Summed's serif titles, with its licence (OFL.txt)
  phones/               six iPhone pictures for the home page (Summed 1.1)
Spell/
  index.html            product page: description → #support → #privacy → #terms
  storm-2048.webp       the app icon's storm, redrawn with more detail: the background of Spell's home page section and the top of the Spell page.
  storm-3200.webp         It comes in three sizes (2048, 3200 and 4096 pixels square); each screen takes the smallest that is
  storm-4096.webp         sharp on it. See "Page backgrounds" for replacing it
  sky.webp              the blue sky in the icon's window (the window itself, its corners and bright edge, is drawn by the styles)
  icon.webp             the app icon with an iPhone's rounded corners, for Spell's tile in the home page's closing grid
  icon.png              the same, small, used as the Spell page's tab icon
  icon-shape.svg        the icon as a one-colour shape (a fine outline with the same rounded corners, and the window filled in), for the home page footer
  phones/               four iPhone pictures for the home page (Spell v1.12)
```

Folder + `index.html` means the URLs are clean: `analog.design/way/`,
`analog.design/way/#privacy`, and so on. The analog logo at the bottom of every page
links back to the home page. Product pages show `logo.svg`. The home page has its
own copy of the same drawing inside `index.html` (`<svg class="studio-logo">`), so
that each letter can move on its own; to change the logo, replace both.

## The studio's colour

The studio logo is white letters on a black box, and the home page opens on a
white screen. (Burnt orange, WAY's accent `#CC5500`, was tried for a morning on
16 December 2026 and taken back.) To try a colour, change one value in each of
three files:

1. `index.html`: near the top of the styles, `--analog: #FFFFFF;`. That one
   value is the opening screen's ground and the colour of the logo's letters on
   the home page, large and small.
2. `logo.svg` (the boxed logo on every other page): replace every
   `fill="white"` and `stroke="white"` with the colour, except on the lines
   that begin `<mask` (those must stay white).
3. `favicon.svg` (the tab icon): the colour in `<g fill="#fff">`.

The box itself stays black throughout.

## Updating the site

On github.com: open the repo → **Add file → Upload files** → drag in the
changed files or folders (keep the same names and folder structure so they
overwrite the old ones) → **Commit changes**. The live site updates in about
a minute. When uploading a whole new copy of the site, open its folder and
drag in what is inside it, not the folder itself.

Uploading only adds files and replaces files of the same name. It never
removes one. A file that is no longer wanted has to be deleted on GitHub by
hand.

To change text: open the page's `index.html` on GitHub, click the pencil,
edit, commit. Each page is one file with its styles at the top and its text
below, in the order it appears on screen.

## App Store buttons and "Coming soon"

All six apps on the site are in the App Store, and each has a "Download from
the App Store" button in two places: at the top right of its own page, and in
the header of its section on the home page. Both are the line
`<a class="store" href="…">Download from the App Store</a>`.

- roam: `https://apps.apple.com/us/app/roam-one-tap-travel-alarms/id6830828485`
- WAY: `https://apps.apple.com/us/app/way-color-your-way/id6833586010`
- Hew: `https://apps.apple.com/us/app/hew-goals-habits-tasks-period/id6836979960`
- LODGE: `https://apps.apple.com/us/app/lodge-outside-memorialized/id6839411568`
- Summed: `https://apps.apple.com/us/app/summed-everyday-digests/id6838906784`
- Spell: `https://apps.apple.com/us/app/spell-bespoke-weather-windows/id6847337104`

An app that is not in the App Store yet (golfa, which is hidden for now) says
"Coming soon" instead, and nothing on the site should suggest Apple has
approved it: no button, no link to the store, and no sentence about its App
Store price. For a new app that isn't listed yet, write
`<span class="soon">Coming soon</span>` where the button would go, in both
places, and leave the sentence about the App Store price out of its page.
When it is approved, put the button in at both and the sentence back. (On the
golfa page the line is `<p class="coming">Coming soon</p>`.)

## The home page

`index.html` is one long scrolling page. Its own notes are at the top of its
styles; the short version:

- **Sections.** Between the opening and the closing there is one
  `<section class="app">` per app, in batch order: roam, WAY, Hew, then
  LODGE, Summed, Spell. Where a section stands in the file is where it shows
  on the page. Each is several screens tall. `style="--len: 5.2"` on a section
  is how many screens of scrolling it lasts.
- **The opening.** The page starts with the studio logo's eighteen letters
  spread over the whole screen, edge to edge (three rows on a wide screen,
  three columns on a tall one). The screen and the letters are the same
  colour, white (see "The studio's colour"), so what shows is the letters'
  black 3D edges. Every letter stands on its row's line, the two o's
  included, and one letter starts out a little lower still: the o of
  "studio". A round letter's dark edge ends higher up than a straight
  letter's, so beside the i and the d that o looked as if it floated above
  the line. `data-sink="33"` on its line in the page (the last of the
  eighteen `<g class="glyph">` lines) sets it down by that many of the
  logo's own units, to where what you see of it ends level with them. The
  same attribute on another letter's line lowers that letter too; it
  changes nothing in the boxed logo. Scrolling gathers the letters into the
  black logo at the bottom left, and the line beside it slides over to make
  room. `--len` on
  `<section id="top">` is how long that takes; part 3 of the script does the
  work. Each letter is in the page twice: `glyph-…` is the logo's own drawing,
  and `shade-…` is the same letter without the logo's fine outlines, which
  look like stray slivers when the letters are this large. The second fades
  into the first as the logo forms.
- **The closing.** After Spell, the app logos rise out of the footer, grow,
  take on their own colours and settle into a grid that fills the screen
  (`<nav class="grid">`; part 4 of the script). Each one opens its app's page.
  There are six, three to a row (on a phone, two to a row). With five the grid
  puts three, then two in the middle.
- **The legal line.** At the very end of the page, once the app logos have
  left the footer, the studio's legal name and the year it was formed show on
  one line ("analog design studio LLC · est. 2026"), in grey, in the middle of
  the footer, under the middle of the closing grid: `<p class="legal">` in the
  footer. It is in the tagline's typeface, a third smaller. In `.legal` (in the styles): the `0.67` in `font-size` is its size
  as a share of the tagline's, and the `0.55` in `color` is how solid the grey
  is (1 would be black). `LAST` in part 2 of the script is how much scrolling
  it takes to arrive. To change the words, edit that line. In a window too
  narrow to centre it without touching the tagline (under about 1400 px
  wide), it sits just to the right of the tagline instead. On a phone it is
  centred in the app logos' row, above the studio logo.
- **Timing.** Inside a section, anything with `data-at="2.55 3.05"` is on
  screen between those two points, counted in screens scrolled since the
  section took over. `data-fade` is how long it takes to arrive and leave.
  To move a moment earlier or later, change those numbers.
- **Words.** All the copy is plain text inside each section, taken from the
  product pages. Edit it in place.
- **Versions.** Each of the first three sections opens with its version, as
  its artwork does: `v1.3` in roam's `<p class="intro">`, `V1.2` in WAY's
  `<p class="caps version">`, and `v1.1` after the big "Hew"
  (`<span class="ver">`). The roam and WAY pages show theirs too, near the
  top. Change them when a new build's artwork arrives.
- **Phones.** The iPhone pictures are in each app's `phones/` folder: the
  phone alone, cut out of that build's App Store artwork, on nothing. A new
  picture saved under the same name takes the old one's place. Hew's all
  have one shape (660 wide by 1400 tall), which the page needs to know: if
  that changes, change `--shape` in `.peek` (in the styles) to the new width
  divided by the new height. golfa (hidden) has no pictures yet, so it shows
  empty outlines: `<div class="slot"></div>`. To use a real picture, replace
  a slot with `<img class="phone" src="/golfa/phones/NAME.webp" alt="…">`.
- **LODGE's phones.** The first stands alone beside "Outside memorialized".
  The other six come two at a time (`<div class="pair">`), each leaning its
  own way, with two headlines set the same way: the first for the left phone,
  and the second, a step to the right, for the right one. The headlines are
  the App Store artwork's own.
- **Header menu.** Each section's header has its logo on the left and a small
  menu on the right: Support, Privacy and Terms (links to those parts of the
  app's page), then the "Download from the App Store" button ("Coming soon"
  for an app that isn't listed yet: golfa). On phones the menu sits above the
  button, and where the button is too wide to sit beside the logo it drops to
  a line of its own. LODGE's button is the longest, so in windows up to 1000
  wide its menu sits above it, and on phones its lettering shrinks to fit the
  narrowest. In Spell's section the window of blue sky hangs under the middle
  of the menu and button (up to 1000 wide the menu sits above the button
  there too); on a phone the window has the top right corner instead, the
  word stands beside it with the menu under it, and the button has the line
  below them both.
- **Phones.** The rules for narrow screens are in one block near the end of
  the styles ("phones and narrow windows"), followed by short blocks for
  windows up to 1000 wide, upright windows (Spell's arrangement there),
  upright tablets (LODGE's), short phones, the shortest phones and the
  narrowest ones.
  Everything keeps clear of the floating letters on the right and the footer
  at the bottom. On the shortest phones two long passages (LODGE's "Log each
  session…" and Spell's "Save a Window…") are left out to give their phones
  the room; both are on the apps' own pages.
- **Capitals.** roam is all lowercase; WAY and LODGE are all capitals; Hew,
  Summed and Spell are written normally (and Spell's "Windows" take a capital
  W). For roam, WAY and LODGE the styles enforce it, so text typed either way
  shows correctly.
- **Logos that arrive.** No section starts with its logo in place. Each logo
  starts large in the middle of its section and shrinks into the top left
  corner as you scroll, and the corner is drawn without it until it gets
  there:
  - roam: the sphere becomes the "o" of the wordmark.
  - WAY: the big wheel turns as you scroll, then rolls up into the corner.
  - Hew: the section opens with "Hi, I'm" and a large "Hew" with its version
    after it; the version fades and the name shrinks into the corner.
  - LODGE: the white antlers lift off the buck and rise into the logo, and
    the word LODGE, which sits hard left until then, slides right to make
    room for them.
  - Summed: the word "Summed." folds down to "S." (its period sweeps left
    over the letters) and that shrinks into the corner (`<div class="name">`;
    `icon.png` takes over from the letters at the very end).
  - Spell: nothing travels. The word is spelled out in the corner, a letter
    at a time, once the window of blue sky has formed (see "Spell's section"
    below).
  - golfa (hidden for now): the golfer joins "golfa.. preserve the game".

  Each travelling piece says where it lines up: `data-joins` names what it
  joins, and `data-spot` is the place on it (centre across, centre down and
  height, each as a share of it). When each one sets off is a number at the
  top of its section's styles: `--tee` (golfa), `--home` (roam), `--roll`
  (WAY), `--hi` (Hew), `--turn` and `--part` (LODGE), `--sum` (Summed).
- **LODGE's opening.** LODGE's section starts with a buck looking straight at
  you (`<div class="deer">` holds him and the white antlers; `LODGE/buck.webp`
  is the deer cut out of his photograph, on nothing). His antlers turn LODGE
  white as he sinks back into the dark, then they travel up into the logo.
  To use another picture, save it over that file (upright, 4 wide by 5 tall,
  transparent background) and change `--ax`, `--ay` and `--ah` in `.deer` (in
  the styles) to where the new buck's antlers are: centre across, centre down
  and height, each as a share of the picture.
- **Spell's section.** The storm from the app's icon fills the screen for the
  whole section (`<img class="storm">`, drifting slowly upward as you
  scroll), and the footer is left see-through over it. The section opens on
  the storm alone. On the first scroll the icon's window of blue sky forms on
  the right (`<div class="pane">`); then the word Spell is spelled out at the
  top left, the menu and button fade in at the top right, above the window,
  and the version shows at the bottom left for a moment, as on the artwork's
  cover. The four phones then form out of the weather one after another, to
  the left of the window, and the section ends on the caution about
  forecasts. When each thing happens is its `data-at`, as everywhere else.
  The storm dims behind the two passages of reading text
  (`.spell .solo::before` in the styles). To change the version, edit
  `<p class="edition">`.
- **Spell's window.** Since 16 December 2026 the window no longer has the top
  right corner. On anything wider than a phone the menu and button have the
  right-hand end of the header, and the window hangs under the middle of
  them, 15% larger than it was, its top level with the top of the phone and
  of the headline. Each phone and its headline stand in the middle of the
  room to the left of the window, and the two passages of reading text stop
  short of it. The numbers are at the top of Spell's styles (`.spell`), each
  with a note. The ones to reach for: `--pane` is the window's size; `--hang`
  is where under the menu and button it hangs (0.5 is the middle; 1 would
  line its right side up with the button's); `--air` is the least space kept
  around a phone and its headline. The window is inside the same box as the
  menu and button in the page (`<div class="hang">`), which is how the styles
  centre it on them whatever their width.
  In an upright window (an iPad held upright) there is no room beside the
  phones, so the window sits just under the menu and button and each phone
  starts below it, with the whole width. On a phone nothing changed: the
  window keeps the top right corner, at the size it had.
- **Spell's phones and headlines.** Each phone moment is a
  `<div class="beat beside">`: the phone on the left and its headline written
  down beside it, a word to a column, as on Spell's Instagram artwork, with
  the pair in the middle of the room to the left of the window (on a phone,
  in the middle of the screen). Everything in the pair is sized from the
  phone's height (`--ph` in `.spell`), so it keeps its proportions on every
  screen. The headline rains in as you scroll: each letter drops into
  place from just above, one after another down its column, and the next
  column starts before the last has finished; on the way out the letters fall
  away the same way. The numbers are in `.rain i` in the styles, with a note
  on each. Each headline is in the page twice: whole (`<span class="sr">`,
  for screen readers and search; it is not shown) and as letters, one `<i>`
  each, a word to a `<span class="col">`. To change a headline, change both.
  A column can hold up to twelve letters.
- **Floating pieces.** "DISAPPEARING LIGHT ON A SCREEN" (`<p class="light">`)
  stays off screen during the opening, comes up with the first app's section,
  then climbs slowly down the right side and fades at the top. The studio
  logo, its line (`<p class="tagline">`) and the app logos (`<nav class="dock">`)
  stay at the bottom. The app logos are drawn in one colour that follows the
  section behind them; tapping one jumps to that app's section.
  (`<div class="tray">` is the room the app logos stand in; the legal line
  shares it.) Each logo is drawn in the middle of a square, and the squares
  are evenly spaced. Summed's S. is narrow, so it has more air at its sides
  than the rest; `--tuck` on its link, and on Spell's after it, draws them a
  little to the left (a share of the logo's own width) so that every gap
  between two logos is about the same. A logo added after these needs
  Spell's `--tuck` too.
- **Motion.** `--m` at the top of the styles scales all drift and tilt
  (1 = full, 0 = none). Visitors who have asked their device for reduced
  motion get 0 automatically.

To add an app: copy a section, give it a new `id`, add a link to it in the
dock, and add a tile for it in the closing grid, all three in the same place
in the order. The dock makes room by itself. The closing grid is set out for
five or six logos. A seventh (golfa's return will make seven) needs another
row and a rule to centre it there. In the styles: change `.grid`'s
`grid-template-rows` from `repeat(2, …)` to `repeat(3, …)` and add
`.grid a:nth-of-type(7):last-of-type { grid-column: 3 / span 2; }`; in the
block for phones change `repeat(3, …)` to `repeat(4, …)` and add the same
rule with `grid-column: 2 / span 2`.

## golfa.. is hidden

golfa.. is off the site until it is ready to launch. Nothing was deleted:

- On the home page its section, its logo in the footer and its tile in the
  closing grid are still in `index.html`, each wrapped in `<template>` tags,
  which keep a piece of a page in the file without showing it. They are
  marked `PARKED 1 of 3`, `2 of 3` and `3 of 3`.
- Its own page, `golfa/`, is untouched apart from one line that asks search
  engines to leave it out. Nothing on the site links to it, but its address
  (`analog.design/golfa/`, with `#privacy` and `#terms`) still answers, so
  anything that already points there keeps working.

To bring it back:

1. In `index.html`, find the three `PARKED` marks and delete the `<template>`
   and `</template>` lines at each. To change where golfa comes in the order,
   move its section, its dock link and its tile to the same place in each.
2. In `golfa/index.html`, delete the line `<meta name="robots" content="noindex">`
   and the note above it.

To take its page down as well, replace `golfa/index.html` with a redirect like
`roam/privacy/index.html`, pointing at `/`.

## Addresses and capital letters

GitHub Pages treats capitals as different addresses. The apps link to
`analog.design/LODGE/`, `analog.design/Summed/` and `analog.design/Spell/`,
so those three folders keep their capitals. `404.html` sends any other
spelling (`/lodge`, `/summed`, `/spell`, `/WAY/`, `/Hew`) to the right
folder, keeping anything after the folder's name (`/WAY/#terms` goes to
`/way/#terms`). When you add a project, add its folder name to the list at
the top of `404.html`.

What each app opens, and so what must always load:

- roam 1.3: `analog.design/roam/`, `/roam/#terms`, `/roam/#privacy`
- WAY 1.2: `analog.design/WAY/`, in capitals. The page lives in `way/`, so
  this one address arrives by way of `404.html`. Don't remove `404.html`, or
  `'way'` from its list.
- Hew 1.1: `analog.design/hew/`, `/hew/#privacy`, `/hew/#terms`
- LODGE v1.21: `analog.design/LODGE/` (the accept screen and Profile)
- Summed 1.1: `analog.design/Summed/`
- Spell v1.12: `analog.design/Spell/` (its Terms and Privacy links both open it)

On every app's page the Privacy policy is `<section id="privacy">` and the
Terms of use `<section id="terms">`. LODGE's, Summed's and Spell's accept
screens ask people to agree to the terms on these pages, so the pages have
to be live before those builds go to anyone.

## The words on the product pages

The copy on each product page comes, word for word, from that app's
"Legalese and Support" doc. When a doc changes, the page is rebuilt from it:
on roam's page the Features, Support, Privacy policy and Terms of use
sections; on the other five the paragraphs above Support as well. The
styles and header of each page are not touched by that.

No page differs from its doc now. (While LODGE and Spell were waiting for the
App Store, their pages left out the doc's sentence about the App Store price;
both sentences went back on 16 December 2026, when the apps were listed.) The
contact address on every page is the one its doc gives:
`studio@analog.design` since 14 December 2026.

## Page backgrounds

- **roam**: the stars are drawn by a script, using the app's own star list and
  seed. On the roam page it is at the bottom of `roam/index.html` (`SIZE`,
  `ALPHA`, `TURN`); on the home page it is part 6 of the script in `index.html`
  (`STAR_SIZE`, `STAR_ALPHA`, `TURN`).
- **WAY**: on the WAY page the wheels are `way/pattern.svg`, tiled by the
  `body::before` rule at the top of `way/index.html`; `opacity` sets how faded
  they are. On the home page the wheels are drawn and turned by part 7 of the
  script in `index.html` (`SPIN` is how fast they turn; `.way canvas` sets how
  faded they are).
- **Hew**: the phone on the Hew page is `hew/phone.png`, cut from the App Store
  artwork and turned upside down (780 by 545; a picture the same shape can be
  saved over it).
- **Spell**: the storm is the app icon's storm, redrawn. It is the ground of
  Spell's home page section and fades down the top of the Spell page. The
  icon's own picture is only 1024 pixels square and soft, and looked fuzzy
  on a large screen however it was worked on, so on 16 December 2026 Blake
  had ChatGPT draw the same picture again: the same framing, a good deal more
  detail in the clouds, the lightning and the rain, and a little darker and
  bluer. (The app icon itself, `Spell/icon.webp`, keeps the icon's own storm.)
  The redrawing is 1254 pixels square, which is still small for a large
  screen, so the site's copy is that picture enlarged to 4096: a faint grid
  the drawing program leaves in it is taken out, it is enlarged, its edges are
  firmed, and it is then corrected until it gives back the redrawing itself
  when it is made small again. Nothing is painted in, so it is as sharp as a
  1254-pixel picture allows and no sharper: clean on every screen, crisp on a
  laptop, softer on a 4K or 5K screen, which shows each of its pixels three
  or four times over. It is saved at three sizes, `Spell/storm-2048.webp`,
  `storm-3200.webp` and `storm-4096.webp`, and each screen takes the smallest
  one that is sharp on it (the `srcset` on the `<img class="storm">` in
  `index.html` and on the storm at the top of `Spell/index.html`).
  **To replace the storm with a sharper one**: a picture that is 4096 pixels
  square or more to begin with will beat this one (the redrawing put through
  an AI upscaler at four times its size would be one). Keep it square with
  the lightning where it is now (the left half), save it as WebP at 4096,
  3200 and 2048 pixels square, and put the three over the three files.
  The window of blue sky is drawn by the styles (`.pane`: a square
  with the icon's rounded corners and a fine bright edge) around
  `Spell/sky.webp`, which is the piece of the app's clear-day sky that the
  icon shows, with a little more sky above and below it so the view can drift
  inside the window on the home page. It is saved at twice the size the app's
  picture has it, with its wisps of cloud firmed up, so no screen shows it
  from too few pixels. Its proportions (460 wide by 760 tall) have to stay.
- **LODGE's antlers** (`LODGE/horns.svg`, `horns-white.svg`) are the app's own
  vector mark (`LodgeMark.svg` in the LODGE build, v1.20 on), so their edges
  are smooth at every size. They replaced two pictures, `horns.png` and
  `horns-white.png`, which nothing uses any more (see "Files no longer used").

## Files no longer used

Uploading never removes a file, so these are still in the repo on GitHub.
Nothing on the site uses them; delete them there or leave them, as you like.

- `LODGE/horns.png`, `LODGE/horns-white.png`: replaced by `horns.svg` and
  `horns-white.svg` on 16 December 2026.

## Adding a project

1. Make a folder: `myapp/`, with an `index.html` — copy `way/index.html` (or
   roam's or golfa's) and swap in your text. Legal and support text lives in
   `<section id="…">` blocks below the description.
2. Put the logo (SVG or PNG) in that folder.
3. On the home page (`index.html`), copy one app's `<section class="app">`,
   give it a new `id`, colours and words, then add a link to it in
   `<nav class="dock">` and a tile in `<nav class="grid">`, in the same place
   in the order.
4. Add the folder's name to the list at the top of `404.html`.

## Domain

analog.design is registered at GoDaddy. Its DNS has four A records
(185.199.108.153, .109.153, .110.153, .111.153) and a `www` CNAME to
`analogdesignstudio.github.io`. Nothing there needs to change when the site
is updated.
