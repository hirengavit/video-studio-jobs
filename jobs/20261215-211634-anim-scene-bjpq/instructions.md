# Fix animated scene s054

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s054" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s054), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s053.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s054.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
#a: the "बनाना" and "लेना" pills sit far left in the empty space where the panel was, not beside the HFINRPT and HPR rows. So the pairing "HFINRPT makes, HPR takes" reads as two loose pills with an arrow. #b: the title, a tiny scanner and a small white "CIF" card with two empty rows and a floating "7", with most of the frame empty. #b's last frame also doesn't match s055's first (white card with a "CIF" label vs a red-header CIF card, and the "7" disappears).
1. Shot #a: attach the pills to their rows. Put "बनाना" in a #fde9a6 pill just left of the HFINRPT row (or inside it, at the end) and "लेना" beside the HPR row. Draw the arrow from the HFINRPT pill down to the HPR pill, about 1 row apart. Pill text at 44 px.
2. Shot #a: on "HFINRPT" (0.72 s) and "HPR" (5.31 s), sweep a #fde9a6 band behind the code as well as greying rows 1 and 4, so the highlight is visible on the row itself.
3. Shot #b: draw the CIF card exactly as s055 opens it, with a red #9e1b1b header "CIF" and white body. Make it larger: x 120–900, y 240–1000, two rows 300 tall.
4. Shot #b: scale the fingerprint-scanner to 0.6 as the storyboard says, at x 1560 y 180 (it renders at about a third of that). Make the "7" a chip beside the title (#fde9a6 pill, 56 px) that stays into s055, rather than a loose circle in mid-frame.

The scene lasts 12.42 s: every time in it is between 0 and 12.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s054.html`: one `<section class="vs-scene" id="s054" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
