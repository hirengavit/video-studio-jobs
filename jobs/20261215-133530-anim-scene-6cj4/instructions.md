# Fix animated scene s257

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s257" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s257), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s256.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s257.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam is a hard jump: s256 ends with the ink phone (screen "Dak Sewa") at left and a big Dak Sewa term card. At 0.0 s257 drops the phone and redraws the term card smaller and in a new place. The storyboard only says the browser leaves. For the rest of the scene everything is packed into the top-left and top-right; the bottom ~40% of the frame (y 640–1010) stays empty.

1. Keep s256's layout at 0.0: phone (`mobile-phone-icon`, same x/y/scale as at the end of s256, screen word "Dak Sewa") and the term card at the same size and position. Only `out` the browser window, its caption, the arrow and "अपना customer app" pill. Don't re-lay out the card at the cut.
2. Put the "Upgraded · Dak MITRA के साथ launch" tag under the term card and the "24 घंटे · हर दिन" clock badge below it. Place the feature chips in the storyboard's box (x 1000–1820, y 620–960) or as a column right of the phone, so the content fills y 150–1010 with even margins instead of ending near y 560.
3. Chip 4 "Post office / PIN Code खोजना" uses smaller type (~32 px) than chips 1–3 (~48 px). Give it the same size: make the chip wider (or two lines inside a taller chip), with Hindi at ≥40 px. Don't shrink the text to fit.
4. Make the "Dak MITRA के साथ launch" line ≥44 px (it reads ~40 px now), and widen the tag card to suit.

The scene lasts 12.26 s: every time in it is between 0 and 12.26.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s257.html`: one `<section class="vs-scene" id="s257" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
