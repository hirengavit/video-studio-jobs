# Fix animated scene s236

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s236" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s236), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s235.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s236.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam with s235 is clean. Row 4 "IFS", its gloss and the pill "UPU software" land on "IFS, UPU का International Financial System" (about 1.6 s). But "· eMO network" and the row 4 tick only appear at about 7.9 s. The voice says "payment eMO network से" at about 5.5–6.4 s, so they come about 2 s late. They also land on the same beat as the row 5 write "Urgent / Normal", so three things change at once. That's why the check notes show a still from 1.98 s to 7.91 s.
1. Write "· eMO network" in the row 4 pill at 5.34 s (on "eMO"). It now arrives at about 7.9 s.
2. Tick row 4 at 6.96 s, before row 5 starts, so that tick and the row 5 write don't share a frame.
3. Keep row 5 "Urgent / Normal" at 7.42 s, with "अत्यावश्यक / सामान्य" at 7.92 s and the pill "2 / 30 दिन" at 8.42 s ("30" at 9.48 s), so every change gets its own beat.
4. Tighten the pill text spacing: one space before "·" ("2 / 30 दिन · 5 /") instead of the wide gap that shows now. Use the same spacing in the row 1 and row 4 pills.

The scene lasts 12.90 s: every time in it is between 0 and 12.90.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s236.html`: one `<section class="vs-scene" id="s236" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
