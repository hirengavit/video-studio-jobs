# Fix animated scene s330

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s330" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s330), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s329.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s330.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The two `invoice-sheet`s are tiny (about 230 px wide at scale 0.8) and the whole left group sits high. Scale both sheets to 1.25 and place them at x 160 and x 560, with their tops at y 340, so the group fills the left half down to about y 800.
2. The sheet titles "Counter TDS" and "agent-commission TDS" are about 36 px. Raise them to 48 px (keep the red "TDS" line) and keep each one inside its sheet's group, so it moves with its sheet.
3. "office accounting के लिए" is a small grey line far below the sheets, detached from both the sheets and the arrow. Make it 46 px ink-coloured, put it directly under the return arrow (centre about x 1000, y 760) and keep the fade at 3.56 s.
4. Enlarge the return arrow (↺) to about 260 px across, centred at x 1000, y 560, with "अपने-आप उलट" at 48 px under it at y 680. Keep the draw at 4.96 s and the label at 5.74 s.
5. The right card (x 1180–1780, y 360–700) mostly holds empty space under "से adjust". Centre it on y 560, size it to x 1180–1800, y 420–700, and set "से adjust" to 48 px.

The scene lasts 12.40 s: every time in it is between 0 and 12.40.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s330.html`: one `<section class="vs-scene" id="s330" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
