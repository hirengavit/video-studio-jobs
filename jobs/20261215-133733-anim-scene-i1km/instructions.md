# Fix animated scene s269

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s269" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s269), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s268.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s269.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The seam with s268 jumps. s268 ends with the "IPPB ↔ POSA balance" row tall at y ~500–550. At 0.0 s here it has shrunk and moved up under the linkage line, and the font is smaller. Keep rows 1–3 exactly as s268 left them. To fit rows 3-tail, 4 and 5, make the card taller (y 160–1000) and space the rows evenly from the start, or move earlier rows up with `move` after 0.66 s rather than snapping.
2. Rows 4 and 5 ("Nomination या पता बदलना", "bill payment · तुरंत alerts") are about 20–22 px and squeezed against the card's bottom edge, and the "तुरंत alerts" tail is faint. Set them at 38–40 px like the rows above, give each its own pill with the same height as row 2, and give the row-3 tail "और linked खातों में transfer" the same pill instead of loose text. Five rows at about 80 px each fit inside y 160–1000.
3. Once the list is full, fade rows 1–2 to the supporting colour (#6f6a63) so the new rows 4–5 stand out (kit rule: fade earlier points when the screen gets busy). Don't shrink them.
4. #bills (7.59 s) doesn't match the s270 bill card it hands over to. Here the heading is a red band, "Bill payment · बिल भुगतान", and the chips are big plain pills. s270 opens with the heading "Bills और recharge" and small chips with icons and Hindi. Build #bills with the same card, heading and chip positions s270 uses, and pop chips 1–3 (Mobile/मोबाइल, Broadband/ब्रॉडबैंड, Water/पानी) with their icons, so the cut into s270 adds chips 4–7 and nothing else changes. Then pop the chips at 8.0 s with "Bill payment" instead of at 8.66, so the empty card doesn't sit alone.

The scene lasts 10.60 s: every time in it is between 0 and 10.60.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s269.html`: one `<section class="vs-scene" id="s269" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
