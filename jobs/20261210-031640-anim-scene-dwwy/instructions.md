# Fix animated scene s301

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s301" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s301), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s300.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s301.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s300 is clean (rows 1–2 ticked). "Detention" and "> 6 घंटे की संभावना" land on their words. "तुरंत: Superintendent + Record Office" arrives on "तुरंत Superintendent" (5.0 s) and the row ticks. But:

1. Some text is too small for a phone. The line "तुरंत: Superintendent + Record Office" under the Detention pill is about 28 px. The row 4 pill "work papers · attendance register · daily report" wraps onto two lines at about 28 px. Make the Detention row taller (1.4× the row pitch) so its pill stays at 36 px and the sub-line is at least 34 px. Set the row 4 pill text to 34 px on one line: widen the pill to the left (start it at x 1000), or split it into two pills, "work papers" and "registers · daily report".
2. Row 4's pill appears at 7.0 s with no term beside it. "18 months" only shows near 11.4 s, so for four seconds the row is an unlabelled pill. Bring in the term "18 months" / "रिकॉर्ड रखने की अवधि" at 7.0 s together with the pill, and keep the tick at 11.4 s on "18 महीने". The voice lists the records first, so the row label tells the viewer what the list is.
3. Card 3 uses the design fixed in s299/s300: card 1's centred title, the seal in the top-right corner, plain ruled rows and filled green ticks. That way it matches cards 1 and 2.

The scene lasts 12.24 s: every time in it is between 0 and 12.24.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s301.html`: one `<section class="vs-scene" id="s301" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
