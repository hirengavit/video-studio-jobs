# Fix animated scene s169

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s169" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s169), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s168.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s169.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The scene's point is "CPRC Chennai, centrally". But the CPRC box is the smallest thing on screen. It is wedged into the gap between the two rows and sits on top of the "RSAO HR to CBS Payments" chip's top edge and the right entry card's bottom edge. Its subline "centrally हिसाब" is about 28 px, which is under the kit's 32 px minimum for Hindi. The seam from s168 and the timing of the source line and green pill are fine. The long still stretches are the planned reading holds.
1. Make room for the box instead of overlapping: narrow the two chips "POSB credits" and "RSAO HR to CBS Payments" to about 520 px wide each, and move them to the left (x ≈ 150–670) and right (x ≈ 1250–1770) of the same row. Put the "CPRC Chennai" box between them (x ≈ 760–1160, y ≈ 700–880) so it touches no other card.
2. Make the box text bigger: "CPRC Chennai" in white bold at 52 px, and "centrally हिसाब" in Noto Sans Devanagari at 40 px with 1.3 line height, both centred inside the box group.
3. Redraw the two arrows as short horizontal lines from the inner edge of each chip into the side of the box (`draw` 0.4 at 0.0, as planned), so nothing crosses the entry cards.
4. Keep "SB Order 10/2026" at bottom left, but use 44 px supporting grey (#6f6a63) so it reads on a phone.

The scene lasts 12.10 s: every time in it is between 0 and 12.10.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s169.html`: one `<section class="vs-scene" id="s169" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
