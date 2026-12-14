# Fix animated scene s050

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s050" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s050), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s049.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s050.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The push at 5.40 is aimed off: at 6.7 s the row 6 agency cell sits at the left, "Infosys" is cut at the top and the right third of the frame is empty canvas past the card. Aim it with {on: '#row-6-agency', zoom: 1.5} so the cell is centred, and lengthen the move to 5.40 → 6.60 (inOut) so it no longer reads as a jump (check-note at 5.72).
2. The full name "Telecommunications Consultants India Limited" is still typing when the camera heads back, and at the wide end framing it is ~18 px on a phone. Start typing at 5.90 (cps 34) so it finishes by ~7.3, hold the 1.5 zoom until 8.0, then ease back to {on: '#agency-column', zoom: 1.2} by 8.5 as planned (not to full wide), so the name stays readable.
3. "TCIL" sits on the top rule of row 6 (at 5.2 s it touches the line under RSI). Lower TCIL so its cap top is 8 px below the row's top rule and set the two grey name lines at 1.2 line height under it, all inside row 6.
4. Let the camera fully arrive at its end framing at least 0.3 s before the cut, so s051's first frame is the same picture (s051 currently settles/shrinks in its first 0.5 s).

The scene lasts 8.50 s: every time in it is between 0 and 8.50.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s050.html`: one `<section class="vs-scene" id="s050" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
