# Fix animated scene s063

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s063" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s063), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s062.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `exam-trap` (Exam trap): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: exam-trap: the banner sentence, the two cards' labels, names, Hindi lines and stamp numbers or short codes (up to about 4 characters), which card is the trap, the underlined words, the remember bar.

## What to change

The current file is `inputs/current/s063.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The equation shot (employer ✗ + recognised degree ✓ = PLI मिल सकता है) is clear and builds on its words. The slate cross is on "पात्र न हो", the green tick on the degree and the pill on "मिल सकता". The cut to the exam-trap banner at 7.84 lands on "Exam में यहाँ".

Fixes:
1. The sand remember bar (y 905–990) already shows "दोनों तारीखें अलग-अलग याद रखें" at 9–11 s, before any voice says it. s065 then writes "दो अलग विस्तार · अलग-अलग तारीखें" into the same bar at 1.86, so two texts would share one spot. Draw the sand bar empty in #trap and remove that text from this scene; s065 fills it.
2. The heading "रास्ता 3 · अलग रास्ता" is centred and in a serif-looking face, unlike every other screen in this part (left-aligned at x 120, y 225, kit heading font). Set it to x 120, text-anchor start, class "heading hi" ('Noto Sans Devanagari', bold, 52, #9e1b1b), and add the `policy-shield-icon` at top right as in s057–s062, so the screen keeps the same frame.
3. In #trap, the space between the banner and the bar (y 380–880) is completely empty from 7.84 to the end (about 4 s). Fade both empty card outlines (L x 120–880, R x 1040–1800, y 380–880; R with its #f2b705 border) at 8.74 on "दो तारीखें", so the two-sided trap is set up while it is said. s064 then writes into them instead of fading them in.

The scene lasts 11.60 s: every time in it is between 0 and 11.60.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s063.html`: one `<section class="vs-scene" id="s063" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
