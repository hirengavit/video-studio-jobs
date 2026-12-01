# Fix animated scene s016

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s016" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s016), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s015.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s016.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The hierarchy is the right picture, and each level lands on its word: Ministry 4.18, Participating institutions 7.86, insurance companies 10.18. But everything is drawn small. For the first 4 s there is only a tiny pair of cards at the top of an almost empty screen, and the bottom cards' labels and every Hindi line are too small to read on a phone.
1. Make the pair bigger: scale the stamp cards from 0.45 to 0.62, centred at x 760 and 1160, y 170–490. Move the Ministry box down to y 540–700 and make it 900 wide (x 510–1410). "Ministry of Finance" goes to 52 px and "वित्त मंत्रालय" to 38 px.
2. Bottom cards (y 760–990): "Participating institutions" and "Insurance companies" go to 44 px Inter bold. Their Hindi ("सहभागी संस्थाएँ", "बीमा कंपनियाँ") goes from about 24 px to 36 px. Scale the bank, post office and insurance icons to 1.0 so the cards are filled, not mostly white space.
3. The pair's Hindi labels ("दुर्घटना बीमा", "जीवन बीमा") are about 20 px at scale 0.45. After fix 1 they must be at least 32 px on screen; raise their font size inside the cards if the scale alone doesn't get them there.
4. Keep the connector lines `draw`n with each level, and re-anchor them to the new box edges so no line ends short of a card.

The scene lasts 12.34 s: every time in it is between 0 and 12.34.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s016.html`: one `<section class="vs-scene" id="s016" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
