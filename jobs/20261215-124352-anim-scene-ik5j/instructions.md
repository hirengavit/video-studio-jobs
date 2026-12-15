# Fix animated scene s066

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s066" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s066), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s065.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s066.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The build is right: CEPT tile → arrow "PMCs की मदद" → four help cards on their words → testing pills. The pop timings match the narration. Two things a viewer notices: the bottom tray shows four empty pill slots from 0.2 s to 9.5 s, and some lettering is far too small for a phone.

1. "procurement documents" in card 2 is about 22 px, half the size of "scope" and "agreements". Break it onto two lines ("procurement" / "documents") at the same size as the other card labels (44 px), and make the cards taller if needed. All four labels should match.
2. Don't show the empty bottom tray and its blank pill slots from the start. Fade the tray in at 9.40 together with the first pill "Field testing" (each later pill pops on its own word, UAT at 10.96). No empty slot placeholders.
3. Raise the pill labels to at least 40 px and size the pills so "Deployment testing" fits with 20 px padding (it overflows its pill in s067). Use four equal pills across x 120–1800 with 24 px gaps.
4. Optional: s065 ends on a big centred CEPT card and this scene starts with a small top-left tile. A 0.5 s `move` of the CEPT tile from centre to its left slot at 0.00 would join the two scenes cleanly.

The scene lasts 12.92 s: every time in it is between 0 and 12.92.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s066.html`: one `<section class="vs-scene" id="s066" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
