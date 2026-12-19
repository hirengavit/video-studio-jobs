# Fix animated scene s144

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s144" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s144), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s143.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s144.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The fee bar explains itself well: "Duty" grows, then the "+ ₹30 fee" block is added on top with "duty नहीं" under it (0.4–1.9 s). The two green ticks land on "duty लगी" (3.5 s) and "category सही" (4.5 s), and the slate line and the strike on "हर case में" come with their words (7.4 / 9.8 s). Two problems. First, the cut from s143 jumps: at 0.2 s the cards are drawn again in a different version (icons moved above the titles, the insured-box and mail-bag icons gone, the chip moved under the subtitle). Second, after the shrink, the Hindi on the cards ("या insured box", "500 g से भारी") is about 26–28 px, under the kit's 32 px minimum.

1. Open on s143's last frame exactly: same two cards (x 120–930 and 990–1800, y 260–860), same icon rows (envelope + insured box, parcel + mail bag) under the titles, chip "500 g से भारी" at the bottom of card 2, footer "ये postal fee है". Then shrink each card as a whole group with one scale number from 0.0 to 0.4 s, before the Duty bar grows at 0.38 s.
2. Use scale 0.75 (not about 0.55), so the cards end at about y 170–620, with the Hindi lines 36 px or more and the "500 g से भारी" chip 36 px or more. Fade the footer "ये postal fee है" out over the shrink rather than letting it overlap the bar.
3. Keep the Duty / "+ ₹30 fee" bar at y 700–800, and move the tick lines and the slate line to y 880–960, so nothing collides with the 0.75-scale cards.

The scene lasts 11.89 s: every time in it is between 0 and 11.89.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s144.html`: one `<section class="vs-scene" id="s144" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
