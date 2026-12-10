# Fix animated scene s122

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s122" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s122), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s121.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s122.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea lands on its words: wrong office at 0.56, other route at 2.38, Rule 57 at 6.44. The still stretches are reading holds. The problems are overlap and size inside card 1.

1. The dashed detour path (drawn at 2.38) runs through the Hindi line "किसी दूसरे office भेज दिया": dashes cross "office भेज" from 4.2 s onward. Re-route the detour so it stays above the text, between the envelope and the "दूसरा office" box (keep it above the line's top minus 16 px). Or move the two Hindi lines 40 px lower so the path never touches them.
2. The "दूसरा office" label runs past the bottom edge of its small slate box and is clipped. Make the box about 30 % taller, or put the label under the box, at 32 px or more.
3. Text size for a phone: the Hindi lines ("किसी दूसरे office भेज दिया", "या तय route छोड़कर दूसरा route") and the ribbon "Postal Manual Vol. V · Rule 57" look about 24–28 px. Bring the Hindi lines to 34–36 px (the kit's minimum is 32 px) and the ribbon text to 30 px. Use the empty lower half of card 1 for the space: move the ribbon to the card's foot, y ≈ 840.

The scene lasts 10.18 s: every time in it is between 0 and 10.18.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s122.html`: one `<section class="vs-scene" id="s122" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
