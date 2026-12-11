# Fix animated scene s321

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s321" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s321), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s320.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s321.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s320 is clean: a cut to the same envelope, with row 3 inking "HIARM" at 0.2 s. Timing matches the voice: the "case papers" chip arrives at 2.9 s (voice 2.5 s), the "5 साल" stamp at ~5.5 s (voice 5.5 s), and the cut to '#kp6' at 6.93 s on "आख़िरी बात". The stills (0.25–2.71, 3.2–5.41, 7.13–10.08) are reading holds on their words and are intended. The problems are on the crowded third row.

1. Row 3 chip "case papers · काम पूरा होने से": the lettering is about 36 px, below the 44 px minimum and much smaller than rows 1–2. Set it to 44 px semibold and widen the chip to fit (about 560 px). Set the "HIARM — सिर्फ ब्याज" chip text to the same 44 px so the row matches.
2. Row 3 `period-postmark` "5 साल": it is squeezed against the envelope's right edge and the tick, and "5 साल" touches the inner ring. Scale it to 0.75 (about 195 px across) and centre it on the row at x ≈ 1640. Set the field text to 40 px so it sits inside #field with a margin. Move the tick to x ≈ 1760, clear of the ring.
3. Row 3 sits about 20 px from the envelope's bottom edge. Either raise rows 1–3 by about 30 px or grow the envelope 40 px downward, so the bottom margin matches the side margins.
4. '#kp6' (6.93 s to the end): four empty boxes are all that is on screen for about 3.5 s, and the lower half is bare. Pop "Record" into box 1 on "तरीका" (about 9.3 s) instead of waiting for s322, so the screen doesn't look unfinished. The other three words still land in s322 as planned.

The scene lasts 10.13 s: every time in it is between 0 and 10.13.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s321.html`: one `<section class="vs-scene" id="s321" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
