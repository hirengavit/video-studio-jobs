# Fix animated scene s150

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s150" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s150), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s149.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s150.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea ("accounted on the date actually received") is right, but the screen is too full and the new elements collide.

1. The "असल में मिलने की तारीख़" postmark (5.4 s) is a red rectangle covering the HO building's door, and its circle overlaps "ये हालत समझाती है". Use the `round-postmark` piece (about 240 px across) with the band text inside it, and place it clear of the building, below HO at x 1400–1660, y 600–840. Before it stamps, fade the "साथ वाली report" label away (or move it as in s149).
2. The chip "entry मिलाई" (1.6 s) overlaps the "अगले दिन" calendar and its label, and the dashed report↔bag link it should label isn't visible. Draw the dashed ink link from the next-day report up to the bag first (1.6 s, 3 px dashes), then put the chip at the link's midpoint, at least 20 px from any other label.
3. At about 10.6 s the strip's old text "दिन का काम ख़त्म होने से पहले" leaves a faint ghost above the strip (y ≈ 1080) while the new text shows. Use `swap` in place on the strip: the old text out by 0.25 s, then the new text in at the same position.
4. Declutter for the stamp: at 3.34 s, when the calendars grey, also fade the "SO report / हिसाब इसमें" group and the "पहले" tag to 35% in the supporting grey, so the postmark is the one strong element.
5. Highlight the postmark's band at 8.7 s with a soft #fde9a6 sweep behind the words, not a recolour of the whole stamp.

The scene lasts 13.60 s: every time in it is between 0 and 13.60.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s150.html`: one `<section class="vs-scene" id="s150" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
