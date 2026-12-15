# Fix animated scene s245

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s245" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s245), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s244.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s245.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The DSS and Dak Sewa highlights land on their words, the "नहीं बदलता" note and underline come in on time, and the ESS stamp card lands on "ESS" (6.82 s). The jumps at 6.99 s and 7.24 s are that stamp, so they are intended. The seam is the problem:

1. s244 ends with a red band titled "MTS induction programme", beige chips and DREAM and APT highlighted. At 0.0 s here the band turns white and reads "MTS · staff training", the heading becomes "Technology topics", the chips turn white, and the DREAM and APT highlights vanish. Rebuild the opening state to match s244's last frame exactly: the same red band and title, the same chip fill and positions, the heading "technology topics", and DREAM and APT already highlighted. Then add DSS (0.0 s) and Dak Sewa (1.10 s).
2. "Aadhaar operations" is about 30 px here too. Apply the same fix as in s244 (Inter 44 on two lines), and keep the two scenes identical.
3. The ESS card (8.2 s) leaves its right half empty until the full form fades in at 8.78 s. Fade "Employee Self Service" and "कर्मचारी स्व-सेवा" in at 7.6 s, just after the stamp settles, since the voice starts "यानी Employee" at about 8.0 s; make the Hindi line 48 px.

The scene lasts 10.28 s: every time in it is between 0 and 10.28.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s245.html`: one `<section class="vs-scene" id="s245" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
