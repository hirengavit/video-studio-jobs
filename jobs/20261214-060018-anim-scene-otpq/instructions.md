# Fix animated scene s211

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s211" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s211), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s210.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s211.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The sand pill "₹5,00,000 · insurance की आम सीमा" in row 14 is much smaller than "₹20,000": its text is about 36 px on the 1920 frame, which is too small for a phone, and this is one of the two numbers the scene exists for. Raise its font to at least 48 px, with "₹5,00,000" bold. If both pills no longer fit on one line, put "₹20,000" on the left and the sand pill on the right, each about 640 px wide. Or put the sand pill on a second line under "₹20,000": grow the row-14 card to about 170 px tall and keep 24 px margins inside it.
2. The green tick at 4.16 s draws pressed against the right end of the sand pill, inside the card padding. At 4.3 s it shows only as a stray mark ("सीमा ·") that looks like a glitch. Give it its own spot about 40 px to the right of the pill, inside the row-14 card (or at the card's right edge, x ≈ 1760, as rows 10–13 do), at the same 56 px size as the other ticks.
3. Keep the sand pill's `fade` on "₹5,00,000" at about 1.6–1.9 s rather than 1.04 s. The voice is still saying "₹20,000 है;" at 1.0 s, so the second number should land on its own word.

The scene lasts 4.92 s: every time in it is between 0 and 4.92.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s211.html`: one `<section class="vs-scene" id="s211" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
