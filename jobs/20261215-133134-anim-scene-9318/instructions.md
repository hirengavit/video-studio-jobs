# Fix animated scene s246

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s246" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s246), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s245.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s246.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The flow shows the idea clearly (कर्मचारी → ESS + LMS → छुट्टी का form with type and अवधि), and each step lands on its words. The still stretches in the check notes are reading holds. Fixes:

1. In the shrunk ESS card at top left, "कर्मचारी स्व-सेवा" is about 28 px, below the kit's 32 px floor for Hindi, and "Employee Self Service" is about 32 px. Scale the card to 0.8, not 0.7, or keep 0.7 and set its Hindi line to 36 px inside the group, so the Hindi stays at least 32 px.
2. The flow row sits in the left two thirds (x 30 → 1720) with the bottom 30% empty. Centre it horizontally (even margins, 160 → 1760) and move it down to y 520 → 900, enlarging the three cards by about 1.2 so the form fields "type" and "अवधि" read at 48 px or more.
3. "apply" sits on the gap between the app card and the arrow, touching the card's edge. Put it centred above the second arrow (12 px above the arrow line, Inter 40, #6f6a63), and make the arrow 120 px long so the label fits its span.
4. At the cut the ESS card snaps from centre to top left (already moved at 0.2 s). Give the `move` a 0.6 s ease starting at 0.0 s so the seam reads as one card moving aside.

The scene lasts 8.92 s: every time in it is between 0 and 8.92.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s246.html`: one `<section class="vs-scene" id="s246" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
