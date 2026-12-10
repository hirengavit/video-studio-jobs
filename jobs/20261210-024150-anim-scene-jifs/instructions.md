# Fix animated scene s182

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s182" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s182), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s181.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s182.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The #van part continues s181 exactly. The cut to "Receipt कहाँ?" lands on its words (3.9 s), and the cross plus "mail list नहीं" land at 6.4 s on "जहाँ mail list नहीं है". The problems:
- The "authorised officials" pill overlaps the bottom-right corner of the wagon's sand box.
- The receipt-book lettering is far too small for a phone: "bag receipt" is about 20 px, "Receipt book" about 28 px, and "office या section" about 30 px.
- The mail-list sheet is small, with a big empty area under the heading.

1. Move the "authorised officials" pill right and down so it clears the wagon box by at least 20 px (start x ≥ the box's right edge + 20, y ≈ 650). Make the right card's arrow end at the van door, not under the pill. Text at 40 px.
2. On the `form-register`, set "Receipt book" to bold 40 px and write "bag receipt" on row 1 at 40 px (not the tiny Inter line now). If the left page can't fit it, scale the register to 1.6 and let the text run across the page's width.
3. Raise "office या section" above the arrow to 40 px in supporting colour (#6f6a63), centred over the arrow.
4. Scale `registered-list-sheet` from 0.8 to 1.1 (keep its centre near x 330, y 500) so the crossed mail list and its "mail list नहीं" chip fill the left side, with even margins to the book.

The scene lasts 12.69 s: every time in it is between 0 and 12.69.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s182.html`: one `<section class="vs-scene" id="s182" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
