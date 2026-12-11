# Fix animated scene s103

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s103" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s103), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s102.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s103.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s102 matches. The out-trips bundle (about 0.8) and the in-trips bundle (about 2.8) arrive close to their words. The highlight on "रोज़ का bundle" lands with "पहले रोज़ के bundles" (about 6), and the `date-name-stamps` piece lands on "name stamp" (8.5). The problem is that the "name stamp" and "date stamp" annotations are drawn as underlines that run straight through the next text line. At 8.6 and 10.8, "+ date stamp)" and "→ monthly bundle" have ink lines through them. That reads as a slate strike-through, which this channel uses for "wrong", on the exact words being taught. Column 1 also carries two highlight bands, and column 2 has an underline and another band, which breaks the rule of one annotation per screen.

1. Remove the two underlines under "set का name stamp" and "date stamp". Instead, sweep a #fde9a6 highlight band behind "set का name stamp" at 8.48 and "date stamp" at 9.92, each kept within its own line's height. Nothing may cross the line below.
2. When the column 2 highlight starts at 5.38, fade column 1's bands ("महीने के अंत में" and "label: section का नाम + महीना") back to no band, so only the current point is highlighted.
3. Put the `date-name-stamps` piece next to the "(set का name stamp + date stamp)" line with 16 px clear of the column divider at x ≈ 1420 (after the s102 width change). Scale it up to about 140 px wide so it reads as stamps rather than a speck.
4. Apply the s102 layout (column widths, 36 px body, the selection-grade note as a separate grey block) so the seam stays exact, and reveal column 2's main block line by line on its words instead of carrying it over from s102.

The scene lasts 10.88 s: every time in it is between 0 and 10.88.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s103.html`: one `<section class="vs-scene" id="s103" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
