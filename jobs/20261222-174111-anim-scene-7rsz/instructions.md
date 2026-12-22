# Fix animated scene s210

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s210" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s210), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s209.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s210.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The fade from s209 is correct, and the table arrives with its heads on "तीन अवधियाँ, screen पर" (6.09–6.43). Problems:

1. Text overlap at about 2.0 s: the Sender chip pops in on top of the "दोनों ज़रूरी" strip while that strip is still visible ("ों ज़रूरी" shows beside the chip). Finish the strip's `out` first (start it at 1.50, 0.25 s long), then `pop` the Sender chip at 1.80.
2. The Hindi under the chips ("भेजने वाला", "पाने वाला") is about 26 px, below the kit's 32 px minimum. Make the chips 110 px tall with the English term at 44 px bold and the Hindi at 34 px beneath it. The chips carry through s214, so keep the same y positions in later scenes.
3. From 0.2 to 6.1 s the screen is almost empty: one small strip at the top, and only one chip from 2 to 4.8 s. Make the "दोनों ज़रूरी" strip a centred band (x 140–1780, y 420–560, text 60 px) for 0–1.5 s, so the carried-over line has weight. Then move the two chips into their top-strip places as they pop.
4. The red "3" badge (7.33) is a small dot in the table's footer corner. Put it beside the heads (for example right of "कब से", 56 px badge), or drop the delay so it lands on "तीन" at 6.40 together with the heads.

The scene lasts 8.67 s: every time in it is between 0 and 8.67.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s210.html`: one `<section class="vs-scene" id="s210" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
