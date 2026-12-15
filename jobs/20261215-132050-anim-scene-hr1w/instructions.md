# Fix animated scene s203

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s203" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s203), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s202.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s203.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The source line lands on "SB Order 10" and the postmark lands on "SB Order 9", both on time. Three things break: the card's layout jumps at the cut, the pulse pushes a row outside the card, and the screen goes blank between the card and the next heading.

1. Seam: at the cut the page-2 card reflows. It gets shorter, and the HRMS row's two lines squeeze together, which doesn't match s202's last frame. Keep the card and row geometry identical to s202's end (same card bottom, same row heights and line spacing).
2. The `pulse` at 3.34 s grows item 3 (HRMS) past the card's left and right edges (frame 4.2 s), and it comes before the words "entries screen पर" (4.7 s). Move it to 4.7 s and cap the scale at 1.02, or replace it with a soft `highlight` band on each row title, staggered 0.2. Rows must stay inside the card.
3. Blank screen: the card leaves at 5.51 s and nothing is on screen until the heading at about 6.4 s (frame 6.0 s is empty). Start the card's `out` at 6.2 s so it crosses with the heading "रोज़ का मिलान" fading in at 6.4 s (on "रोज़ का मिलान"). Keep the postmark `stamp` on "SB Order 9" at about 8.9 s.
4. The "SB Order 10/2026" source line sits on a yellow pill, but the kit keeps yellow for highlights. Make it a plain source line in supporting grey #6f6a63 (or a small round postmark) under the card, inside the margins.

The scene lasts 10.03 s: every time in it is between 0 and 10.03.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s203.html`: one `<section class="vs-scene" id="s203" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
