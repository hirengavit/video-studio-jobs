# Fix animated scene s017

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s017" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s017), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s016.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s017.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea reads: the bar fills to the limit, HO approves anything beyond it, and the record strip lands on "record". But the screen is built small. The bar card sits in the top half (about 1020×470) and the bottom half stays empty for 10 s. The badge captions are about 34–36 px, too small for a phone.

1. Enlarge the bar card to about 1100×560, centred at y 200–760. Scale the bar, its limit mark and the "सीमा" label with it, so "सीमा" is at least 40 px. Move the Superintendent and HO badges down to sit beside the card at its vertical centre (y ≈ 480). The record strip at y 790–980 still fits underneath.
2. Make the badge captions bigger: "तय करते हैं · हर office की अलग" and "आगे की निकासी: HO की मंज़ूरी" at 40 px (two lines each), and the Hindi role names (अधीक्षक, प्रधान डाकपाल) at 38 px. Widen both badges to about 340 px so the text doesn't touch the edges.
3. Make the "past the limit" part visible. At 5.30, draw the dashed extension as a 14 px thick grey (#6f6a63) dashed bar, the same height as the filled bar, running about 260 px past the mark. It is a thin hairline now. At 8.00, when the HO badge pops, draw a small arrow from the HO badge to the dashed part, so the approval visibly applies to it.
4. In the record strip, raise "हर SO को भेजे पैसे का record" to 44 px. Scale the `register-book` to about 1.5× so it reads as a book, not a red block.

The scene lasts 14.30 s: every time in it is between 0 and 14.30.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s017.html`: one `<section class="vs-scene" id="s017" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
