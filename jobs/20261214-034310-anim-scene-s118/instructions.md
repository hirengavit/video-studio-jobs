# Fix animated scene s029

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s029" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s029), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s028.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:india-post-delivery-van` (and `photo:india-post-delivery-van-cutout`, its subject cut out): a red India Post mail or delivery van on a street or outside a post office, whole van visible, side or three-quarter view (Mail Van) (shown in the scene before; use it where this scene continues that frame), 1920×1440; `photo:rms-mail-van-railway` (and `photo:rms-mail-van-railway-cutout`, its subject cut out): an Indian Railway Mail Service (RMS) mail van / postal railway coach on a train, side view, the coach clearly visible (Mail Service Coach), 1184×888. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s029.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Rows 8–9 arrive on their words, and the row 9 (RMS/TVP) highlight lands on "RMS और रेल वाली row" (6.2–8.4 s). Count against the screen notes: all 10 rows are present and every amount matches. Three problems:
- Row 10 arrives only at about 10.3 s, so the complete table holds for only about 3 s (to the s030 cut at 2.4 s). The notes ask for 6 s "from RMS और रेल वाली row" (6.2 s).
- Row 10's "कोई limit नहीं" is written in the left column ("Armed escort — कोई limit नहीं") with the amount column empty. Every other row puts its limit right-aligned in bold in the amount column.
- The RMS photo is a thumbnail of about 80 px, squeezed inside row 9 between the text and the amount, with an unreadable "RMS" caption.

1. Bring row 10 in with row 9: fade "Armed escort" in at 6.4 s, so the full table is complete from about 6.4 s and holds still to the cut (with s030's 2.4 s, that's about 6.6 s).
2. Move "कोई limit नहीं" out of the row 10 text into the amount column: right-aligned at x 1780, bold 44 px, like the other amounts. Row 10's left cell reads just "Armed escort".
3. Take the RMS photo out of row 9. Place it as a cut-out about 260–300 px wide (white border, 2° tilt, caption "RMS" 30 px or more, grey credit) in the title bar's row of photos beside the van, or overlapping the card's top-right corner. It must not cover any row text, amount or the "Line limit" header. Fade it in at 6.18 s.
4. If the van photo sits over rows 8–10 (per the s027 fix), move it up to sit beside the RMS photo by 0 s, before row 8's text, so no row is ever covered.
5. Keep the row 9 band as the only full-row highlight while the table holds. Fade the rows 5–7 word highlights to the plain row style at 6.18 s, so row 9 is the one thing in yellow.

The scene lasts 10.38 s: every time in it is between 0 and 10.38.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s029.html`: one `<section class="vs-scene" id="s029" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
