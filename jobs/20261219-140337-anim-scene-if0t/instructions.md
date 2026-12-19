# Fix animated scene s298

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s298" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s298), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s297.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:india-post-parcel` (and `photo:india-post-parcel-cutout`, its subject cut out): an India Post or Speed Post parcel with its postal label visible, whole parcel in view (RegisteredMailBarcode) (shown in the scene before; use it where this scene continues that frame), 1920×1259. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s298.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Band text shrinks at the cut. In s297 the band line "2 March 2026 से offices of exchange पर अटके items" is about 48 px at y≈910. At 0.0 here it is about 36 px and sits higher, so the sentence visibly jumps. Keep it the same size and position as s297's last frame: 48 px, the same x and y, and keep the underline under "offices of exchange".
2. The added line "→ लौटाए जा सकते हैं · शर्तों के साथ postage refund claim" is about 30 px and won't read on a phone. Grow the band to y 830–1000 (or move line 1 up to y≈880). Write line 2 at 44 px at y≈950 as one text, with no big gap between "हैं" and "· शर्तों". Fade the first part on "लौटाए जा सकते" at 0.0, and fade "शर्तों के साथ postage refund claim" at 3.00. Put the green tick right after the words (not at the far edge of the band), with a pop at 3.30.
3. #dated: the three postmarks (r≈50) look small in the 1400×720 card. Scale them to about r 70 at y 360 and spread them at x 620 / 960 / 1300, so the card doesn't sit mostly empty until 7.26.

The scene lasts 12.40 s: every time in it is between 0 and 12.40.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s298.html`: one `<section class="vs-scene" id="s298" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
