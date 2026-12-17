# Fix animated scene s203

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s203" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s203), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s202.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s203.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s202 matches (card 7b with its two ticked lines). "85%" is highlighted near "85% तक" (2.1), "may" lands on "सिर्फ इजाज़त" (4.5–5.5), and the pills come in on "English" (7.0) and "French" (9.0), all well timed. The two pills side by side are a good, clear close for the card. Three problems in the layout: lines 3 and 4 sit only about 80 px apart, tighter than the lines above, so "कम दरें…" and "“may”…" read as a cramped pair. The pill texts have a wide gap ("UPU      · French"). And the whole build stays small, at about 40 px.

1. Continue s202's grid: 56 px, pitch 110 px. Line 3 "कम दरें → international दर के 85% तक" at y 550, line 4 "“may” · सिर्फ इजाज़त" at y 660, and the language pills row at y 790. Keep the ticks at x 200 and the text at x 260.
2. Language pills: make each pill 520×110 with 52 px text, placed at x 260 and x 820 (y 790), and letter "APPU · English" and "UPU · French" as a single text centred in each pill, so the gap after "APPU"/"UPU" goes. Keep "APPU"/"UPU" bold red and "English"/"French" in ink. The pill still pops in first, with the language typed on 7.66 and 9.9.
3. Line 3 has no tick while every other line does: add the tick on line 3 at 3.6 (after the 85% highlight, before "may"), so the tick column reads evenly.

The scene lasts 11.02 s: every time in it is between 0 and 11.02.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s203.html`: one `<section class="vs-scene" id="s203" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
