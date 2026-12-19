# Fix animated scene s138

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s138" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s138), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s137.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s138.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from s137 jumps: the recap card is drawn again in a different version. The Hindi translations under every term are gone, the round ticks become square checkboxes, the flap reads "RECAP · दोहराव" instead of "दोहराव", the rows move up and the pills lose their yellow fill. The highlight and tick timing is good (row 2 at 3.4/4.2 s, row 3 at 5.0/7.4 s, against "Duty Drawback" at 3.9 s and "RoSCTL" at about 7 s).

1. Build the card exactly as s137 builds it: same flap text ("दोहराव" over "Parts 5 and 6", seal "5" at the same spot), same row y positions (rows 120 px from y 360) and the same envelope x 200–1720, y 160–980, so the first frame is the same as s137's last frame.
2. Put back the Hindi translation under each term, as in s137 (Noto Sans Devanagari, 36 px or more, supporting grey): "बाहर जाने वाली डाक का विनिमय कार्यालय", "शुल्क वापसी", "निर्यात प्रोत्साहन योजनाएँ", "मूल्यांकन ज्ञापन", "रोक ≠ ज़ब्ती". The kit wants every postal term in English with its translation beneath.
3. Use s137's round tick circles, with row 1 already ticked green at 0 s, instead of square checkboxes; draw the row 2 and row 3 ticks in the same green circle style at 4.2 s and 7.4 s.
4. Bring back the yellow fill on the right-hand pills (#fde9a6 with #8a5d00 text), as in s137.

The scene lasts 8.56 s: every time in it is between 0 and 8.56.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s138.html`: one `<section class="vs-scene" id="s138" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
