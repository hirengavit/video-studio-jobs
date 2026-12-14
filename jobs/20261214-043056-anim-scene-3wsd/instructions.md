# Fix animated scene s089

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s089" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s089), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s088.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s089.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The build follows the words well. Liabilities is written at 0.3 s, the account bag at about 1.9 s, Cash at about 4.5 s, the clock at about 7 s and the wedge at about 9 s. The still stretches in check-notes are the planned holds while the voice reads, so they are fine. The real problem is the clock: it says the wrong thing.

1. **The 15-minute wedge is on the wrong side of the hand.** The minute hand points to 12 and the hour hand to 3, so dispatch is 3:00. The yellow wedge fills 12 → 3 o'clock, which is 15 minutes *after* dispatch. "15 मिनट पहले" means 2:45 → 3:00, so the wedge must fill the quarter from 9 o'clock to 12 o'clock (−90° to 0°, going anticlockwise from the minute hand). Redraw the wedge path for that quarter and grow it from the 9 o'clock edge towards 12 on "15 मिनट पहले" (≈7.9 s).
2. **The caption under the account bag is too small.** "office के समय में जाए" is about 32 px. Raise it to 44 px and "Account bag" to 52 px. If they need room, move them down 20 px.
3. **The report sheet is small inside a large card.** It is about 480 px wide in an 1100 px card. Scale the sheet up about 1.25× around its centre (keep the bag on the left and the clock on the right) and raise the row words "Liabilities" and "Cash" to 56 px, so the two figures the voice names read as the main thing on a phone.
4. **The push to the clock is too weak to notice.** Keep `{on:'#clock', zoom:1.15}`, but start it at 6.6 s over 1.2 s and check that the clock labels ("dispatch time", "15 मिनट पहले") stay inside the frame at the end. Both labels should be at least 44 px.

The scene lasts 9.72 s: every time in it is between 0 and 9.72.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s089.html`: one `<section class="vs-scene" id="s089" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
