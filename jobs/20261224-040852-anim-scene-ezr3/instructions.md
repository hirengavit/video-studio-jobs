# Fix animated scene s223

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s223" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s223), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s222.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `step-list` (Step list): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: step-list: 3 to 4 steps (bilingual screens hold fewer); the closing chip (a rate with its quarter, a fee, a time limit) or drop it; move the highlight to the key word, written as its own text so the band fits.

## What to change

The current file is `inputs/current/s223.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The carry-over from s222 is exact, "SB-AOF" lands on time, and the shot to #chk lands on "रोज़". Problems: (a) "non-eKYC" is squeezed in under the highlighted line and touches the top of the consent-form sheet. (b) In step 1 a wide blank gap splits the line ("दोबारा try से पहले ______ status देखें"), which looks like a layout bug. (c) All four step frames appear empty at 4.7 s, and rows 2–4 stay blank for the rest of the scene (row 4 stays blank through all of s224). (d) The invoice sheet is small and alone in a wide empty strip.

1. Fix the text spacing in the step lines. Lay out "दोबारा try से पहले status देखें" as one continuous run (no reserved gap for the highlight; the highlight is drawn behind the words where they already are). Apply the same fix to step 2 ("Daily Transaction Report बनाने से पहले") so s224 inherits it.
2. Show each step frame only when its words arrive: at 4.72 s show the title, #inv and frame 1 only; frames 2–4 pop with their words (frame 2 at s224 2.16, frame 3 at 7.34, frame 4 in s225).
3. Move the right card's "non-eKYC" line up into the text block (directly under "किसी भी depositor का CIF", 48 px) and push the form sheet down ~30 px, so there is a clear gap between text and form.
4. Scale #inv from 0.8 to 1.2 and centre it in the space right of the step cards (x ~1680, y 610) so it doesn't look like a stray icon.

The scene lasts 10.28 s: every time in it is between 0 and 10.28.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s223.html`: one `<section class="vs-scene" id="s223" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
