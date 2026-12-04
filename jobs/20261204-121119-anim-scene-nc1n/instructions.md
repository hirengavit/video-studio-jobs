# Fix animated scene s001

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s001" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s001), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Not found:** money-order-form-india (A real Indian money order form (India Post / Indian Posts and Telegraphs), the whole form visible with its parts, no private details legible). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s001.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The dashed line between the eMO screen and the post office (x 540–760, y 560) goes on with `draw`, so it ends solid, while s002 opens with it dashed: a visible flick at the cut. Replace `draw` at 5.34 with `reveal` {from: 'left', dur: 0.8} so the dash pattern stays the whole time.
2. "electronically" (48 px) starts right on the monitor's right edge and touches it (frames 7.2 s–11.8 s). Centre it over the dashed line: text-anchor middle at x 650, y 520, 44 px, so it clears the monitor (ends x 520) and the post office (starts x 760) by 20 px or more on each side.
3. Start the `type` of "electronically" 0.2 s after the reveal (5.54), so the line appears first and the word lands on "electronically" (voice 5.3–6.2).

The scene lasts 11.90 s: every time in it is between 0 and 11.90.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s001.html`: one `<section class="vs-scene" id="s001" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
