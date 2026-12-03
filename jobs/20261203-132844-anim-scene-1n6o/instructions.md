# Fix animated scene s097

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s097" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s097), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s096.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s097.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The still stretches are intended: the title holds until "table" (1.9 s), the cards hold through "दो groups … पहला group", and row 1 then holds while it's read. The cut from s096 is clean, and the build lands on its words. The problem is size. Row 1 renders at about 40 px and "नहीं देना" at about 30 px, small and grey, inside an 820×720 card that stays almost empty. On a phone it's hard to read, and the slate "नहीं" doesn't come across as the point.

1. Row text in the left card (and the same classes on the right card): raise the main Hindi line from 42 px to 52 px, and set every sub-line to 40 px (Hindi must stay at least 32 px). Row 1 should still fit: about 640 px wide from x 210, so it ends near x 850, inside x 940.
2. "नहीं देना" (row 1, fades at 10.48): make it slate #4b4f58, 44 px, weight 600, at y 440, 60 px under the main line. Right now it reads as a faint grey note.
3. Row layout for the coming scenes: step lines 56–60 px apart inside each row (row 1 at 380 / 440 / 496 / 552, row 2 at 610 / 668 / 724, row 3 at 800 / 858), so the bigger text never touches the next row.
4. Slate cross circles: make them r 30 instead of r 26, centred on the main line's middle (y about 365 for row 1), so they line up with 52 px text.

The scene lasts 11.62 s: every time in it is between 0 and 11.62.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s097.html`: one `<section class="vs-scene" id="s097" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
