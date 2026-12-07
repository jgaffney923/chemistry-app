---
id: 0004
title: "New game: Crystal Garden"
status: todo        # todo | in-progress | blocked | review | done
priority: 3         # 1 = high, 2 = normal, 3 = low
depends_on: []      # e.g. [0001, 0002]
agent: any          # claude | copilot | any
plan: done          # the Architect writes a design plan before anyone builds
---

## Goal
A new game in the **Lab** room where kids dissolve salt or sugar, hang a string, and watch crystals grow. They learn that dissolved things come back out as crystals when the water leaves, and that crystals have regular shapes.

## Context
- Design: PLAN.md 10.7. Follow §10 "Principles for every new module".
- What kids do: dissolve lots of salt or sugar in warm water, hang a string, and check back. Crystals grow a little each time the app is opened, or straight away with a fast-forward sun button. The magnifier shows their shapes: salt makes little cubes, sugar makes chunky rock-candy crystals, and frost on a window makes snowflakes that always have six sides.
- **Never punishing (PLAN.md §2):** crystals only ever grow. Kids never have to wait, because the sun button always works. A changed device clock must never shrink or reset anything.
- Save the growth and last-visit time through `src/systems/save.js`.
- **Accuracy (PLAN.md §9):** dissolving is not disappearing; the salt or sugar is still in the water until the water leaves. Warm water comes from warm tap water or a hot plate in the game, never a flame, and nothing reads as "try this at home".
- Reuse the toolkit: Lab dissolving, the magnifier (`src/lab/Magnifier.js`), the particle grid.
- New-game file pattern: see "New games follow the existing structure" in CLAUDE.md. Suggested id `crystal`.
- **Parallel test:** this ticket and 0003 Water Cycle will run at the same time in separate worktrees. Add only new files plus the normal registration lines. Don't reorganize shared files (`main.js`, `BootScene.js`, `games.js`, `rooms.json`, `save.js`, `narration.json`), so the merge stays simple.

## Design plan

_Written by the Architect (claude-opus-5-5) on 2026-12-06. The owner approves it by merging; builders follow it._

Crystal Garden is a new game in the Lab room. Kids mix three scoops of salt or sugar into warm water on the hot plate, hang a string in it, and the jar goes to a sunny windowsill. A big sun button runs a whole day and night: the sunny day dries a little water from the jars so the crystals grow, and the cold night grows frost on the window glass. No one ever has to wait, and opening the app again later also grows everything one step. Nothing ever shrinks. The magnifying glass shows salt's little cubes, sugar's chunky crystals and frost's six-sided ice, each with a pretend up-close view of how the tiny pieces line up, and earns one of 3 stickers. The design reuses the Kitchen Lab's beaker, magnifier and hot plate, and the Heat Slider's particle grid. It builds on the Water Cycle code that is already merged. It adds new files plus the usual one-line registrations, which Element Hunt will also touch, so the plan names those spots and how to merge them.

### What the user sees
Game units are 2048x1536 (the iPad shows all of it at about 0.58 CSS px per unit). `MIN_TOUCH` = 200 units, and every target is at least that size.
1. **Top bar (y 130):** 🏠 x 130, 💡 x 350, 📖 x 570 (each `makeRoundButton` r 90, as in PotionsScene). Title "Crystals" (`addLabel` size 96) at x 1100. Counter `💎 n / 3` at the top right.
2. **Window (left):**
   - Glass x 140–1260, y 260–900, with 2x2 bars. Outside: sky 0x9fd4f5 and a snowy ground strip, drawn outside the glass.
   - **Frost zone:** the top of the glass, y 280–540 (above the jars).
   - Sill (0x8d6e4a) x 100–1300, y 900–960. Jar spots: salt x 430, sugar x 970, each with a name tag ("Salt" / "Sugar") on the sill.
   - Each jar uses the Lab beaker art at scale 0.6, centre y about 714.
   - A spot without a growing jar shows a faint (alpha 0.35) jar outline holding its box picture. Tapping the outline gives the start hint.
3. **Counter (bottom left), y 1250:** salt box x 260, sugar box x 520 (`addItemArt` ids `salt`/`sugar`), and the pencil with string x 780, each in a cream circle r 110. Name tags at y 1380. The magnifier's home is at (1080, 1250).
4. **Mixing spot (right):**
   - The hot plate (`hotPlateTexture`, never a flame) at (1640, 1400). A `Beaker` stands on it at (1640, 1000), scale 1, whenever any kind is `none` or `mixing`.
   - The beaker shows the mixing kind's dissolved state, or clean water.
   - Three scoop marks (circles r 28 at x 1580/1640/1700, y 660) are outlined when empty and filled when full, so they don't rely on colour.
   - When both jars are growing, the hot plate stays empty.
