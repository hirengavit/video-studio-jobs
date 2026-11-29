# Fix animated scene s124

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s124" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s124), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s123.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s124.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s123 is clean. "contribution बड़ा" sits beside the arrow for "तो contribution उतना बड़ा", then at 2.62 the scene cuts to half 2 on "अब बाकी आधी". All nine rows of screen 2 are present and correct against the screen notes (10–17 and "18 और ऊपर"; 5,56,550 … 10,00,000). The row 17 band (about 6 s) and the amber "9,29,370" (9.5 s) land on "17 साल पर, ₹9,29,370". The stills are reading holds and are intended. Problems: the same too-small header (~26 px Hindi heads), and the label "contribution बड़ा" is written vertically (rotated 90°). Rotated Devanagari is hard to read in the ~2 s it's on screen.

Fixes:
1. Use the same two-band header as the s122 fix in both #half1 and #half2: column heads at 36 px, rows from y 320 to y 990. In #half2, keep the "2/2" kicker and the source line in the title bar.
2. Write "contribution बड़ा" horizontally instead of rotated: a #fde9a6 pill at 40 px placed over the arrow's lower end, right of the table (about x 1560–1800, y 900), with its pointer end touching the arrowhead, and `fade` it at 0.32. If it doesn't fit, narrow the table card to x 160–1560 for #half1 only.
3. Keep #half2's table geometry identical to s122/s123's (same x, same row heights) so the 1/2 → 2/2 cut reads as the same table turning its page.

The scene lasts 11.38 s: every time in it is between 0 and 11.38.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s124.html`: one `<section class="vs-scene" id="s124" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
