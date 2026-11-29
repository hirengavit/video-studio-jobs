# Fix animated scene s129

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s129" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s129), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s128.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s129.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The envelope recap is the right look and the reveals land on their words: the "NSC" tag at ~6 s, "3 grounds" at ~8.8 s and "death" then "+ forfeiture" as they are said. The empty envelope for the first 5.8 s fits the "let's revise before going on" lead-in, and the automatic "frozen" note isn't a real problem, because the reveals are small fades. The layout is the problem, and the same fixes must go into s130–s132 so the cuts stay seamless.

1. Row 1 sits on the envelope's flap line. That line runs from the seal (960, 456) up to the right corner (1712, 264), and the "death" and "+ forfeiture" pills sit right on it at about x 1080–1490, y 390–425; the seal also crowds the row. Move the whole row block down: row tops at y 470, 595, 720 and 845 (125 each, so the last row ends by y 970 inside the envelope), with the divider lines moved to match. Put the pill column at x 1040–1580, which clears the seal (right edge x 1006) and the flap line (y 446 at x 1000), and keep the ticks at x 1640.
2. The text is too small for a phone: the pills are about 28–30 px and the Hindi lines under the row titles about 26 px. Make pill text 40 px (pill height 54, with a 10 px gap when two pills stack in one row) and the Hindi lines 36 px in warm grey #6f6a63. Keep the English row titles at 48 px bold.
3. Put the "NSC" tag inside row 1's group, to the left of "3 grounds" on the same line (tag at x 280–360, title starting at x 380), so the row moves as one unit and doesn't spill into the flap area.

The scene lasts 13.72 s: every time in it is between 0 and 13.72.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s129.html`: one `<section class="vs-scene" id="s129" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
