# Fix animated scene s176

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s176" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s176), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s175.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `myth-fact` (Myth vs fact): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: myth-fact: the myth (strike one word with words:, or the whole line dimmed), the Hindi wrong-reasoning line, the fact, the highlighted word, one or two reason lines (English + Hindi), the postmark word.

## What to change

The current file is `inputs/current/s176.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The myth card opens on "Option कहे कि", and "हर sender" lands on its word. But the line is written as three pieces with uneven gaps ("हर sender   अलग से  30 बार"). Worse, the correction is on screen for under a second: the strike, cross and "गलत" come at 5.14, the green fact at 5.60, and the cut to #example at 6.09. So the green fact is never readable, and it is the point of the scene.

1. Retime the trap to the words: strike "अलग से 30 बार", slate cross and slate "गलत" at 4.75 (on "तो गलत"). Write the green fact "एक beneficiary: 30 बार, सभी senders मिलाकर" at 5.10.
2. Move the #example shot from 6.09 to 7.05 (just before "एक beneficiary"), so the fact holds about 2 s. Put the grey kicker "एक example" on at 7.05 with the card, keep "एक beneficiary" at 7.59 and "इस calendar year में" at 8.95.
3. Make the myth line one evenly spaced line: "हर sender" and "अलग से 30 बार" as two `<text>` pieces with a single word gap (about 18 px), at 56 px. Or use one `<text>` with `strike` `{words: 'अलग से 30 बार'}`.
4. #example: the empty sand box under the card (the counter slot) sits blank from 6.09 to 8.95 and looks like a missing element. Draw the box together with the "0" at 8.95 (`pop` the counter group), or show "0" in it from the start in grey and turn it red at 8.95.

The scene lasts 10.23 s: every time in it is between 0 and 10.23.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s176.html`: one `<section class="vs-scene" id="s176" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
