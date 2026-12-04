# Fix animated scene s062

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s062" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s062), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s061.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s062.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The first frame matches s061. The arrow and card 2 (envelope, "Article / डाक वस्तु") come in on "article", and the pill "→ लेने वाले के हाथ में" on "लेने". The cut to #ink, the signature slip and pen, "Insured articles / बीमाकृत वस्तुएँ", and the chips "स्याही से" and "या ball pen से" land close to their words. The stills at 5.74–7.99 s and 8.24–9.48 s are reading holds, which is fine. The problem is the screen-notes keyword "Receipt first, then article": it is on screen for only about 2 s before the cut to #ink, and the red "Postman की ज़िम्मेदारी" pill for about 1.2 s. The kit asks for at least 3 s.

Fixes:
1. Bring the bottom band "Receipt first, then article" in sooner: reveal it from the left at 2.0 s (just after "लेने वाले के हाथ में" ends, before "ये") instead of 3.56 s, so it holds about 3.6 s before the cut at 5.66 s.
2. Pop the red pill "Postman की ज़िम्मेदारी" at 3.6 s (on "ज़िम्मेदारी") instead of 4.44 s, so it holds about 2 s and lands on the word it says.
3. #ink: the right column is light next to the large slip panel. Set the chips "स्याही से" and "या ball pen से" to 56 px (from about 48) with taller pills (about 96 px), and move the chip row down to about y 640. Then the heading and chips fill x 900–1780 and line up with the centre of the slip panel. Keep the layout still after the chips land.

The scene lasts 11.03 s: every time in it is between 0 and 11.03.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s062.html`: one `<section class="vs-scene" id="s062" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
