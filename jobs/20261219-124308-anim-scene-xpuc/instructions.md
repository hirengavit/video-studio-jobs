# Fix animated scene s108

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s108" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s108), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s107.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s108.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

This scene is meant to continue s107 with a cut, but the first frame jumps. The envelope shrinks and re-centres, its "To / From / CITY · POSTCODE / COUNTRY" lettering disappears, and the table rows change from two-line to one-line rows. A viewer sees the picture reset mid-explanation. The stamp-area outline and the 74 mm row are on time ("Stamp की जगह", 0–3.7 s). The line-gap bracket is a tiny yellow mark that can't be seen on a phone, and the table text is small (about 30–36 px).

Fixes:
1. Seam: start from s107's last frame exactly. Keep the envelope at the position and scale it ended with (after the corrected s107 move), with its To/From/CITY · POSTCODE/COUNTRY lettering, the 15 mm margins, the 40 mm bracket and the 10 mm dashed zone. Keep the table rows in s107's two-line format, and only colour rows 1–3 to #6f6a63 at 0.0 s.
2. Line-gap bracket (5.74 s): draw it about 3× larger, as a yellow #f2b705 bracket (stroke 5) spanning the gap between two address lines, just right of the address block. Add a 40 px "1–5 mm" tag in #8a5d00 beside it, so "1 mm से ज़्यादा और 5 mm से कम" (6.3–10 s) shows on the envelope.
3. Table text: set "74 mm तक" and "1 mm < line gap < 5 mm" in 48 px bold ("74 mm तक" in #8a5d00 as the new item), and the descriptions ("stamp area, ऊपर right") at 36 px or more. Rows 1–3 keep their s107 size, just in grey.
4. Pulse "74 mm" (amount 0.14) at 4.56 s as planned, then hold. Nothing else moves until row 5, which keeps the screen calm.

The scene lasts 11.06 s: every time in it is between 0 and 11.06.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s108.html`: one `<section class="vs-scene" id="s108" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
