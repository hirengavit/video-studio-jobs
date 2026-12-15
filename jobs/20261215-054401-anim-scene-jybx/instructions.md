# Fix animated scene s016

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s016" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s016), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s015.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s016.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The brace at x 1760 runs as one bracket from FSI down to MOH, so it also takes in the NI row (row 4). NI is one of today's three segments, not "applications और hardware". Replace the single brace with two ink braces, one beside row 3 (FSI) and one spanning rows 5–8 (CSI–MOH). Draw them at 6.62, 3 px ink, rounded ends, with the tag pointing at the larger one. NI must stay outside both braces.
2. Tag "applications और hardware": it sits in the table's footer next to "Source: …" and reads like part of the footer. Its outline is faint and the text is small after the table scale. Make it a filled sand pill (#f3ead6 fill, 3 px ink outline) with Noto 44 ink text. Place it just below the table's bottom edge, right-aligned under the brace (around x 1500–1780, y 1000–1050 within the safe area), or else over the right end of the source footer with the source text faded out first. It must never share space with the source line.
3. Camera: the planned {on: '#row-1', zoom: 1.35} doesn't happen; the frames stay wide. Push in over 0.8 s from 0.00 so "workforce तैयार करना, training" (highlight at 1.20) reads big. Then go back to wide over 0.8 s starting at 4.68, before the five rows turn grey.
4. Fade rows 3, 5, 6, 7 and 8 to supporting grey on "बाकी पाँच segments" at about 4.4 s, instead of after it. The voice starts the phrase at about 4.0 s.

The scene lasts 9.31 s: every time in it is between 0 and 9.31.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s016.html`: one `<section class="vs-scene" id="s016" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
