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

1. The #term card is broken. At 4.7 s it shows the stamp card with a white inner panel and an empty circle on its left, with "normal" and the start of "Prema…" crammed beside them. There's no room for "Premature closure" at 96 px or for the Hindi line. Draw piece:stamp-term-card without the #window panel, at scale 1.5, centred x 390–1530 y 270–840. Centre the text on x 960: the "normal" pill 52 px at y 400, "Premature closure" white 96 px at y 560, "समय से पहले खाता बंद करना" #fde9a6 52 px at y 680.
2. Once the card is fixed, at 5.64 s put the slate strike across "Premature closure" (y 545, x 520–1400) and the slate cross at (1440, 400). The "not a normal premature closure" point then reads while the voice says it (4.5–6.8 s).
3. The 2% and 1% strikes are thin and hard to see on a phone (2.5 s). Use a 6 px slate #4b4f58 strike over each label so the "no deduction" beat on "कटौती भी नहीं" (1.2–2.8 s) is visible.
4. #claim fills only the upper-left two-thirds of the frame, with the Nominee and Legal heirs cards only about 270 px wide. Use the storyboard's sizes so the group fills the frame: left cards x 160–700 (Nominee y 260–480, Legal heirs y 560–780), the Accounts Office card x 1000–1760 y 300–700, and the "claim" pill at y 760.

The scene lasts 11.33 s: every time in it is between 0 and 11.33.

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
