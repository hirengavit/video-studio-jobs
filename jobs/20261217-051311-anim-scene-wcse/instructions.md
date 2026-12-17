# Fix animated scene s113

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s113" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s113), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s112.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s113.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The table carries over cleanly from s112 and "= 1 MB/s" lands on the voice's first words (0.4 s). The still stretches (0.74–6.18 s, 6.67–9.39 s) are intended holds for reading. The problem: the scene's reason, "8 bits = 1 byte", is the line the voice dwells on (2.2–5.9 s), and it shows only as tiny grey type squeezed above "(decimal, ideal)". On a phone it can't be read.

1. "8 bits = 1 byte" note (row 4, right of "= 1 MB/s"): raise it from about 30 px to at least 44 px, ink #2b2622 instead of the supporting grey, and give it its own line. Move "(decimal, ideal)" below it at 32–36 px, or shift it right so the two never stack in a 40 px row. If row 4 is too short, make row 4 about 120 px tall instead of shrinking the text.
2. Sand strip "असल file transfer इससे धीमा हो सकता है": Hindi is about 36 px; set it to 44 px in 'Noto Sans Devanagari', Inter, sans-serif, with line height 1.3, and grow the strip's height to fit so the text doesn't touch its edges.
3. At 3.06 s, add one highlight sweep (highlightSoft) behind "8 bits = 1 byte" as it fades in, so the eye goes to the reason. It replaces nothing else; the "धीमा" underline stays as the screen's one annotation.

The scene lasts 9.44 s: every time in it is between 0 and 9.44.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s113.html`: one `<section class="vs-scene" id="s113" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
