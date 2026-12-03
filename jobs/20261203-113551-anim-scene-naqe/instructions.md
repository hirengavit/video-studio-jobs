# Fix animated scene s239

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s239" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s239), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s238.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s239.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The idea reads well. The inward arrow is drawn on "inward remittance" (about 1.7 s), with "Inward remittance / भारत में आने वाला पैसा" under the globe. The dashed "सीधे" path runs from the India pin to the phone (left to right, which matches the money flow), and "UPI-enabled bank खाता" is written on its words. The problem is at the end: the phone-transfer piece's #arrow is drawn as a small arrow pointing up and out beside the phone at about 7.3–8.5 s. In an inward-money scene, it reads as money leaving the phone or as a stray mark. The phone screen also stays an empty outline from 3.8 s to 7.3 s. At the seam, the s238 globe already had its arrow, and here the globe starts without it. That's acceptable because the arrow is redrawn on "inward", but it is noticeable.
1. Don't draw the phone-transfer #arrow at 7.32 s; keep it hidden for the whole scene. Only the green tick on #screen lands there, so the last beat says "money arrived" and nothing points outward.
2. Move the green tick on #screen to about 7.6 s, on "पहुँचता है", and hold it to the cut with no other change.
3. Optional, for continuity with s238: start the globe with #arrow-in already drawn at a low opacity (0.35), then at 1.68 s `color`/`pulse` it to full instead of drawing it from nothing. That way the first frame matches the end of s238.

The scene lasts 8.56 s: every time in it is between 0 and 8.56.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s239.html`: one `<section class="vs-scene" id="s239" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
