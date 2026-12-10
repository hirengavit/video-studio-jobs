# Fix animated scene s153

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s153" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s153), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s152.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s153.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The flow (three registered abstracts → Branch summary, then the Parcel SA card and "यही authority →") lands on its words: the label at 3.6 s against "तय official" (3.3), the summary at 5.1, the Parcel SA card at 7.6 and the authority line at 11.5. The still stretches noted by the check are reading holds and are intended. The problems are size and placement.

1. The red "Regd. abstract" tags on the three small sheets are about 22–24 px on a 1080 frame and won't read on a phone. Make the tag text at least 32 px bold (widen each tag pill to fit), and raise the three `invoice-sheet` from scale 0.5 to 0.65 so the tags stay inside the sheets' width. Keep the stagger so they don't overlap.
2. The whole group sits in the upper 60 % of the frame and leaves about 300 px empty at the bottom. Move the left cluster (the abstracts, arrow and summary with its labels) and the right column down by about 100 px so the content is centred between the header (y ≈ 140) and the bottom (y ≈ 1000).
3. The first 3.6 s show only the three small sheets in the top-left corner, which makes a weak opening. With the larger sheets from fix 1, that corner fills out. Also show the empty arrow path faintly (supporting colour #6f6a63, opacity 0.35) from 0.0 s, and keep drawing it fully at 4.70 as planned.
4. Raise "शाखा सारांश" from about 36 px to 40 px and "तय official जोड़ता है" to 44 px, so the line that carries the point isn't the smallest text on screen.

The scene lasts 12.32 s: every time in it is between 0 and 12.32.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s153.html`: one `<section class="vs-scene" id="s153" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
