# Fix animated scene s040

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s040" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s040), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s039.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s040.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s039 is exact. Rows 3 and 4 complete block 1, and every one matches the screen notes: Passbook for Lost or Mutilated Certificate ₹10, per registration; Dishonour of Cheque ₹100, distinct from cheque-book charges. Row 1's band, the "service fee" highlight on its word (7.0 s) and the underline on "minimum balance का charge नहीं" all follow the voice. The long still from 3.4 s to 10 s is a reading hold on a full table, which is fine.

Fixes:
1. Same column-1 overflow as s039: "Statement of Account or Deposit Receipt" runs right up to the Fee divider, and "Passbook for Lost or Mutilated Certificate" nearly does too. Wrap long English names to two lines, or cap the text width at 860 px (x 160–1020), keeping at least 30 px clear of the divider. Use the same column widths as s039 so the cut stays invisible.
2. Row 1 notes cell: "service fee; minimum balance का charge नहीं" touches the row's top line, and the underline at 8.0 s runs along the row's bottom border. Centre the note vertically in the row (36 px, line height 1.3) and set the underline 8 px under the text baseline, inside the row.
3. The tax chip "ज़्यादातर पर tax अलग" sits right under the series pill, almost touching it. Move the chip down so there's a 20 px gap (chip y ≈ 175–235, same x 1300–1800), and keep it clear of the table header at y 260.
4. Timing: the band on row 1 comes at 3.24 s, after "Duplicate passbook ₹50" has started (about 2.0 s). Start the band at 2.0 s, and keep the "₹50" pulse at about 3.6 s (on "₹50").

The scene lasts 10.06 s: every time in it is between 0 and 10.06.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s040.html`: one `<section class="vs-scene" id="s040" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
