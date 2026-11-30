# Fix animated scene s374

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s374" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s374), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s373.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s374.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The content is right: "Order number = number + साल + विषय" with "साल" and "विषय" highlighted on their words, the 05/2025 example chip, then "जारी होने की तारीख ≠ लागू होने की तारीख" with its example (issued 3 April, effective 2 April, which matches the screen notes). The problem is continuity with s372–s373, which this screen should copy ("Layout: as s372").

Fixes:
1. Heading: it reads "20 ज़रूरी बातें", in a larger size than on s372–s373, where it was "याद रखने वाली बातें" (52 px red, y 140–200). Use the same text, size and position, so the cut from s373 doesn't jump. If "20" is wanted, it belongs on all the key-point screens, not from screen B on.
2. Number badges: these are small red circles (about 40 px). On s372–s373 they were red perforated stamp badges (x 150–330, white Inter Bold 80). Use the same perforated badge for "4" and "5", with the slot text starting at x 380.
3. Slot 5: add the underline under "≠" at 8.38 s that the storyboard plans (one ink annotation, `draw` about 0.4 s, highlight colour #f2b705). At present the "issued ≠ effective" point gets no emphasis at all.

The scene lasts 10.03 s: every time in it is between 0 and 10.03.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s374.html`: one `<section class="vs-scene" id="s374" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
