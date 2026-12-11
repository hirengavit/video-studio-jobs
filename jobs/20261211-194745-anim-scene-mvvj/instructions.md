# Fix animated scene s274

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s274" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s274), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s273.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s274.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from s273 matches. The chip at 0.0 on "Reject होते ही … नष्ट नहीं", the strike and cross at 1.45, and the band moving to row 2 at 2.81 all land on the voice. Two things a viewer will notice: the struck chip sits at the very bottom edge of the frame in tiny grey type, and the word highlight in row 2 can't be seen because the row band is already the same yellow.

1. Slate chip "reject होते ही नष्ट": it sits at y ≈ 1000–1060, under the content area (y ≤ 1010) and against the frame edge, with ~28 px grey-on-grey text. Move it into the table's empty rows: centre it in row 5 of the record column (x ≈ 660, y ≈ 795). Make it a white chip about 640×90 with a 3 px #4b4f58 border, and Noto Sans Devanagari 40 px in #4b4f58. The strike goes across the text, and the slate cross is drawn just right of the chip (x ≈ 1010, 3 px, 40 px across). Keep the timing at 0.0, with the strike at 1.45.
2. Row 2 highlight at 5.31 ("डकैती, चोरी, धोखाधड़ी"): a highlight in #ffd54a at 0.35 on top of the #fde9a6 row band can't be seen. Use `highlight` with color '#f2b705', opacity 0.55, on those words only. Then set the words' fill to the deep amber #8a5d00 as the sweep passes (dur 1.6, as planned).
3. Apply the s273 sizes so the cut doesn't jump: chips 34 px Hindi in 400×96 chips, "3 साल" pill 36 px inside x ≤ 1780, record text 40 px (row 2 two lines at 36 px).

The scene lasts 8.64 s: every time in it is between 0 and 8.64.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s274.html`: one `<section class="vs-scene" id="s274" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
