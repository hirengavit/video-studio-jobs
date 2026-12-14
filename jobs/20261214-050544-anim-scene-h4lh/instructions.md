# Fix animated scene s121

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s121" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s121), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s120.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s121.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
Seam from s120 is clean (same cards, chip 1 carries over) and the amounts land on their spoken words (₹5,000 at 2.4 s, ₹2,000 at 5.74 s). The problem is the bottom strip, which carries the scene's point.
1. The "सिर्फ ₹3,000 net" strip touches the cards' bottom edge and the "कभी net नहीं" tag (strip top ≈ card bottom at y ~900). Move the strip down so its centre is at y 985 (a gap of at least 40 px under the cards) and widen it to x 560–1360.
2. The struck text is pale slate on a pale strip and about 36 px tall, so it doesn't read on a phone. Set the strip text to 54 px in ink #2b2622 while it is shown, then `strike` it in the slate/wrong colour #4b4f58. Keep the strike at 10.22 s.
3. "दो गलतियाँ छिपीं" (12.5 s) is small and grey. Make it 52 px, bold, in the heading colour #9e1b1b. Put it to the right of the strip, outside it, with a gap of at least 30 px so it never touches the struck text.
4. The kit allows one annotation per screen: drop the extra slate cross "X" after the struck text, because the strike already says "wrong".

The scene lasts 14.27 s: every time in it is between 0 and 14.27.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s121.html`: one `<section class="vs-scene" id="s121" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
