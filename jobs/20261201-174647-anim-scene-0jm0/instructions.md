# Fix animated scene s020

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s020" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s020), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s019.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s020.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The chips land on their words ("maturity" at 3.4, "premium वापस" at 6.6–7.3) and the strikes follow. However, at about 3.4 s the Balance chip and its "नहीं बनता" line vanish all at once to make room for the Maturity chip. That's a sudden loss of a point that is still true, and the right panel is cramped: the "बिना claim साल" heading is about 28 px and jammed against the panel top, and the chips are thin white pills with small text. The kit asks for rejected items in slate with a strike, and these chips are white with an ink strike.
1. Don't remove the Balance chip. With the s019 layout fix (right panel y 440–970), stack three slots: Balance (kept, crossed) at y 520–620, Maturity की रकम at y 650–750, Premium वापस at y 780–880. If Balance needs room, `color` it to supporting grey #6f6a63 at 0.00, never `out`.
2. Draw the Maturity and Premium वापस chips as slate rejected chips: fill #eceae6 or white with a 3 px #4b4f58 border, text #4b4f58 at 42 px ('Noto Sans Devanagari'), with the `strike` in slate #4b4f58.
3. Make "बिना claim साल" a 40 px supporting-grey heading at y ~470 inside the right panel with at least 24 px clearance above the first chip. `fade` it at 0.00 on "साल बिना claim".
4. Make each chip about 640×90 so the text fills it, and keep the `slide` up distance short (40 px) so it reads as one calm arrival.

The scene lasts 8.62 s: every time in it is between 0 and 8.62.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s020.html`: one `<section class="vs-scene" id="s020" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
