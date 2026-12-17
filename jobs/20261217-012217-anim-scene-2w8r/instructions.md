# Fix animated scene s015

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s015" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s015), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s014.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s015.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is good: "Data" stamps at about 2.6 s (spoken about 1.4–3.6 s), "डेटा" and "system में डाले गए तथ्य" follow, "Information" + "सूचना" land at about 5.7–6.2 s, the meaning at about 7 s and the "process" arrow at about 8.3 s, before "process होकर" at 9.3 s. The "still" stretches in the automatic check are reading holds, which is intended.

Problems: the two cards are thin solid red bars (about 850×230) instead of the planned `term-stamp-card` (white perforated stamp, red inner frame, cream window). For the first 2.5 s they look like two empty red banners. Everything sits in the top 60 % of the frame, so the area from y 800 to 1000 is empty, against the kit's "main card fills most of the space". The "process" label on the arrow is small.

Fixes:
1. Use the library `term-stamp-card` at scale 0.68 for both cards (x 110 and 1010, y 300, as planned). Put "Data" / "Information" in ink Inter Bold 96 in the cream window, and "डेटा" / "सूचना" in Devanagari 48 #6f6a63 under the term inside the window. Each card's text lives in its card's group.
2. Move the meaning lines down to y 720 and set them to Devanagari 48 ink, centred under each card, so the composition reaches toward the bottom margin.
3. Make the arrow's "process" label Inter Bold 48 and move the arrow to run between the two cards' facing edges at card mid-height (about y 450), not down at the meaning lines.

The scene lasts 11.81 s: every time in it is between 0 and 11.81.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s015.html`: one `<section class="vs-scene" id="s015" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
