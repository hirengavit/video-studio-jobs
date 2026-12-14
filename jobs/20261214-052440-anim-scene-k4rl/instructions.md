# Fix animated scene s157

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s157" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s157), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s156.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:india-post-letter-box` (and `photo:india-post-letter-box-cutout`, its subject cut out): A red India Post pillar letter box standing on a street or outside a post office, whole box visible, front view (India Post letter box in Bhopal -1) (shown in the scene before; use it where this scene continues that frame), 1920×1440. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s157.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats are right ("नुकसान", the Postmaster's card, clearance ✓, "+ उसका समय" highlighted, "5 जाँचें"). But the card squeezes into the top-right corner over the earlier pieces, so by 7.7 s the screen holds nine items: the box, "रोज़ खाली", the clock, the card, "देर से clearance", the bar and van, "तय dispatch", "डाक छूट गई" and "नुकसान". The "5 जाँचें" badge sits on the card's bottom border, almost touching the grey "देर से clearance" pill below it.

Fixes:
1. Make the card taller, so the "5 जाँचें" badge sits inside it with at least 24 px clear above the bottom border. Or move the badge to the card's top-right corner, beside the heading. Either way, keep at least 32 px between the card's bottom edge and the "देर से clearance" pin label (move the card up or shift the pin label down by about 30 px).
2. When the card slides in at 1.82, `dim` the s156 pieces it doesn't need to the supporting grey at about 40% opacity: the "रोज़ खाली" pill, the clock, "देर से clearance" and "तय dispatch". Keep "डाक छूट गई" and "नुकसान" at full strength. This leaves the card as the one main element, as the kit's five-item rule asks.
3. The card holds only one line from 2.8 to 4.7. Size it for that line plus "+ उसका समय" from the start, with no tall empty bottom, and let it `grow` slightly when the badge arrives at 7.74.

The scene lasts 8.70 s: every time in it is between 0 and 8.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s157.html`: one `<section class="vs-scene" id="s157" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
