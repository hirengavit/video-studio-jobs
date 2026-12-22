# Fix animated scene s197

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s197" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s197), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s196.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Not found:** ad-card-cn07-real (a real international advice of delivery card (CN 07 / AR 'Avis de réception'), the whole card visible and readable as the form, no readable private details). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s197.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The CN 07 card (the fallback piece, with its caption) and the key-term card make a clear opening. "(CN 07)" is stamped on its word, the posting line comes in on "posting के समय", and the red "4" badge on "चार चीज़ों". But the right card stays about 60% empty from 0.2 s to 9.9 s: the four rows only start at 9.92, and three of them wait for s198. This is the 7-second still stretch the check flagged (2.46–9.82 s). A viewer stares at a big blank white card while being told "four things". The rows' Hindi line (पंजीकृत पत्र-डाक वस्तु) is also about 24 px, under the kit's 32 px minimum.

Fixes:
1. At 6.50, with the "4" badge `pop`, `fade` in the four row shells: empty soft-sand rounded rects, x 940–1740, each 92 px tall, y 520–920, with 10 px gaps. The card then shows four slots from the moment "चार" is said. Each row's text still slides into its slot on its word, as now (row 1 at 9.92 here, rows 2–4 in s198).
2. Row text: English at 40 px bold at row y+40, Hindi at 32 px (`.hi`) at row y+78, clear of the row's bottom edge. s198 must use the same row geometry.
3. Raise the posting line "posting के समय माँगें · किसी भी देश के लिए" to 38 px (about 30 px now).

The scene lasts 12.08 s: every time in it is between 0 and 12.08.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s197.html`: one `<section class="vs-scene" id="s197" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
