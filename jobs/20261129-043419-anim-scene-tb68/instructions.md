# Fix animated scene s097

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s097" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s097), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s096.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s097.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea (permission first, then the amount) lands on time: cards at 5.78 on "पहले अनुमति", arrow, tick on "मिली", bar on "रकम", "कितना समय पूरा हुआ" at 11.88 on its words. The still stretches are reading holds and are fine. What hurts: for the first 5.7 s the screen is only one small line at the top of an empty canvas, the three reason icons are pale and small, and the bar's tick labels are too small for a phone.

1. Make the opening line the anchor: raise it from 48 px to 60 px and widen its sand pill to match, so that during 0–5.7 s it reads as the scene's statement rather than a caption.
2. Left card icons (lily, shield, gavel): scale 0.6 → 0.9 and draw them in ink #2b2622 with a 3 px stroke, not the pale grey. Spread them across x 220–800 at y 640, so the lower half of the card is no longer empty.
3. Duration bar tick labels "1 साल", "3 साल", "5 साल": 34 px → 40 px, ink #2b2622 instead of light grey, set 50 px below the bar (y 690).
4. Move "कितना समय पूरा हुआ" to y 840 at 48 px so it sits clear of the tick labels and fills the right card's lower part evenly.

The scene lasts 13.76 s: every time in it is between 0 and 13.76.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s097.html`: one `<section class="vs-scene" id="s097" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
