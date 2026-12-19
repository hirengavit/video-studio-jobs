# Fix animated scene s294

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s294" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s294), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s293.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s294.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam from s293 is exact. The cut to #last on "Post Office का" (5.3), the yellow band on stop 2 and the stamp "स्वीकार ≠ sender छूटा" landing on "ज़िम्मेदारी" (7.1) all read well, and the parcel rests on the Post Office stop. The problem is row 4 on the recap card, which overflows.

1. Row 4: the "निर्देश: 30 दिन · कुल: 90 दिन" chip (from 1.5 s) hangs below the row box and sits across row 4's bottom border and the card's bottom edge, so text overlaps lines. Make row 4 tall enough for two pill lines (about 150 px) and grow the card bottom to y 1000 before the chip arrives, with at least 16 px between the chip and the borders. Alternatively, start this scene with row 4 already that tall, since the card is the same as at the end of s293.
2. Row 4's first line: the storyboard says the pill grows, but a separate pill "· 7: पुष्टि" appears with a stray leading dot. Grow the existing pill to "3 working days: खबर · 7: पुष्टि" (or keep two pills but drop the "·"), with its text at 40 px or more. The current text is about 32 px.
3. Draw the row 4 tick at 3.78, after the 30/90 chip, so all four rows end ticked before the cut at 4.32. It isn't visible at 3.7 s.

The scene lasts 9.48 s: every time in it is between 0 and 9.48.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s294.html`: one `<section class="vs-scene" id="s294" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
