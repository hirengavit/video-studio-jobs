# Fix animated scene s013

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s013" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s013), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s012.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s013.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Seam: #case3 at 0.00 doesn't match s012's last frame. The top chain and the heading "एक-दूसरे पर टिकी" vanish. The office jumps up-left and a link line and a data-centre icon appear that weren't there. The monitor doubles in size, and the training board drops below the office. Rebuild #case3 so it is exactly s012's final frame: same chain, same heading, board at x 360, same office and monitor positions and scales. Then the only change before 1.76 is the slate cross popping on the monitor's entry rows at about 0.3 s, on "सही नहीं होंगे".
2. #tiles: the tile labels are in two strengths. DCF, NI, FSI, CSI and RSI are dark, while RH, MOH and CM are pale, and CM is one of today's three segments. That emphasis means nothing yet and confuses the viewer. Set all eight tile labels to the same ink #2b2622 when they are shown at 1.76; the DCF, NI and CM lighting belongs to s014.
3. Definition strip: the strip and "Silo =" sit empty from 7.5 s to about 9.2 s, while the voice already says "Silo मतलब, project का एक" (7.7 s). Start the words on the definition text at 8.0 s instead of 9.20, so the text arrives with the voice. Keep the highlight on "अपनी ज़िम्मेदारियों" at 11.48.
4. #tiles framing: the tile block stops at about y 600 and the strip is at y 900, which leaves a big empty band between them. Scale the segment-tiles-8 group up to about 1.15 (one scale number) around its centre, keeping it inside x 140–1780, so the eight tiles fill the space down to about y 850.

The scene lasts 12.70 s: every time in it is between 0 and 12.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s013.html`: one `<section class="vs-scene" id="s013" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
