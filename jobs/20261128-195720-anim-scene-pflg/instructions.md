# Fix animated scene s250

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s250" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s250), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s249.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s250.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Notes: the seam is right (it carries s249's envelope with row 1 ticked, and "Death" lands on the first word). The still stretches the check noticed (0.25–2.4 s, 2.6–5.3 s) are holds while the voice reads. The real problem is at the end: the row 2 tick starts at 5.12 s and the scene cuts before it draws. The last frame (5.3 s) and the first frame of s251's seam show only a faint dot where the tick should be, so the row never shows as done.

Fixes:
1. Move the row 2 tick earlier so it finishes on screen: start it at 4.55 s (duration 0.35 s), right after "पिछले महीने तक" ends (about 4.5 s). Then it is fully drawn by 4.9 s and holds to the cut.
2. Move the highlight on "पिछले महीने" from 4.70 s to 4.10 s (the voice says it from 3.9 s), so the highlight lands on its words and comes before the tick.
3. Give the bottom line "ब्याज: पिछले महीने तक" room above the envelope's bottom edge. Move the "Death" row group up by 30 px (term at about y 700 instead of 730), so the bottom line sits at about y 900 and not about 930 against the border at about 990. Keep "कोई कटौती नहीं" and the tick in line with the pill, as they are now.

The scene lasts 5.81 s: every time in it is between 0 and 5.81.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s250.html`: one `<section class="vs-scene" id="s250" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
