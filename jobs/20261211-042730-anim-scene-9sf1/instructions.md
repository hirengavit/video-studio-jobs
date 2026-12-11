# Fix animated scene s053

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s053" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s053), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s052.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s053.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s052 matches. "+ अपने transit sections" appears at about 2.2 s for "अपने नियंत्रण वाले transit sections" (0–3.6 s). The switch to the sorting-list sheet at about 4.75 s comes just before "अब sorting list को सही रखना" (5.5–7.0 s), and "हर Sorting Assistant" at about 7.5 s for 7.0–8.8 s. Problems:

1. The added "+ अपने transit sections" is squeezed in at about 26 px between "+ transit BOs" and the pill, in amber on the card's bottom edge, and it shares the cramped row 3 that s052 has. Apply the same row-3 layout as the s052 fix (row 3 300 px tall). Then put this item as a third line in the left column (under "+ transit BOs") at 34 px, amber #8a5d00 because it is the added item. Keep the slate excluded chip on its own line below it.
2. "सही रखना" is a small 44 px label floating right of the sheet at x about 1300, y 200, and it is not the screen's heading. Make it the heading in the same place and style as "M-9 lists कौन देता है?": centred at the top (y 200), heading red, about 60 px, reading "Sorting list सही रखना". Fade it on "सही रखना" (6.5 s) and keep its one `underline`.
3. The sheet is at the left-centre with empty space to the right and below. Centre it at x 960 (now about 860) and bring it down to y 300–860 at scale 1.6, so that the step chips in s054 still fit below it. Keep the left label, "हर Sorting Assistant" with its name-tag icon, at x 160–560, vertically centred on the sheet, and raise it to 44 px.

The scene lasts 8.85 s: every time in it is between 0 and 8.85.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s053.html`: one `<section class="vs-scene" id="s053" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
