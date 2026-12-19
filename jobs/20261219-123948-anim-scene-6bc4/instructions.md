# Fix animated scene s104

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s104" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s104), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s103.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s104.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

At this cut the screen is redrawn instead of continuing s103, and a viewer sees everything jump on frame one:
- the plain envelope becomes an airmail-bordered one with new dashed boxes;
- the heading changes from "Insured value / बीमित मूल्य" to "बीमा मूल्य · Insured value", a different Hindi term with Hindi first, against the kit's rule of English term first and translation beneath;
- the dispatch note is restyled, and its line becomes "Insured parcel पर भी";
- everything moves.

Then the clear zone draws as an empty green box at ~4.2, and its label arrives at ~6.1. The "भरा cover" drawing and "स्वीकार नहीं" are small and cramped.

1. Start from s103's exact last frame. Keep the same envelope (no airmail border), the same "Insured value" heading with "बीमित मूल्य" beneath, and the same dispatch-note card and text. Only add the "शब्दों + अंकों" chip to the dispatch note at 0.0.
2. Clear zone: draw the dashed zone (2.91) on the envelope's right side, below the band, without overlapping the stamp square. Fade its label "Postal labels · official entries के लिए जगह" in at ~4.0–4.6 at 36 px, with the green tick at 6.31. Remove the unexplained dashed box at bottom-left.
3. Crowded cover (7.11): scale the drawing to about 300×200 px in the right column (x 1300–1760, y 640–900), with "भरा cover" at 36 px beneath. At 9.45, put the slate cross over the drawing and "स्वीकार नहीं" at 40 px on one line below it, not squeezed beside it.
4. Keep every Hindi line at 32 px or more. "Insured parcel पर भी" and "शब्दों + अंकों" on the dispatch note are about 22 px now; set them to 34 px.

The scene lasts 10.63 s: every time in it is between 0 and 10.63.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s104.html`: one `<section class="vs-scene" id="s104" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
