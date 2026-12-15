# Fix animated scene s048

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s048" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s048), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s047.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s048.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
Point 1 arrives at about 3 s with "sanction" highlighted (said about 2.1–3.7), the chip "total contract cost समेत" at about 4.7, and point 2 with "outlay के अंदर" at about 8.6. The list builds on its words.
1. Seam jump: s047 ends with a large two-line title, a red bar, the Hindi name in red and a big postmark centred on the right. On s048's first frame all of this has snapped to a one-line red title at the top, small grey Hindi and a smaller postmark. Start s048 with s047's end layout and animate the compression over 0.0–0.7 s (move/scale the title group to the top band, shrink the postmark to its new spot with `ease`), so the cut is invisible.
2. Point 1 has no anchor while "ये IT 2.0 के projects को sanction करती है" is spoken (0–2.8 s): the card under the title is empty. Fade point 1 in at 1.8 and keep the "sanction" highlight sweeping on the word at 2.3.
3. The postmark's "22 MARCH" again overflows the ring, as in s047. Fit it inside with 30 px text, or a larger stamp at about 200 px, with clear space inside the ring.
4. The chip "total contract cost समेत" has text of about 28 px. Raise it to 34 px (chip about 64 px tall) and place it directly under "sanction" with a short arrow or indent, so it reads as part of point 1.
5. The Hindi name "परियोजना संचालन समिति" under the title becomes about 26 px grey. Keep it at least 32 px (kit minimum) in red as in s047, so the term pair stays consistent.

The scene lasts 11.34 s: every time in it is between 0 and 11.34.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s048.html`: one `<section class="vs-scene" id="s048" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
