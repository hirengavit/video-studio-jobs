# Fix animated scene s068

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s068" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s068), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s067.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s068.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from s067 is clean. The bag sitting on the counter scale reads well and rests properly, and the "=" carries the matching idea. The stills from 1.96 s to 4.4 s and from 4.89 s to 7.34 s are fine reading holds. The problems are the size of the new lettering and a gap on the left.

1. In the fifth row, "ताला" is about 24 px and "leather bag" about 20 px, too small for a phone and under the kit's 32 px minimum for Hindi. Make the row as tall as the others, with "ताला" at 36 px, and put "(leather bag)" at 28 px Inter beside it, not squeezed underneath. If it doesn't fit, widen all five check tags by the same amount.
2. Between about 7.0 s and 7.58 s the open account bag on the left has gone and the memo has not yet arrived, so the left third is empty. Have the account bag `out` at 7.4 and the memo `pop` at 7.5 in its place, so one replaces the other. The memo should arrive on "memo of remittance" (7.2–8.8).
3. The memo card is small and its lines are tiny ("Sub-Account Assistant" about 20 px). Scale it to about 1.5×, so it matches the scale-plus-bag group in height. Write "Remittance Memo" at 44 px, put "धन प्रेषण ज्ञापन" at 32 px beneath it (the kit's key term with its official Hindi), and set "Sub-Account Assistant के पास" to at least 32 px.
4. Use the "=" as the scene's one annotation: `draw` it at 8.9 on "मिलाता है", a beat after the memo lands, not on the same frame as the memo's pop.

The scene lasts 9.84 s: every time in it is between 0 and 9.84.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s068.html`: one `<section class="vs-scene" id="s068" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
