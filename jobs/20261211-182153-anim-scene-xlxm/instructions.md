# Fix animated scene s035

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s035" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s035), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s034.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s035.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The exception tag under row 1 — the "छूट" pill and "SO में 2 से ज़्यादा PA नहीं" — is about 22–24 px, under the kit's 32 px Hindi minimum and unreadable on a phone; it is the point of the scene. Make row 1 taller (about 170 px) and rows 2–3 about 150 px each, and set the tag on its own line inside row 1 at 38 px ('Noto Sans Devanagari'), the "छूट" pill 40 px tall in #f2b705 with #8a5d00 text. Don't shrink row 1's main text.
2. "सिर्फ पहली" is already on screen from about 2 s, but the voice says "सिर्फ पहली पाबंदी" only at 7.4–9.2 s. Keep it hidden until 7.4 s, then write it at 38 px in #8a5d00 (not red: red is the brand; amber marks added material) and draw its underline at 7.8 s.
3. The automatic check found the scene frozen: the tag and the circle appear without visible movement. Bring the tag text in word by word from 1.5 s (words-in, 0.15 s stagger) and `draw` the circle around "≠ Treasurer" over 0.6 s at 4.8 s.
4. The circle cuts into the "PA" before "≠"; widen the ellipse by about 20 px and centre it 10 px further right so it wraps only "≠ Treasurer".

The scene lasts 10.04 s: every time in it is between 0 and 10.04.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s035.html`: one `<section class="vs-scene" id="s035" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
