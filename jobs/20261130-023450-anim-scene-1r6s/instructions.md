# Fix animated scene s192

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s192" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s192), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s191.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s192.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The first frame matches s191. The beats land on their words:
- the merge arrow and "merge" at about 0.8 s, on "दूसरे का balance"
- "सालाना सीमा के अंदर" on those words
- the rupee stack and "Extra: बिना ब्याज वापस" on "extra बिना ब्याज लौटता है"
- passbook 3, "बाद के खाते", just before "इनके बाद के खातों"

The timing is right, but the layout is crowded.
1. The `rupee-stack` (around x 1100–1270, y 800–860) overlaps the "प्राथमिक खाता" label under passbook 1, so the text and the piece touch. Move the rupee stack and its "Extra: बिना ब्याज वापस" pill down to centre y 870, under passbook 2 (x 1160) as the storyboard says, so it clears the label by at least 20 px.
2. The curved arrow from passbook 2 to passbook 1 is tiny (about 60 px, squeezed into the gap between the books) and reads as a stray mark. Draw it as an arc over the tops instead: from passbook 2's top centre (1160, 290), up to y 235, and down to passbook 1's top centre (820, 290). Use a 4 px stroke with the arrowhead at passbook 1, and put "merge" (44 px) at the top of the arc (990, 220).
3. "सालाना सीमा के अंदर" sits in the card's top-right corner, touching the card's top edge and far from the arrow. Place it right of "merge" on the same line (starting at x 1080), at least 24 px below the card's top edge, at 40 px.
4. The note "Investor दो में से चुनता है / सबसे पुराना हो — ज़रूरी नहीं" disappears at about 4.5 s with no transition as the pill takes its place. Fade the note out over 0.3 s starting at 4.2 s, so it is gone before the rupee pill pops at 4.5 s and the two never share the spot.

The scene lasts 8.60 s: every time in it is between 0 and 8.60.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s192.html`: one `<section class="vs-scene" id="s192" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
