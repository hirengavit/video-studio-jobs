# Fix animated scene s291

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s291" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s291), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s290.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s291.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

There's a hard break at the seam. At 0.0 s the top "लिखित request" band disappears, the left card's header loses "· बाहर गया item", the envelope row is gone, and every row is rebuilt in a smaller font. On top of that, almost all the text in both cards is 28–36 px, which can't be read on a phone.

1. Seam: start from s290's exact last frame. Keep the sand band at y 170–300, the left-card header "Outward recall · बाहर गया item", the envelope row "sender → booking office" and the sizes of rows 2 and 3. Only fade the tail "… administrative instructions से तय" into row 3 at 0.0 s.
2. Text size: every row in both cards at least 44 px (labels 46 px; arrows at least 80 px long). The right-card header "Inward redirection" should be 48 px, and its subtitle "नए पते पर भेजना" at least 34 px (it's about 22 px now).
3. Chip "Free request ≠ refund की guarantee" (2.82 s): set it at 46 px bold, as a white chip with a yellow border. Place it at row 4, y 860, inside the left card so it doesn't touch the card's bottom edge. Keep the underline on "guarantee" at 5.26 s.
4. Right card x 980–1780, y 340–960 (6.68 s): slide it in from the right with its header, keeping the band above it. Draw row 1 "addressee → delivery office" at 48 px on "addressee" (9.6 s) rather than at 10.56 s, so it doesn't sit half-faded at 10.7 s.

The scene lasts 13.18 s: every time in it is between 0 and 13.18.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s291.html`: one `<section class="vs-scene" id="s291" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
