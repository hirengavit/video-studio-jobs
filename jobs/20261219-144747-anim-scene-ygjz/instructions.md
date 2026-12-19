# Fix animated scene s198

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s198" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s198), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s197.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s198.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Continuity at the seam: s198 "Continues: s197", but on the cut the number badges 1 and 2 disappear, the row text moves left, the "3 तरह" pill shrinks from a wide pill to a small one, and the pill text gets smaller. The new pill "institution + मकसद की शर्त" is about 36 px, below the 44 px minimum. The trap shot works: "Trap" label, the stamp lands, then the Hindi line, and "legal नहीं" is underlined on its word. But the stamp is small for the one idea on screen, and its text runs to the stamp's edges.

1. Start `#angle` exactly as s197 ended: keep the red number badges (1, 2, and add 3 for "Insect वाले अपवाद"), the same row text x, and the same pill widths. Make the new pill as wide as "3 तरह" (about 600 px).
2. Set the pill text for "institution + मकसद की शर्त" to ≥46 px in ink, with the same yellow fill at full opacity. Fade it over 0.4 s on "institution" (about 1.9 s) instead of the slow, pale fade.
3. In `#trap`, scale the key-fact stamp up to about 1.4 (about 840 px wide, y 330–750), with at least 40 px padding inside around "Duty doesn't legalise prohibition". Move the Hindi line to y ≈ 830 and set it to ≥56 px, so the frame isn't empty below y 600.

The scene lasts 9.38 s: every time in it is between 0 and 9.38.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s198.html`: one `<section class="vs-scene" id="s198" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
