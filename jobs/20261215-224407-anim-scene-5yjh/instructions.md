# Fix animated scene s338

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s338" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s338), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s337.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s338.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is good:
- "/ खाता / दिन" appears on "एक खाते में एक दिन" (0–2 s), and tick-1 draws at about 2 s.
- "Aadhaar → any office" arrives on 3.9–5.3 s and "paper → उसी BO" on 6.6 s.
- Tick-2 draws at about 8 s and "No linked mobile" arrives at about 9 s.

The cut from s337 is clean. The problems are text size and crowding:

1. "/ खाता / दिन" is about 24 px grey. That is below the kit's 32 px minimum for Hindi and unreadable on a phone. Set it to 34 px #6f6a63 (Noto Sans Devanagari). Make room as in fix 2 of s337 (pills start at x 700, with less padding), so it sits at least 24 px clear of tick-1 instead of touching it.
2. Put the rows on the same 90 px pitch as s337 (term/pill centres at y 540, 630, 720, 810, 900). Cover the piece's dividers with a white rect (x 300–1620, y 585–975) and draw your own 2 px #ead9a8 dividers at y 585, 675, 765 and 855, so this scene matches s337 and s339 at the cuts.
3. Put every tick at the same x, at the row end (x ≈ 1600). Right now tick-1 sits further left than the others because row 1 runs too long.

The scene lasts 11.40 s: every time in it is between 0 and 11.40.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s338.html`: one `<section class="vs-scene" id="s338" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
