# Fix animated scene s177

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s177" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s177), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s176.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s177.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The #dispatch beat carries over cleanly from s176, and the "Sender: खाते वाला post office" chip lands on time. The cut to #status at 2.84 works, and VERIFIED (5.5) and COMPLETED (10.56) land on their words. But the status track is small and sits in the upper-left middle of an otherwise empty frame.
1. #status: scale the whole status track (VERIFIED pill, arrow, COMPLETED pill, caption) up by about 1.5 and centre it horizontally, so it spans roughly x 260–1660 at y about 520. That way the track fills the space under the header with even margins and isn't stuck at the left.
2. "छपाई + dispatch" caption under the arrow is about 26 px. Raise it to 36 px (Noto Sans Devanagari, ink #2b2622) and place it 24 px below the arrow so it doesn't touch the pills.
3. Move the "Response consume होने तक" label so it sits directly above the VERIFIED pill (left-aligned with it, 30 px gap) instead of centred at the top. It qualifies VERIFIED, and right now it reads as a separate heading.
4. The 2.94–5.39 s hold shows only the label on a blank canvas. Bring the empty status-track shell (both pill outlines in #ead9a8 and an undrawn arrow) in with the cut at 2.84 so the screen has its anchor. Keep VERIFIED's text and amber outline popping at 5.5.

The scene lasts 12.06 s: every time in it is between 0 and 12.06.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s177.html`: one `<section class="vs-scene" id="s177" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
