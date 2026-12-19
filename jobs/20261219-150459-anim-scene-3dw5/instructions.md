# Fix animated scene s253

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s253" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s253), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s252.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s253.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Timing is right: the footer "Export-promotion schemes imports भी बाहर" lands with the opening line, the chips land on "value", "personal use" and "gift का नाम", and "असली सामग्री" then "+ permissions ✓" land on their words. But the shrunk table is too small for a phone, and the bottom half of the frame is empty.
1. Table shrink at 0.78 s: scale it down less. Keep the card at x 160–1760, y 150–640, with rows about 80 px apart, English row text ≥ 44 px (about 36 px now) and the Hindi column ≥ 34 px (about 28 px now, under the kit's 32 px minimum). Keep the rows grey but readable, as the storyboard says.
2. The footer row "Export-promotion schemes imports भी बाहर": make it 44 px, on its own band at y 600–650 inside the card.
3. The chip row at y 700–960: scale up the three chips "value", "personal use" and "gift का नाम" to 52 px text, about 90 px tall, and spread them over x 160–1100. Use the slate fill (#4b4f58 text on a light slate chip) the storyboard asks for.
4. The arrow and the green card "असली सामग्री + permissions": enlarge the card to about 560×240 at x 1200–1760, y 700–940, with "असली सामग्री" at 60 px and "+ permissions ✓" at 48 px.

The scene lasts 14.02 s: every time in it is between 0 and 14.02.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s253.html`: one `<section class="vs-scene" id="s253" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
