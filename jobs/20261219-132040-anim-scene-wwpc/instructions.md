# Fix animated scene s231

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s231" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s231), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s230.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s231.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

"15 दिन" is big and lands on "15". But the notice card overlaps the parcel's right side. It slides up across the parcel's corner, and for ≈ 1 s (1.0–2.2 s) it is an empty white box over the parcel. The scene's real point, "आने की अवधि ≠ complaint की समय-सीमा", is a small warm-grey line in the bottom-left corner, split into two pieces with a wide gap.

1. Move the notice card clear of the parcel: centre it at (1560, 800) and make it 520×230 (x 1300–1820). Or shift the parcel group left by 80 px at 0 s as the camera eases back. Either way, leave ≥ 30 px of canvas between the parcel's right edge and the card.
2. Pop "15 दिन" with the card (at ≈ 1.2 s, as it lands) instead of 2.24, so the card is never empty. Keep the pulse on "15" at ≈ 2.6–3.2 s.
3. Make the bottom note one centred line under the parcel and card (centre ≈ (960, 975)). "आने की अवधि" goes in ink #2b2622 at 44 px, then "≠ complaint की समय-सीमा" in the same size right after it with a normal word gap, not ≈ 150 px. Keep the underline on the second half at its time.
4. When the note arrives (≈ 4.6 s), fade the "Delivery office" icon and the chip to the supporting look (opacity ≈ 0.6), so the eye goes to the card and the note.

The scene lasts 9.36 s: every time in it is between 0 and 9.36.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s231.html`: one `<section class="vs-scene" id="s231" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
