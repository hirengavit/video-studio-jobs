# Fix animated scene s237

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s237" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s237), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s236.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s237.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The storyboard says this scene is a cut that keeps s236's layout with rows 1-4 greyed. Instead the first frame is a different screen: the SO building is gone, the card is full width, rows 1 and 2 are renamed "जाँच पूरी", row 3 loses "Deposit में दिखाई रकम", the badges shrink into a tiny box, and all the text gets smaller. Viewers lose what was checked. (The automatic check calls the scene "frozen" because the moves are small.)
1. Keep s236's layout at 0.00 s: building and caption on the left, the same checklist card, the same row texts ("cash गिनना", "stamps की कीमत", "Deposit में दिखाई रकम → सच में cash में", "IPO stock सही") and the same SPM / Assistant pills. Only colour rows 1-4 to the grey supporting colour. Never replace them with "जाँच पूरी".
2. Make room for rows 5-6 by growing the card down (to y ~980), or by shrinking the row spacing a little and lifting the rows. Don't redo the whole layout. Keep the row text at 44 px or more; it is about 40 px now.
3. Give row 5 "Insured और सुरक्षित articles" its number "5" and the same row style as rows 1-4. Pop the small safe icon and "safe में" at ~4.0 s (voice "सच में safe में" 3.9-5.3 s) with a tick on the row's line.
4. Row 6 "Daily transaction report का closing balance" types at ~6.7 s; keep it to one line inside the card at row size, numbered "6".

The scene lasts 9.64 s: every time in it is between 0 and 9.64.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s237.html`: one `<section class="vs-scene" id="s237" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
