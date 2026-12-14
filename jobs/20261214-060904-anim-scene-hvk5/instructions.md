# Fix animated scene s250

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s250" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s250), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s249.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s250.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The grey line never finishes its words: from 0.25 s to the cut at 2.42 s it shows only "system वाला ब्योरा:", and the planned "दोबारा manual entry नहीं" plus its slate strike never appear (the check saw nothing move from 0.25 to 2.21 s). Make `type` put "दोबारा manual entry नहीं" on the grey line at 0.38 s (dur ~0.8), then `strike` with `words: 'manual entry'`, colour #4b4f58, at ~1.5 s, so both finish before the 2.42 s sub-shot. The voice says "दोबारा manual entry नहीं" at 0.0–1.9 s, so this is the point of the opening beat.
2. Seam: s249 ends with "15 मिनट पहले" highlighted (#fde9a6 band), but in s250's first frame the band is gone. Start #stmt1 with the same highlight already drawn on "15 मिनट पहले" (set it at t=0 with dur 0) so the cut doesn't visibly change anything.
3. #stmt2 sits empty under its title from 2.42 to 7.26 s (about 5 s). Keep the title at 2.42 s, but bring the four ruled rows in with the card only, with no separate empty-card hold: fade the row lines in at ~5.4 s, when the voice says "SO के statement में", so the card arrives close to its first items. Row 1 still lands at 7.26 s.

The scene lasts 11.06 s: every time in it is between 0 and 11.06.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s250.html`: one `<section class="vs-scene" id="s250" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
