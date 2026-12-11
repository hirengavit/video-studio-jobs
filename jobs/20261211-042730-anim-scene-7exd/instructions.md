# Fix animated scene s052

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s052" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s052), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s051.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s052.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is right: the "हाथ से लिखी lists" chip comes at about 0.4 s for 0–1.3 s, "तय sub-offices" at about 2.2 s for 3.4 s, "+ transit BOs" at about 4.3 s for 5.0–8.0 s, and the excluded chip at about 8.7 s, then the strike, for 9.5–11.7 s. But row 3 is crammed into a 200 px card built for one line, and two items are hard to read:

1. The slate chip "सीधे RMS से जुड़े — नहीं" sits on row 3's bottom border, under the pill, and is about 24 px tall, so it is cut by the card edge and unreadable on a phone. Grow row 3's card to 300 px tall: keep rows 1–2 at y 300/520 and make row 3 y 740–1040, or tighten all rows to 190 tall with 12 px gaps first. Then place the chip inside the card on the left, under "+ transit BOs" (x 230, about y 990), at 34 px with a #4b4f58 slate strike-through and a small slate ✕. Don't put it under the pill.
2. Strike only the words "सीधे RMS से जुड़े" and keep "नहीं" unstruck after them, or drop the strike and keep the slate ✕. Striking the "नहीं" as well reads as a double negative.
3. The "हाथ से लिखी lists" chip touches row 3's top border at y about 745 and is about 26 px. Move it to the right of the condition lines (x 640, centred vertically in row 3), or above the officer pill. Set it at 34 px with a 28 px pen icon, and keep its one `underline`.
4. Raise "तय sub-offices" and "+ transit BOs" to at least 34 px with Hindi line-height 1.3. They are now about 28 px and touch each other.

The scene lasts 12.80 s: every time in it is between 0 and 12.80.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s052.html`: one `<section class="vs-scene" id="s052" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
