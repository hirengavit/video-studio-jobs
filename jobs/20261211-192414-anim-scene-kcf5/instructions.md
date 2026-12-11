# Fix animated scene s207

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s207" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s207), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s206.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s207.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The third blocker "बाद का निर्देश" and the caption "लागू रहता है" come in on their words, and the cut to the trap screen lands on "Exam में trap". The jump at 10.72 s is the planned cut to the four-tile grid, so it is intended. There are two problems: the trap screen's timing runs ahead of the voice and leaves too little time to read the answer, and the trap screen uses only the top half of the frame.

1. Timing of the trap screen: the green pill pops at 8.38 s, a second before the voice says "दो अलग शर्तें" (9.4 s), and it is cut away at 10.55 s, giving only about 2 s to read two lines. This also skips the one-second still beat that the screen notes require after the trap line. Move the `strike` + slate cross on the wrong card to "दो अलग" (9.4 s) and the green pill `pop` to 9.7 s. Hold everything still, and move the cut to #four to 11.3 s, on "हर preservation entry को".
2. Trap layout: the banner, wrong card and pill sit in y 150–560, leaving y 560–1010 empty. Make the wrong card 1600×200 at y 300–500 with its text at 52 px, and the green pill 1600×240 at y 620–860 with its text at 52 px. This centres the trap screen in the content area.
3. Caption "लागू रहता है" under "बाद का निर्देश": at about 32 px it is the smallest text on screen. Make it 38 px in the supporting colour so it reads on a phone.

The scene lasts 12.51 s: every time in it is between 0 and 12.51.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s207.html`: one `<section class="vs-scene" id="s207" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
