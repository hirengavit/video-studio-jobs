# Fix animated scene s106

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s106" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s106), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s105.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:post-office-counter-scale` (and `photo:post-office-counter-scale-cutout`, its subject cut out): A post office counter with a letter or parcel weighing scale on it, counter and scale clearly visible, no identifiable faces (HK Sheung Wan Post Office 上環郵局 Des Voeux Road Central 322 West Exchange Tower Nov-2013) (shown in the scene before; use it where this scene continues that frame), 1920×1440. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s106.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from s105 is clean (same envelope, chip and title). The CAPITAL-letters callout and the highlighted CITY · POSTCODE / COUNTRY lines land on "capital letters" (5.4 s), and the gentle push to 1.05 is fine. Most of the scene's words are too small for a phone. The callouts sit in a narrow 260 px column at about 30 px. The "To" and "From" labels and "CITY · POSTCODE / COUNTRY" are about 30–34 px, and they are the very things the voice is teaching.

Fixes:
1. Callouts: widen the column to x 1480–1820 and set the callout text to 44 px ("Roman letters" bold heading red with "0–9" in ink beneath at 40 px; "CAPITAL letters" bold with "+ postcode" at 40 px). Size each card to its two lines and stack them at y 300 and y 470.
2. Address-block lettering: set "To" and "From" at 44 px bold heading red, and "CITY · POSTCODE" and "COUNTRY" at 40 px or more in Inter bold caps on the #fde9a6 band. Shorten the grey rules to fit, keeping the block inside the envelope's right half.
3. "POSTCODE underline" at 6.34 s: use `underline` with `words: 'POSTCODE'`, colour #f2b705, width 5, so it reads as its own mark on "सही postcode के साथ" (7.3 s). Right now only the band shows.

The scene lasts 12.34 s: every time in it is between 0 and 12.34.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s106.html`: one `<section class="vs-scene" id="s106" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
