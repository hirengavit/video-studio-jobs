# Fix animated scene s192

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s192" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s192), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s191.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s192.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The "2 · दो खास Record Offices" group at the end is far too small for a phone: "Record Offices" is about 24 px and "दो खास" about 32 px, squeezed into x 1330–1440 beside the Record Officer pill. Move the Record Officer pill left to x 300–1060 (same y 790–930), then put the yellow-edged "2" stamp at x 1140–1280 (a 140 px circle, numeral 72 px) with "दो खास" (Hindi 44 px, amber #8a5d00) above "Record Offices" (Inter 44 px bold, ink) at x 1310–1740, still stamping at 7.27 s.
2. The "Record Office" header card is smaller than planned (text about 48 px, card about 600 px wide). Set the text to 64 px white bold and the card to x 660–1260, y 190–300, so it reads as the heading over the three supply cards.

The card pops are on their words (forms 0.4 s, bags 1.1 s, stationery 2.3 s), the Record Officer pill and its Hindi land on "Record Officer", and the supply icons (form sheet, mail bag with seal, ink pot and pencil) are simple and in the kit's ink style.

Note (not a scene fix): the section label is cut off by the series pill ("…DAILY RE"), as in s191; that's the app frame.

The scene lasts 9.87 s: every time in it is between 0 and 9.87.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s192.html`: one `<section class="vs-scene" id="s192" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
