# Fix animated scene s131

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s131" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s131), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s130.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s131.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. #scale (0.26–4.06): the slate "ठीक 10 kg" chip and the green "Above 10 kg" pill are the point of this beat, but they sit squeezed in the bottom-right corner. Their text is about 40 px and "ठीक 10 नहीं" is about 28 px, below the kit's 32 px minimum for Hindi. Make the slate chip text 52 and the green pill "Above 10 kg" 64 bold with "ठीक 10 नहीं" at 40. Spread them across x 640–1600 at y 920 so the pill is the biggest thing on that row. At 0.26, color the intimation slip and the RP-53 register to #6f6a63 so the eye goes to the correction.
2. #ipp: the parcel is small (about 300 px) and hangs in mid-air near the top centre, with a large empty middle. Scale `parcel-icon` to 2.0 at about (780, 330) and `place` it on a thin ink ground line at y 640 (or on the sand band), so it rests on something and fills the frame.
3. #ipp: nothing links the parcel to its two destinations, so "authorised person को या पते पर" doesn't read as an either/or. At 6.22, draw an ink arrow from the parcel down-left to the "Authorised person" chip. At 8.50, draw an ink arrow from the parcel right to the house. Fade "या" 44 between the two arrow heads at 8.0, which is when the word is spoken.
4. #ipp: make `doorstep-house` scale 1.0 (from 0.7) and the "पते पर" chip 56 (from 48), so the address option carries the same weight as the "Authorised person" chip.
5. Keep the bottom band at 11.42. Check that it still clears the enlarged chips by at least 24 px.

The scene lasts 14.18 s: every time in it is between 0 and 14.18.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s131.html`: one `<section class="vs-scene" id="s131" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
