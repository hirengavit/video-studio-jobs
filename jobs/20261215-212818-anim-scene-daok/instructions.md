# Fix animated scene s091

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s091" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s091), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s090.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s091.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is right: card 3 at ~2.2 s with its text on "EMV Chip और PIN वाले cards से बदलने", the yellow key card 4 on "1 January 2019" and the highlight on "ज़रूरी" at ~13.5 s. The still stretches are reading holds. The problems are size and agreement with the plan:

1. The cards are too small for a phone. They are ~400×190, with event lines ~32 px, grey Hindi lines ("दूसरे नेटवर्क पर भी", "Thyagaraya Nagar HO Chennai") ~28 px, and the subtitle "एटीएम और कार्ड का सफ़र" ~28 px. The storyboard asks for date 40 bold and event 36. Use cards of 440×200, date 42 px bold, event line 38 px in ink #2b2622, and every secondary line ≥ 32 px. The band below y 800 is empty, so there is room.
2. The plan says "exactly the s084 timeline" with six stops at x 220, 520, 820, 1120, 1420, 1720, but this scene draws a four-stop track (stops ≈ x 210, 710, 1210, 1710). That breaks continuity with s096, which adds stops 5–6. Draw all six stop dots at the planned x (5 and 6 empty, with the pale track beyond stop 4). Put card 3 above stop 3 (x 620–1020) and card 4 below stop 4 (x 920–1320), keeping cards 1–2 exactly as s084/s085 left them.
3. Card 3's text breaks as "stripe cards → EMV / Chip + PIN cards से बदले", which splits "EMV Chip". Break it as "stripe cards →" / "EMV Chip + PIN cards से बदले".
4. Card 1's event line reads "First ATM". The kit keeps only terms in English, and s096 shows "पहला ATM", so write "पहला ATM" here to match.

The scene lasts 14.83 s: every time in it is between 0 and 14.83.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s091.html`: one `<section class="vs-scene" id="s091" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
