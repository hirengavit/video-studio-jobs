# Fix animated scene s297

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s297" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s297), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s296.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s297.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The row-by-row inks never happen. From 0.25 s to 8.4 s the only change is the "2026" group label going bold. The voice names "खाताधारकों की term", tax forms, voucher limit and BO eKYC while every row stays grey, then all rows turn colour at once at ~8.6 s. The 07/2025 rows also stay red under "खाताधारकों" when they should hand over.

1. At 0.00 ink #o11 (the "11/2025 · खाताधारकों की term" row: date red, subject ink) with the same colour change s296 used for #o9/#o10, over 0.3 s. It is grey in every frame now.
2. At 3.02 turn #o9, #o10 (the 07/2025 · 07A/2025 rows) and #o11 back to grey (0.3 s), so only the "2026" group label is lit when "2026 के तीन" is said.
3. At 4.36 ink #o12 ("02/2026 · Income-tax forms"), at 5.70 #o13 ("03/2026 · voucher-free निकासी सीमा"), at 7.58 #o14 ("06/2026 · BO में eKYC"). Each takes 0.3 s and is the only red row while its word is spoken (grey the previous row as the next one inks).
4. Keep the all-rows colour ink at 8.60, which works and holds to the cut, but start it only after #o14 has been lit alone for at least 1 s.

The scene lasts 9.84 s: every time in it is between 0 and 9.84.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s297.html`: one `<section class="vs-scene" id="s297" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
