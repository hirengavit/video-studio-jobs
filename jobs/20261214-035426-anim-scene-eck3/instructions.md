# Fix animated scene s022

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s022" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s022), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s021.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s022.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from s021 holds, and each beat is on its word: "माँगने पर" at 1.74, the paper slip on "paper वाली SO slip", the system slip on "system से बनी slips", and the cross and "रोज़ ज़रूरी नहीं" on the last line. The scene's real point, system slips replacing the paper SO slip, is far too small. The monitor moved left but kept its full size (it still spans about x 130–1250), which leaves the right column only about 500 px wide. The paper-slip and system-slip icons are thumbnails. The "की जगह" label is about 16 px, unreadable on a phone. The "blank paper slip" shows as a bare square with an X, so it reads as a checkbox, not a slip.

1. Shrink the monitor as it moves. Use `move` by [-440, 0] together with a scale to about 0.78, so the panel fits x 120–1000 as planned. That frees the right column x 1080–1800.
2. Make the swap readable. Paper SO slip at (1240, 600) scale 0.9 and system slip at (1640, 600) at the same size. Their header lettering ("SO slip", "system slip") should be at least 40 px. The arrow between them is 6 px ink with a red head, and the "की जगह" label above the arrow is 40 px Noto Sans Devanagari.
3. Draw the blank slip as a slip: use the same paper-slip piece with an empty body at (1300, 880) scale 0.7, and draw the slate (#4b4f58) cross over it at 10.14.
4. Set "रोज़ ज़रूरी नहीं" to 44 px at (1620, 880), in ink or slate text with no grey pill, so it reads as the rule beside the crossed slip.
5. Dim the monitor's cash and documents rows to #6f6a63 at 3.6 ("साथ में"), so the eye moves to the right column for the slip swap.

The scene lasts 13.66 s: every time in it is between 0 and 13.66.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s022.html`: one `<section class="vs-scene" id="s022" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
