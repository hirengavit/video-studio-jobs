# Fix animated scene s165

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s165" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s165), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s164.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s165.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The definition shows wide gaps inside its lines ("criminal proceeds     or   terrorist financing,", "transaction has      unusual or unjustified complexity", "or   no apparent…"), because the coloured phrases are separate texts with padded positions. Write each line as one `<text>` and mark the phrases with `highlight`/`color` `words:` options (e.g. `[4.92,'color','#def-l3',{words:'criminal proceeds', to:'#8a5d00'}]`), so the sentence spaces normally.
2. The text fills only the left two-thirds of the card at about 40 px, and the lower third of the screen is empty for the whole scene. Use the storyboard's five line breaks ("…acting in good faith / has reasonable grounds to suspect criminal proceeds or terrorist / financing, or where the transaction has unusual or unjustified / complexity or no apparent economic rationale or genuine purpose"), in Georgia at 46px with line-height 76, so each line runs across the card (x170–1750). Make the card y180–760, with the source at y800.
3. The `color` changes on "criminal proceeds" and "terrorist financing" are hard to see, and in the motion check the scene reads as frozen. Use `highlight` (color #fde9a6, opacity 1) on those two phrases as well, at 4.92 and 6.98, so each spoken ground is marked the same visible way as "good faith" and "reasonable grounds".

The scene lasts 8.72 s: every time in it is between 0 and 8.72.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s165.html`: one `<section class="vs-scene" id="s165" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
