# Fix animated scene s013

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s013" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s013), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s012.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s013.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s012 is clean. "Application" pops at 0.0 s on its word, and "एक खास काम" fades on "खास काम" (3.3 s). The APT box builds in step with the voice ("APT" ~7.5 s, "Advanced Postal Technology" 9.2 s, "application platform · मंच" ~13 s). Problems:

1. At about 4.6 s "Training" and "Implementation" vanish under the "IT 2.0 · बड़ा project" box, just after the voice said the project includes all four. Fix this by moving things, not deleting them. Keep all four chips, recolour their text to the supporting grey #6f6a63 at 4.6 s as the storyboard says, and place "IT 2.0" below them (y ≈ 740–950, free after s012's chip move).
2. "बड़ा project" appears with "IT 2.0" at 4.6 s, but the voice says it at about 6.0–6.6 s. Pop "IT 2.0" at 4.6 s and fade "बड़ा project" beneath it at 6.0 s.
3. The pill "application platform · मंच" uses about 28 px text, so "मंच" is under the kit's 32 px Hindi minimum. Set the pill text to 40 px (Hindi in Noto Sans Devanagari). Widen the pill to the APT box's width, or put "मंच" on its own line beneath.
4. The storyboard calls for `stamp-term-card` (postal-red, perforated edge, white English, #fde9a6 Hindi) for "IT 2.0" and "APT", but these are plain sand boxes. Use the stamp-term-card at scale 0.6–0.7 so the key terms match the other part and app openers.

The scene lasts 14.90 s: every time in it is between 0 and 14.90.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s013.html`: one `<section class="vs-scene" id="s013" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
