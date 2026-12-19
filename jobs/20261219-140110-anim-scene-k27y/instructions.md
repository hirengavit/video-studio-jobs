# Fix animated scene s059

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s059" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s059), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s058.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s059.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The eKYC chip lands on "eKYC". The cut to three cards falls on "तीन चीज़ें, तीन काम", and card 1 (ID icon, KYC, → sender की पहचान) builds on "KYC, sender को पहचानता है". The still stretches are intended holds. Two cards empty for the rest of the scene are what the storyboard plans: they fill in s060.

1. The #kyc sub-shot redraws the merchandise chip with the same overlap as s058: the parcel icon sits on the "M", and "डाक" touches the right edge. Give the icon its own 64 px slot and start the text at chip left + 88. Widen the chip to the text width + 120 px.
2. In each tall card (y 240–960), the content ends around y 760 and leaves the bottom third empty. Move the icon, term and job line down so they are centred vertically (icon centre at about y 420, term at y 600, job line at y 700), or enlarge the icon from about 290 px to 360 px wide. Apply the same positions to cards 2 and 3 so s060 matches.
3. The three empty cards draw at 4.22 s and card 1 fills only at 6.0 s. Start card 1's ID icon and "KYC" at 5.4 s, 0.6 s earlier, so the empty grid doesn't hold for almost 2 s before "KYC" is said at 6.0 s.

The scene lasts 8.78 s: every time in it is between 0 and 8.78.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s059.html`: one `<section class="vs-scene" id="s059" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
