# Fix animated scene s356

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s356" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s356), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s355.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s356.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

It continues cleanly from s355. "serial no." and "1" come on "serial number फिर 1 से" (1.6–3.3 s), and the green tick comes on "verify कर ले" (8.3 s). The still stretches the check found are holds and are fine. But `#settle-card` lands on top of the register (from about 3.6 s): it covers the "initials" and "misc transactions / transfer entries" cells, and you can see "initials" sticking out above the card. The two grey lines at 9 s are about 30 px, sit inside the register's bottom margin over its red rule, and replace the "हर FY के अंत में बंद" pill.

1. Shrink the register group to scale about 0.8 and move it up and left (x ~140–1250), so its lower edge ends at about y 760. Then put `#settle-card` in its own space at x 1150–1800, y 780–960, as the storyboard says, without covering any cell.
2. Put `#grey-1` and `#grey-2` below the register on clear background (y ~860 and ~920, x 140–1100), at least 38 px in warm grey #6f6a63, and don't let them cover the register's margin rule.
3. Keep `#fy-tag` "हर FY के अंत में बंद" visible all through the scene (it belongs with the serial-restart fact). Don't take it away when the grey lines arrive.
4. Move `#serial-label` and `#serial-1` onto the register's left margin, inside its edge, so the "1" sits in the serial column rather than floating outside the card.

The scene lasts 9.32 s: every time in it is between 0 and 9.32.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s356.html`: one `<section class="vs-scene" id="s356" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
