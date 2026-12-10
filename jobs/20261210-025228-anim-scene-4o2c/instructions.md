# Fix animated scene s209

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s209" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s209), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s208.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s209.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Timing matches the voice well: the three chips land on "समय", "class" and "station", the right card arrives as "आए हुए messages" starts, "original" lands on "original में", and "की गई कार्रवाई" lands on its word. The still stretches in the check notes come between beats while the voice keeps talking, so they're fine. The fixes are about readability and the frame.

1. The section label "PART 9 · RECORD OFFICE, ROUGH NOTEBOOK और DAILY REPORT" runs under the series pill and is cut at "DAILY RE". Keep the exact text but make it end before the pill: label font-size down to about 22 px and letter-spacing to 0.04em (or max-width 1180 px), so it ends near x 1240 with a clear gap before the pill at about x 1280.
2. Both cards stay about 40% empty below their contents for the whole scene. Make the left card's chips bigger: row height 130 px, text 50 px, gap 24 px, starting at y 340, so the three chips fill the card down to about y 860. Do the same on the right card: the original slip at y 340–620 (scale it up about 1.4×) and "की गई कार्रवाई" as a 130 px chip at y 680–810.
3. Write "की गई कार्रवाई" in the highlight colour (#8a5d00 text on #fde9a6) so it reads as the added point, not as a fourth grey chip.

The scene lasts 10.19 s: every time in it is between 0 and 10.19.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s209.html`: one `<section class="vs-scene" id="s209" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
