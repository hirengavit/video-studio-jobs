# Fix animated scene s373

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s373" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s373), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s372.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s373.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The scene's first point is "HACINT ज़रूरी है" (0–3.5 s), but after the flow and the chips shrink up, the green "ज़रूरी" stamp `#must` is ~28 px and the HACINT label ~16 px: unreadable on a phone. Shrink the flow and chips less (scale ~0.75 instead of ~0.5), or make `#must` a stamp of its own at 56 px or more beside the HACINT screen; Hindi must be at least 32 px.
2. During the 9.74 s push (1.0→1.06), the HACINT monitor and the "ज़रूरी" stamp slide under the series pill at the top right (frame 13.4 s). Aim the push at the ledger (`{on:'#ledger', zoom:1.06}`) and/or move the flow group down and left, so nothing touches the series pill at any time.
3. `#must` stamps at 1.82 s, but "ज़रूरी" is said at ~1.0–1.5 s, right after "HACINT". Stamp it at 1.0 s.
4. The ledger card (scale 0.8) holds only two lines in its top third and is otherwise mostly empty. Reduce its height or move the lines to the vertical middle, and set "HACINT सफल → तभी" and "Consolidated Interest Payment" to 48 px or more.

The scene lasts 13.50 s: every time in it is between 0 and 13.50.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s373.html`: one `<section class="vs-scene" id="s373" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
