# Fix animated scene s010

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s010" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s010), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s009.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s010.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The idea reads: the earner turns slate on "मृत्यु", the income bar and down arrow come in on "घट जाती है", and the red Social security insurance card takes the pills' place on "Social security insurance". The 0.75–3.23 s and 6.45–9.18 s stills are fine reading holds. Some of the text is too small for a phone, and the ending ("पैसे का सहारा") is small and squeezed into the bottom-left corner.
1. Chip "मृत्यु या स्थायी दिव्यांगता" above the earner: raise the Hindi from about 28 px to 40 px, widen the sand pill to fit with 24 px padding and keep it centred over the earner (x 960, y ~300).
2. icon-claim-cheque + "पैसे का सहारा" (9.06 / 9.86): scale the cheque from 1.2 to 2.0 and place it under the family, centred at about x 480, y 900. Set the label to 44 px, put it beside the cheque at x ~640, y 915, and keep both inside y ≤ 990 so they don't crowd "एक कमाने वाला".
3. In the Social security insurance card, raise "सामाजिक सुरक्षा बीमा" from about 28 px to 36 px (#fde9a6). Grow the card's height so the Hindi has 1.3× line height and doesn't touch the card's edge.
4. Label "आमदनी": raise it to 40 px. The slate down-arrow keeps its `draw` at 4.60 ("घट जाती है").

The scene lasts 11.22 s: every time in it is between 0 and 11.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s010.html`: one `<section class="vs-scene" id="s010" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
