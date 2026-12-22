# Fix animated scene s213

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s213" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s213), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s212.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s213.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s212 matches (zoom back at 1.0, underline kept), and the chips pop on "ITPS", "registered", "parcels" and "6 महीने". The new Inquiry strip is the problem:

1. The text in the sand strip is too small for a phone. "Inquiry · पूछताछ: समय पर" and "compensation का हक बचाने को" are about 32 px, and the chips "ITPS / Registered / Parcels" about 28 px. Raise the strip to y 800–1040 (about 240 px tall): line 1 at 44 px (label in heading red, Hindi in Noto Sans Devanagari), and the chips 56 px tall with 40 px text. To make room, tighten the table rows from 108 to 96 px and move the table up 20 px. Don't remove the Sender / Addressee strip.
2. Show "Inquiry" as a term, English first with the Hindi beneath ("Inquiry" 44 px bold, "पूछताछ" 34 px), not as one run-in line with "समय पर". Then put "समय पर · compensation का हक बचाने को" on the right of the same strip.
3. The "6 महीने" chip reads "posting से 6 महीने", which is right, but it pops at 9.16, 0.3 s before the voice says "6 महीने" (≈9.5). Move it to 9.45.

The scene lasts 10.22 s: every time in it is between 0 and 10.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s213.html`: one `<section class="vs-scene" id="s213" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
