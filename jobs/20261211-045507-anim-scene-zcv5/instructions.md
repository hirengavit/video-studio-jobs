# Fix animated scene s098

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s098" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s098), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s097.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s098.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
Route row (Record Officer → Divisional Office) and the जाँच / कार्रवाई chips land on their words and read well. Two problems: the MS-83 sheet and the daily note from s097 fade out in the first frame, so when the voice says "Head Sorting Assistant की daily report के साथ file करता है" nothing on screen is the daily report; and the "FILE" stamp is an English rectangle floating above the chips, not a postmark on anything.
1. Don't fade out the MS-83 sheet + daily note bundle at 0.0 s; `move` it down-left to sit beside the "Record Officer" tile (left of x 550, y ≈ 880, scale ≈ 0.8) so the voice's "Record Officer के ज़रिए" has something travelling.
2. At ~9.5 s ("फिर इन्हें, Head Sorting Assistant की daily report के साथ"), `move` the note+sheet bundle onto the Divisional Office tile (right edge, slight overlap), so the notes and the report arrive together.
3. Replace the "FILE" box with a round postmark `stamp` (≈ 140 px, heading red, text "file" over "दर्ज") on the bundle/Divisional Office tile at 12.7 s, on the word "file", instead of above the chips.
4. Keep the chips where they are; drop their yellow fill to the soft band (#fde9a6) so they don't read as "highlighted/added" more than the tile itself.

The scene lasts 13.89 s: every time in it is between 0 and 13.89.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s098.html`: one `<section class="vs-scene" id="s098" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
