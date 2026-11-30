# Fix animated scene s247

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s247" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s247), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s246.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s247.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam is good: the s246 card is carried, the zoom eases back and the card slides left as "customer" is said. The chips pop on POSA, PPF and SSA, and "खाता चालू रहे" gets its tick. The strip is struck and crossed on "नहीं है" (10.4 s). But the right column is cramped and too small for a phone, and the carried card's lines become unreadable.

1. The three chips are about 260×150 px, with Hindi at about 22 px wrapping to two lines. Make each chip 260×190 px at y 320–510, at x 960–1220, 1250–1510 and 1540–1800. Use 52 px for the English and 32 px for the Hindi, with no letter-spacing.
2. Move "खाता चालू रहे" and its tick to y 590 (52 px green), clear of the bigger chips. Put the tick right after the words (gap 24 px) rather than at a far column.
3. At scale 0.55 the carried card's "migration से पहले के" and "छूटे लेनदेन" come out at about 16 px. Use scale 0.65 (x 120–910) so "SB ORDER 15/2025" and the date stay legible, and let the small lines be a reference only. Don't grow them past what fits.
4. The bottom strip (y 720–900) holds a single line at 44 px in a big grey box. Set "हर scheme · हर closure case" at 56 px and draw the slate cross at x 1700 centred on the text line.

The scene lasts 11.42 s: every time in it is between 0 and 11.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s247.html`: one `<section class="vs-scene" id="s247" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
