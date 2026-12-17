# Fix animated scene s202

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s202" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s202), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s201.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s202.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s201 matches (same three ticked lines and the BANGKOK postmark). "32 members" lands on 0.0, Australia on 2.3, the card 7b sub-shot on "तीन organs" (4.3) and the APPC highlight on 7.5, all on time, and the holds read as intended pauses. The trouble is the spacing. On page 1, line 5 ("Australia → दोनों unions में") is squeezed against the card's bottom edge and sits under the postmark's cancel lines. On page 2, two small lines sit at the top of an empty card for 5 s.

1. Use the same type and spacing as s201: 56 px, line pitch 110 px, rows at y 330 / 440 / 550 / 660 / 770, ticks at x 200, text at x 260. Line 4 "32 members" goes at y 660 and line 5 "Australia → दोनों unions में" at y 770, each with at least 120 px clear of the card's bottom edge.
2. Keep the BANGKOK postmark where s201 puts it (scale 0.9, x 1540, y 760), and limit lines 4–5 to x ≤ 1380 so no text runs under the ring or the wavy lines. If line 5 is too long at 56 px, put "दोनों unions में" on a second line (+66 px), not under the stamp.
3. Page 2 (#card7b): use the same 56 px / 110 px pitch, starting at y 330. "3 organs: Congress · Executive Council · Bureau" at y 330 and "Bureau का training section = APPC" at y 440, which leaves rows 550 / 660 for s203's lines 3–4, so the card fills as it builds.
4. Put "32" in bold postal red (#9e1b1b) at 64 px inside line 4, so the pulse at 0.18 has a number worth looking at.

The scene lasts 8.94 s: every time in it is between 0 and 8.94.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s202.html`: one `<section class="vs-scene" id="s202" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
