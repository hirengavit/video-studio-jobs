# Fix animated scene s054

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s054" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s054), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s053.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s054.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

From the first frame all four rows are already filled in, including the Convention and Agreements rows, which the voice reaches only in s055–s056. The "reveal" of rows 1–2 becomes just a yellow band moving over text that was already there. This breaks the kit's "Do not show anything before the voice reaches it". The row text is also far below the storyboard and kit sizes: English Act names about 34 px, Hindi translations ("संविधान", "सामान्य विनियम") about 24 px, which breaks the kit's 32 px Hindi minimum, and the काम column about 34 px. On a phone the table is hard to read.

1. First frame = the fixed s053 last frame: table card and header only, every row empty. Build row 1 at 0.00 (`reveal` "Constitution / संविधान" with the yellow band behind row 1), "Basic Act" `pop` at 2.12, and the काम `words` "बुनियादी ढाँचा और सिद्धांत" at 3.76. Build row 2 at 6.08 (band moves, `reveal` "General Regulations / सामान्य विनियम") and its काम `words` "Constitution लागू करना, Union का काम" at 7.66. Leave row 2's binding cell empty; s055 pops it at 0.64. Rows 3–4 stay absent.
2. Set the row text to the storyboard sizes: English Act 44 px bold Inter, Hindi translation 34 px Noto Sans Devanagari in #6f6a63, काम column 40 px, binding column 40 px. Rows are 181 px tall (tops at y 276 / 457 / 638 / 819 inside the card x 100–1820, y 180–1000), and the columns are x 100–700 / 700–1360 / 1360–1820 with 28 px left padding. Don't shrink text to fit; wrap it inside the cell instead.
3. Keep the hold after row 2's काम (7.66 to the end) free of new elements. Once the text is big, that is the right reading hold.

The scene lasts 12.22 s: every time in it is between 0 and 12.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s054.html`: one `<section class="vs-scene" id="s054" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
