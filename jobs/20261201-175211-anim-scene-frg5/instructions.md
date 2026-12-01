# Fix animated scene s025

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s025" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s025), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s024.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s025.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Seam from s024 is clean (same table, same ids, cut). The rows land on their words: the PMSBY add-on around 1–3 s while the voice says "दूसरी general insurance companies… मिलती-जुलती शर्तों पर", PMJJBY at about 7.7 s and its insurer at about 9.6 s. The stills in check-notes are the intended reading holds of a growing table. What a viewer would notice is the small Hindi and a cramped PMSBY row.

1. The added PMSBY insurer line "+ मिलती-जुलती शर्तों वाली दूसरी general insurers" renders at about 30 px and its last line touches the row divider. Set it to 36 px with line-height 1.3, and grow row 1 to about 300 tall (push the row-1/row-2 divider and row 2 down about 40 px) so it has at least 16 px of padding to the divider. Don't shrink the English lines above it.
2. The Hindi sublabel "बीमा कंपनी" under "Insurer" in the header row is about 24 px, under the kit's 32 px minimum. Make it 32 px (fill #fde9a6 on red) and grow the header row to about 90 tall so it doesn't touch the header's bottom edge.
3. The table fills only y 220–780, leaving y 780–1000 empty for the whole scene (the trap line only comes in s026). Make each body row about 40 px taller, so the table ends near y 860 and still leaves the trap slot at y 880–960 free. Raise body text from about 40 px to 44 px.
4. The insurance-company icon in the PMSBY insurer cell sits tight against the text column. Move it 20 px right, or drop its scale to 0.4, so the two-line add-on never runs under it.

The scene lasts 13.38 s: every time in it is between 0 and 13.38.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s025.html`: one `<section class="vs-scene" id="s025" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
