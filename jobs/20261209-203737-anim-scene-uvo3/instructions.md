# Fix animated scene s084

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s084" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s084), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s083.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s084.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The fade-in is right for a new sub-topic. The big token and the "Government property" stamp card read at once. The push onto the token at 3.88 brings the token's face in on its words, and the return at 8.14 makes room for the stock box. These fixes are about readability:

1. The lettering on the token face is too small for a phone (~36 px for "RMS ___ DIVISION"). Set "RMS ___ DIVISION" to 48 px and "No. 27" to 64 px bold, and widen the face text box so "DIVISION" isn't squeezed against the rim.
2. The label inside the stock box, "Record Office stock", is ~28 px on a white tag. Raise it to 44 px. Or drop it, since the caption below says the same thing, and draw 3 small token discs inside the box so it reads as "tokens in stock".
3. Draw the stock box bigger (≈ x 1120–1780, y 640–900, matching the card's width above it). Set the caption "Record Offices के stock का हिस्सा" to 48 px ink (#2b2622) from the moment it fades in at 9.02; at 9.2 s it is still pale grey.
4. Move the token from its current y ≈ 440 to the storyboard's 700,560, so the left column is centred vertically against the card and box on the right. Right now the lower third of the frame is empty on the left.

The scene lasts 11.86 s: every time in it is between 0 and 11.86.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s084.html`: one `<section class="vs-scene" id="s084" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
