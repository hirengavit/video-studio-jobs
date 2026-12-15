# Fix animated scene s186

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s186" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s186), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s185.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Not found:** post-office-computer-counter (A post office counter with a computer terminal on it (screen and keyboard), India if possible, no identifiable faces). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s186.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The fade suits the change of section (SUMMARY → CLOSE). On the map shot, Navi Mumbai, then Mysore, then the WAN area, then CM light up on their words ("Navi Mumbai" at about 2.2 s, "Mysore" at about 3.5 s, "ढाँचा" at about 5–6 s). The slow 1.04 zoom keeps the whole map in frame and carries into s187. That part works.

The counter shot (0–2.1 s) is weak:
1. Physics and composition. The post-office building is small and stands right behind the large monitor, so only its red roof and name band show above the screen. The roof looks like it sits on top of the monitor. Fix: put the building (`po-building-icon`) behind the counter and make it fill the frame, at scale 1.4 or larger and about 900 px wide, centred around x 960 with its base on the desk line, so its walls and door show on both sides of the monitor. Put `computer-screen-panel` at scale 0.5 in the lower third, standing on the desk in front of the door, smaller than the building.
2. The monitor screen is blank, so "हर booking" has nothing to point at. Write a simple booking line on the screen inside the panel's group, e.g. "Booking ✓" in Inter Bold 44 px ink, fading in with the caption at 0.94 s. Also raise the caption "हर booking" from below the desk to sit just under the monitor (about y 900). Keep it at 48 px or larger.

Check note: the still stretch from 0.25 to 1.97 s is acceptable once the counter picture reads clearly (the caption lands at 0.94 s), and the map follows at 2.1 s.

The scene lasts 9.40 s: every time in it is between 0 and 9.40.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s186.html`: one `<section class="vs-scene" id="s186" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
