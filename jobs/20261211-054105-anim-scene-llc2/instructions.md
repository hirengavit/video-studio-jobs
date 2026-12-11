# Fix animated scene s242

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s242" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s242), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s241.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s242.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The route is right and every beat lands on its word: tick on "जाँच" (2.9 s), stamp on "stamp" (7.0 s), signature on "sign" (8.5 s), extracts on "extracts" (10 s), Deputy on "Deputy" (12.6 s). But the whole route is drawn small in the top half of the frame: the bottom ~40 % of the canvas is empty and several labels can't be read on a phone.
1. Scale the whole route group up about 1.35x and centre it vertically under the title (route centre y560 -> y600, left sheet x330 -> x300, destination card right edge at most x1820), so it fills the width with even margins and the empty band below shrinks.
2. Stamp lettering: the "Record Office" text inside the round postmark renders at about 24 px. Make it at least 40 px (e.g. drop "Office" to a second line, or widen the stamp radius to ~110), or put the label "Record Office" under the stamp at 44 px.
3. Destination card: "Deputy Superintendent" and "या" render at about 28-30 px. Set "Superintendent" and "Deputy Superintendent" to 44 px bold and "या" to 36 px, and grow the card to fit (about 380x220).
4. "Set की daily report" sheet label (~40 px) and the "जाँच" word beside the tick (~36 px, green on white) should go up to 44 px; keep the green tick.

The scene lasts 15.00 s: every time in it is between 0 and 15.00.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s242.html`: one `<section class="vs-scene" id="s242" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
