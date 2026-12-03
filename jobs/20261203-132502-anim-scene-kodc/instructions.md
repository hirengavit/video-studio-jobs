# Fix animated scene s092

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s092" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s092), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s091.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `chapter-title` (Chapter title stamp): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: chapter-title: part number and total; English and Hindi title; subtitle; the icon in the stamp (post box, envelope, parcel, scales, building) and the small word beside the value.

## What to change

The current file is `inputs/current/s092.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The chapter title fades in cleanly, and the bag is drawn into the stamp on time. In shot #ban the chips arrive on their words (advertisements at about 6.4 s, handbills at 8.1 s, trade circulars at 9.5 s, notice at 12.3 s), and each one is struck after it lands. Problems: the chip text is small and sits in the chips' top-left corners, leaving most of each 560×290 chip empty. The Hindi lines look around 32 px in light grey. Once struck, the English terms are hard to read on a phone. The heading is in ink, not the kit's heading red, and the bag's crossed arrow is tiny.

1. Chips: centre the text in each chip. Set the English to 56 px bold (#4b4f58 once struck) and the Hindi to 44 px (#6f6a63) beneath it, with a line gap of about 1.3. Keep the strike line at 3 px so the word underneath stays readable.
2. Heading "Duty पर: जनता की ओर से कुछ नहीं बाँटना": set it to 56 px in heading red #9e1b1b, centred at y 220, so it matches the other headings in this lecture.
3. Crossed arrow: lengthen the dashed arrow so it runs from the bag's right edge (about x 470) to x 600, and draw the slate cross bigger (about 60 px across, 4 px stroke) so "नहीं" reads at phone size.
4. Bag: grow postman-bag-icon to fill its planned box (x 160–460, y 430–730; one scale number, about 1.25×), so it balances the chip grid.

The scene lasts 13.17 s: every time in it is between 0 and 13.17.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s092.html`: one `<section class="vs-scene" id="s092" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
