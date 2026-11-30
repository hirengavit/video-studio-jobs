# Fix animated scene s253

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s253" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s253), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s252.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s253.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The beats follow the voice: "HO → CPC" at 0.0, "authorised users तय" at 2.68 (spoken 2.7–4.5), CEPT at 5.32, "system का अधिकार" at 6.24 (spoken 7.3), and "तय तारीख के लिए parameter में ढील" with its highlight at 9.3–9.7 (spoken 9.3–10.5). The push-in at the end is slow and lands on the card. The long "still" from 0.25 to 9.68 isn't a real still: the check missed the small text fades in it, and the gaps between them are reading holds. The problem is card 8. Five lines are packed into it, the last one sits on the card's bottom border, and the Hindi names of CPC and CEPT are about 22 px.

1. Card 8: split it into two halves with a thin #b8403a rule at y≈730. Top half: "HO → CPC" (bold 48) at y≈620 and "authorised users तय" (40) at y≈690. Bottom half: "CEPT" (bold 48) at y≈780, "system का अधिकार" (40) at y≈830, and "तय तारीख के लिए parameter में ढील" (40) at y≈870. Keep at least 16 px from the card's bottom edge (890); if it doesn't fit, grow card 8 down to y 960.
2. "केंद्रीकृत प्रसंस्करण केंद्र" and "डाक प्रौद्योगिकी उत्कृष्टता केंद्र": raise both to at least 32 px, the kit minimum, and put each on its own line under its term instead of squeezing it to the right.
3. Push-in: keep zoom 1.06 on '#card8', but check that the grown card's bottom stays at least 60 px inside the frame at the zoom's end. If it doesn't, use 1.04.

The scene lasts 12.21 s: every time in it is between 0 and 12.21.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s253.html`: one `<section class="vs-scene" id="s253" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
