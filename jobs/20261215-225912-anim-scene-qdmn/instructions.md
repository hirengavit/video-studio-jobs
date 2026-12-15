# Fix animated scene s386

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s386" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s386), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s385.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s386.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

From 0 to about 3.4 s the screen shows only a one-line ink caption at the top left and a thin divider over an empty cream canvas. That caption also gives the whole answer ("लिखित application + card जमा") before the voice says it at 3.4–5.7 s. The calendar strip is small and its "अंतिम" label is far below 32 px.

Fixes:
1. First frame: give the scene its anchor at 0. Show `#application` (complaint-form-sheet) already at 0 s, pale or at about 40% opacity, and bring it to full at 3.36 with `pop`. Split the caption: "खाता बंद →" at 0, and "लिखित application + card जमा" fades at 3.36 with the form. Nothing should read "लिखित application" before 3.4 s.
2. Make the caption the screen's heading: heading colour #9e1b1b, about 48 px, at x 120, y 200, so it reads as the title rather than loose ink text.
3. Calendar strip under `#card-big`: scale it up about 1.6× (cells about 90×90 px) and set the "अंतिम" label to at least 36 px Noto Sans Devanagari, centred in the last cell. Draw `#last-day-circle` around that larger cell. The strip should run the width of the big card.
4. Right side composition: move `#card-big` and the strip down so the group (card, strip and `#valid-caption`) is centred vertically in y 220–1000, with `#valid-caption` at least 44 px. That fills the empty bottom third.
5. Keep `#card-small` at the same 3 px ink outline and corner radius as `#card-big`, so they read as the same card at two scales.

The scene lasts 11.32 s: every time in it is between 0 and 11.32.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s386.html`: one `<section class="vs-scene" id="s386" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
