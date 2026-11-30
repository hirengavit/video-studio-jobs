# Fix animated scene s355

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s355" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s355), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s354.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s355.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Pair 6 lands on its words: 12/2025 at 0.86, "+" with 16/2025 at 2.66, "आम accounting", then "बाद में सारा TDS centrally". The highlight on "TDS centrally" arrives near "centrally" (7.4 s) and holds to the end. The problem is that the third row is squeezed into what space is left. Its cards are shorter than rows 1–2, the year postmark is visibly smaller, and the keywords "आम accounting" and "बाद में सारा TDS centrally" are around 30 px, under the 32 px minimum for Hindi. The shared line "ब्याज और principal: अलग" now sits almost on top of the row-3 cards.

Fixes:
1. Draw pair 6 at the same size as pairs 4–5: card height, postmark scale and 46 px keyword. Make room by spacing the three rows evenly from y 230 to y 1000, rather than shrinking row 3.
2. Give the shared line above (ब्याज और principal: अलग) the same clear 22–26 px gaps above and below as in s354, at 46 px, so it doesn't touch the row-3 cards.
3. Keep the right keyword fitting the card at 46 px: if "बाद में सारा TDS centrally" overflows, break it onto two lines ("बाद में सारा" / "TDS centrally") inside the card and grow the card's height to fit. Don't shrink the text.

The scene lasts 8.54 s: every time in it is between 0 and 8.54.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s355.html`: one `<section class="vs-scene" id="s355" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
