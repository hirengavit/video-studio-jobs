# Fix animated scene s041

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s041" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s041), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s040.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s041.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Seam from s040 is clean (same trap screen, cut), and the cut to #order at 5.27 lands on "अब national नियम कब", so the 5.43 s jump is intended. The long stills are reading holds on a calm slide, which is fine.

1. The highlight band behind "inland regulations" (9.29 s) stops before the final "s" of "regulations" (see 11.3 s). Size the band from the measured text width of the whole phrase plus about 8 px padding on each side, so it covers "inland regulations" completely.
2. The right card arrives at about 0.8 s with only its lower pill "कौन-सा product मिलता है" and an empty top half. Its heading "भारत के regulations" only appears after 3.3 s, though the voice says it at 1.7–3.2 s. Bring the heading in at 1.7 s, inside the card's group, so the card never shows a blank top. Keep the tick at 4.48.
3. The #order card (y 290–980) is mostly empty from 5.3 s to the end (about 6 s) while it waits for s042. Keep the card's frame, but grow it with its content: start it at about y 230–440 around the heading and statement, and let s042 extend it. Or fade the empty lower area to the canvas colour, so it doesn't read as a blank white panel.

The scene lasts 11.39 s: every time in it is between 0 and 11.39.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s041.html`: one `<section class="vs-scene" id="s041" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
