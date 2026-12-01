# Fix animated scene s037

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s037" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s037), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s036.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s037.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The #prem part works: the year tiles pop on "हर साल", the underline is on "साल 1", and the cut to the table lands on "benefit table". But #table appears at 5.21 s already holding all five rows with their labels and amounts, so ₹1,00,000 and every disability row show before the voice reaches them. s038 to s040 then blank and rebuild those rows, which makes them flicker at every seam. That is the jump at 5.23 s.

1. At the 5.21 s cut, show only the card, the title "PMSBY benefit table", the source line and empty row rules. Rows 1–5 (icons, labels and amounts) start at opacity 0.
2. Row 1 (icon and "Accidental death · दुर्घटना से मृत्यु") `fade` at 7.65 s, matching the voice's "Accident से मृत्यु" at 8.7 s. Leave its amount hidden: s038 counts it at 0.0.
3. Make the table readable on a phone. Row labels are about 36 px and amounts about 40 px. Raise the labels to 48 px and the amounts to 52 px bold, and the icons to scale 0.7. Widen the card to x 120–1500 so long labels like "दोनों आँखों की पूरी, अपूरणीय हानि" fit; rows stay 130 tall.
4. The year tiles' text ("साल 1 · ₹20") is about 36 px. Raise it to 44 px and the tiles to about 260×200, and spread them along the right column (y 560–760, as planned) below the Auto-debit chip.

The scene lasts 10.26 s: every time in it is between 0 and 10.26.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s037.html`: one `<section class="vs-scene" id="s037" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
