# Fix animated scene s248

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s248" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s248), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s247.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s248.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Row 5 and the trap line land on their words. But the trap bar sits on top of row 5, and row 5 plus the bar are much smaller than rows 3–4, so the scene's main takeaway ("Periods start from different events") is the hardest text to read.

1. The trap bar overlaps row 5: the row 5 chips are cut by the bar's top edge (y≈920). At 4.0 s, before the bar reveals, move the card up and compress it: animate the card and rows 1–5 up by about 40 px with row pitch 140 → 125 px over 0.4 s. Then row 5 ends by y≈880 and the bar sits clear at y 900–1000.
2. Row 5 text: "4 महीने · posting से" and "30 दिन · शिकायत या दावा से" are about 26 px in thin chips. Match rows 3–4: chips about 300×56 with 36 px text. Shorten the second chip to "30 दिन · निपटारा" and drop the separate "निपटारा" label, so the row fits.
3. Trap bar text: the English "Periods start from different events" and the Hindi "हर समय-सीमा अपनी अलग घटना से" are about 28 px. Make the English 40 px bold Inter (#2b2622) and the Hindi 36 px Noto Sans Devanagari, side by side as now. Sweep the soft-yellow #fde9a6 highlight band behind "अलग घटना" at 6.1 s so the highlight is visible (it barely shows now).

The scene lasts 8.65 s: every time in it is between 0 and 8.65.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s248.html`: one `<section class="vs-scene" id="s248" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
