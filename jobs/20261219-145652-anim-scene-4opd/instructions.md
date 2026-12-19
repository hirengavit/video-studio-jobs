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

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:antique-coin` (and `photo:antique-coin-cutout`, its subject cut out): an ancient Indian coin (a Gupta or Kushan gold coin, or a punch-marked coin) in a museum, front view, sharp (Coin of Chandragupta II) (shown in the scene before; use it where this scene continues that frame), 330×330. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s231.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The first half works: "75" lands on "75 साल" and the push to row 1 with the "= 100 ✓ अंदर" chip matches "ठीक 100 साल भी". The cut is clean against s230. At 6.2 s, though, the antiquity card shrinks uniformly to about 55 %. That makes all its text 20–30 px (chips, Hindi lines, "75 years or more"), with empty space under it, and the Section 3 sheet has a blank dashed circle.

1. When the card condenses at 6.21, scale it to about 0.8, not about 0.55. Place it at x120–980 and keep it vertically filling y170–960 (centre it at y ~565) so its text stays ≥ 40 px. If it doesn't fit, condense the width only by re-flowing the chips into two rows rather than shrinking the whole card.
2. Remove the empty dashed circle at the Section 3 sheet's bottom-right, or fill it: a `round-postmark` with "1972" in the centre band, stamped on at 8.0. An empty ring reads as a missing piece.
3. Raise the "= 100 ✓ अंदर" chip text from about 32 px to 44 px. It is the point of the line "ठीक 100 साल भी… अंदर है".
4. The Section 3 sheet's lower half is empty until s232. Move the "antiquity / art treasure" line and the "export" underline area to the sheet's middle (y ~560–700), and make "antiquity / art treasure" 48 px.

The scene lasts 11.55 s: every time in it is between 0 and 11.55.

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
