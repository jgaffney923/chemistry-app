---
id: 0005
title: "New game: Element Hunt"
status: todo        # todo | in-progress | blocked | review | done
priority: 3         # 1 = high, 2 = normal, 3 = low
depends_on: []      # e.g. [0001, 0002]
agent: any          # claude | copilot | any
plan: done          # the Architect writes a design plan before anyone builds
---

## Goal
A new game in the **Kitchen** room where kids explore a picture of a house, tap everyday objects, and collect element cards. They learn that an element is one kind of atom, and everything is made of elements, alone or joined together.

## Context
- Design: PLAN.md 10.10. Follow §10 "Principles for every new module".
- Objects and their cards:
  - party balloon: helium
  - pencil middle: carbon (graphite)
  - soda can: aluminum
  - frying pan: iron
  - ring: gold
  - wire inside a cable: copper
  - table salt: sodium and chlorine
  - water: hydrogen and oxygen
  - air: nitrogen and oxygen
  - fun fact: a diamond is carbon too
- **Accuracy (PLAN.md §9, elements):**
  - Pencil "lead" is carbon (graphite), not lead.
  - Table salt is sodium and chlorine joined together; don't call it a molecule.
  - Water is hydrogen and oxygen joined together.
  - Air is a *mix* of nitrogen and oxygen, not joined together.
- Reuse the toolkit: atom art with one color per element (`src/art/atoms.js`; keep existing colors and add new ones for the new elements), the sticker book pattern for the cards.
- Art-heavy: draw the house and objects in code like the existing art, unless a ticket comment says otherwise.
- New-game file pattern: see "New games follow the existing structure" in CLAUDE.md. Suggested id `elements`.

## Design plan

_Written by the Architect (claude-opus-5-5) on 2026-12-06. The owner approves it by merging; builders follow it._

Element Hunt becomes the sixth game in the Kitchen room. Kids see a cut-away house with four rooms and ten things to tap: balloon, pencil, soda can, cast-iron pan, ring, lamp cord, salt shaker, glass of water, open window (for air) and diamond. Tapping a thing fills a fixed "pretend zoom" window beside the house, so nothing ever covers the house. The window shows the thing's atoms, each with an outline and its letter. One kind of atom means an element; salt and water show two kinds joined together, and air shows nitrogen pairs and oxygen pairs mixed but not joined. The matching element cards appear under the zoom window every time, and any card the child didn't have yet flies into a card book (11 cards, one per element). Everything is drawn in code and saved on the iPad. The first visit is guided by a pointing hand, and a 💡 button points at the next thing to find.

### What the user sees
Game units are 2048x1536 (FIT; on the 1180x820 iPad, 200 units ≈ 107 CSS px). Everything is done by tapping; there is no dragging.
1. **Kitchen room menu:** 6 buttons in two rows (MenuScene already lays out 4–6). The new button is teal, with three atom balls and a 🔎. Its badge reads `🔎 n / 10`.
2. **Top bar** (y=130, same as PotionsScene): 🏠 (x=130), 💡 (350), 📖 (570), the label "Element Hunt" (96px, x=1000), and the counter `🔎 n / 10` at the top right (x=W−80).
3. **House, left side** (x 120–1440): a roof band at y 270–380 and a body at y 380–1440, split into four rooms at x=780 and y=910. Bedroom upper left, desk room upper right, kitchen lower left, living room lower right. Centres and tap radii come from JSON:
   - Bedroom: balloon (260,590, r120) · ring (460,790, r105) · diamond on a cushion (680,790, r105)
   - Desk room: pencil (950,780, r115) · lamp cord coil with plug (1270,700, r115)
   - Kitchen: cast-iron pan on the stove (250,1250, r125) · salt shaker (485,1260, r105) · soda can on a shelf (680,1080, r105)
   - Living room: glass of water (950,1270, r115) · air, an open window with blowing curtain and wind lines (1250,1120, r140)

   Every pair of tap circles is at least r1+r2 apart (the closest pairs are ring–diamond, 220 ≥ 210, and pan–salt, 235 ≥ 230). The builder re-checks this with a small loop over the JSON.
