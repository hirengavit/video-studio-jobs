# Fix animated scene s272

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s272" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s272), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s271.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `exam-trap` (Exam trap): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: exam-trap: the banner sentence, the two cards' labels, names, Hindi lines and stamp numbers or short codes (up to about 4 characters), which card is the trap, the underlined words, the remember bar.

## What to change

The current file is `inputs/current/s272.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats are on their words: the Circle box at 0.42 for "orders के लिए Circle को", the line at 3.72, the underline of "नहीं" at 7.58, the trap banner at 10.32 on "Exam में trap", and card 1 at 11.60. Trap card 2 and the remember bar arrive in s273, so the empty right half at the end is the planned build. The problem is that the scene's main point, "Circle → orders", is a small pill squeezed onto the top of the officer card with a barely visible arrow.

1. The "Circle → orders" box is a thin pill with about 36 px text, sitting almost on top of the officer card. Make it a proper box about 420×110 at x1400, y250, with "Circle" in bold Inter 52 px and "→ orders" (or "आदेश के लिए") at 40 px, on a white card with the #ead9a8 border, so it is the most prominent new thing on screen.
2. Draw the up arrow from the top of the "Government officer" card to the Circle box, at least 60 px long, 3 px ink with a clear head. `draw` it before the box pops (arrow 0.42–0.70, box `pop` at 0.75). If the title gets in the way, move the officer card down 40 px.
3. On trap card 1, the Hindi "सरकारी अधिकारी" is about 26 px. Make it 34 px #6f6a63, and set "जानकारी माँगे" to 44 px.
4. The line "सिर्फ माँगने से — नहीं बताते" (about 40 px) is the lesson and holds alone from 4.75 to 10.2 s. Raise it to 50 px bold.

The scene lasts 13.54 s: every time in it is between 0 and 13.54.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s272.html`: one `<section class="vs-scene" id="s272" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
