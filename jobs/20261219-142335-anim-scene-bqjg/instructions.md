# Fix animated scene s120

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s120" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s120), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s119.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `step-list` (Step list): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: step-list: 3 to 4 steps (bilingual screens hold fewer); the closing chip (a rate with its quarter, a fee, a time limit) or drop it; move the highlight to the key word, written as its own text so the band fits.

## What to change

The current file is `inputs/current/s120.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

I checked the screen notes against the scene. All six SOP steps are there and complete, and they are correct against the notes: arrival-day presentation; EAD → risk-based before arrival, otherwise after presentation; physical exam only on RMS, intelligence, a rule or a discrepancy, with the scan-report reason; the Call Letter by registered email, manual otherwise, queries clear and together; 30 days → available records; electronic clearance, non-EAD manual, clearance + payment → delivery. The footer "All steps: FPO Import Application" is there too. What doesn't work is readability.

1. The body text in the six cards is about 30 px, below the kit's 32 px minimum and the storyboard's 40 px. Every card's third line also sits on the card's bottom border. Widen the grid to the full content area (columns x 100 and x 970, cards 850 wide) and start the rows at y 200 with 20 px gaps (rows y 200 / 470 / 740, cards 250 tall). Set the Hindi body to 36–40 px at line height 1.3, with 18 px padding inside each card.
2. The step 1 yellow outline isn't visible at 2.7 s or 5.0 s; card 1's border looks like the others. Only step 2 gets a clear gold outline, at about 7.3 s. Give step 1 the same 4 px #f2b705 outline at 2.46 s, on "शुरुआत, पहुँचने के दिन", and return it to normal at 7.3 s.
3. The footer "All steps: FPO Import Application" is about 24 px. Make it 32 px or more, grey, at y 1000, inside the content area.
4. If the body still doesn't reach 36 px after fix 1, move the title "Personal import SOP · 6 steps" up to y 150 and give the cards that height. Don't cut any step text; the screen notes need it all.

The scene lasts 12.20 s: every time in it is between 0 and 12.20.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s120.html`: one `<section class="vs-scene" id="s120" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
