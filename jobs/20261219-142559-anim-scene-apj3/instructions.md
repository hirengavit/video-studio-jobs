# Fix animated scene s128

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s128" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s128), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s127.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s128.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The new beat after a cut is fine, and the timing follows the voice: the chip on "हर article" (~2 s), the term card on "नया customs serial number" (~5.5 s), the label at ~7.1 s and "AB" on "letter" (~9.3–10 s). Problems:
- The parcel is small and sits high, not at the planned scale 1.6 with its base at y 820.
- The label hangs over the parcel's bottom edge instead of sitting on its front.
- A stray vertical line shows inside the parcel at ~7.2 s.
- At ~5.5 s the bottom chip is replaced by a second, differently placed box.
- The callout is tiny.

1. Place `foreign-parcel-tagged` at x 520, base y 820, scale 1.6 as planned. It is now about scale 1 with its top at y ~260. At the new size the parcel fills the left half and the label can sit on its front face.
2. Put the serial label inside the parcel's group, fully inside the parcel outline on its front face (centred around x 520, y ~640 at the new size). Remove the stray vertical stroke that appears inside the parcel's lower left when the label starts drawing (~7.1 s).
3. Keep one bottom-right chip. Bring it in at 1.67 s as "हर customs article" already in its final box (x 1000–1780, y 640–900), and add "FPO पर नया" above it inside the same box at 5.5 s.
4. Set the "office का letter" callout at 36 px Hindi in a pill ~260×60 below the label, with its leader line ending on the "AB" box.

The scene lasts 11.93 s: every time in it is between 0 and 11.93.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s128.html`: one `<section class="vs-scene" id="s128" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
