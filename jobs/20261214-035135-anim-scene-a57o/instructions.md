# Fix animated scene s040

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s040" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s040), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s039.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s040.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is right: row 2 ticks at 1.7 s, "Superintendent तय" arrives on its word at 2.3 s, and "फिर HO की मंज़ूरी" and row 3's tick land on "HO की मंज़ूरी". The problem is the pills. When a pill gets its second phrase, the text is squeezed onto two lines inside a pill of the same size, at about 26–28 px: "एक SO · Superintendent / की मंज़ूरी" and "Superintendent तय / फिर HO की मंज़ूरी". It can't be read on a phone, and the kit says never to shrink Hindi to make it fit.

1. Widen the row 2 and row 3 pills toward the empty middle of each row: start them at x about 900 instead of about 1190, ending at the same right edge (about 1700), so each is about 800 px wide. Keep their text on one line at 40 px: "एक SO · Superintendent की मंज़ूरी" and "Superintendent तय · फिर HO की मंज़ूरी". Use the same 40 px as row 1's "बेवजह नहीं".
2. If a phrase still doesn't fit on one line at 40 px, make that row taller (about 110 px) and set the pill as two lines at 40 px each, rather than shrinking the font.
3. Grow the pill's width over 0.3 s as the added phrase arrives (the text stays inside the pill's group), so the old phrase doesn't jump to a new size or position at 0.0 s and 5.64 s.

The scene lasts 8.52 s: every time in it is between 0 and 8.52.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s040.html`: one `<section class="vs-scene" id="s040" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
