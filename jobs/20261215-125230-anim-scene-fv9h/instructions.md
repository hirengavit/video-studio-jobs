# Fix animated scene s104

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s104" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s104), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s103.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s104.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Seam jump: s103 ends on white dotted stamp outlines with red "1" and "2" postmarks; at 0.0 they are suddenly solid red cards and the numbers are gone. Start s104 with s103's outlines and numbers, then fill each card on its name (card 1 fades to red with "Quick Book" at 0.0–0.3 s, card 2 at 1.2 s), and keep the "1" / "2" postmark as a small 56 px disc on each card's top-left corner.
2. "मेल बुकिंग" is already on card 2 at 0.2 s while "Mail Booking" hasn't typed yet (and "त्वरित बुकिंग" shows under a half-typed "Quick Bo"). Fade each Hindi line in after its English name finishes typing (Quick Book Hindi at about 0.8 s, Mail Booking Hindi at about 2.0 s).
3. The "Digital payment चालू ✓" chip is small (about 36 px) and jammed between the cards' bottom edge and the bulk band, touching both. Move the cards up 40 px (y 480–780), set the chip text to 44 px at y 840, and keep at least 24 px clear above and below it.
4. The bulk band slides in at 4.14 s, before "Bulk mail के लिए" (about 5.0 s). Move the slide to 4.9 s with the grid icon drawn just after; keep the 'Excel template' highlight on "Excel template" (about 6.9 s).

The scene lasts 8.82 s: every time in it is between 0 and 8.82.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s104.html`: one `<section class="vs-scene" id="s104" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