4. **Zoom window, right side, always there:** a circle at (1750,700), r=260, with a light blue-grey fill (0xdde8f5) and a dark outline (10px, 0x2b2350). A 🔎 sits on its rim with the small label "Pretend zoom". Before any tap it shows a faint 🔎 and nothing else. It sits outside the house, so it never covers or catches a tap meant for an object.
5. **Card shelf:** under the zoom window, at y≈1240, x=1650 and 1850. It shows the matching cards (at 0.85 scale) for the current object.
6. **Tap an object:** the object squishes, the zoom window swaps to that object's atoms (a fade of about 200 ms), the card shelf shows **all** of its cards, and the object's line plays (`elements.obj.<id>`).
   - A **newly earned** card also gets a copy that pops (350 ms), holds (700 ms) and flies to 📖 (600 ms), with a burst and the `star` sfx, as in Potions `discover()`.
   - A card the child already owns stays on the shelf with a small ✅.
   - The window and shelf stay until the next tap; there is no auto-close timer.
   - Tapping the zoom window replays the current line.
7. **Zoom views** (`view` in JSON). Every atom has a dark outline and its letter (H, He, C, …). Bonds are thick dark lines (14px, 0x2b2350): one line for a single bond, two for O=O, three for N≡N.
   - `gas`: 5 separate helium atoms drifting.
   - `packed`: a tight grid of one kind of atom jiggling in place (aluminum, iron, gold, copper, and diamond carbon).
   - `layers`: 3 rows of carbon, with clear gaps between the rows (graphite).
   - `salt`: a 4x3 checkerboard of Na and Cl, with Cl drawn bigger and no bond lines.
   - `water`: 3 H₂O shapes (104.5°), sliding.
   - `air`: 4 N≡N pairs and 1 O=O pair, drifting, never bonded to each other.
8. **Found objects:** each found object gets a ✅ (60px) at its top right and a name tag under it (Potions `addNameTag`). Tapping a found object replays steps 6–7 but nothing flies.
9. **Card book (📖):** a full-screen overlay like the StickerBook, with 11 cards in atomic-number order: H He C N O Na Al Cl Fe Cu Au.
   - Cards are 200x270, cream, with a border in the element's colour, an outlined atom ball (r=62) with its letter, the symbol at 70px and the name at 34px.
   - Rows of 6 and 5, spaced 235 apart across and 360 down.
   - A missing card is grey with "?". Tapping an owned card plays `elements.card.<el>`. ✕ closes the book.
10. **Nothing locks input.** A new tap cuts off the current line (`say` already stops the previous one) and replaces the window. Cards already in flight keep flying; they are independent scene objects, not children of the window.

### Files
**New files:**
- `src/scenes/ElementsScene.js`: scene key `'Elements'`. Holds the top bar, the house, the objects, the zoom window and card shelf, the guide, the hint and the hand. Copy Potions' `pointAt`/`pointAtEach`/`clearHand`, with a 👇 hand above the target.
- `src/elements/art.js`: `drawHouse(scene)` and `objectArt(scene, id, x, y, size)`. Each picture is drawn once into a texture `elements-<id>`, using the `texture()` pattern from `src/potions/art.js`.
  - No brand marks.
  - The pan is a black cast-iron skillet with a thick handle.
  - The ring is a plain gold band; the diamond is a separate gem on a cushion.
- `src/elements/zoom.js`:
  - `zoomAtom(scene, x, y, element, r)`: `makeAtom`, plus a 6px dark outline and the symbol letter (dark text, or white on the `LIGHT_FACE` elements).
  - `fillZoom(scene, container, view)`: builds a view's atoms, bonds and tweens inside the window container.
  - `clearZoom(container)`: kills those tweens and removes the children.

  It does not use `drawMolecule`, so the Builder art stays as it is.
- `src/elements/cards.js`: `makeCard(scene, element, x, y, scale)` and `openCardBook(scene, elements, ownsCard)`, modelled on `src/lab/StickerBook.js` (depth 5000, a dim interactive backdrop, the ✕ button, intro line `elements.book`).
- `src/data/elements.json`: the content (see Data and storage).

**Shared files: append only.**
- `src/main.js`: one import, and `ElementsScene` appended to the `scene:` array.
- `src/scenes/BootScene.js`: add `this.load.json('elements', 'src/data/elements.json');` after the potions line.
- `src/home/games.js`:
  - New imports: `makeAtom` from `../art/atoms.js`, and `elementFindCount` from `../systems/save.js`.
  - A new `elements` entry after `cycle`: color `0x1f6f8b`; icon of 3 `makeAtom` balls (gold, chlorine, helium) plus a 🔎; `start` calls `scene.scene.start('Elements', {})`; progress `{ label: n ? \`🔎 ${n} / ${total}\` : '', fraction: n / total }`.
