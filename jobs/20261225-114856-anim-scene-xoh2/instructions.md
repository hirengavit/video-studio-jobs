# Fix animated scene s229

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s229" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s229), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s228.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s229.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Far too crowded: about ten items on one card (the kit allows five), with the new points crammed into the bottom strip in the smallest text. Start on the last frame of the corrected s228: the row "Nomination ✗ Legal evidence ✗", the row "Dispute → Succession certificate" with its note and tick, and row 3 "Claim कौन मंज़ूर करे?" at x 180–820, y 710–820. Do not bring back "Death से 6 महीने बाद", "₹5,00,000 तक" or "officer का विवेक".
2. The answer "Office का status" is a thin sliver against the card's bottom edge. At 0.96 `pop` it beside its question: cream pill x 860–1580, y 710–820, text 48 px, with tick 3 at x 1680, y 765 (drop the ✓ typed inside the pill).
3. "Office transfer | Pledge", the point of the line, is unreadable on a phone. At 3.0 use `out` (dur 0.35) on the dispute row, its note and its tick. At 3.78 `slide` in a white two-half card in that space, x 180–1740, y 440–680, divider at x 960, headings "Office transfer" and "Pledge" in Inter bold 52 px at y 515.
4. Inside that card, at 5.08 `pop` the green pill "Nomination साथ जाता ✓" under the left heading, and at 7.56 the slate pill "Nomination cancel" under the right one, struck with `strike` in #4b4f58. Each pill about 620×90, centred at y 610, text 44 px. Draw tick 4 at 8.80 at the same size as the other ticks (now it is a tiny speck in the corner), centred at x 1780, y 560.
5. The Latin letters and digits in mixed lines fall back to a Times-like serif and change at the cut from s228 ("Death", "Claim", "Office", "Nomination", the source line). Set `font-family="'Noto Sans Devanagari', Inter, sans-serif"` on every mixed text and `Inter, sans-serif` on English-only text, and keep the source line at baseline y 976 so it doesn't jump at the cut.

The scene lasts 10.09 s: every time in it is between 0 and 10.09.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s229.html`: one `<section class="vs-scene" id="s229" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
