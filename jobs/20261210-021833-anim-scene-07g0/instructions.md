# Fix animated scene s098

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s098" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s098), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s097.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s098.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. Caption "अपने हिस्से के mail bags, dispatch के लिए" comes in only after the arrow (~5.8 s), but the voice says "अपने हिस्से के mail bags" at 3.0–4.7. Fade the caption in at 3.0 together with the bags (`pop` stagger 0.2 at 3.0 instead of 4.66), and keep the arrow `draw` + "dispatch" label at 5.76 on "dispatch के लिए तैयार".
2. At 2.64–4.66 the right half of #job shows only the bags' empty ground line, with no bags. Hide that ground line until the bags pop (put it in the bags' group).
3. #job leaves the top half of its white card empty: the bundle and bags sit at y≈420–520, and the whole space above them is blank under the "साथ में" kicker. Scale the bundle and the bags up about 1.3× and centre the row vertically between the kicker and the caption (row centre y≈560), so the picture fills the card.
4. Check that card 3 (special-mail-bag + "office के नाम आए bags में") is fully on by 0.8 s and holds until the cut at 2.64. If it only flashes, move its `pop` to 0.2 so it reads with "office के नाम आए bags में".

The scene lasts 12.13 s: every time in it is between 0 and 12.13.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s098.html`: one `<section class="vs-scene" id="s098" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
