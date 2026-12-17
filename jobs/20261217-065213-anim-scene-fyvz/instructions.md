# Fix animated scene s306

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s306" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s306), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s305.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s306.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from half 1 to half 2 works, and all 7 rows are there and correct (IMPS, NEFT, RTGS, EFT, ECS, DBT, DCT). The NEFT and ECS highlights land on their words. The main problem is the ECS note: it is tiny (about 14px), crammed against the right edge over the end of the meaning column, and written as an English sentence ("Some papers write:"), which the kit doesn't allow (only terms appear in English). The Hindi meanings are also under the kit's 32px minimum.

1. ECS note: make the text "कुछ papers में: Electronic Clearance Service = वही ECS" at least 32px, on a #f3ead6 note panel. Put it below the table (a full-width strip at about y 960–1030, joined to the ECS row by a thin ink arrow), not on top of the meaning column. "Electronic Clearance Service" stays in Inter, the rest in Noto Sans Devanagari.
2. Note timing: move the note's `fade` from 7.84 s to 8.5 s, when the voice says "कुछ papers", so it doesn't show before the voice reaches it.
3. Meaning column: 32px Hindi with line-height 1.3, column about 860px wide, so "हर transfer का अलग, gross settlement" and "payment instructions की electronic processing" fit on one line, or at most two clean lines inside a row of about 112px.
4. Full forms: 30px; terms: 40px bold. Size the 7 rows to fill the card down to about y 940 (above the note), keeping the same column positions as s305 so the cut between the two halves feels steady.

The scene lasts 12.48 s: every time in it is between 0 and 12.48.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s306.html`: one `<section class="vs-scene" id="s306" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
