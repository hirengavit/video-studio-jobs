# Fix animated scene s161

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s161" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s161), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s160.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s161.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea lands on time: "Regulation" pops as it is said (1.34 s), the slate strike and cross come on "में नहीं" (2.48 s), and the green "Administrative instructions" card arrives as the words begin, then holds through 3.9–6.3 s. That hold is intended. The cut to #home at 6.34 s and the "Home delivery" term at 7.14 s match the voice, and the still stretch from 7.55 to 9.01 s is a fair hold into s162, which continues the same layout. The parcel rests on the scale's pan, so the physics is fine.

The problem is framing. In #where, two 620×240 cards sit in a band from y 380 to 620, and the whole lower half of the frame (y 620–1080) is empty for six seconds. That breaks the kit's first rule ("the main card fills most of the space below the header, with even margins").

Fixes:
1. #where: enlarge both cards and centre them in the space below the heading. Put the slate "Regulation" card at x 160–880 and the green "Administrative instructions" card at x 1040–1760, both at y 420–780 (360 tall). Keep the arrow between them at y 600 (x 900–1020).
2. Scale the card text with the cards: "Regulation" 80 px bold, "विनियम" 44 px; "Administrative instructions" 68 px bold on two lines, "प्रशासनिक निर्देश" 44 px. Leave at least 40 px of padding to the card edges, and place the slate cross at the card's right inside edge (x ≈ 820).
3. Move the heading "सीमा की रकम कहाँ?" to 60 px at y 300 so it sits above the larger cards with even spacing. Keep all timings as they are.

The scene lasts 9.06 s: every time in it is between 0 and 9.06.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s161.html`: one `<section class="vs-scene" id="s161" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