- `src/data/rooms.json`: add `"elements"` at the end of the kitchen's `games` and of `suggestedOrder`. If Crystal Garden's `"crystal"` is also present, keep `crystal` before `elements`.
- `src/systems/save.js`:
  - In DEFAULTS, after `potionsFound`: `elementsFound: [], // Element Hunt: things found in the house`.
  - Add `hasElementFind(id)`, `elementFindCount()` and `addElementFind(id)` (returns true if new), copied from the potion trio.
- `src/layout.js` COLORS: add `helium 0x7fe0ef, sodium 0xa86ee8, aluminum 0xb3bcc8, chlorine 0x4cc95a, iron 0x8d5a3b, copper 0xe08a3c, gold 0xf5c518`. The existing four stay unchanged.
- `src/art/atoms.js`: replace the `carbon || nitrogen` face test with an exported `LIGHT_FACE` set: {carbon, nitrogen, iron}. Existing atoms look the same.
- `src/data/narration.json`: a new block after the `cycle.*` block, with a blank line before it. Then run `node tools/make-narration-script.mjs`.
- **Docs:**
  - STATUS.md: a status bullet, and the games-at-a-glance row `Element Hunt | elements | Kitchen | src/elements/`.
  - README: the milestone line, and a new iPad test step numbered after the last existing one.
  - PLAN.md: an "As built (M15)" line in §10.10, and move Element Hunt from the Lab to the Kitchen in **both** §10.1 (line 209) and §11.5 (line 446).
- **Release, last of all:** run `node tools/update-sw.mjs`, then set `APP_VERSION` to the next minor version above whatever is on the branch at that moment (today that is `'0.16.0 (elements)'`).

### Data and storage
`elements.json` holds two lists:
- `elements`: 11 entries `{ id, symbol, name }` in atomic-number order. Each `id` is a COLORS key: hydrogen, helium, carbon, nitrogen, oxygen, sodium, aluminum, chlorine, iron, copper, gold.
- `objects`: 10 entries `{ id, label, x, y, r, view, elements: [...] }`, in hint order:

| Object | Elements | View |
|---|---|---|
| balloon | helium | gas |
| pencil | carbon | layers |
| can | aluminum | packed |
| pan | iron | packed |
| ring | gold | packed |
| cable | copper | packed |
| salt | sodium, chlorine | salt |
| water | hydrogen, oxygen | water |
| air | nitrogen, oxygen | air |
| diamond | carbon | packed |

**Save:**
- The save stores found object ids in `elementsFound`.
- Cards are derived: a card is owned if any found object lists its element. There is no second list that could drift out of step.
- When an object is tapped, the scene works out `before = owned cards`, calls `addElementFind(id)`, then `after = owned cards`. The newly earned cards are `after − before`. All of the object's cards always show on the shelf.
- Old saves get `[]` from the DEFAULTS merge, and "reset progress" clears the list.
- The counter, the badge and the book all read the save when they draw. The counter refreshes right after `addElementFind`, not when a flight ends.

**Guide state:** `tipShown('elements')` / `markTipShown('elements')`.

**Narration:** 37 lines, all `"recorded": false`. The wording is a draft; keep the facts.
- `elements.intro`: "Everything is made of tiny building blocks called atoms. An element is one kind of atom. This window is a pretend zoom: it shows atoms much, much closer than any magnifying glass could. Let's hunt for elements! Tap the balloon."
- `elements.welcome`, `elements.free` ("…your card is in the card book. Now tap anything in the house!"), `elements.book`, `elements.allFound`, and `elements.zoom` (spoken on a tap of the empty window: "Tap something in the house to zoom in!").
- `elements.obj.*`:
  - balloon: "…filled with helium… it's lighter than air, so it floats up."
  - pencil: "The dark middle of a pencil is mostly carbon, called graphite. People call it lead, but there's no lead in it!"
  - can: "…mostly aluminum."
  - pan: "This heavy black pan is cast iron. It's mostly iron!"
  - ring: "This gold ring has gold in it. Gold is an element!"
  - cable: "Inside the cord's plastic cover is a copper wire. Electricity moves through copper easily. Cords and plugs are for grown-ups to handle." (The last sentence depends on question 2.)
  - salt: "…two elements joined together: sodium and chlorine." Never say "molecule".
  - water: "…hydrogen and oxygen joined together: two hydrogen atoms join one oxygen atom."
  - air: "Air is a mix! Most of it is nitrogen, in pairs of nitrogen atoms. Some is oxygen, in pairs of oxygen atoms. The pairs float around together, but nitrogen and oxygen aren't joined to each other."
  - diamond: "Fun fact: a diamond is carbon too, the same element as pencil graphite, with its atoms packed a different way."
