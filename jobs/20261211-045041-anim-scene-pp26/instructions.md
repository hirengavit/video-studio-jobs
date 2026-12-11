# Fix animated scene s096

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s096" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s096), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s095.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s096.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The words land on the voice: "LSG" at ~1.5 s, "/ HSG" at ~3 s, "Head Sorting Assistant" at ~4 s, and "+ LSG Supervisors" on "LSG Supervisors" at ~6.2 s. The seam with s095 matches. The problem is framing. Both tiles sit in a thin band just under the heading, and the lower ~60% of the canvas stays empty for the whole scene. "LSG" first types against the tile's top edge instead of its centre.

1. Move the tile row down to centre on y ~560 and enlarge the tiles (HSA tile ~760×260, Supervisors tile ~560×260). Raise the "LSG / HSG" and "LSG" lines to 64 px and "Head Sorting Assistant" and "Supervisors" to 48 px, so the pair fills the space below the heading with even margins. s097's note card and MS-83 sheet need the matching new positions.
2. Centre "LSG" (and then "LSG / HSG") vertically in the tile while it is the only line. Move it up to its two-line position as "Head Sorting Assistant" fades in, or reserve both line positions from the start so the text doesn't sit against the top border.
3. Make the "+" between the tiles 56 px so it reads as "as well as".

The scene lasts 8.96 s: every time in it is between 0 and 8.96.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s096.html`: one `<section class="vs-scene" id="s096" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
