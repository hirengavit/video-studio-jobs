# Fix animated scene s309

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s309" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s309), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s308.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s309.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The builds match the voice: Receipts at about 1.3 s, Dispatches at about 2.1 s, the "Closing balance" highlight at about 3.1 s, each bag tag on its spoken name, and "अलग-अलग हिसाब" at about 7.6 s. The problem is size. The `form-register` is drawn about 760 px wide instead of the storyboard's x 420–1500 at scale 1.9. Everything written on it shrinks with it: "आवक", "जावक", "अंतिम शेष", and the tag Hindi lines "कैनवस थैले" / "नीले हवाई डाक थैले" are about 24 px, well under the 36 px Hindi minimum and unreadable on a phone. The "अलग-अलग हिसाब" label also sits on the book's bottom cover edge.

Fixes:
1. Scale the register up to about x 460–1460, y 250–860 (about 1.35× the current size), leaving y 880–980 free for the s311 summary band. Make the same change at the start of s310–s312 so the seams still match.
2. Raise "आवक", "जावक" and "अंतिम शेष" to 36 px, and "Receipts" / "Dispatches" / "Closing balance" to 44 px.
3. Widen the two side tags to about 300 px (x 130–430 and x 1490–1790). English goes to 40 px and Hindi to 36 px.
4. Move "अलग-अलग हिसाब" off the book cover onto its own pill just below the register (centred, y about 890), 44 px.

The scene lasts 8.80 s: every time in it is between 0 and 8.80.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s309.html`: one `<section class="vs-scene" id="s309" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
