# Fix animated scene s087

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s087" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s087), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s086.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:rms-mail-van-railway` (and `photo:rms-mail-van-railway-cutout`, its subject cut out): an Indian Railway Mail Service (RMS) mail van / postal railway coach on a train, side view, the coach clearly visible (Mail Service Coach), 1184×888. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s087.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. From about 1.7 s the tiles get shorter, and their labels ("ज़मीन", "समुद्र", "हवा") now sit on top of the lorry's road line, the ship's waves and the plane's dashed line. The text overlaps the drawings. Keep the tiles at their s086 height (y 300–760) and put the term pills below them, or move each label down below its icon with at least 16 px clear.
2. The photo caption "डाक ज़मीन से · भोपाल, 2011" measures about 22 px, under the kit's 32 px minimum for Hindi. Set it to 34 px. The photo itself is too small and dark to read as a mail van at 380 wide. Enlarge it to about 480 wide with the paper cut-out treatment (white border, `url(#vs-cutout)`, 1–2° tilt).
3. The bottom band sits off to the right, beside the photo (x 655–925 in the sheet), rather than as a centred band. "Freedom of transit" is a key term but appears only inline. Centre the band at y 860–980. Set "Freedom of transit" bold in Inter 48 px with "पारवहन की स्वतंत्रता" 34 px beneath, then "Convention की शर्तों के अंदर" (44 px) to its right. Keep the highlight on "शर्तों के अंदर" at 9.31.

The scene lasts 11.09 s: every time in it is between 0 and 11.09.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s087.html`: one `<section class="vs-scene" id="s087" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
