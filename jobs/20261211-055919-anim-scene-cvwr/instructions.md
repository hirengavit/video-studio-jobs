# Fix animated scene s307

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s307" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s307), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s306.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `exam-trap` (Exam trap): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: exam-trap: the banner sentence, the two cards' labels, names, Hindi lines and stamp numbers or short codes (up to about 4 characters), which card is the trap, the underlined words, the remember bar.

## What to change

The current file is `inputs/current/s307.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The CBO ↔ CBO arrow draws as the voice says "Circle Bag Offices के बीच", "नियंत्रित" is highlighted at about 4.0 s on its word, the cut to the trap comes on "Exam में trap" (5.7 s), and "stock" is struck out on "न bags का stock" (8.5 s). The 5.74 s jump is the planned cut. There are two problems. On the ladder screen, the new arrow row sits between the D Section card and the leftover CBO inspection/verification rows (see s306), so the screen mixes two offices. The trap screen uses only the top ~55% of the content area: the cards end at about y 760 and y 780–1000 is empty. The cards' Hindi sub-lines are about 28 px and "bags का stock / day bag book" about 36 px, which is small on a phone.

Fixes:
1. Follow the s306 fix: at 0.00 the CBO inspection/verification rows are grey and grouped with the shrunk CBO card (or gone), so only the Directorate card and the new "Circles के बीच आवाजाही · नियंत्रित" row are in full colour.
2. Scale the trap layout to fill the content area. Keep the banner at y 170–330. Make the cards x 160–900 and x 1020–1760, y 380–860. Card titles go to 64 px, Hindi sub-lines to 40 px, the "bags का stock" / "day bag book" lines to 48 px, and the STOCK ✓ / NONE stamps to about 1.5× their current size.
3. Reserve y 890–980 for the remember bar ("Stock और day bag book → CBO तक") that s308 fades in, so it has a place without moving the cards.

The scene lasts 10.54 s: every time in it is between 0 and 10.54.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s307.html`: one `<section class="vs-scene" id="s307" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
