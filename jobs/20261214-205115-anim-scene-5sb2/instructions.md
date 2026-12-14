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

"Data Centre" and "Disaster Recovery Centre" land on their words, and DCF arrives on "DCF" (4.6). Two problems:

- **The DCF stamp is crowded.** It renders as a small red label squeezed between DARPAN's tag and the "Data Centre" chip. It doesn't read as a tile that holds the two chips, and a stray dot-line appears under the tag at about 4.2 s.
- **The three header pulses don't happen.** They should land on "software solution, project segment, और अलग initiative" (5.8–9 s). The check found nothing moving from 4.4 s to 9.77 s, and no header changes in the frames.

1. **Redraw DCF as a tile that holds the chips.** Make it a perforated red stamp tile x 715–1205, y 640–960 in the "Project segment" column, with "DCF" (Inter 52, white) at its top (y 690). Put the "Data Centre" chip at y 730–800 and the "Disaster Recovery Centre" chip at y 830–900 inside it, both at Inter 36. Put the chips inside the tile's group.
2. **Give DARPAN's tag room.** Keep the DARPAN chip and its tag above y 600 so there is at least 30 px between the tag and the DCF tile. Remove the stray dots/ellipsis under "Rural ICT · RH + RSI".
3. **Make the header pulses visible.** At 5.82, 7.16 and 8.60 s, sweep a highlight band (#fde9a6) behind "Software solution", then "Project segment", then "अलग initiative". For each, fade the band in over 0.3 s and scale the header to 1.06 and back over 0.5 s.
4. **Move the highlight off the old header.** Remove the held highlight on "अलग initiative" left over from s066 at 0.0 s, so only the header being spoken is lit. Leave all three plain after 9.4 s, ready for s069.

The scene lasts 9.82 s: every time in it is between 0 and 9.82.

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
