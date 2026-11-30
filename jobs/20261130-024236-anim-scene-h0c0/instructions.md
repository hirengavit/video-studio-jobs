# Fix animated scene s213

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s213" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s213), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s212.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s213.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut to the table at 6.18 (the "jump" the check found) is planned and lands on "Table screen पर है", so that part is fine. Two things a viewer will notice:
(a) In the #atm part, "दूसरे banks के ATM" and the "1 November 2025 से" pill are squeezed into the bottom-right corner under the postmark, small and close to the frame edge. The pill text is about 24 px and hard to read on a phone.
(b) The table's note line sits on the card's bottom border (the text touches the edge). The table only reaches y 800, which leaves an empty strip of about 250 px under it, and every later table scene inherits this.

1. #atm: at 0.76 fade the browser panel to opacity 0.35 (an earlier point stepping back). Put "दूसरे banks के ATM" (Hindi 56, ink) at x 980–1800, y 930, and the amber pill "1 November 2025 से" (text 44, pill height 64) on the same line or just below. Leave at least 40 px of margin from the frame bottom, and lift the circular label and postmark to y ~800 to make room.
2. #table: make rows 170 tall from y 300 (rows end at y 810). Put the note line at y 860 (Hindi 40, grey) and the card bottom at y 910, so the note has 30+ px clear of the card edge and the table fills the space below the header. Carry the same geometry into s214–s216.
3. Raise the Hindi sub-headers in the red header row (मुफ़्त लेनदेन, वित्तीय, गैर-वित्तीय) from 34 to 38 px, and make the header 130 tall if needed so they don't touch its bottom edge. They are the smallest Hindi on screen and read poorly on a phone.

The scene lasts 11.28 s: every time in it is between 0 and 11.28.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s213.html`: one `<section class="vs-scene" id="s213" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
