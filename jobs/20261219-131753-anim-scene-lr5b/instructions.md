# Fix animated scene s224

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s224" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s224), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s223.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s224.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. At 2.40 the Postage / Insurance fee / enquiry rows suddenly give way to a big empty tan panel with one line in it. The rows the boxes refer to disappear mid-thought, and the panel sits mostly empty. Keep the three rows, dimmed to 0.45 opacity, and `fade` the line "थोड़ा नुकसान: पूरे loss वाला postage refund" below them as a single 48 px line at y ≈ 900 (shrink the rows a little if needed). Or, if the rows must go, `out` them at 2.20 and draw the panel only as tall as the line (about 140 px), centred in the free space.
2. The line should be slate (#4b4f58), since it states a wrong idea that gets struck. It renders in near-black ink now. Set fill #4b4f58 and keep the slate `strike` at 5.80 (with the voice at "नहीं मिलता" ≈ 5.9). That holds the strike about 1.4 s before the cut to #exam10 at 7.22.
3. #exam10: at 7.22 the card arrives with four empty ruled rows that stay empty for the rest of the scene, against the craft rule "a card doesn't sit mostly empty". Draw each row rule only when its row text arrives (`draw` {dur: 0.4} with the row). Or size the card for row 1 now and grow it as rows arrive.
4. Row 1 details "असली कीमत ·" (10.20) and "insured value ·" (11.44) are in pale grey at about 40 px, smaller and fainter than the row name, though they're the content being said. Set them in ink #2b2622 at 44 px, keeping the same timings.

The scene lasts 12.68 s: every time in it is between 0 and 12.68.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s224.html`: one `<section class="vs-scene" id="s224" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
