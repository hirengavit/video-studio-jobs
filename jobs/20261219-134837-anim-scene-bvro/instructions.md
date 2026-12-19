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

The seam with s279 is exact. Each row's term arrives on its words, and the pills and green ticks land with the voice: "दूसरे सबूत से liability", then "30 दिन" on "30 दिन", then "compensation से बाहर" on 11.9 s. All four rows end ticked, which is the kit's recap pattern. The stills are reading holds. The fixes are the same readability ones as s279.

1. The pill text ("दूसरे सबूत से liability", "30 दिन", "compensation से बाहर") is about 24–26 px, under the kit's 32 px Hindi minimum, and "दूसरे सबूत से liability" is the smallest of all. Widen the pills to about 380×56 and set their text to 32 px bold, as in s279.
2. Match s279's seal clearance: move the rows down 24 px, or the seal up 16 px, keeping both scenes identical so the seam stays still.
3. Row 4 "Registered M-Bag · / Private mailbox" wraps onto a second line that sits close to the envelope's bottom edge. Move row 4's term up to sit centred on its row, or put "Registered M-Bag" and "Private mailbox" on two clean lines without the trailing "·", leaving at least 24 px above the envelope edge.
4. Put the row-3 translation "धोखे की जाँच" on its own line under "Fraud check" (32 px, supporting grey), following the kit's term-over-translation rule, as fixed for row 1 in s279.

The scene lasts 13.97 s: every time in it is between 0 and 13.97.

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
