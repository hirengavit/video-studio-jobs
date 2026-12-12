# Fix animated scene s081

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s081" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s081), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s080.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s081.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The voice opens on "क्रम से sign करते हैं" (0.0–1.4), but only signature 1 is ever drawn: the 0.2 s frame shows "1" plus a squiggle in the Mail Guard row, and the check finds nothing moving from 0.25 s to the 1.98 s cut. The Sorting Assistant and Van Attendant rows stay empty, so "in order" never comes across. After the cut the chips land on their words (3.80 / 5.48 / 6.66) and the handbag pops on "handbag" (10.2). That part is right.

Fixes:
1. Shot `#daily`, opening: draw all three signatures in order, as the storyboard plans. Signature 1 `draw` at 0.00 (0.35 s), signature 2 in the Sorting Assistant row at 0.45 s, signature 3 in the Van Attendant row at 0.90 s, each with its red number "2" and "3" `fade` beside it on the same beat. Hold all three until the 2.10 cut.
2. Chips: the "Mail Guard" chip is filled white while the other two use the envelope surface #f3ead6. That reads as a highlight with no meaning. Give all three chips the same #f3ead6 fill and #ead9a8 border, here and as they carry into s082.
3. Handbag (10.2 pop): it is drawn at about 180 px wide in the empty left half. Keep the `handbag-bedding-roll` piece at the planned scale 1.4 (handbag part about 300 px wide, base y 820), so the bag fills its side of the frame before the roll joins it in s082.

The scene lasts 11.70 s: every time in it is between 0 and 11.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s081.html`: one `<section class="vs-scene" id="s081" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
