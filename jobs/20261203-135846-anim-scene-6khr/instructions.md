# Fix animated scene s186

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s186" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s186), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s185.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s186.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The first half (#handover) is good: it continues s185 exactly, and the chip "mobile की entry = सौंपा गया सामान" (0.98) plus the green tick (3.40) match "मिलनी चाहिए". The #seq half is the problem. The end node is too small to read on a phone, and a dashed line floats on its own before the things it joins exist.

1. Dashed line between SAP and phone: at 5.7 s it is already on screen with no monitor and no phone, so it floats as stray dashes. Hide it until the phone is drawn: `fade` it in at 7.70 (after the phone `draw` at 7.39), dur 0.3.
2. system-screen-icon: scale 0.45 → 0.6 (about 240 px wide, x 1380–1620, y 420–660, centred on the phone's mid-height), and write "SAP" on its screen at 40 px bold ink. At the current size "SAP" renders about 20 px and can't be read on a phone. Keep mobile-phone-icon at 0.6, x 1668–1800. s187–s189 must use the same sizes and positions.
3. Grey "एक क्रम" under the title renders about 30 px. Set it to 44 px as the storyboard says (Noto Sans Devanagari, #6f6a63, line height 1.3), y 300, so it doesn't touch the title.

The scene lasts 9.47 s: every time in it is between 0 and 9.47.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s186.html`: one `<section class="vs-scene" id="s186" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
