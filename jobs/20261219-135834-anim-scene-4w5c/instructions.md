# Fix animated scene s296

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s296" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s296), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s295.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:india-post-parcel` (and `photo:india-post-parcel-cutout`, its subject cut out): an India Post or Speed Post parcel with its postal label visible, whole parcel in view (RegisteredMailBarcode) (shown in the scene before; use it where this scene continues that frame), 1920×1259. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s296.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats are on time: "भारत" at 1.2 s, "liability" at 3.0 s, the 21.08 postmark on "21 August", and the countries on their words. The seam has two breaks, though. The refund row is swapped for the sand chip at 0.0 s and its tail "लागू instructions से" is left hanging under the chip. And the "21.08.2026" postmark lands on top of the parcel photo at 5.7 s, after which the photo just vanishes.

1. Seam: if the refund row gives way to the chip at the top, fade out "लागू instructions से" with it at 0.0–0.3 s. Alternatively, follow the s295 fix and carry the tail inside the row, so it leaves with the row. Nothing from the row may stay under the chip.
2. Parcel photo: if s295 still has it, fade it out at 0.0–0.4 s, well before the track and the postmark at 5.66 s. It must never sit under the 21.08.2026 ring or vanish suddenly.
3. Postmark "21.08.2026": use the same fix as s295 (the date inside the ring at 34 px with "2026" beneath, or a bigger ring), so no text crosses the ring.
4. Card "कुछ mail फिर शुरू" (9.12 s): lay out "Iraq · Kuwait · Lebanon" with even single gaps (no wide gap before each "·"), at 48 px. Give the title the correct colour at 40 px.

The scene lasts 12.04 s: every time in it is between 0 and 12.04.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s296.html`: one `<section class="vs-scene" id="s296" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
