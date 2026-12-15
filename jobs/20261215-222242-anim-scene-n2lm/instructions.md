# Fix animated scene s267

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s267" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s267), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s266.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s267.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

From 0.2 s to 6.6 s the screen shows only a small heading line on an empty canvas: 6+ seconds of near-blank while the voice speaks. The scene also fills all six tiles, which leaves nothing for s268 and causes a jump at the seam.

1. Bring the white card and its six numbered empty badges in at 0.3 s (fade 0.4 s), not 6.71 s. The card is the anchor for "RD और PPF के छह काम", so the frame isn't empty for 6 s.
2. Write only tiles 1–3 in this scene (7.64, 8.95, 9.51 s). Leave tiles 4–6 empty, as the storyboard plans: s268 writes them on "loan देना, PPF की allowed निकासी, loan चुकाना". Right now all six are filled by 8.6 s, and at the cut to s268 the text of tiles 5 and 6 disappears.
3. Make the heading bigger and one unit: 52 px, with "RD / PPF" in the heading colour. Close the gap before "· 27 Jun 2025 से · e-KYC के छह काम". Underline "छह काम" on "छह" (4.5 s) as the one annotation, instead of a long still stretch.
4. Raise the tile text from about 44 px to 50 px. The tiles are 760×190 and have room.

The scene lasts 10.83 s: every time in it is between 0 and 10.83.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s267.html`: one `<section class="vs-scene" id="s267" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
