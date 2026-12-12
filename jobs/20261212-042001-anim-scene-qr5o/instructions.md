# Fix animated scene s168

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s168" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s168), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s167.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s168.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats follow the voice: pill on "Divisional Head" (1.36), offices from "जिस office से" (about 5.6), arrows at 6.7, bottom line at 8.1. But everything is drawn small in a big empty canvas. The sorting case is about 330 px and the post offices about 140 px, so the sign-plate numbers 1/2/3 can't be read on a phone. The opening second is a small grid alone in the middle.

1. Scale up the main elements to use the frame: `icon-sorting-case` scale 1.2 → 1.9, centred about (760, 590); the three `post-office-front` icons scale 0.35 → 0.6 at x 1520, y 360 / 590 / 820, keeping one scale number each.
2. Re-letter the sign-plate numbers 1, 2, 3 at ≥ 44 px Inter bold, inside each office's group so they move with it. If the plate is too small, put a 56 px red-badge number just left of each office.
3. Redraw the three arrows from the new case's right edge (about x 960) to each office's left edge (about x 1400), 3 px ink, rounded ends. Keep the `draw` at 6.74, stagger 0.15.
4. Have the first item in at 0.0, with the pill sooner: `pop` "Divisional Head का तरीका" at 0.6 (the voice says "Divisional" at about 0.9–2.1), so the hook frame has the case plus its heading.
5. Keep the bottom line "जिस office से डाक बदलती है — हर एक के लिए" at y 950 with the larger icons, and make sure it clears the lowest office by ≥ 30 px.

The scene lasts 9.80 s: every time in it is between 0 and 9.80.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s168.html`: one `<section class="vs-scene" id="s168" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
