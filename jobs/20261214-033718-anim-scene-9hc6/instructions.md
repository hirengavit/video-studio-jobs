# Fix animated scene s004

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s004" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s004), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s003.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s004.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Rows 5–8 are already filled in by the end of s004 (11.2 s frame), but the voice only names them in s005–s006, and s005 opens with those rows empty, so they visibly vanish at the cut. Reveal only rows 1–4 here (8.39 s, stagger 0.3) and leave rows 5–8 as empty numbered slots, exactly as s005 starts.
2. Row text is about 30 px, and two-line rows ("Account bag बंद करना, रखना, खोलना", "HO से SO: account bag और SO slip") fill their pills edge to edge. That is under the kit's 32 px Hindi minimum. Raise the row text to 40 px (Hindi line-height 1.3) and the row height to 130 px, using the empty space under the rows (the card runs to y 980). Widen each column to about 780 px so the two lines keep 16 px padding.
3. The card heading "इस lecture के 8 हिस्से" and the empty discs arrive at 5.49 s, before the voice says "इस lecture" (≈5.9 s). Move the `#chapters` shot to 5.9 s.
4. Office shot: the cards pop at 1.18 / 1.80 / 2.86 s, ahead of "complaint" (≈1.5 s), "letter box" (≈2.3 s) and "currency notes" (≈3.4 s). Move them to 1.5, 2.4 and 3.3 s.

The scene lasts 11.23 s: every time in it is between 0 and 11.23.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s004.html`: one `<section class="vs-scene" id="s004" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
