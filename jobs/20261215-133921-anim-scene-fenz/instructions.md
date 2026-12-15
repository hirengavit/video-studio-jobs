# Fix animated scene s274

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s274" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s274), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s273.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s274.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Seam: s273 ends with the two panels and the trap banner at the bottom (y 820–980). s274's first frame has no panels and the banner already at the top, which reads as a jump. Start the banner at its s273 place and size (y 820–980, with the "₹10,000 की सीमा…" pill). At 0.10 s fade the panels out (0.3 s) and move the banner up to its top spot over 0.6 s (ease in-out), then type "सिर्फ इसी खाते की शर्त है".
2. The two chips don't match. "हर IPPB customer" is a large chip, but "हर app" is tiny (about 28 px text, unreadable on a phone). Give both the same chip style: about 520×110 px, 52 px text. Centre the pair under the banner (x 360–880 and 1040–1560).
3. The strike on both chips (5.40) doesn't show in any frame, and the chips are on screen for under a second before the cut. Make the strike clear: a 6 px slate line drawn over 0.3 s. Move the strike to 5.20 so it holds about 1 s before the #merchant cut at 6.36.
4. #trap leaves the bottom half of the frame empty. Put the bigger chips (fix 2) in the middle of the space below the banner (y ≈ 520) so the frame is balanced.
5. #merchant: the white right card is blank from 6.36 to about 8.4. Make the card appear with the shop icon (draw the icon starting 6.5), or bring the card in at 8.3 with the icon. "दुकानदार और businesses के लिए" stays at 9.47.

The scene lasts 11.55 s: every time in it is between 0 and 11.55.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s274.html`: one `<section class="vs-scene" id="s274" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
