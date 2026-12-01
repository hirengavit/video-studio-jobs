# Fix animated scene s196

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s196" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s196), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s195.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Not found:** pli-premium-receipt-book (A Postal Life Insurance premium receipt book or premium receipt from an Indian post office, the receipt clearly visible, no personal details legible). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s196.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
This is a strong trap screen: the green पैसा मिला pill, then the Acceptance letter card struck through in slate with a slate cross, then the stamp "Receipt ≠ Acceptance" on "acceptance letter… नहीं है", then the slate line, all on their words. The fade from s195 is right for a new idea. Two things are off:
1. The receipt stands on the counter overlapping the left post and edge of the "Premium" counter sign (from 2.2 s on). Move `#receipt-photo` left so it ends at least 30 px before the sign (about x 180–440 at the same scale) or move the sign right by 120 px. Keep the receipt's base resting on the counter top.
2. "स्वीकृति पत्र" under "Acceptance letter" is about 24 px. Set it to the planned 38 px Noto Sans Devanagari with 1.3× line spacing, and grow the white card (y 300–460) so the text clears its bottom edge by at least 16 px.
3. The empty strip between the banner and the pill leaves the counter group sitting low and small. Scale the counter, receipt and pill group up by about 1.1 (one number, base still at y 990) so the left side fills its half evenly.

The scene lasts 14.86 s: every time in it is between 0 and 14.86.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s196.html`: one `<section class="vs-scene" id="s196" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
