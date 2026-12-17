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

## What to change

The current file is `inputs/current/s272.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Seam break with s271: s271 ends with the ESS box big (red "ESS" on a sand panel) and a separate "apply" pill below it. s272 opens with a smaller white box holding ink "ESS" and a tiny grey "apply" inside, and the boxes have shifted. The jump is visible at the cut. The supervisor step's labels are too small: "leave management" and "मंज़ूरी" are about 26–28 px grey text, under the kit's 32 px Hindi minimum. After the cut the table is complete (IPVS, DPMS, PMA, MBE, LSM, matching card A of the screen notes) and IPVS is highlighted on its word.

1. Make frame 0 of #leave match the end of s271 exactly: the "कर्मचारी" badge, the arrow, and the ESS box with red Inter Bold "ESS" on the sand panel, with the "apply" pill below it, all at the same positions and sizes. Then draw the second arrow and pop the "supervisor" box at x 1560 on the same y as the ESS box (0.5 s).
2. Supervisor labels: write "leave management" in Inter 40 px ink as a pill under the supervisor box (2.04 s), on its words "leave management". Write the green tick "मंज़ूरी" as a #2e7d4f pill in 'Noto Sans Devanagari' 40 px with a 3 px tick (3.52 s, on "मंज़ूरी देता है").
3. The flow sits in the top third with y 600–1000 empty. Move the whole row to y ≈ 520, centred in the content area, in both this scene and the matching end state of s271. If moving s271 isn't possible, keep this scene matching s271 and skip this step.
4. #mailA table: set the term column to Inter Bold 50 px #9e1b1b, as in the office-applications tables, so the house tables look the same. Move the "1 / 2" tag into the header row at the right, as in s266, instead of below the card.

The scene lasts 9.11 s: every time in it is between 0 and 9.11.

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
