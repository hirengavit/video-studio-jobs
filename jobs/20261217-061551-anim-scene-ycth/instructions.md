# Fix animated scene s199

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s199" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s199), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s198.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s199.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Row 4 changes at the seam. s198 ends with "Password — custodian's mobile number", but from 0.2 s s199 shows "Password setup — Follow authorised service instructions". That wording isn't in this row in the screen notes, and s200 then changes it back. The highlights and pulses themselves land well (row 1 at 0, underline "employee ID" at 4.3, amber pulses on Group A 7.26, gazetted 9.04, Inspector Posts 10.72).

1. Restore row 4 exactly as in s198: label "Password" with Hindi "पासवर्ड", value "custodian's mobile number" with Hindi "custodian का मोबाइल नंबर". Delete the "Password setup / Follow authorised service instructions" text. (The authorised-service note belongs to s201's footer band.)
2. The `color` pulses on row 2 pull the words apart: "Group A officers,   gazetted officers," gets a wide gap after the first comma. Keep the value one text line, with the three names as tspans and no extra x offset, so only their colour changes.
3. Use the s198 table text sizes (values 46 px, labels 48 px, Hindi 32 px, value column from x 620), so the table reads on a phone and stays the same across s198–s200.
4. Dim row 1 to the supporting tint (#F6EBC8) when row 2's `highlight` comes on at 6.66, so the row being read stands out.

The scene lasts 12.68 s: every time in it is between 0 and 12.68.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s199.html`: one `<section class="vs-scene" id="s199" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
