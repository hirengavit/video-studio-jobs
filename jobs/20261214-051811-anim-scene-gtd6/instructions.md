# Fix animated scene s161

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s161" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s161), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s160.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s161.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The swap from the s160 bottom card to the two chips works, and the seam with s160 is clean. But the lane-1 receipt items are tiny and the receipt book comes in late:

1. Make the lane-1 items bigger: scale `cash-notes-icon`, `receipt-slip` and `register-book` by about 1.6 (one scale number each). Set their labels ("खुला cash", "carrier की receipt", "Hand-to-hand receipt book") to at least 44 px; right now they are about 30 px and won't read on a phone. To make room, drop the "पैसा SO को" kicker to 30 px and move the HO → SO arrow 60 px to the left.
2. Bring the hand-to-hand receipt book in earlier: pop it at 9.0 s, on "SO को जाने वाले पैसे के लिए" / "hand-to-hand receipt book" (8.9–10.7 s), not at about 11 s, when the voice has already moved on.
3. Keep "Hand-to-hand receipt book" on one line, or give it a proper two-line label with 16 px between it and the lane's right edge. At the moment it is squeezed against the right edge of the lane card.
4. Add the planned highlight: sweep a highlight-soft band behind "Line Limit" in the bottom chip at 2.38 s (the word "line limit" is at 1.8 s). The chip pair needs that one accent to show which part matters.
5. Fade the lane-1 "Head of Circle" badge out 0.3 s before the cash icon pops (start the fade at 3.5 s). Don't cut it on the same frame, so the lane doesn't change two things at once.

The scene lasts 11.17 s: every time in it is between 0 and 11.17.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s161.html`: one `<section class="vs-scene" id="s161" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
