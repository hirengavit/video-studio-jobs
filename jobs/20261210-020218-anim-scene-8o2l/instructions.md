# Fix animated scene s043

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s043" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s043), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s042.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s043.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Timing is right: Set 1 is picked on "हर sorting set" and the four tiles land on "departments" (1.2–3.0 s). The three tags arrive on "Office, set और department" (3.0–5.3 s), and the chip on "तीन अलग चीज़ें". The seam with s042 is exact. The problems are framing and readability:
1. The tags "Office / Set / Department" sit right on the office frame's red right border (frame edge ~x 1720, tags ~x 1340–1780), so the border line runs into the tag boxes. Move the three tags into a clean column fully outside the frame: shrink the office frame to x 140–1380 and put the tags at x 1440–1800 (y 300, 470, 640), keeping their leader lines to the frame top, to Set 1's outline and to a tile.
2. Set 1 is too small for what it holds: it uses about a third of the office frame and leaves the lower right empty. Grow #set1 to about x 180–1000, y 450–930 (scale up as the others dim) and keep Set 2 / Set 3 as small dimmed chips to its right.
3. The department tile labels (Mail, Sorting, Registration, Parcel) render at about 34–36 px and Set 2 / Set 3 at about 30 px. Make the tiles about 360×110 inside the bigger Set 1, with labels at 44 px bold, and the dim set chips at 36 px at least.
4. The chip "तीन अलग चीज़ें" crosses the office frame's right/bottom border (it pokes past x 1720). Place it fully inside the frame at bottom right (about x 1040–1360, y 860–930) or fully under the tag column (x 1440–1800, y 780), not straddling the edge.

The scene lasts 8.22 s: every time in it is between 0 and 8.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s043.html`: one `<section class="vs-scene" id="s043" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
