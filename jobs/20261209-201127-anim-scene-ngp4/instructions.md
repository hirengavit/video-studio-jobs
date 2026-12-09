# Fix animated scene s005

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s005" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s005), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s004.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s005.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. 0–3.7 s: the kit row at scale 0.4 is a small strip in the middle of a mostly empty canvas while the voice says "थैलों और stationery के नियमों से चलता है". The chips "थैले" and "stationery" have no picture of their own. Raise the kit row to scale 0.8 (shelf at about y 700). Put a `special-mail-bag` (scale 0.5) above the "थैले" chip and a `stationery-bundle` (scale 0.6) above the "stationery" chip, and `pop` each with its chip (थैले at 0.2 s, stationery at 0.86 s).
2. The map rows are about 40 px in cards that have room to spare: each row uses less than half its card's width, and Hindi such as "Custody, सफाई और जाँच" is thin on a phone. Raise the row text to 46 px (Hindi line height 1.3) and the number badges by the same ratio, keeping the 140 px row pitch; the two-line rows (4, 7, 9, 10) still fit. Raise the title "इस lecture के 10 हिस्से" to 60 px.
3. The map `reveal` at 3.73 s happens as "इस lecture के दस हिस्से" starts (3.7–5.0 s), which is right. Keep the row stagger at 0.12 s so all 10 rows are in by 5.0 s, when "screen पर हैं" is said.

The scene lasts 11.47 s: every time in it is between 0 and 11.47.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s005.html`: one `<section class="vs-scene" id="s005" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
