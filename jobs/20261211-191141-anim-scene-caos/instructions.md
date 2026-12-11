# Fix animated scene s161

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s161" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s161), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s160.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s161.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. Rows 2–5 are on screen from 0.0 s while row 1 is blank until 2.24 s: the table shows four limits before the voice reaches any of them, and the row being spoken is the empty one. Start rows 2–5 hidden (opacity 0) and keep them hidden to the end of s161; only row 1 `reveal`s at 2.24 s. (s162–s164 reveal them on their words; right now those reveals hit rows that are already visible, so rows 4 and 5 blink out and retype.)
2. Row 4 ("SBCO In-charge + HO Postmaster joint sign," | "copy Divisional Office") is set at about 24 px, smaller than every other row and too small on a phone. Set it at the same size as the other rows (34–36 px), wrapped to two lines at 1.3 line height inside its 110 px row, left-aligned with the other row text.
3. Row text (about 32 px) and pill text ("अगला working day", "अगला दिन", "4 तारीख तक", about 24 px) are small for a phone while row 6 sits empty. Raise row text to 38 px and pill text to 32 px (widen the pills to fit), with Hindi never under 32 px.
4. The title "समय-सीमाएँ" is squeezed into the header row next to the "काम" column label. Put the title in the "काम" header cell in place of "काम" (so the header reads "समय-सीमाएँ" | "समय"), or move it above the card as a 48 px heading, so the header row holds no more than two labels.

The scene lasts 10.50 s: every time in it is between 0 and 10.50.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s161.html`: one `<section class="vs-scene" id="s161" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
