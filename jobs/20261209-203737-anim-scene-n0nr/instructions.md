# Fix animated scene s082

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s082" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s082), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s081.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s082.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut to the exception card at 6.91 lands on "अब अपवाद". "Supervising Officers" comes in with `tracking` on its word, and the green "साफ़ छूट" pill arrives at 12.71, before "साफ़ छूट" (13.5). The timing is good. The fixes:

1. At 0.2 s a faint "?" is left next to the row 4 Group D pill (x ≈ 960, y ≈ 790) while row 5's text comes in. The swap #q → #row5 is moving the "?" upward instead of fading it where it stands. Make the "?" go out in place (`fade` out 0.2 s, no y move) before the row 5 text fades in, so the two never share the screen.
2. Row 5 "Reserved compartment के mailmen" and rows 3–4 use the same small ~48 px text and thin row as in s081. Match rows 1–2: 110 px rows, 56 px text, and a yellow band across the whole row (#fde9a6), not only behind the words.
3. The Group D pill on row 4 is still two lines of about 32 px. Make it one line, "Group D" at 48 px, the same as in the s081 fix.
4. The exception card (y 220–940) holds only the heading and term in its top half from 6.9 to 12.7 s. Move the "अपवाद" heading, the term and the Hindi line down by about 80 px, and the pill up to y ≈ 760, so the card's content is centred and the empty band is gone. Raise the Hindi "पर्यवेक्षी अधिकारी" from ~44 px to 52 px.

The scene lasts 13.91 s: every time in it is between 0 and 13.91.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s082.html`: one `<section class="vs-scene" id="s082" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
