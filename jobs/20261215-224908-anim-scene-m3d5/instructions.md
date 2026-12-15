# Fix animated scene s359

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s359" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s359), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s358.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s359.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The flow is right and on its words: "SBCO In-charge" from the start, the download arrow and "हर महीने download" on "download करता है" (~4.6 s), Postmaster on "Postmaster" (5.6 s), "Cash Books" at 8.3 s and "HO · SO · BO accounts" before "ज़रूरी accounts". The still stretches the check found are holds and are fine. Three things are wrong. The shrunken formula card (scale 0.6) is too small to read: its Georgia text is about 25 px and its gist about 20 px. That card also touches the "POSB · CBS" series pill at the top right. And the SFTP card's sub-line is tiny, while the whole diagram sits high with an empty band below it.

1. Move `#doc` so it can't touch the series pill: top edge at y ≥ 150 and right edge at x ≤ 1500. Or, since s358 has already shown and read the formula, shrink it further to a quiet reference strip and leave it alone; don't keep it at a size that half-reads.
2. Move the diagram row (`#sftp-card`, `#sbco-ic`, `#pm-card` and its chips) down to about y 560–900 and make it bigger (scale about 1.25), so the cards use the empty lower part of the frame.
3. Make the "CBS Reports Team · monthly data" line on `#sftp-card` and the `#dl-label` "हर महीने download" at least 40 px.
4. Make `#dl-arrow` and `#pm-arrow` longer, at least 90 px, with clear space at each end, so the direction (SFTP → SBCO ← Postmaster) is easy to see on a phone.

The scene lasts 14.20 s: every time in it is between 0 and 14.20.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s359.html`: one `<section class="vs-scene" id="s359" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
