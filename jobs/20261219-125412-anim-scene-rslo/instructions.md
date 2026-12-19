# Fix animated scene s150

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s150" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s150), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s149.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s150.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The comparison chip pops on "बिल्कुल postage due की तरह" and the second fee tag lands on "हर सफ़र पर नई insurance fee", so the timing is right. The 0.74–7.56 s still stretch is too long because the planned pulses at 2.5 s (parcel) and 6.2 s (A→B arc) don't read. The chip is cramped: "= postage due की तरह" wraps onto two lines, touches the T badge and is about 30 px. The new A→B fee tag sits on the "redirect" label and the arc, and the "हर सफ़र" label sits on the arrowhead next to देश B.
1. Make the "= postage due की तरह" chip one line, 44 px, about 560 wide, at (1450, 300). Put `t-stamp-mark` at scale 0.35 to the chip's right with 24 px clearance so the text and the T never touch.
2. Place the A→B "नई insurance fee" tag above that arc's peak, mirroring the B→India tag at the same y. Before the tag pops at 7.52, move the "redirect" label below the arc (or `out` it at 7.4) so the two never share a spot.
3. Put the "हर सफ़र" label between the two fee tags at the same y (centre x 960), 48 px amber text, clear of the arrowheads and the देश B pill.
4. Make the pulses visible: parcel at India `pulse` amount 0.2 at 4.3 (on "Insured foreign parcel"), A→B arc `pulse` or a short highlight at 5.8 (on "एक देश से दूसरे देश").
5. Keep the enlarged diagram sizes from s148/s149 (land pills ≈420×130 at y 720) so the cut stays seamless.

The scene lasts 9.96 s: every time in it is between 0 and 9.96.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s150.html`: one `<section class="vs-scene" id="s150" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