5. **Sun button:** `makeRoundButton` r 120 at (1640, 420), navy 0x31508a, content `sunArt(scene)` from `src/cycle/art.js`.
6. **Mixing rules** (from the saved phase; `busy` = a scoop or slide is running):
   - **Box tapped, or dropped on the beaker:**
     - Its kind is growing: the box wiggles, `crystal.alreadyGrowing`, and the hand points at its jar.
     - The other kind is mixing: the box bounces home, `crystal.oneKind`, and the hand points at that box (or at the string if that kind has 3 scoops).
     - Its kind already has 3 scoops: the box bounces, `crystal.full`, and the hand points at the string.
     - `busy`: the box wiggles.
     - Otherwise a scoop goes in. Save `scoops + 1` (phase `mixing`) first, then `beaker.addIngredient(kind)`. At 1200 ms (salt grains land by 1125 ms) `beaker.stir()` runs and `crystal.dissolve.<kind>` plays (first scoop) or `crystal.more`, as the grains fade. `busy` clears at 3000 ms (the grain fade ends about 1710 ms after the stir). Scoops are capped at 3.
   - **String tapped or dropped:**
     - No kind is mixing: it bounces, with `crystal.hint.start` pointing at an unstarted box (or `crystal.bothGrowing`).
     - Fewer than 3 scoops: it bounces, `crystal.needScoops`, and the hand points at that box.
     - 3 scoops and not `busy`: save the kind as `growing`, stage 0. Pencil and string settle on the rim, `crystal.stringIn`, the lens goes home if it was over the beaker, and the beaker slides and shrinks to its sill spot (1200 ms, `busy`). Its `CrystalJar` already exists there hidden. When the slide ends, the jar is shown at its *saved* stage and the stand-in is destroyed. A new `Beaker` fades in on the hot plate if a kind is still `none`.
   - **Both growing:** the boxes and string are dimmed to alpha 0.5, and taps say `crystal.bothGrowing`.
   - A growing jar never goes back to mixing.
   - **Returning to a half-mixed jar:** the beaker is restored with `beaker.state[kind] = 'dissolved'` and the scoop marks, even if the other jar is growing.
7. **Sun cycle (always works, about 2800 ms):**
   - At the tap: `fastForward` runs, the result is saved, and the before and after stages are kept as a snapshot.
   - Day (0–1200): ☀️ arcs over the window, and purple gas dots (0xc3a2ff, as in Unmix `evaporate`) rise from the growing jars. At 900 ms each jar calls `setStage(after)`: the water drops a step and the crystals pop in.
   - Dusk (1200–1600): the sky tweens to 0x1d2a5a, and 🌙 and stars appear.
   - Night (1600–2400): at 2000 ms the frost calls `setStage(after)`: feathery white lines creep in from the top glass edges, and six-armed frost crystals grow in place on the glass. No falling snow.
   - Morning (2400–2800).
   - Line: `crystal.sun.first` the first time, `crystal.sun` after that, or `crystal.allGrown` when nothing grew.
   - Lock: a second tap only wiggles the sun, and a timer clears the lock at 2900 ms.
   - `setStage(n)` means "show stage n": it never lowers anything, and calling it again does nothing. A jar revealed mid-cycle shows its saved stage and can't grow twice.
   - The sun does not change `lastGrowAt`.
8. **Growth looks (stages 0–5):**
   - Jar water height = full × (1 − 0.1 × stage).
   - Crystals sit at fixed spots on the string and the jar bottom (`CRYSTAL_SPOTS`, no randomness). Stage s shows spots 0..2s−1 at sizes [0, 34, 44, 54, 62, 70][s].
   - Salt: cubes (3 shaded faces). Sugar: chunky slanted prisms with angled ends. Both white with a 6-unit 0x2b2350 outline.
   - Frost: feathers plus 2 more six-armed crystals per stage, in the frost zone only (`FLAKE_SPOTS`).
