# Fix animated scene s185

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s185" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s185), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s184.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s185.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The "bags and mail list go into the transit bag" beat barely reads: the two small bags and the list sheet are tiny (about 60 px), sit up by the heading (around x 520–590, y 380) on no surface, and vanish within about 2 s. Draw them at scale 0.5 (each about 200 px tall) resting on a floor line to the right of the transit bag (x 860–1080, y 720–920; the right side is empty until 5.4 s anyway), then `place` each into the bag mouth (about x 550, y 330) on its word: bag 1 at 0.4 s, bag 2 at 0.8 s ("bags"), the list at 1.6 s ("list"), each clipped or faded as it passes the rim.
2. The transit bag already shows a red seal on its neck from the first frame, but the bag is only closed and sealed in s186 (where a second seal then gets stamped above it). Hide the piece's own seal in this scene (opacity 0 on its seal element via `update`, or cover it with a bag-coloured patch) so the bag reads as open and unsealed.
3. After the items go in (about 2 s) nothing moves until 5.5 s while the voice says "Transit bag, हमेशा": add a slow push-in on the transit bag from 2.0 s to 5.0 s (`{on: '#transit-bag', zoom: 1.08}`, whole bag and heading kept in frame), easing back to wide as "हमेशा … के सामने" fades in at 5.46 s.

Note (not a scene fix): the fixed section label "PART 8 · MAIL GUARD, HEAD MAIL GUARD और MAIL AGENT" runs right up against the series pill; that is the app frame's layout for long Part names.

The scene lasts 10.76 s: every time in it is between 0 and 10.76.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s185.html`: one `<section class="vs-scene" id="s185" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
