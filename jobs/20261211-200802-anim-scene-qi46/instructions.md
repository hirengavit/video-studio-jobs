# Fix animated scene s313

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s313" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s313), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s312.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s313.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s312 is clean (same grid, card ① already highlighted), and each card highlights and gets its chip on time: BO at 1.36, Mail Office "3 साल" stamped at 6.34 just after "3 साल", Record Office at 10.07. The quiet stretches flagged by the check are the reading holds between beats and are intended. The problem is the chips, which carry the answer.

1. Chip ② "Divisional Superintendent की इजाज़त" is crammed: the text nearly touches both ends of the green pill and renders at about 30 px, below the kit's 32 px minimum for Hindi. Widen the chip to the card's full inner width (about 430 px) and set its text to at least 34 px. If it still doesn't fit, break it into two lines, "Divisional Superintendent" / "की इजाज़त", inside a taller chip (about 84 px, line height 1.3). Don't shrink the Hindi.
2. Raise all chip text (chips ①–④) to 34–36 px and make the chips about 56 px tall, so "3 साल" and "Circle Head की इजाज़त" read on a phone. Keep every chip inside its card's group.
3. When the next card highlights (4.55 and 7.70), fade the previous card's name highlight from #fde9a6 back to plain (0.3 s). By 10 s all four names are yellow, so the highlight no longer points at the card being spoken about. The highlight should follow the voice; the chips stay.

The scene lasts 12.47 s: every time in it is between 0 and 12.47.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s313.html`: one `<section class="vs-scene" id="s313" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
