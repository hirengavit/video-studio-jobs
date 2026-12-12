# Fix animated scene s195

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s195" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s195), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s194.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s195.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The "#to" screen works: card 1 on "Senior Superintendent…" and card 2 on "या संबंधित Head Record Officer" (5.0 s), both readable. The jump at 0.5 s is the planned cut to #to, so it is intended. The "#stand-in" screen is the problem. At scale 1.6, the two `role-badge`s are small chips in an empty canvas: "Head Mail Agent" is about 26 px, and the struck "System Administrator" can't be read at all on a phone. The point of the scene (no SA, so the HMA runs the options) is lost.

1. #stand-in: raise both `role-badge`s from scale 1.6 to 2.6 (name text at least 48 px). Centre them on y 520, SA at x 140–860 and HMA at x 1060–1780, with the arrow `draw` between (x 880–1040).
2. If the badge's name text is fixed in the piece and stays under 44 px at that scale, write the names in the scene instead, inside each badge's group: Inter 52, bold, ink (SA name in slate #4b4f58).
3. Make the SA `strike` at 11.02 s a 4 px slate line across the larger name, so the name can still be read under it.
4. Caption "options चलाता है": move it to y 780 at 52 px Hindi, ink, centred under the HMA badge (x 1420), and keep its `fade` at 14.22 s.
5. #to: enlarge the grey "या" disc to 72 px with a 40 px "या", so the choice between the two cards reads.

The scene lasts 15.18 s: every time in it is between 0 and 15.18.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s195.html`: one `<section class="vs-scene" id="s195" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
