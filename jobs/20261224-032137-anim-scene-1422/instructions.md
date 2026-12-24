# Fix animated scene s064

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s064" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s064), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s063.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s064.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s063 is right (same checklist). Row 5 "पहचान के documents" lands on "पहचान", and the change of shot to "Aadhaar" at about 8.4 s matches the voice. The long still stretch (2.25–8.23 s) is a reading hold, which is fine once the chip can be read.

Fixes:
1. The dashed chip "Office चाहे तो: business और financial status के documents" is about 22–24 px, too small to read on a phone, and it is the point of the next 6 s of narration. Make it a full-width grey dashed panel under the checklist (about x 780–1800, h 110) with the text at 34 px Noto Sans Devanagari, on two lines if needed. To make room, shrink the checklist rows by about 10 px each, or move the card up to y 180. Bring it in on "Office" (2.0 s).
2. The "Aadhaar" shot uses the envelope-fold card with a round medallion. The kit keeps the envelope fold for recaps, so this looks like a recap. Put "Aadhaar" (Inter 96 bold, red) on a plain envelope-colour (#f3ead6) panel with no flap and no "A" medallion, centred, about x 360–1560, y 360–820.
3. Row 5's id-card icon is smaller and fainter than the icons in rows 1 and 4. Match their size, and put a green tick before it like the other rows.

The scene lasts 9.53 s: every time in it is between 0 and 9.53.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s064.html`: one `<section class="vs-scene" id="s064" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