- `elements.card.<11 ids>`: one short line each ("Sodium! It's in table salt.").
- `elements.hint.<10 ids>`: "Can you find the …?" For air: "Look at the open window. Air is all around!"

### Reuse
- `makeAtom` (`src/art/atoms.js`), wrapped by `zoomAtom`.
- `makeRoundButton` (`src/ui/button.js`); `addEmoji` / `addLabel` (`src/ui/emoji.js`); `burst` (`src/ui/effects.js`).
- `say`, `sfx`, `stopNarration` (`src/systems/audio.js`).
- From PotionsScene: the top bar, `discover()`'s card flight, `addNameTag`, the hand helpers, the shutdown hooks, and the `this.told === told` guard.
- The StickerBook overlay structure (`src/lab/StickerBook.js`).

### Guide and timing rules (one rule set)
- **Guide on** when `!tipShown('elements')`. The hand points at the balloon and is put back after the book closes.
- **The first find of any object completes the guide.** In the same tap handler, straight after `addElementFind`, call `markTipShown('elements')` and set `this.guide = false`, before any speech. Leaving the game, opening the book or interrupting the line can never leave a saved find with an unfinished guide.
- Tapping something other than the balloon first is fine: it counts as the first find.
- After that first line ends, play `elements.free` and pulse 📖. Skip both if `this.told !== told` (another tap came first), if the book is open, or if the scene is inactive. `say()` also resolves when a line is interrupted, so this guard is required.
- **Timers:** there are no delayed closes. Hint hand timers go in `this.handTimers` and are cleared by `clearHand()` on every tap, on book open, and on shutdown. Card flights are scene tweens on their own objects; shutdown destroys them with the scene.
- **💡:** points at the first unfound object in data order, or says `allFound`.

### Rules
- **§9 accuracy:**
  - Atoms are "tiny building blocks". Faces are fine, but no line says they want or feel anything.
  - An element is one kind of atom.
  - The pencil is graphite, not lead.
  - Salt is joined, never called a molecule, and is drawn as a lattice with no bond lines.
  - Water is joined, in the real H₂O shape.
  - Air is a mix: N₂ and O₂ pairs, never N–O, in a 4:1 ratio, the same as Air Builder.
  - "Mostly" is used for the can, the cast-iron pan and the pencil (alloys and clay binder). "Has gold in it" is used for the ring (gold jewellery is often an alloy).
  - The zoom is called pretend, and the line says no magnifying glass could show atoms.
  - Name the guardrails you checked in the log.
- **Safety:** nothing to try at home, and the salt is never tasted. The inside of the cord appears only in the zoom window; no cord is ever shown being cut or opened.
- **Accessibility:**
  - Every atom carries its letter and an outline. Bonds are dark and thick. The window background is not white, so the near-white hydrogen stands out.
  - Cards carry the letter and the name. Colour is never the only cue.
  - Tap radius is at least 105 (≥ MIN_TOUCH/2).
  - Text is dark on cream.
  - Every line is spoken, and there is no fail state.
- **§10:** a guided first find, an always-on hint, and cards to collect.
- **CLAUDE.md:** the standard new-game structure, content in JSON, no new libraries, and the release steps last.

### Build order
1. Add the data file, the BootScene load, the save trio, the COLORS entries and `LIGHT_FACE`. Check: the app still runs, and the Builder looks unchanged.
2. Add a bare scene (top bar, house outline, empty zoom window) and register it in main.js, games.js and rooms.json. Check: the button opens the game, and 🏠 goes back.
3. Draw the house and the 10 objects with their tap areas. Run the overlap check.
4. Build the zoom window with all 6 views (outlined, lettered atoms and dark bonds), plus the object lines.
5. Save finds. Add the card shelf, new-card flights, ✅ marks, name tags and the counter.
6. Add the card book.
7. Add the guide, the 💡 hint and `allFound`, following the timing rules above.
8. Narration script and docs. Then `update-sw.mjs` and the version bump. **Then** run `node tools/browser-check.mjs` and the manual checks below.

