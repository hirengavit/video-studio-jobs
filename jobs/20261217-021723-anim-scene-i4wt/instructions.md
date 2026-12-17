# Fix animated scene s090

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s090" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s090), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s089.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s090.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The condition is cut short. The strip ends at "…छपाई या प्रसार के कानून", but the voice says "पर खरी न उतरे" at 3.1 s and that's the whole point of the condition. Type the full text "सामग्री उस देश के छपाई या प्रसार के कानून पर खरी न उतरे" (44 px) as one run straight after "के". Close the wide gap between "के" and "छपाई", and finish typing by about 3.4 s, so the complete line holds for about half a second before the cut to #parcel at 3.88.
2. There's a jump at the seam. s089 ends with the two hazard tiles drawn as small icon tiles with crosses, but s090's #cond shot opens with them redrawn as plain grey text pills, and the pills and strip shift position. Rebuild #cond to match s089's last frame exactly: the same icon tiles with slate crosses in the top row, and the same pill and strip positions.
3. The #parcel screen is small and top-heavy: a small icon box at the top left, one line of text, and the bottom half of the frame empty for 4 s. Scale it up: parcel-box-icon at 1.6, centred at x 520, y 400–800; "Parcels के लिए भी" 72 px at x 900, y 440; the guarantee seal at x 900–1700, y 560–760, with its text at 56 px.
4. "Parcels के लिए भी" is still half-faded at 4.0 s and sits alone until 7.96. Fade it in fully by 4.3 s. Start the guarantee seal sooner, as an empty green outline `draw` at 6.2 (on "freedom of transit"), then fade its text in at 6.4 and draw the tick at 8.0 on "guarantee". That fills the 4.2–8.0 s still stretch with the line it belongs to.

The scene lasts 9.52 s: every time in it is between 0 and 9.52.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s090.html`: one `<section class="vs-scene" id="s090" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
