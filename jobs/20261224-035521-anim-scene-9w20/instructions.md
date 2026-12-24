# Fix animated scene s169

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s169" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s169), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s168.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s169.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The chain builds on the right words: arrow-1 and the stamp land on "दिन" (1.8), box 2 lights on "Head of the Division" (3.5), and the list sheet and arrow-2 come on "list" and "दिन" (8.5). The seam from s168 matches. Nothing floats. The still stretches are reading holds on the caption and are intended. The problem is size. The ladder is a thin strip across the middle of the frame, with a big empty band between the heading and the boxes and another under them. The box labels are about 28 px in English and about 24 px in Hindi (मंडल, डाकघर), under the kit's 32 px minimum for Hindi, and the "उसी दिन" postmarks are about 20 px, so they won't read on a phone.

1. Make the str-office-ladder bigger: scale it from 1 to 1.3, keeping one scale number, and re-centre it so it spans about x100–1820, y300–860. That fills the empty band under the heading. Apply the same transform in s168, s170 and s171 so the seams still match.
2. Inside the boxes, set the English labels to 40 px and the Hindi labels to 34 px ('Noto Sans Devanagari', line height about 1.3). If a label doesn't fit, widen the box band rather than shrinking the text.
3. Scale the "उसी दिन" postmarks (#mark-1, #mark-2) up to about 1.6× so the stamp's Hindi is at least 32 px. Keep them on the arrows, clear of the box labels.
4. The registered-list sheet on box 2 (pop at 6.38) reads as a red-and-white blob on the box's edge. Scale it from 0.3 to 0.45 and place it just below box 2, not overlapping its label.

The scene lasts 9.26 s: every time in it is between 0 and 9.26.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s169.html`: one `<section class="vs-scene" id="s169" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
