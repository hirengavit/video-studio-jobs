# Fix animated scene s236

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s236" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s236), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s235.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s236.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s235 is clean and the flow runs left → right (stock → bag → Record Office), as the continuity rules want. The date-seal at the bag's neck on "date-seal" (≈2) and the Record Office card with its arrow on "Record Office" (≈4.2–5.3) are good. Problems:
- The month-end sheet pops at 9.30, but "महीने के अंत में" is said at about 6.6–8.0. The still from 4.45 to 9.14 is the scene waiting about 2 s too long.
- The right column (Record Office card and month-end sheet at x 1500–1800) is cramped: "ब्योरा", "महीने के अंत में" and the "जमा" stamp are around 28 px, while the left heap card is large.
- The padlock and the "जमा" stamp are green. Green is only for correct answers or allowed rules.

Fixes:
1. Pop the month-end sheet at 6.9 (on "महीने के अंत"), with its "ब्योरा" line at 8.6 (on "बची चीज़ों का ब्योरा"). Keep the "जमा" stamp at 10.84.
2. Rebalance the layout: shrink the heap card to scale 0.8 at x 120–560 and move the bag to x 700–1060, then widen the right column to x 1280–1800. That makes the Record Office card about 500×300 (y 260–560) and the month-end sheet about 500×330 (y 600–930), with "Record Office" at 40 px and "महीने के अंत में · ब्योरा" at 36 px.
3. Recolour the padlock to slate #4b4f58 (ink outline). Make "जमा" a round postmark in postal red #9e1b1b or amber #8a5d00, 40 px, landing with a `place`, not green.
4. Keep the red seal's pulse at 3.32 to one soft pulse (it is right on "seal होकर"). Leave the final hold untouched.

The scene lasts 12.75 s: every time in it is between 0 and 12.75.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s236.html`: one `<section class="vs-scene" id="s236" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
