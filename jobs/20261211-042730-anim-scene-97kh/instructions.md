# Fix animated scene s051

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s051" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s051), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s050.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s051.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam is fine and the beats are on their words: "Superintendent RMS" at about 0.2 s, the "+ mail office…" line at about 2.1 s for 2.5–8.4 s, and row 3's pill at about 8.7 s on "Superintendent of Post Offices" (8.4–10.5 s). Two readability problems:

1. Row 2's second line "+ mail office से सीधे जुड़े Post Offices" is about 26–28 px, under the kit's 32 px minimum for Hindi, and grey on cream. Raise it to 34 px with line-height 1.3 and move it down so it sits about 14 px below the condition line, inside the card. Keep it in ink #2b2622 rather than a pale grey, because this item is one of the screen notes' items (Superintendent RMS: "उसके mail office से सीधे जुड़े Post Offices").
2. Row 3's pill "Superintendent of Post Offices" has its text shrunk to about 26 px to fit the same pill width, so it no longer matches rows 1–2 (about 38 px). Widen all three officer pills to x 1000–1740 (740 wide) and set one font size for every pill (36 px, Inter 700, white), so the long name fits at the same size. Keep the pills right-aligned in their cards with a 40 px right margin.
3. Shorten row 3's typing so the full name is readable by 9.6 s, rather than finishing near 10.5 s with "Superintend" half-typed at 9.2 s. Alternatively, `fade` the pill text in as a whole at 8.7 s instead of `type`.

The scene lasts 11.52 s: every time in it is between 0 and 11.52.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s051.html`: one `<section class="vs-scene" id="s051" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
