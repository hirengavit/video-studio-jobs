# Fix animated scene s053

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s053" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s053), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s052.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s053.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The document card is right for the kit: Georgia exact text, source beneath, the highlight sweep on "compounded annually" on its word, then the सार and the chips "principal + ब्याज → maturity पर ही" on "principal के साथ, maturity पर ही". The cut to `#cmp` on "Annual compounding का मतलब क्या?" is clean, and the amber ब्याज block grows on "जुड़ा ब्याज". Readability is the problem. In `#cmp` the small labels are under the kit's 32 px minimum for Hindi. "साल के आख़िर" renders at about 28 px, and the ब्याज block label is small too. The whole comparison also sits in the top 40% of the frame.

1. Set "साल के आख़िर" to Hindi 36 px (line height 1.3) and move it to y 330 so it clears the bar top by at least 16 px. Keep the tick from it to the bar end.
2. Make the "ब्याज" label inside the amber block Hindi 38 px bold #8a5d00, and widen the block to x 1000–1220 so the word sits inside with padding.
3. Make the bars taller (row height 120, "साल 1" label Hindi 40) and move row 1 to y 400, so the comparison reads as the main element rather than a thin strip. s054's row 2 then sits at y 640.
4. In `#doc`, raise the quoted line to Georgia 60 and move the source to y 400. The card currently has a large empty white area under a modest-sized line.

The scene lasts 12.39 s: every time in it is between 0 and 12.39.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s053.html`: one `<section class="vs-scene" id="s053" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
