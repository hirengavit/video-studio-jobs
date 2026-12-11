# Fix animated scene s236

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s236" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s236), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s235.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s236.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The 2.7 s screen shows all eight Savings Branch records at once in a 2-column grid. The text is too small for a phone (about 28–34 px), and every period is given away before the voice reaches it. The "अवधि" header also sits over a column of record names. Replace this grid with the storyboard's #sav-a layout, the same single-column table s237 opens on: header "Savings Branch · आठ records" with "1/2" on the right, record names in #col-record, period pills in #col-period, text at least 44 px.
2. Row 1 "special error book, SB branch" `reveal` + band at 3.6 s (the voice says it at 3.5 s); "3 साल" pill `pop` at 7.5 s.
3. Row 2 "special error book, PO certificates" `reveal` + band row 2 at 8.46 s; "3 साल" pill `pop` at 11.8 s; hold.
4. To answer "आठ records, table में screen पर" (1.7–3.5 s), show a small sand counter chip "8 records · 1/2 और 2/2" under the header at about 1.8 s (`fade`, 48 px text) rather than all eight cells. Remove the chip before row 1 arrives, or keep it out of the rows' area. The full list is still covered across s236–s238.
5. The last frame must match s237's first frame (rows 1–2 with "3 साल" pills, row 2 band, "1/2" in the header) so the cut to s237 doesn't jump. At the moment the whole table relayouts.

The scene lasts 12.72 s: every time in it is between 0 and 12.72.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s236.html`: one `<section class="vs-scene" id="s236" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
