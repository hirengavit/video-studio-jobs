# Fix animated scene s231

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s231" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s231), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s230.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s231.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The automatic check called this scene frozen, but row 5 "सीमा पार" does arrive at 0.52, and the arrows at 6.06/7.52 and the label at 8.2 do appear. The list now holds all five reasons from the screen notes. The return idea on the globe doesn't read yet. The dashed return arrow runs almost on top of the solid inward arrow, so on a phone it looks like one tangled arrow, not "came in, goes back". The label under the globe is too small.

1. Route the dashed return arrow on its own path: from the India pin, curve it below the solid arrow-in (offset about 50–60 px lower at mid-arc, bending the other way). End it with its arrowhead about 30 px short of the arrow-in's start, so the two lines never overlap.
2. Make the label "Undeliverable inward → origin देश" 40 px as the storyboard sets (it is about 30 px now), Inter 700 for the English and Noto Sans Devanagari for "देश". Centre it under the globe at y 880–970, and if it doesn't fit in x 1260–1780, break it after "→" into two lines.
3. Draw the dashed return arrow in the highlight-amber #8a5d00, or keep it ink with a 4 px stroke and 14/10 dashes, so it is clearly distinct from the red inward arrow. Keep it drawing at 7.52, after the arrow-in (6.06).

The scene lasts 10.63 s: every time in it is between 0 and 10.63.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s231.html`: one `<section class="vs-scene" id="s231" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
