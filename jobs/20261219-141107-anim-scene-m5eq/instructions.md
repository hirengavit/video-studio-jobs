# Fix animated scene s314

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s314" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s314), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s313.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:gold-jewellery` (and `photo:gold-jewellery-cutout`, its subject cut out): Gold jewellery: a necklace, bangles or earrings laid out, whole pieces visible, plain background (Hair ornament, Bangalore, Karnataka, India, 19th century, gold and silver, Honolulu Academy of Arts) (shown in the scene before; use it where this scene continues that frame), 1920×1336. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s314.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The "frozen" note is a false alarm. The two green ticks (0.2 s, 1.2 s) and the emblem (about 2.0 s) all appear on their beats; they are just too small for the motion check to register. The seam with s313 matches: same layout and same push. One real flaw at the lecture's final hold:

1. The sign-off `insured-envelope-emblem` (scale 0.35 at x 1640, y 880) straddles the right card's bottom border: its lower edge and wax seals cross the card's outline and stick out below it, so the last frame looks like a misplaced sticker. Move it fully inside the card, below the chips, with even space around it (for example x 1660, y 930 with the base anchor, keeping its bottom at least 30 px above the card edge, about y 1000 after the 1.06 push). Or put it fully outside the card in the empty canvas under the jewellery cut-out. Keep scale 0.35 and the pop.
2. The "हिसाब" tick is squeezed into the narrow gap between the two chips, almost touching the "नियम" chip. Move the "हिसाब" chip about 30 px to the right, or draw each tick on the chip's right side, so each tick clearly belongs to its own chip.

The scene lasts 3.01 s: every time in it is between 0 and 3.01.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s314.html`: one `<section class="vs-scene" id="s314" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
