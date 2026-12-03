# Fix animated scene s078

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s078" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s078), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s077.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s078.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats land well: left tile on "सही delivery", right tile on "सही eMO payment", red card on "ज़िम्मेदारी", "Postman की" at 5 s, the sand band on "हर शक वाले case में", and the "पूरी पूछताछ" highlight. The still stretches are reading holds. Fixes are for type sizes and spacing.

1. The right tile's label has been squeezed: "सही eMO payment" renders at about 40 px against the left tile's 56 px, and the Hindi gloss "इलेक्ट्रॉनिक मनीऑर्डर" is under 32 px. Scale rupee-notes-bundle 1.2 → 0.9 and move it to x 1060 to free room. Then set "सही eMO payment" to 56 px like the left tile, and the gloss to 36 px #6f6a63 directly beneath it (about 1.3× line gap).
2. In the red card, "ज़िम्मेदारी:" and "Postman की" sit about 150 px apart, like two separate labels. Place "Postman की" 24 px after the colon so the line reads "ज़िम्मेदारी: Postman की". The two parts can still arrive at 3.86 s and 5.02 s. Centre the line in the card (x 960, text-anchor middle, measured at the full width).
3. The sand-band Hindi looks about 44 px; set it to the planned 52 px with 1.3× line height (lines at about y 830 and y 900) so "देने से पहले पूरी पूछताछ" reads as the takeaway.

The scene lasts 11.42 s: every time in it is between 0 and 11.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s078.html`: one `<section class="vs-scene" id="s078" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
