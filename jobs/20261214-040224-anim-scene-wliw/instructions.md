# Fix animated scene s030

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s030" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s030), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s029.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s030.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Item 3 arrives on "HO के लिए पैसा", the note band reveals on "साथ के documents, तभी…", "उस दिन" is highlighted on its words, and the "14 items" pill lands on "14 items". The timing is good.

Fixes:
1. A jump at the seam: on the cut from s029 the SO box, the arrows, the bag and the "Account bag" label all move up about 70 px, and the arrows shorten. Open s030 with the diagram exactly where s029 ends it (SO box top around y 880 in the 1080 frame). Then lift the band to make room, or shorten the arrows inside s029 itself if the band needs the space.
2. At the new position, the grey down arrow's tip runs into the SO box and the "Account bag" label sits right on the band's top edge. End the arrows 12 px above the SO box and keep 16 px or more between the label and the band (band at y 900–990, with the label's baseline no lower than about y 880).
3. Item 3's `leather-cash-bag` at scale 0.5 renders at about 60 px and can't be read as a cash bag. Raise it to about 0.8 (about 100 px tall) inside the card, with the same right alignment as the DTR icon in item 1.
4. Hindi in item 1 is too small (about 24 px). Carry over the s029 fix (34 px) so both scenes match.

The scene lasts 12.67 s: every time in it is between 0 and 12.67.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s030.html`: one `<section class="vs-scene" id="s030" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
