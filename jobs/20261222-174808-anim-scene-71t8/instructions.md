# Fix animated scene s236

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s236" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s236), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s235.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s236.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
Dimming cards 1–2 and putting the pill under card 3 makes the point: compensation only on accountable international items. The cause chips land on "वजह", "पता" and "बर्ताव". But the words in the pill are tiny, and after the push the pill and "तय शर्तों के साथ" are squeezed against the bottom edge.
1. In the pill, "Accountable international items" is about 22 px and "जवाबदेह अंतरराष्ट्रीय डाक" about 24 px. Make the English 34 px Inter bold and the Hindi beneath it 32 px 'Noto Sans Devanagari', line-height 1.3. Grow the pill to about 560×110, drawn in the scene at one scale, and centre it under card 3.
2. The camera push 1.06 on card 3 pushes the pill and "तय शर्तों के साथ" down to y ≈ 1030 of 1080. Either drop the push and stay wide, or aim it at the group of card 3 and the pill with zoom 1.03. The last line must end at least 40 px above the frame bottom.
3. Make "तय शर्तों के साथ" 34 px (now about 28 px), #2b2622, 12 px under the pill. Keep its fade at 4.68.
4. The grey "सिर्फ" inside card 3 is about 28 px and crowds the label above it. Make it 34 px with the underline under it. Keep this the screen's only annotation.

The scene lasts 11.44 s: every time in it is between 0 and 11.44.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s236.html`: one `<section class="vs-scene" id="s236" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
