# Fix animated scene s281

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s281" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s281), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s280.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s281.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The three-step story reads left to right and lands on the words: "खोया" at 0, card 2 at 1.72 under "compensation", "मिल गया" at 4.48 under "मिल" (4.6), the loop arrow at 8.12 just before "लौटाकर", and the underline on "item लो" at 9.68. The Part strip is a clean opener. The problem is the small secondary text inside the cards.

1. Two sub-lines render at about 26–28 px, below the kit's 32 px minimum for Hindi and unreadable on a phone: card 2's "जिसे compensation मिला" (added at 5.80) and card 3's "(पूरा या हिस्सा)". Set both to 38 px Noto Sans Devanagari with line-height 1.3. Place each sub-line about 52 px below its main label's baseline so it doesn't touch the label above. Grow the cards by about 40 px (cards y 340–800) and move the band to y 840–980.
2. The pictures fill under half of each 480 px card. Scale `registered-intl-envelope` from 0.45 to 0.5 and the coin stack about 1.2×, centred in the top 60% of each card, so the story reads as pictures first.
3. Keep the soft-yellow highlight on card 2 at 5.80 behind the new sub-line only (it also tints "compensation दिया" now). One highlight on the new words matches the voice's "जिसे compensation मिला था".

The scene lasts 11.08 s: every time in it is between 0 and 11.08.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s281.html`: one `<section class="vs-scene" id="s281" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