### Risks
- **Merge hotspots with 0004 Crystal Garden:**
  - These lines are shared: the `scene:` array in main.js, `suggestedOrder` and the room lists in rooms.json, BootScene's load list, the end of GAMES in games.js, the end of DEFAULTS and the functions in save.js, narration.json, STATUS.md and README lists, and PLAN.md §10.1 and §11.5.
  - **Keep both** every time, with `crystal` before `elements` in every list.
  - Regenerate `narration-script.md` after merging narration.json.
  - Whoever merges second renumbers their README step, reruns `update-sw.mjs`, bumps `APP_VERSION` again, and says so in the log.
- **Kitchen menu is full:** this is the Kitchen's 6th game, the menu's limit. A 7th game would need menu work.
- **Art time:** the art is code-drawn, so keep each object to simple flat shapes with one outline colour.
- **Missing colour:** an element id with no COLORS entry draws a black ball. Check that all 11 ids exist.
- **Window size:** the zoom window must fit 12 salt atoms at r ≈ 45 to 55. Check that the letters stay readable at iPad size.

### For the Tester
Run at 1180x820, by mouse and by touch emulation.
- **Kitchen:** 6 buttons. The new badge appears after the first find.
- **First visit:**
  - The hand points at the balloon. Tapping the can first instead still finishes the guide.
  - Open 📖 during the first line, close it, then leave and come back: the guide doesn't repeat, and the find is saved.
  - Leave right after the first find: there are no errors.
- **All 10 objects:**
  - The zoom window never covers the house.
  - Tap quickly from the cord to the window, and from the pan to the balloon. Each tap switches straight to the new object.
- **Views:**
  - Salt: an Na/Cl checkerboard with no lines.
  - Water: H₂O shapes with dark bonds.
  - Air: 4 N≡N and 1 O=O pairs, never N–O.
  - Every atom shows its letter. Check salt, water and air with a grayscale filter (DevTools › Rendering › emulate vision deficiency › achromatopsia).
- **Cards, in both orders:**
  - Pencil then diamond, and diamond then pencil: the carbon card shows both times but flies only once.
  - Water then air, and air then water: oxygen shows both times but flies only once.
  - The counter counts objects (10); the book counts elements (11).
- **Book:** H…Au order, ? for missing cards, owned cards speak. Reload: finds and cards survive. The parent corner reset clears them.
- **💡** points at the first unfound object.
- **Automated and offline:**
  - After the cache regeneration and version bump, `node tools/browser-check.mjs` passes and every other game opens. It runs at 1366x1024 and only opens the game, so the checks above are still needed.
  - Offline: load once, switch the browser to offline, reload. Element Hunt and the saved book still load.
- **For the owner on the installed iPad:** offline launch, device-voice narration of the new lines, and readability of the atom letters.

### Questions for the owner

- Room: the ticket puts Element Hunt in the Kitchen, but PLAN.md §10.1 and §11.5 list it in the Lab. In the Kitchen it is the 6th game, which fills that room's menu. Recommended: Kitchen, as the ticket says. Until you answer, the plan assumes the Kitchen and updates both PLAN.md lists to match.
- Safety line for the lamp cord: should the copper explanation end with "Cords and plugs are for grown-ups to handle"? Recommended: yes. Until you answer, the plan assumes yes.
- Cards: one card per element (11 cards; salt, water and air each show two, and the diamond shows the carbon card again) or one card per object (10 cards)? Recommended: per element, because it teaches "an element is one kind of atom". The counter still counts the 10 objects found. Until you answer, the plan assumes per element.

## Acceptance criteria
- [ ] New `elements` game in the Kitchen room, with a home-screen button, icon, and progress badge
- [ ] All ten objects can be found, each giving the correct card with a spoken explanation
- [ ] Cards are collected in a book that survives closing and reopening
- [ ] Guided first visit and 💡 hint button
- [ ] Every spoken line is in `narration.json`; `narration-script.md` regenerated
- [ ] Checked against PLAN.md §9; guardrails named in the log
- [ ] Works by touch at iPad size; STATUS.md and the README's iPad test steps updated
- [ ] `node tools/update-sw.mjs` run and `APP_VERSION` bumped
- [ ] App builds (or serves) and runs locally with no console errors, and existing features still work
- [ ] Follows the design rules in this repo's CLAUDE.md

## Log
<!-- Agents append entries here. Newest at the bottom. -->
- 2026-10-07 [claude] (opus): created from the starter ticket list
- 2026-12-06 [claude] (opus-5-5): design plan written by the Architect; waiting for the owner's OK
