# Fix animated scene s045

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s045" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s045), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s044.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s045.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The rows arrive on their words: "registered bags" at 0.46 s, "parcel articles → किन offices को सीधे" at 2.76 s, and "और किस तरह" with its underline at 7.98 s. The automatic check calls the scene frozen only because the fades are small: the screen does change on the words. The real problem is size. The row text is about 32–36 px (Hindi "किन offices को सीधे" about 32 px), the bag icons are about 60 px, and the yellow underline is a hairline. Everything sits on a narrow sheet with the left half of the screen empty, so on a phone the content of the scene is unreadable.

1. Match the enlarged sheet from the s044 fix: `registered-list-sheet` at about scale 2.1, x 900–1560, y 170–1000. Keep the first frame identical to s044's last frame.
2. Rows at 44 px (English bold) and 40 px (Hindi), each about 130 px tall: row 1 "offices → mail bags", row 2 "registered bags", row 3 "parcel articles →" with "किन offices को सीधे" on its own line beneath, row 4 "और किस तरह".
3. Draw the `insured-letter-bag` and `parcel-bag` row icons at about 90–100 px, right-aligned inside the sheet margin. They must not touch the row text.
4. Make the underline under "और किस तरह" a 6 px highlight #f2b705 stroke that spans the phrase, keeping its timing at 7.98 s.
5. Add a highlight band (#fde9a6) behind each row as it is spoken (0.46 s, 2.76 s, 7.98 s), moving it from the previous row, so the eye knows which line the voice is on.

The scene lasts 8.98 s: every time in it is between 0 and 8.98.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s045.html`: one `<section class="vs-scene" id="s045" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