9. **Magnifier (`CrystalLens`):** it stays where it is dropped, as in the Lab. Dropped over nothing, it goes home. Each target and what the lens shows:
   - **Beaker:** the real `beaker.lensView()` result (`water`, `grains` or `dissolved`) with the matching line `lab.magnify.water`, `crystal.look.grains` ("Those grains are dissolving right now. Watch!", never "stir") or `lab.magnify.dissolved`.
   - **Jar at stage 0:** `dissolved` and `lab.magnify.dissolved`.
   - **Jar at stage ≥ 1:**
     - The lens shows crystals in the lower half and dissolved dots in the water above them, because the rest is still dissolved.
     - Dropping the lens there gives the sticker if it is new: a burst, then the sticker flies to 📖 (as in Potions `discover`).
     - Line `crystal.disc.<kind>`.
     - The up-close circle opens.
   - **Frost zone at frost stage ≥ 1:** six-sided ice plates and six-armed crystals on dark glass, then the sticker and `crystal.disc.frost`.
   - **The up-close circle** (r 170, depth 2500, at the target's x, y 430):
     - Shows the pattern.
     - Stays open while the lens rests on that target, so it doesn't depend on sound.
     - Closes when the lens is picked up or the circle is tapped.
     - Reopens on every look.
     - Tapping it once plays `crystal.pattern.<kind>`, which says the dots are a pretend close-up.
   - After any growth, call `lens.refresh()` to rebuild the view if it rests on a target.
10. **Taps:** a jar says `crystal.tap.jar` (or `crystal.tap.full` at stage 5), the window says `crystal.tap.window`, and the magnifier says `lab.magnifier`.
11. **App open:** growth is applied before drawing, then the scene draws at the new stage, with a grow pop and `crystal.grew` if anything grew. Otherwise `crystal.intro` (first visit) or `crystal.welcome`.
12. **Guide** (while `tipShown('crystal')` is false):
    - The step and the 👇/👈 hand come from the saved state each time, so the guide picks up where the kid left off:
      - no jar started → the first `none` box;
      - mixing with fewer than 3 scoops → that box;
      - mixing with 3 → the string;
      - growing at stage 0 → the sun (`crystal.guide.sun`);
      - growing at stage ≥ 1 without its sticker → the magnifier, then that jar (`crystal.guide.look`).
    - It re-checks after each action's line ends, with the stale-line check from Potions `afterLine`.
    - It ends **only** when a salt or sugar sticker is earned: `markTipShown('crystal')`, then `crystal.free`. Frost can be found during the guide, but it doesn't end the guide.
    - The hand code is copied from PotionsScene `pointAt`, `pointAtEach` and `clearHand`.
13. **💡 hint, first match wins:**
    1. Mixing: `crystal.hint.scoop` (box) or `crystal.hint.string`.
    2. A jar at stage ≥ 1 without its sticker: `crystal.hint.look` (magnifier, then jar).
    3. Frost at stage ≥ 1 without its sticker: `crystal.hint.frost` (magnifier, then the frost zone at (700, 400)).
    4. An unstarted kind: `crystal.hint.start`.
    5. Anything below max: `crystal.hint.sun`.
    6. Otherwise: `crystal.allFound`.
14. **📖:** `openStickerBook` with the 3 stickers. Every action above does nothing while the book is open (`this.book?.active`).

### Files
New:
- `src/scenes/CrystalScene.js`: scene key `Crystal`. Builds the layout and runs mixing, the sun cycle, the guide, hints and stickers. It calls `pattern.step()` in `update`. On `shutdown` it runs `stopNarration` and `clearHand`, and removes its `visibilitychange` listener.
- `src/crystal/garden.js`: the pure rules for saving, cleaning the save, growth and progress (see Data and storage).
- `src/crystal/visits.js`: what counts as an app open.
  - On import, `openPending = true`.
  - A `document` `visibilitychange` listener sets it true when the page becomes visible again.
  - Exports `takeAppOpen()`, which returns the flag and clears it.
  - It is imported by games.js, so the import happens at app load.
- `src/crystal/art.js`:
  - `prepareCrystalArt(scene)`: textures `item-saltCrystal`, `item-sugarCrystal` and `item-snowflake`, in the items.js drawing style.
  - `drawWindow(scene)` and `frostArt(stage)`.
  - `lensCrystals(scene, container, kind)`.
  - `CRYSTAL_SPOTS` and `FLAKE_SPOTS`.
- `src/crystal/CrystalJar.js`: a Container with `beakerTexture` at 0.6, a water rectangle, pencil and string, and crystals. It has `setStage(n, animate)` and `contains(x, y)`.
- `src/crystal/CrystalLens.js`: `extends Magnifier`, built with `super(scene, x, y, null, handlers)` plus a `findView(x, y)` callback from the scene.
  - Overrides `look()`: no `this.beaker` access; it asks `findView` for `{ target, type }` and updates the view only when the type changes.
  - Overrides `build(type)` for `saltCrystals`, `sugarCrystals` and `frost`, and calls `super.build` for `water`, `grains` and `dissolved`.
  - Adds `refresh()`.
- `src/crystal/pattern.js`: `class CrystalPattern extends ParticleView`.
  - Reuses its particle list, the solid-state `jiggle` (temp 0, so a tiny wiggle) and `step`.
  - After `super(...)`, sets each part's `hx`/`hy` for the kind, then calls `setMaterial(color)` to snap the dots into place:
    - salt: a 6x6 checkerboard, alternate dots larger (r 18) and smaller (r 12), two colours;
    - sugar: identical dots in slanted rows (each row shifted 22);
    - frost: honeycomb rings.
  - Overrides only `draw()`, for the two sizes and colours.
  - `src/heat/ParticleView.js` is not changed, so Heat Slider is unaffected. Water Cycle doesn't use it.
- `src/data/crystal.json`:
  - `maxStage` 5, `scoopsNeeded` 3, `growGapMinutes` 60.
  - `kinds` salt and sugar (label, box icon).
  - `stickers` `salt`/`saltCrystal`, `sugar`/`sugarCrystal`, `frost`/`snowflake`.
  - `items` with emoji fallbacks 🧂 🍬 ❄️.

Shared files, additions only:
- `src/main.js`: an import line, and `CrystalScene` at the end of the scene array.
- `src/scenes/BootScene.js`: `this.load.json('crystal', 'src/data/crystal.json');` after `potions`.
- `src/home/games.js`: one import from `../crystal/garden.js` and `../crystal/art.js`, plus a `crystal` entry after `cycle`.
  - `color` 0xf2b01e.
  - `icon`: `prepareCrystalArt`, then three `addItemArt` pictures.
  - `start`: `scene.scene.start('Crystal', {})`.
  - `progress`: `crystalProgress(scene.cache.json.get('crystal'))`.
  - Also `import '../crystal/visits.js';`.
- `src/data/rooms.json`: `"crystal"` at the end of the Lab `games` list and of `suggestedOrder`.
- `src/systems/save.js`: `crystal: null,` in `DEFAULTS`, and `getCrystalSave()` (returns a `structuredClone`) and `setCrystalSave(v)` (stores and calls `persist()`) at the end of the file. `resetProgress` already clears it.
- `src/data/narration.json`: a `crystal.*` block, then `node tools/make-narration-script.mjs`.
- STATUS.md (bullet plus "Games at a glance" row), README iPad step "Crystal Garden check", PLAN.md §10.7 "As built", `src/version.js` `0.16.0 (crystal)`, `sw.js` via `node tools/update-sw.mjs`.
- `src/lab/*` and `src/heat/ParticleView.js` are imported only, never edited.

### Data and storage
The save key `crystal` in `chemistry-save-v1`:
`{ jars: { salt: { phase, scoops, stage }, sugar: {…} }, frost: { stage }, lastGrowAt: ms|null, found: [] }`.
`null` (all existing saves) means a fresh garden.

`garden.js` exports:
- **`normalizeGarden(raw, cfg)`:** the one cleaner, used by both the scene and the home badge. It keeps every valid value.
  - If the root is not a plain object, start a fresh garden.
  - A missing or non-object jar or frost record gets defaults.
  - `scoops` and `stage`: if a finite number, round down and clamp to 0..3 and 0..max; otherwise 0.
  - Reconcile phase with the numbers:
    - stage ≥ 1, or phase `growing` → `growing` with scoops 3;
    - scoops ≥ 1 → `mixing`;
    - otherwise → `none`.
  - If both jars come out `mixing`, keep the one with more scoops (salt on a tie) and set the other to `none`.
  - `lastGrowAt`: a finite number > 0, otherwise null.
  - `found`: if an array, keep only known ids, without duplicates; otherwise [].
- **`loadGarden(cfg)`** and **`saveGarden(g)`.**
- **`growOnOpen(g, now, cfg)`** returns `{ garden, grew }`:
  - `gap = growGapMinutes * 60000`.
  - If `lastGrowAt` is null, or `now < lastGrowAt` (clock moved back): set `lastGrowAt = now` and grow nothing.
  - Else if `now − lastGrowAt ≥ gap`: +1 to every growing jar and to the frost (capped at max), and set `lastGrowAt = now`.
  - At most +1 per open, however far the clock jumps forward.
- **`fastForward(g, cfg)`:** +1 to growing jars and frost below max. `lastGrowAt` is left alone.
- **`addCrystalSticker(g, id)`** returns true if new; `hasCrystalSticker(g, id)`.
- **`crystalProgress(cfg)`:** label `💎 n / 3` (empty when 0); fraction = (stickers + gardens at max) / 6.

No function ever lowers a stage.

**When growth runs:** in `create`, the scene calls `takeAppOpen()`. While the scene is on screen, its own `visibilitychange` listener (added after the one in visits.js) calls `takeAppOpen()` when the page becomes visible. Either way, if it returns true, the scene runs `growOnOpen`. Entering the room again without reopening the app doesn't grow anything.

**Save before animating:** every scoop, string, sun tap, sticker and `growOnOpen` result is saved before its animation, including a clock correction that grows nothing. Leaving at any moment loses nothing.

### Reuse
- `Beaker` (`addIngredient`, `stir`, `lensView`, `state`), `Magnifier` (subclassed), `hotPlateTexture` and `beakerTexture` (`src/lab/`).
- `ParticleView` (`src/heat/ParticleView.js`, subclassed).
- `openStickerBook` (`hasSticker`, `narrationPrefix: 'crystal.disc'`, `intro: 'crystal.stickers'`).
- `makeDraggable` and `returnTo`; `makeRoundButton`, `addEmoji`, `addLabel`, `burst`.
- `say`, `sfx`, `stopNarration`; `tipShown` and `markTipShown`.
- `sunArt` (`src/cycle/art.js`, already on main from Water Cycle); `addItemArt`.
- The hand, wiggle and sticker-fly code follows PotionsScene.

### Rules
- **§9 accuracy:**
  - **Dissolving:** the water stays clear, the lens shows dissolved bits, and dissolved bits still show in the water left in a growing jar.
  - **Evaporation:** water leaves as an invisible gas (dots, as in Unmix), and the salt or sugar comes back out as crystals.
  - **Shapes:** salt cubes; sugar as slanted prisms (the sugar *box* shows pressed sugar cubes); six-sided ice.
  - **Frost** forms right on the cold glass at night. It's not falling snow, it's not made from dissolved stuff, and it never grows in sunshine.
  - **Six sides:** lines say "Ice crystals grow in six-sided shapes, so frost and snowflakes often have six arms." Never "always".
  - **Pattern lines** say the dots are a pretend close-up, far too small to see.
  - **Salt** is "two kinds of tiny pieces joined together", never "a molecule". Nothing is alive or "wants" anything.
  - **Warm water:** no claim that it helps salt dissolve.
  - **Safety:** no "try this at home", no real-life amounts, heat only from the hot plate.
- **Never punishing:** stages only go up, the sun always works, a clock change never shrinks or resets anything, and wrong drops bounce back with a spoken pointer.
- **§10:** guided first visit, 💡, 3 stickers plus growth on the home badge, each line at the moment of change, content in JSON.
- **Accessibility:**
  - Targets ≥ 200 units, labels at size 44 or more.
  - Salt and sugar are told apart by shape, tag and position; salt's two kinds of dots differ in size; scoop marks are filled or empty.
  - The 0x2b2350 crystal outline is measured on the sky 0x9fd4f5 and on the night sky (white crystal 0xffffff on 0x1d2a5a), both above 7:1.
- **Release:** STATUS and README, `update-sw`, `APP_VERSION` last. New lines use device speech; list them in the log.

### Build order
1. `crystal.json`, save.js fields, `garden.js`, `visits.js`, `art.js` (at least `prepareCrystalArt`) and a CrystalScene with the top bar. Then the registrations and icon. Check: the Lab shows 5 games (3+2), the game opens from its real button and goes home, and `browser-check` passes.
2. Window, sill, `CrystalJar`, frost. Render saved state; seed the `crystal` field of `chemistry-save-v1` in devtools and reload.
3. Mixing rules (every case in "What the user sees" 6) and the slide.
4. Sun cycle with its snapshot and lock; `growOnOpen` on create and on resume.
5. `CrystalLens`, `CrystalPattern`, stickers, counter, book.
6. Guide, hints, taps, narration lines, `make-narration-script`.
7. Docs, `update-sw`, version, full checks.

### Risks
- **Merge hotspots with 0005 Element Hunt** (keep both in each): the `main.js` scene array; the `BootScene` load list; `games.js` imports and the end of GAMES; `rooms.json` `suggestedOrder`; save.js DEFAULTS and the end of the file; `narration.json`; STATUS; README step numbers (renumber). After the second merge, rerun `make-narration-script` and `update-sw` on the combined tree, so `CACHE_VERSION` ends up above the deployed one, and bump `APP_VERSION`.
- **Magnifier coupling:** the base `look()` reads `this.beaker`. CrystalLens must override `look()` completely. The beaker stays at scale 1 (`lensView` ignores scale).
- **Timing:** the scoop timing (1200/3000 ms) depends on the Beaker's grain counts. If the stir runs before the grains land, raise the lock rather than editing Beaker.
- Clean up the day/night tweens, timers and the visibility listener on `shutdown`.

### For the Tester
Test at 1180x820 with touch emulation, entering through the Lab room button. `browser-check.mjs` (1366x1024, direct start) is an extra check, not a replacement.
- **Fresh save:** salt ×3 → string → sun → magnifier → jar sticker → `crystal.free`. Tapping the sun first and finding frost doesn't end the guide. Leave halfway through mixing and come back: the guide resumes at the right step and the beaker is back with its scoops.
- **Mixing:** a 4th scoop is refused. A growing kind's box is refused, as is the other kind's box while one is mixing. The string is refused before 3 scoops. Rapid taps during a scoop only wiggle. The lens over the beaker says water, grains, then dissolved, with matching lines.
- **Sun:** one step per tap, up to 5. Tap the sun right after the string: the jar arrives at its saved stage, and no garden grows twice. Rapid taps during the cycle do nothing. No snow falls during the night; the frost appears on the glass.
- **Shapes:** cubes, slanted prisms and six-armed ice, in the jar and the window and in the lens. Grown jars still show dissolved dots in the water. With sound muted, the up-close circle stays open until the lens moves or the circle is tapped.
- **Opening:** seed `lastGrowAt`:
  - an hour ago, then reload → +1 and `crystal.grew`;
  - in the future → no change, then +1 on an open an hour later;
  - a year ago → still +1.
  - Leave the room and come back at once → no growth.
  - Hide and show the tab after the gap, with the scene open → +1.
- **Corrupt saves:** a string, missing jars, scoops 9, stage −2, NaN, duplicate or unknown stickers. No crash, and valid parts are kept.
- **Persistence and home:** stickers, stages and scoops survive closing. The badge shows `💎 n / 3`, the parent-corner reset clears the garden, the other games open, and there are no console errors.

### Questions for the owner

- How often should crystals grow between visits? The ticket says 'a little each time the app is opened'. The plan grows every jar and the frost one step each time the app is opened or brought back to the screen, but only if at least 1 hour has passed since the last growth, and never more than one step per opening. Without the 1-hour gap, a child could open and close the app over and over to grow everything. The sun button still grows them straight away. Until you answer, the plan assumes 1 hour.
- The sun button plays a whole day and night: the sunny day dries the jars, and the cold night grows frost on the window, which shows a snowy winter outside. This is because sunshine melts frost rather than growing it. Is that OK? Until you answer, the plan assumes yes.
- The ticket says snowflakes 'always' have six sides. Ice crystals are six-sided, but rare odd snowflakes exist, so the spoken lines say frost and snowflakes 'often have six arms'. Is that OK? Until you answer, the plan assumes yes.

## Acceptance criteria
- [ ] New `crystal` game in the Lab room, with a home-screen button, icon, and progress badge
- [ ] Salt, sugar, and frost each grow their correct shape, seen through the magnifier
- [ ] Growth carries over between visits, never goes backwards, and the sun button makes it work without waiting
- [ ] Guided first visit, 💡 hint button, and something to collect that survives closing and reopening
- [ ] Every spoken line is in `narration.json`; `narration-script.md` regenerated
- [ ] Checked against PLAN.md §9; guardrails named in the log
- [ ] Works by touch (drag and tap) at iPad size; STATUS.md and the README's iPad test steps updated
- [ ] `node tools/update-sw.mjs` run and `APP_VERSION` bumped
- [ ] App builds (or serves) and runs locally with no console errors, and existing features still work
- [ ] Follows the design rules in this repo's CLAUDE.md

## Log
<!-- Agents append entries here. Newest at the bottom. -->
- 2026-10-07 [claude] (opus): created from the starter ticket list
- 2026-12-06 [claude] (opus-5-5): design plan written by the Architect; waiting for the owner's OK
