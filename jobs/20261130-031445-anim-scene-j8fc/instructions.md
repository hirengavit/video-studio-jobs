# Fix animated scene s312

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s312" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s312), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s311.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s312.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
Row 1 is correct against screen-notes ("POSB TDS 194A, 194EE, 194N to 14 May 2025 → DDO"; the DDO comes in s313). The row strip and band arrive at 0.96 s on "14 May 2025 तक", and col 1 on "दर्ज POSB TDS" (3.5 s). The 3.7–6.45 s still is the reading hold.
1. 0–6.5 s: the header highlights carried from s311 ("कहाँ दर्ज TDS", "अवधि") stay lit while the row band is also lit, so two highlight colours compete. Clear the carried header highlight (fade 0.3 s) at 0.96 s, when row 1's band appears (or, if s311 switches to underlines, fade the underline).
2. Row 1 col 1: the Hindi line "दर्ज POSB TDS" renders small and grey, near or under the kit's 32 px minimum. Set it to 36 px, ink #6f6a63, at row top +105 as planned, with 1.3× line spacing from the English line.
3. Row 1 alignment: col 1 is top-aligned (English at about row top +40) while col 2 "14 May 2025 तक" is centred in the row. Put the English line at row top +55 as the storyboard says, and centre the col-2 date on the two-line col-1 block, so the row reads as one line across.

The scene lasts 6.50 s: every time in it is between 0 and 6.50.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s312.html`: one `<section class="vs-scene" id="s312" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
