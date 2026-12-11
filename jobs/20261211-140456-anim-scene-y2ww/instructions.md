# Fix animated scene s049

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s049" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s049), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s048.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s049.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s048 is clean, and step 2 turning bold at the start matches "दूसरा" at 0.0 s. Two problems: steps 3–5 already show their full text (including step 3's sub-line "सारे B orders, सिर्फ वही") five to twenty seconds before the voice reaches them, which breaks the kit's "nothing before the voice". The new grey sub-line is also too small for a phone.

1. Rows 3, 4 and 5: show only the numbered badge and the empty row (no text) for the whole scene. Each step's words arrive in its own scene (s050 step 3, s051 step 4, s052 step 5), as the storyboard plans. s048's last frame must match this, so it needs the same change.
2. Grey sub-line "हर जुड़े set की guidance book में" (step 2): raise it from about 28 px to 34 px Noto Sans Devanagari, #6f6a63, line-height 1.3, and make row 2 tall enough that it doesn't touch the row's bottom edge. Bring it in at 5.8 s ("हर उस set की"), with a 0.3 s fade-up.
3. Step 2's label jumps upward when the sub-line arrives (the layout changes during its reading hold). Set the label at its final position, with room for the sub-line, from 0.0 s.
4. The scene has no eased motion (still from 0.25 s to 5.6 s and from 6.1 s to 10.3 s, and the change snaps). Animate the bolding of step 2 and the sub-line's arrival over about 0.3 s (fade plus a 12 px rise), and keep everything else still.

The scene lasts 10.32 s: every time in it is between 0 and 10.32.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s049.html`: one `<section class="vs-scene" id="s049" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
