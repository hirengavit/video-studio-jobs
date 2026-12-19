# Fix animated scene s023

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s023" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s023), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s022.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `chapter-title` (Chapter title stamp): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: chapter-title: part number and total; English and Hindi title; subtitle; the icon in the stamp (post box, envelope, parcel, scales, building) and the small word beside the value.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:aerogramme-real` (and `photo:aerogramme-real-cutout`, its subject cut out): a real aerogramme (air letter sheet), folded, address side with its printed stamp and airmail border, whole item visible, no readable private address (Aerogramme unfolded, outer view), 1698×2400. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

**Not found:** m-bag-printed-matter (A canvas postal mail sack (M-bag) of printed matter with its tag, whole bag visible). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s023.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The divider works: the emblem, the title reveal, and the Hindi title underlined on "छह तरह के items". The cut to the list at 3.78 s comes on "पूरी list screen पर". All six items from the screen notes are there and complete (Letters, Postcards, Printed papers, Aerogrammes, Literature for the blind, M-Bags), each landing on its word. The problem is size: the rows use small type in a card with room to spare.
1. Rows #row-1..#row-6: English 48px bold (from ~38px) and Hindi 38px (from ~32px), with line-height 1.3. Put the Hindi on the same line after " · " for every row, as in rows 1–4. Row 5 currently puts it beneath, which breaks the pattern. If "Literature for the blind · दृष्टिहीनों का साहित्य" doesn't fit, wrap it for that row only.
2. The list card sits empty from 3.78 s to 5.96 s while "पूरी list screen पर" is spoken. Bring #row-1..#row-4 in from 4.5 s (stagger 0.25), on "आम letter-post items".
3. Photo captions ("Aerogramme", "M-Bag"): 32px (from ~22px), and add the small credit line under the aerogramme photo, as the kit's photo rule asks. The M-Bag is the drawn fallback and needs no credit.
4. Photo cards: give the photos a 1–2° tilt and a soft shadow (paper cut-out, per the kit), so they don't read as empty white boxes.

The scene lasts 12.60 s: every time in it is between 0 and 12.60.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s023.html`: one `<section class="vs-scene" id="s023" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
