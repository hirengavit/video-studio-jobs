# Fix animated scene s135

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s135" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s135), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s134.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s135.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The plan works: ticks on HO, SO and BO, then the postmark "Post Office Regulations 2024 · Reg. 82(1)(a)", then the line "complaint का एक तरीका" with an arrow to the book, then the date band "16 December 2024 से लागू" on "16 December 2024" (9.4 s). The still stretches are reading holds. But the cut from s134 jumps.
1. Seam (cut, continues from s134): the first frame doesn't match s134's last. The book changes from the spine-view register-book at (420, 900) scale 1.0 to a different, bigger cover view; the term card turns from red to white and its Hindi changes colour; the MS-94 stamp vanishes; and the three office icons jump up and lose their labels. Start with s134's exact end state: the same register-book piece, position and scale; the red term card; the MS-94 stamp; and the icons at x 1100/1380/1660 with base y 960 and their HO/SO/BO labels. Then `draw` the three ticks above those icons and `out` the term card, the stamp and the icons at 0.76 s as planned.
2. The date band "16 December 2024 से लागू" is too tight: "लागू" touches the band's right edge and the band touches the bottom of the postmark ring. Add 24 px padding each side of the band text, and move the band down 20 px so there's a clear gap under the ring.
3. The arrow from "complaint का एक तरीका" points at the book's top corner. End its head on the book's cover, about 40 px inside the right edge at mid-height of the cover's top third, so it plainly points at the book.

The scene lasts 12.14 s: every time in it is between 0 and 12.14.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s135.html`: one `<section class="vs-scene" id="s135" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
