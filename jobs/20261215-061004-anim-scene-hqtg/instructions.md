# Fix animated scene s089

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s089" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s089), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s088.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:vsat-antenna-dish` (and `photo:vsat-antenna-dish-cutout`, its subject cut out): A VSAT satellite dish antenna (small terminal dish on a mount) outdoors, whole dish visible (Ku and Ka VSAT antennas), 1920×1440. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s089.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Seam from s088 (fade, new screen) is clean, and the three column plates are there from 0.0. RF, VSAT and the dongle each land on their spoken word, and `highlight` 'device' at 11.92 is right on "device" (12.5). The still stretches flagged by the check are the voice explaining each column, so they're intended.

1. VSAT photo (column 2): the black dish shows a readable consumer-brand logo ("star…"). That is a product brand, not a generic VSAT terminal. Use a VSAT photo without a logo, or fall back to `satellite-dish-icon` (scale ~0.9, centred in column 2 at y ~520). If you keep a photo, add the kit's cut-out treatment: white border, soft shadow, 1–2° tilt, and a caption/credit of 32–36 px grey under it.
2. Grey Hindi lines "वायरलेस कनेक्शन" and "सैटेलाइट टर्मिनल" are about 38 px and pale. Raise them to 44 px in `supporting` #6f6a63 at full opacity (the kit floor is ≥ 40 px and they must read on a phone). Do the same for "device" in column 3: 44 px.
3. Column 3: the dongle sits loose beside the phone, small, and reads as floating. Rest it on the phone's lower edge, or place both on a shared baseline at y ~620. Raise `usb-dongle-icon` to scale ~1.2 so it matches the visual weight of the arcs and the dish.
4. Each column's content ends at about y 700, which leaves the lower ~240 px of every plate empty. Move icons and labels down ~60 px, or enlarge the icons by ~1.2, so each column is evenly filled.

The scene lasts 12.94 s: every time in it is between 0 and 12.94.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s089.html`: one `<section class="vs-scene" id="s089" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
