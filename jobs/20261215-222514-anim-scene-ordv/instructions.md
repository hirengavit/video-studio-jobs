# Fix animated scene s280

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s280" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s280), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s279.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s280.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s279 is weak. For the first 2.4 s the screen is a thin grey strip "₹10 लाख rule: शर्त नहीं हटती" at the top of an empty canvas. Then a full five-row table appears, completely empty, and stays mostly empty for 12 s while only row 1 fills.

1. Make the carry note the main element for 0–2.44: put it centred (y 440–640, x 260–1660) at 60 px, with "शर्त नहीं हटती" in a soft #fde9a6 band. Then send it out before the table header pops. Today it is a 40 px strip in the top margin over a blank screen.
2. Don't draw all five empty rows at 2.44. Pop the header with row 1's empty frame only, and let each later row's frame appear with its content (in s281/s282), growing the card down. The CRAFT rule is that a card shouldn't sit mostly empty while its items wait.
3. Highlight at 7.06: the yellow band sits on "Record" only. Put it on the whole header row (both cells, soft #fde9a6 behind the text) on "table में", or drop it. Picking out one cell suggests "Record" is the key word.
4. Row 1's right cell reads "day-end · अलग bundle" but the screen notes give "to CBS-CPC at day-end, separate bundle". Write "day-end पर अलग bundle → CBS-CPC", adding "→ CBS-CPC" when the voice says it, if that word falls in s281.

The scene lasts 14.72 s: every time in it is between 0 and 14.72.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s280.html`: one `<section class="vs-scene" id="s280" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
