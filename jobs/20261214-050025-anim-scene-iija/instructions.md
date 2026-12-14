# Fix animated scene s118

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s118" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s118), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s117.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s118.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The seam (cut from s117) breaks continuity. s117 ends with a left-aligned heading, the Finacle/APT row inside a card with a red APT box and a yellow "Day End से पहले" pill, and track 2 as a line ending in a red CSMDAY flag with "से पहले". s118's first frame re-lays out all of it: a centred heading, white boxes, a grey "Day End से पहले", a beige bar with a CSMDAY pill, and "से पहले" gone. Open s118 on s117's exact last layout (heading at s117's x, the same card, red APT box, yellow pill, track line + flag + "से पहले") and make changes only after that.
2. Put the green tick on the flag at 0.98 s. Put the slate lock + "कोई लेन-देन नहीं" at 2.46 s to the right of the flag on the track, with the Hindi at least 36 px, fully inside the frame and touching no edge. Right now it is about 32 px and runs into the bar's right end.
3. At 3.60 s take track 1 (the Finacle card) `out` and pop the chips into the space it frees. If the track should become a compact bar, do it at this beat with a 0.6 s `move`, not as a jump at 0.0 s.
4. Lift "सही जुड़ें" to sit 20 px under the DTR sheet, clear of the track bar below (they nearly touch at 8.2 s), or place it to the right of the DTR at x 1560.

The scene lasts 8.98 s: every time in it is between 0 and 8.98.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s118.html`: one `<section class="vs-scene" id="s118" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
