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

This scene departs from the storyboard and breaks the seam into s046. The table card sits empty for 6 s, then all ten commands pop in at once in a two-column, ten-row grid with text about 20–26 px, unreadable on a phone. s046 then shows a different single-column 5-row page with only row 1 filled, so the ten-command grid vanishes at the cut.
1. Rebuild the table as the storyboard's page 1/2, using the same layout s046 opens with: Command | काम header, one column of 5 rows (x 120–1800, rows about 64 px high, codes Inter Bold 44+, meanings 36+). Remove the CSCACM/CSCCAAC/CSCAOP/CSCAOPV/CSCAM column from this scene; those rows belong on page 2 in s047–s048.
2. Draw the 5 empty row lines with the header at 0.0 s, not 5.96 s, so the card isn't a blank box for 6 s.
3. On "CMISAOP" (~6.2–6.7 s) reveal only row 1 "CMISAOP". On "TD, MIS," (~8.9 s) write its meaning "खोलना: TD, MIS," and leave room for s046 to complete "…NSC, KVP". This way s045's last frame equals s046's first frame.
4. Make the chips under the title (TD, MIS, Certificates, SCSS) 32 px+ text in pills about 52 px high. They pop on their spoken words (0.18 / 1.06 / 2.0 / 3.24 s). Keep them in s045's last frame only if s046 also keeps them; otherwise fade them out before 9.5 s.

The scene lasts 10.96 s: every time in it is between 0 and 10.96.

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
