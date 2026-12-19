# Fix animated scene s188

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s188" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s188), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s187.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:india-post-parcel` (and `photo:india-post-parcel-cutout`, its subject cut out): an India Post or Speed Post parcel with its postal label visible, whole parcel in view (RegisteredMailBarcode), 1920×1259. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s188.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea lands: the ceiling applies to the contents, postage comes after, then the 5 kg lost parcel arrives on "अब 5 kg का खोया parcel", with the real parcel cut-out and its "5 kg" tag. The stills in the check notes are reading holds. The problems: the line "≤ 130 SDR (सामग्री पर)" is squeezed onto the stamp card's bottom perforated edge at about 30 px, partly over the card edge. And at the seam, s187's parcel outline disappears (fix that in s187).

1. Move "≤ 130 SDR (सामग्री पर)" off the card edge. Put it inside the white field under the formula, at y about 560, size 38 (Noto Sans Devanagari for the Hindi part), colour #8a5d00, with at least 16 px of clearance from the field's edge. Grow the field down if it needs room; the card ends at y 620.
2. "+ postage, बाद में" chip in the band: 40 px text, and place it right after the struck line with a gap of 40 px instead of at about x 1000, so the band reads as one line of thought.
3. Parcel cut-out: give it the kit's photo treatment, a white border, soft shadow and a tilt of 1–2°, plus a small grey credit caption (24–28 px) under it. Keep the "5 kg" tag at 38 px.

The scene lasts 11.11 s: every time in it is between 0 and 11.11.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s188.html`: one `<section class="vs-scene" id="s188" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
