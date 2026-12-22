# Fix animated scene s080

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s080" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s080), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s079.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `recap-card` (Recap envelope): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: recap-card: title and seal number; 3 or 4 rows (English term, Hindi term, fact pill); pills can hold a date, a number or a short Hindi phrase.

## What to change

The current file is `inputs/current/s080.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The fade into the recap envelope fits the kit's rule for recaps. Row 1 colours in and its pill pops at 5.6 s, on "7 free दिन", and the tick at 8.72 s lands on "8वें दिन से". The "frozen" note is just the scene's static reading hold, which is intended.

Problems:
- Readability fails on a phone. The rows are squeezed into the lower part of the card on about a 112 px pitch.
- The Hindi translations under each term are about 24 px, well below the kit's 32 px minimum. Row 4's "डाकघर से स्वयं प्राप्त करने वाली डाक" wraps onto a second line that drops below the row's divider.
- The pill text "7 दिन · charge 8वें से" is about 28 px.

1. Use the full card height for the four rows: start row 1 just under the seal (about y 470) and end row 4 at about y 930, so each row is about 115–120 px tall. Shrink the title strip and the "RECAP · दोहराव" line slightly if needed. Don't drop any row.
2. Set the English terms to Inter 44 px bold, and the Hindi beneath to 'Noto Sans Devanagari' 34 px in #6f6a63 with 1.3× line height. Give the term column a text width of about 760 px so row 4's translation "डाकघर से स्वयं प्राप्त करने वाली डाक" stays on one line inside its row.
3. Enlarge the pills: text 38 px weight 600 (Devanagari font on the Hindi), height about 60 px, right-aligned to end about 40 px before the tick circle (x about 1540). Keep the `pop` at 5.6 s.
4. Keep the rows not yet spoken in grey (#6f6a63) and turn row 1 to ink only at its `color` at 5.6 s, as the storyboard says. On the sheet, all rows look nearly the same tone.

The scene lasts 9.26 s: every time in it is between 0 and 9.26.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s080.html`: one `<section class="vs-scene" id="s080" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
