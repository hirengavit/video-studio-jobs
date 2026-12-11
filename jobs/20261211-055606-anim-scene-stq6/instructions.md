# Fix animated scene s302

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s302" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s302), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s301.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s302.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The ladder slides left, and the "UBO में" card slides in from the right. Its three rows land on their words (post offices ~2 s, EDSOs ~4.5 s, RMS Record Offices ~7.3 s, then "unit वाली भूमिका" highlighted at ~9.5 s), and they match the screen notes' UBO list completely. But scaling the ladder to 0.78 makes its labels too small, and the left half is empty below the ladder.
1. Scale the ladder to 0.92 instead of 0.78 and place it at x 80–1000, y 200–1000, so it fills the left half. At 0.78, "Unit Bag Office" is ~36 px and the Hindi "इकाई थैला कार्यालय" ~24 px, crossing the tier's bottom border. Keep the Hindi inside the tier with at least 12 px clearance.
2. Set the heading "4 bag offices · नीचे से ऊपर" at ≥ 44 px and drop its underline. The slate underline under "BO छोड़कर" is this screen's one hand-drawn mark.
3. Set the detail card's terms at 52 px and the grey sub-line at ≥ 36 px. "Extra Departmental Sub Offices" is ~28 px now.
4. Bring the "UBO में" card in at 1.8 s together with row 1, sized to y 560–760, and grow it to y 980 as rows 2–3 arrive. Then it isn't an empty white box from 0.5 to 1.9 s.

The scene lasts 11.02 s: every time in it is between 0 and 11.02.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s302.html`: one `<section class="vs-scene" id="s302" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
