# Fix animated scene s204

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s204" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s204), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s203.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s204.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The age row fades at 2.28 s on "उम्र" (and "interview की तारीख पर" at 3.2 s). The underline on "18 साल से ज़्यादा" arrives at 4.84 s, matching the voice (4.8 s). The cut to the list at 7.73 s lands on "कौन बन सकता है". The rows stagger in by ~10.7 s, while the voice says "पूरी list screen पर है". I counted the list against the screen notes: all nine categories are there, complete and correct (1 बेरोज़गार या स्वरोज़गार युवा … 8 ग्राम पंचायत के सदस्य, plus the band "9 · Head of the Division द्वारा उपयुक्त माना गया कोई व्यक्ति").

1. In the 7.2 s frame, the underline under "18 साल से ज़्यादा" runs into the top of the sub-line "interview की तारीख पर" beneath it, so the text touches. Move the sub-line #r5-sub down by 14 px (or give the underline an offset of 6 px instead of the default) so there's clear space between the underline and the next line.
2. The r5 sub-line now sits about 40 px above the card's bottom border. After moving it, keep at least 24 px clear inside the card. If needed, shift the whole r5 group up 10 px. Don't shrink the text.

The scene lasts 11.77 s: every time in it is between 0 and 11.77.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s204.html`: one `<section class="vs-scene" id="s204" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
