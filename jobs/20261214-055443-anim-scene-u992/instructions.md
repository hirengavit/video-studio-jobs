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

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:iron-cash-chest-safe` (and `photo:iron-cash-chest-safe-cutout`, its subject cut out): An old iron cash chest or strongbox / office safe, whole box visible, front or three-quarter view (Safe, early 1800s, wood, iron - Old Colony History Museum - Taunton, Massachusetts - DSC03851), 1805×2400. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s220.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The wipe into the new Part works. The title stamp and the cut-out photo (white border, tilt, caption and credit) fit the kit, and the safes and chips pop on their words ("reserve safe" 2.0, "अलग safe" 2.6–3.1, the chips on सरकारी पैसा / नोट / stamps / cash receipts). The still stretch from 10.39 to 14.1 is the reading hold. Problems:

1. The two `office-safe-two-locks` are drawn with #door hidden, so they read as empty open shelf frames, not iron safes. This sets up s221's padlocks on open shelves. Show the closed door with its two keyholes (#door, #lock-1, #lock-2 visible; #inside hidden) on both safes.
2. The safes are small (about 280 px wide) with a dead gap between them and the photo (x ~900–1180). Scale both to 0.75 and set their centres at x 300 and x 720 (bases still at y ~860). Set the labels "Reserve safe" / "Daily safe" at 44 px bold and the Hindi under them at 36 px.
3. The chip text on the sand strip is about 32 px. Make the chips 64 px tall with 44 px text, and keep the strip within y 920–1000.

The scene lasts 14.15 s: every time in it is between 0 and 14.15.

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
