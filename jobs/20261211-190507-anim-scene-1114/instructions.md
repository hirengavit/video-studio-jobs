# Fix animated scene s137

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s137" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s137), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s136.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s137.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is right: SBCO arrives on its word, and HO Summary, SO Summary, SODA and BODA each pop on their spoken word. The trouble is size. The point of this scene is the four records going to SBCO, but on a 1920×1080 frame the chips are drawn at about 24–26 px text in a thin strip squeezed between the सार panel and the card's bottom edge. The old doc-card header is still the biggest thing on screen.

1. Make the four record chips readable: chip text Inter bold 38 px, chip height 70 px, rx 12, padding 24 px each side, gap 20 px. Lay the row (4 chips + arrow + SBCO box) across x 100–1800. Make the SBCO box 220×76 with 40 px white bold text and the arrow 120 px long with a 4 px stroke.
2. Make room for that row: shrink the doc header ("SB Order 09/2026 / dated 24 July 2026, Annexure I") to 44 px / 30 px and pull the सार panel up by about 40 px. Put the chip row at y ≈ 800–870, inside the card, at least 30 px clear of the card's bottom border.
3. Move the line "चार records → SBCO" out of the सार panel (it now sits on the panel's label row and reads as part of the gist). Put it on its own line directly above the chip row, left-aligned at x 100, in Noto Sans Devanagari 600 at 44 px, ink colour. Keep its fade at 0.0.
4. Keep the pops as they are (3.44 / 5.04 / 6.64 / 7.98). After BODA, hold still to the end of the scene with no extra motion.

The scene lasts 9.24 s: every time in it is between 0 and 9.24.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s137.html`: one `<section class="vs-scene" id="s137" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
