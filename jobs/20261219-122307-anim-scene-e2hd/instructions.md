# Fix animated scene s048

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s048" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s048), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s047.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s048.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The band's lines land on their words: line 1 at 1.82 on "ये नियम डाक में मिले item का", line 2 from 4.48, and the underline on "छूट नहीं" at 9.40. The ruling is clear. But the scene doesn't start the way s047 ended, and the jump at the cut is very visible.

1. Seam: s047 ends on the white card with the heading "डाक में पहुँच चुका item", the house beside the post box, the tag above the envelope, the pill on the route, and the "Outward international item" label at the bottom. At 0.00 here everything is redrawn. The white card is gone, the heading becomes "Outward item / भारत से बाहर जाने वाली डाक", the house shrinks and moves, the tag moves under the envelope, and the pill moves under the house. Start from s047's exact final layout (same elements, positions and sizes, including the s047 fixes).
2. Make room for the note band without covering live content. At about 1.5 s, `fade` out the bottom "Outward international item" label (0.3 s), then `slide` the note band up (x 160–1760, y 800–960) at 1.82. The band must never cover anything still showing.
3. While re-basing, keep the two current overlaps out: "destination नहीं" sits on the dashed route line, and the yellow tag covers the bottom of the envelope and the shore. Keep both where s047 places them.
4. Note band line 2 ("Counter: कम postage वाला registered item — लेने की छूट नहीं") is about 36–40 px on one long line. Set it to 44 px. If it doesn't fit in 1560 px, break it after "registered item —" and grow the band to about y 780–960.
5. The planned push to 1.08 on the band (4.48 → 6.0) doesn't show in the frames. Aim it with `{on: '#band', zoom: 1.08}` so the band's edges stay in frame, or drop the push and hold still.

The scene lasts 10.70 s: every time in it is between 0 and 10.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s048.html`: one `<section class="vs-scene" id="s048" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
