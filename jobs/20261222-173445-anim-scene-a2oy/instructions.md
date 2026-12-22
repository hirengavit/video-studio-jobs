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

**Components.** The storyboard asks for `recap-card` (Recap envelope): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: recap-card: title and seal number; 3 or 4 rows (English term, Hindi term, fact pill); pills can hold a date, a number or a short Hindi phrase.

## What to change

The current file is `inputs/current/s185.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The recap envelope is set up properly. Rows fade in at 0.34 s, pill 1 pops at about 5.7 s on "Sender का निर्देश" and the green tick draws at about 9.96 s, so the timing matches the voice and the still stretches are the intended holds. The problem is that the lettering inside the card is too small for a phone. The card fills the width, but its words don't: the pills, the Hindi lines and the flap strip are each about 24–30 px.
1. Pill text: raise "अवधि नहीं बढ़ाता" (and every pill on this card) to at least 44 px (weight 700). Widen each pill to run from about x 880 to x 1540, and make it about 72 px tall to fit the text.
2. Row terms ("Sender's instruction", "Dispatch note", "No instruction", "Advice of non-delivery"): raise them from about 40 px to 52 px. Raise the Hindi lines under them ("sender का निर्देश", "प्रेषण पत्र", "कोई निर्देश नहीं", "अवितरण की सूचना") from about 26 px to at least 40 px. To fit the larger text, make each row about 150 px tall: start row 1 at about y 470 and let row 4 end near y 1000, which uses the empty band at the bottom of the card.
3. Flap strip: raise "Parcel instructions" to 44 px and "RECAP · दोहराव" to 34 px, and widen the red strip to fit them. Make the seal number "4" at least 40 px with a seal circle about 64 px across.
4. Tick circles: make them about 56 px across (stroke 4 px) so the green ticks read on a phone.

The scene lasts 10.78 s: every time in it is between 0 and 10.78.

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
