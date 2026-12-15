# Fix animated scene s099

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s099" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s099), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s098.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `glossary-list` (Glossary list): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: glossary-list: the four terms, their Hindi and meanings (about 4 words; Hindi line under the English); the icons (envelope, rupee note, seal, parcel; draw new simple ink icons for other terms); 3 terms in a row or 4 in the grid..

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:network-router-cables` (and `photo:network-router-cables-cutout`, its subject cut out): A network router with ethernet patch cables plugged into its ports, ports and cables clearly visible (Network cables plugged to router 20170903) (shown in the scene before; use it where this scene continues that frame), 1920×1442; `photo:network-switch-ports`: A network switch with a row of ethernet ports and cables plugged in, front view (RJ45 Switch Ports) (shown in the scene before; use it where this scene continues that frame), 1920×1280. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s099.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Several things are wrong. By about 5.4 s all four cards are filled in: NIOP, TNF and NOFN with their full names. The voice only reaches NMS at 6.0 s and the other three in s100–s102, which breaks the kit's "don't show anything before the voice reaches it" (the storyboard has only card 1 here). At 3.0 s the title "चार abbreviations" ghosts in on top of the line "किसी और make का हो सकता है" (two texts in one spot). The text inside the cards is far smaller than planned and leaves each card mostly empty.

1. Keep cards 2, 3 and 4 as empty frames for the whole scene. Remove the NIOP, TNF and NOFN abbreviations, full names and icons from s099 (they pop in s100 and s102 on their words). Only card 1 fills: "NMS" `pop` at 5.96 s, full name `words` at 7.80 s, Hindi at 9.74 s.
2. Fix the title swap at 2.86 s: fade the line "किसी और make का हो सकता है" fully out (0.3 s) before "चार abbreviations" comes in at the same spot, or use a real `swap` so they never share a frame.
3. Set the card text to the storyboard sizes: abbreviation 72 bold, full name 44, Hindi meaning 36, with the icon about 90 px. At the moment they look about 48/30/28. Lay them out to fill the 780×330 card with even padding.
4. Keep the Hindi "नज़र रखने और संभालने के tools" inside the card with 24 px clear of the yellow highlight border (now it sits on the bottom edge), in ink rather than light grey so it reads.
5. Make the opening line "किसी और make का हो सकता है" at least 44 px (it's about 30 px grey) so the first second has a readable anchor.

The scene lasts 13.36 s: every time in it is between 0 and 13.36.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s099.html`: one `<section class="vs-scene" id="s099" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
