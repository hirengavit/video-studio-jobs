# Fix animated scene s201

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s201" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s201), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s200.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s201.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea lands on time (tag at ~1 s, "Section" on 4.9, "out-trip के अंत में" on 6.4), but the planned push-in on the Bags block never happens. The whole form stays wide, so the new tag and its Hindi read tiny on a phone, and the arrow is a small squiggle that doesn't visibly link "हाथ में बचे bags" to the tag. The still stretches (2.98–4.96, 6.69–10.41) are reading holds and are fine.

1. Camera: at 0.00 add `{on: '#bags', zoom: 1.25}` over ~2 s (as the storyboard asks) so the Bags block fills the frame; check the block's left/right edges stay inside the frame at the zoom's end.
2. Tag text: "Returned to Record Office" to 48 px bold and "Record Office को लौटाए" to at least 36 px (now ~28 px, under the kit's 32 px floor); grow the white tag to fit with 16 px padding.
3. Arrow at 2.90: `draw` a clear ink arrow (3 px, rounded) from the right end of "हाथ में बचे bags" up to the tag's lower-left corner, length ≥ 140 px, instead of the small hook at the far right.
4. "Section" and "out-trip के अंत में" pills: move them inside the zoomed view (just under the Bags block, ~20 px below the form) and set pill text to 40 px; "out-trip के अंत में" is Hindi and is now ~28 px.
5. Keep the Bags equation at the same y as at the end of s200 (it drops ~35 px when the tag arrives at 0.96); place the tag in the empty Dispatches space above the equation instead of pushing the line down.

The scene lasts 10.46 s: every time in it is between 0 and 10.46.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s201.html`: one `<section class="vs-scene" id="s201" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
