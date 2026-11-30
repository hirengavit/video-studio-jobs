# Fix animated scene s057

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s057" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s057), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s056.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s057.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Seam (fade from the route board, route 2 highlighted) works: the "रास्ता 2" pill carries the idea over, and "September 2017" types on the date as it is said. NSE (6.52) and BSE (7.54) pop on their words. The still stretches are reading holds between reveals and are fine.

The real problem is the left "Professionals" card. It fades in at 2.42 as a full 940×700 white box and stays empty apart from its title for the rest of this scene and the first 6.7 s of s058, about 16 s. A viewer sees a big blank card while the voice talks about NSE/BSE (CRAFT: a card doesn't sit mostly empty while its items wait).

Fixes:
1. Left card (x 120–1060, y 290–990): at 2.42, bring it in with `grow` (axis y, origin top, to 0.25) instead of a full fade, so only the header strip (y 290–465) holding "Professionals / पेशेवर" shows. s058 grows it to full height when the chips arrive (see s058).
2. Right card: the "Listed companies" title is planned for 8.26 but the card, icon and NSE are already up from 5.36. Fade "Listed companies" with the card at 5.36 so the card never sits untitled with a lone "NSE" in it. Keep "के कर्मचारी" on its word at 9.62.
3. At 0.25 s the screen is only the pill, a partly typed date and the icon. Raise the typing speed of "September 2017" from cps 30 to cps 45 so the date is whole by about 0.4 s and the header reads as the anchor straight away.

The scene lasts 11.30 s: every time in it is between 0 and 11.30.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s057.html`: one `<section class="vs-scene" id="s057" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
