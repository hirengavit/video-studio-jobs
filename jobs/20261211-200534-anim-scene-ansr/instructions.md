# Fix animated scene s305

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s305" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s305), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s304.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s305.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s304 is clean (same table, row 6 banded), and the '#perm' screen builds the three items on their words ("Order Book" 2.7, "token holders" 4.5, "documents" 7.6), with the red permission bar on "Head of the Circle" (9.2). The trouble is the first beat on the table.

1. Row 6 amber chip "case बंद होने के बाद" is tiny (about 22 px) and tucked into the record column under the row text, where it reads like part of the record's name. Move it into the period column of row 6 (#col-period, centred), at 34 px Noto Sans Devanagari, deep amber #8a5d00 on the #fde9a6 band. Put the "1 साल" stamp pill under it at the same size as the "3 साल" / "18 महीने" pills in rows 5 and 7.
2. Make sure the "1 साल" stamp lands at 1.33 s and holds at least 1 s before the cut at 2.45 (no sampled frame shows it). If the chip and stamp crowd the row, stamp at 1.1 s (when "1 साल" is spoken) so it holds about 1.3 s.
3. The spine and label lettering on the register-book ("Order Book", "Record Office") is unreadable at phone size. The card captions below already name it, so hide the spine text or scale it up so it doesn't read as noise.

The scene lasts 12.52 s: every time in it is between 0 and 12.52.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s305.html`: one `<section class="vs-scene" id="s305" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
