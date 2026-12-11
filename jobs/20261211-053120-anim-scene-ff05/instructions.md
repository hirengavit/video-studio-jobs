# Fix animated scene s210

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s210" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s210), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s209.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s210.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The "back to wide" camera move at 7.74 shrinks the card and drops it into the lower half (card ends at y ≈ 470–930 with ~40 % empty canvas above it); the move adds nothing and unbalances the frame. Remove it: hold the medium framing from s209 for the whole scene (or ease to {on: '#checks', zoom 1.0} so the card stays vertically centred, y ≈ 200–960).
2. "एक bundle" is the idea of the last beat but the `work-paper-bundle` is a small icon stuck in the card's corner (≈ 180 px). Pop it at scale 0.8 to the right of the ticked lines (x 1450–1780, y 560–860) inside the card, label "एक bundle" at 44 px beneath, on "bundle" (≈ 11.6 s), with a short ink arrow `draw`n from the list toward it so "these papers go into one bundle" reads.
3. Line 5 has a wide gap between "abstracts पर" and "signature" (the underline band); close it to a normal word space so it reads "5 abstracts पर signature".
4. If s209 keeps lines 4–5 written in grey from the start (see s209 fix 1), turn them to ink on their words here (line 4 at 0.0, line 5 at 4.2) instead of fading them in.

The scene lasts 13.16 s: every time in it is between 0 and 13.16.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s210.html`: one `<section class="vs-scene" id="s210" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
