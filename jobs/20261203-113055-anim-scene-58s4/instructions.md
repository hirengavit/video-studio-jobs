# Fix animated scene s220

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s220" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s220), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s219.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s220.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Seam and timing are right: "+ partner instructions" is added to the strip on "partner की instructions", the cut to #offices comes at 3.57 s, BO pops at 5.63 s and PO at 8.15 s on their words, and the slate cross and strike land at 9.85 s on "से नहीं होता". The new screen is too small to read on a phone, though.
1. Hindi labels "शाखा डाकघर" and "बिना computer वाला office" are about 20 px; set them to 34 px (Noto Sans Devanagari, line height 1.3) as the storyboard layout gives, and the English labels to 42 px Inter bold. Keep them as two lines inside x 160–540 and x 600–980.
2. Scale both post-office-icons up (one scale number) so each fills its box x 160–540 / 600–980, y 340–660. They now cover only about 280 × 170 px, which leaves the lower half of the left side empty.
3. Make the strip addition "+ partner instructions" read "+ partner की instructions" in Noto Sans Devanagari. The kit keeps only terms in English, and the voice says "partner की instructions".
4. Keep the strike-through on the labels, but leave the slate labels at full opacity (#4b4f58) under the strike, so the struck words stay readable for the 1.4 s hold before the cut.

The scene lasts 11.31 s: every time in it is between 0 and 11.31.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s220.html`: one `<section class="vs-scene" id="s220" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
