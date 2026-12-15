# Fix animated scene s147

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s147" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s147), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s146.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s147.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam is good: the table moves up and dims on the cut. The flow lands on its words: Closure → Linked POSA at about 2 s, the screen chip at 4.9 s, "Net रकम" at about 7.5 s, "+ Penalty" at about 9.5 s. But the scene's actual point (where the money goes, and what the system shows) is a thin strip squeezed against the bottom edge. The dimmed table still takes about 75% of the frame. The bottom margin is only about 30 px, "Net रकम" sits at the top of an oversized grey chip, and while "Linked Post Office Savings Account" wipes in it shows cut-off words ("Post Offi", "Accou").
1. At 0.3 s, scale the table down to about 0.75 and move it up, so it ends around y 560. That frees y 640–960 for the flow strip.
2. Make the three strip cards about 150 px tall, with text at least 48 px ("Closure", "Linked Post Office Savings Account" on two lines, "Net रकम + Penalty"). Keep an even 60 px margin at the bottom and sides.
3. In the right chip, scale the screen icon up to about 0.6 and centre the "Net रकम" / "+ Penalty" text block vertically next to it. Reserve both lines' space so "Net रकम" doesn't sit at the top of an empty box before Penalty arrives.
4. Change the POSA card's entry from a left-to-right wipe to a 0.4 s `reveal` (fade + rise) of the whole card group, so a cut-off half-word never shows.

The scene lasts 9.86 s: every time in it is between 0 and 9.86.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s147.html`: one `<section class="vs-scene" id="s147" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
