# Fix animated scene s308

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s308" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s308), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s307.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s308.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. Seam: s307 ends with "staff के apps" big and centred in the card, but s308 opens (0.2 s) with it small at the top, so the heading jumps at the cut. Start s308 with the heading at s307's position and size, then move it to the top over 0.4 s as row 1 "PMA" arrives.
2. Row 2's label reads "80 minute" (the voice and storyboard say "80 minutes"), and it sits on the card's left border and touches the bar. Write "80 minutes", put it inside the card at x ≥ card left + 30 px (or above the bar as its own label line), and start the bar ≥ 24 px to the right of the label's end.
3. "20 बाद में" shows as a small chip next to a long bar instead of the yellow part of a 60 | 20 bar. Draw the yellow segment as part of the same bar (one-third the width of the red part, growing from the left at 7.86 s), with "20 बाद में" inside it at ≥ 34 px, so the 60 + 20 = 80 split reads in proportion.
4. From 0.2 s to 5.2 s the card is about two-thirds empty below row 1. Draw the bar outline and the "80 minutes" label at 0.2 s in the supporting colour, then fill them on their words; or size the card to the rows present and grow it as rows arrive.

The scene lasts 11.72 s: every time in it is between 0 and 11.72.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s308.html`: one `<section class="vs-scene" id="s308" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
