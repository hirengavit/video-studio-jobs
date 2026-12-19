# Fix animated scene s185

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s185" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s185), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s184.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s185.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats land on their words (bees 1.9, leeches 2.8, silkworms 3.9, line 5.9, chip 9.1) and the long still stretches are reading holds on a calm slide, so that's intended. The real problem is space: card 2 is laid out so that s186 has no room left. s186 has to reflow the whole card at 0.5 s (icons, line and chip all jump up), and that jump is visible at the seam. Card 2 is also only about 520 px wide, so the English names under the icons come out at about 32 px, below the planned 44 px.

Fixes:
1. Pack card 2 tighter now, so s186 can add its two items below without moving anything. Heading at y 330–390 (2 lines). Icon row centred at y 440 with labels at y 500. "Harmful insects को खत्म करने वाले जीव" at y 560–630. The "सिर्फ insect control के लिए" chip at y 680. That leaves y 760–990 free for s186's institutions chip and Drosophilidae line.
2. Raise the icon labels (bees, leeches, silkworms) to 40–44 px. Shrink the gap between the icons, not the text. If they don't fit in one row, put the labels under the icons in two lines rather than shrinking them.
3. Keep the Hindi line and the chip text at 36 px or more, with 1.3 line height (kit: Hindi never under 32 px). Widen the line's text box to the card's full inner width (about 480 px) so it still wraps to two lines at most.

The scene lasts 11.58 s: every time in it is between 0 and 11.58.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s185.html`: one `<section class="vs-scene" id="s185" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
