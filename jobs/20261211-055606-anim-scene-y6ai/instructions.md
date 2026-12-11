# Fix animated scene s298

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s298" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s298), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s297.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s298.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The pill "18 महीने" pops at the start on the voice's "18 महीने", row 5 builds Record Office → Order Book → token roll → "से ही नष्ट", and the final tick plus the hold to the cut work. But at about 1.5–2.5 s the list rescales again, and everything above row 5 becomes unreadable on a phone.
1. Remove the second auto-shrink at ~1.5 s, when row 5 arrives. Rows 1–4 drop to ~20–28 px terms, and the Hindi sub-lines are ~16 px. Keep the s297 row sizes (terms ≥ 48 px) and place row 5 in the free space at y ~830–960. If the content doesn't fit, reduce the row pitch to 130 px rather than the font size.
2. The seal "5" (x ~1180–1240 in the 1.7 s frame) touches the row-1 pill "2 monthly". Keep the seal centred on the flap point and move the pill column to x ≈ 1380–1640 so nothing sits under the seal.
3. Align all five pills ("2 monthly", "IO की इजाज़त", "Circle को", "18 महीने", "HoC की इजाज़त") in one right column with the same width (~260 px) and height (~64 px). "HoC की इजाज़त" is now larger and lower than the rest.
4. Give row 5 the term-plus-sub-line pattern of rows 1–4. Put "Record Office · Order Book · token roll" on one line at ≥ 48 px with "अभिलेख कार्यालय" beneath at ≥ 36 px, and put "से ही नष्ट" beside the pill, not on a third line that crowds the card's bottom edge.

The scene lasts 8.51 s: every time in it is between 0 and 8.51.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s298.html`: one `<section class="vs-scene" id="s298" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
