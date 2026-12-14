# Fix animated scene s133

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s133" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s133), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s132.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s133.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut to the Manual | System card on "Manual तरीके" works, and "वज़न: शब्दों + अंकों में" lands on its words. Shot a has a scale and readability problem: the dispatch bag is smaller than the account bag it is meant to hold.

1. Scale: the `special-mail-bag` "Dispatch Bag" is about 120 px wide, roughly half the account bag, yet the account bag goes inside it. Pop it at 1.92 s at a scale where it is about 1.4× the account bag (about 300 px wide, 400 px tall), resting on the same baseline as the account bag (bottom ≈ y 850) at about x 1300–1600, not up near the SO→HO arrow.
2. To make room, fade out "ख़ुद" and the grey "सफ़ेद label" at 1.80 s (their beats are over) before the dispatch bag pops. Keep the Personal Custody stamp; it is still true until the handover.
3. Draw the "अंदर" arrow from the account bag's right edge to the dispatch bag's mouth (≈ x 1090 → 1320, y 640), 3 px ink line, with "अंदर" at 40 px Noto Sans Devanagari above it. The label "Dispatch Bag" goes under the bag at ≥44 px Inter 600.
4. Pop the `role-badge` "Carrier · वाहक" at 3.50 s at x ≈ 1720, y ≈ 600 (right of the dispatch bag, under the HO building, clear of the arrow line), at the same size as the SPM badge. Draw "सौंपे" with a short arrow from the dispatch bag to the carrier at 4.48 s, 40 px.
5. The Manual card stays empty for about 1.6 s (5.24–6.84 s). Bring item 1 in at 6.5 s, when the voice reaches "Manual तरीके में", so the card arrives with its first item sooner.

The scene lasts 9.48 s: every time in it is between 0 and 9.48.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s133.html`: one `<section class="vs-scene" id="s133" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
