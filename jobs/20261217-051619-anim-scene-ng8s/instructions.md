# Fix animated scene s143

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s143" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s143), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s142.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s143.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Lines 1–2 turn grey and line 3 arrives with "designated operators" highlighted on its word. The condition bar comes on "शर्त एक है" and the slate underline lands on "कम फ़ायदा". The timing is right, but the bar is squeezed into the bottom ~30 px of the card. "शर्त एक है" is about 24 px (the plan says 44 px), the second line is cramped against the bar's lower edge (and still faint at 7.4 s), and line 3 runs to within a few px of the card's right edge.

1. Start from s142's corrected layout: grey lines 1–2 at 46 px, in the same positions as s142's last frame.
2. Line 3 "national कानून इजाज़त दे, तो designated operators भी": 46 px. Wrap it after "दे," so neither row comes within 40 px of the card's right edge. Place it at y≈640.
3. Condition bar: a sand rect x 790–1790, y 760–890 (inside the card, ≥20 px from its edges). "शर्त एक है" 40 px amber #8a5d00 at y≈805. The second line "जनता के लिए UPU Acts से कम फ़ायदा …" 40 px ink at y≈860, with ≥18 px clear below it.
4. Re-place the slate underline under "कम फ़ायदा" at its new position (4–6 px below the text's baseline, the same width as the words).

The scene lasts 12.18 s: every time in it is between 0 and 12.18.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s143.html`: one `<section class="vs-scene" id="s143" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
