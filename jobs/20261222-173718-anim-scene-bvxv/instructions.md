# Fix animated scene s200

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s200" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s200), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s199.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s200.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from s199 keeps the layout. The cut to #claim lands on "अब insured claim बचाना", step 1 and step 2 arrive on their words, and "आपत्ति" is highlighted on time. The card's lower half is left for s201's steps 3–4, as planned. There are three problems:
- The opening note "AD न लिया हो, तब भी" under card 2's FREE pill is about 22 px green text pressed against the card's bottom border. It is the whole point of the first 3 s, and the kit says Hindi is never under 32 px and never touches an edge.
- After the cut, the right card stands empty from 3.27 to 5.63 s with no icon.
- The step texts are about 32 px in thin bars.

Fixes:
1. "AD न लिया हो, तब भी": set it at 34 px (`.hi`) in #8a5d00 on a soft yellow (#fde9a6) tag inside card 2, above the FREE pill. Move the pill down 20 px or grow card 2 to y 560–930, and keep the tag at least 16 px from every edge. `fade` it at 0.00 as now.
2. After the cut, bring the parcel-damaged-icon `draw` in at 3.60 (with "insured claim") instead of 5.63, so the left half isn't empty. Keep step 1 `pop` on "सामान कम या खराब" (about 6.20).
3. Steps: make each step bar 96 px tall with 40 px text (`.hi`) and a 48 px number disc. Put step 1 at y 330 and step 2 at y 440 inside the card, leaving y 560–800 free for s201's steps 3–4.

The scene lasts 10.87 s: every time in it is between 0 and 10.87.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s200.html`: one `<section class="vs-scene" id="s200" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
