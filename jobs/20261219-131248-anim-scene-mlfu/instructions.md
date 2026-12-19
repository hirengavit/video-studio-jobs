# Fix animated scene s201

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s201" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s201), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s200.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s201.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam breaks: s200 ends on the "Exam angle · परीक्षा की नज़र से" card (big rows, "में से कम" pill, "≤ 130 SDR" highlight), and s201 opens at 0.0 on a different card, a dense "Loss compensation · Schedule III Table IX" table with every row reworded. That is a jump on a `cut` that should carry on (Continues: s200). The table text is about 24–30 px (well under 44), it holds seven items (counting ITPS and the source), and the lower third of the frame stays empty until the trap banner arrives. ITPS is never spoken in this scene.

Fixes:
1. Drop the "Loss compensation" table. Start on s200's #exam card exactly as s200 left it (card x 100–1820, y 170–760, heading "Exam angle · परीक्षा की नज़र से", row 1 "Registered item" + "declared value और 30 SDR" + pill "में से कम" + "+ postage" at y 270; row 2 "Parcel" + "40 + 4.5 SDR per kg" + "≤ declared value" + highlighted "≤ 130 SDR" at y 390), with the same sizes and positions, so the cut is invisible.
2. Row 3 at y 510: `fade` at 0.0 "EMS merchandise ≠ EMS documents" in Inter bold 44 px (same size as the row 1–2 labels); `pop` a soft-yellow pill "नियम अलग" (Hindi 40 px) at the right at 3.08. Remove the grey "Merchandise: …" and "Documents: …" sub-lines and the ITPS line. They aren't spoken here and they crowd the card.
3. Row 4 at y 630: `fade` at 4.14 "थोड़ा नुकसान:" (Hindi bold 40 px) + "postage refund" (Inter 44 px); `strike` (slate) "postage refund" at 6.0–6.44, when the voice says "refund नहीं".
4. Trap banner: `slide` from up at 7.06 into y 790–980 (as the storyboard says), "Trap · परीक्षा का जाल" 40 px, "Registered M-Bag" Inter bold 52 px at 7.72; the slate cross + "compensation से बाहर" chip at 9.30 with 44 px Hindi text, inside the banner's group.
5. Keep the source line out of this card (the #exam card has none). Fade rows 1–2 to the supporting grey #6f6a63 when row 4 lands, so that at most four or five items stay prominent.

The scene lasts 11.68 s: every time in it is between 0 and 11.68.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s201.html`: one `<section class="vs-scene" id="s201" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
