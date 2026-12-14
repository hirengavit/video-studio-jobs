# Fix animated scene s193

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s193" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s193), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s192.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s193.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The postmark lands on "Third Amendment" (1.06 s vs voice 0.0–1.6 s) and the arrow ties it to ₹5,00,000. "eligible" lands near "eligible" (8.1 s). The long hold from 1.5 to 9.3 s is intended: one point is being read. Problems a viewer will notice:

1. Postmark "Third Amendment" (≈(1400, 890)): the word "Amendment" spills past the circle's ring on both sides. Make the circle bigger (r ≈ 120 instead of ≈ 105), or set the text in two lines at 30 px with "Amendment" at most 170 px wide, so every letter sits inside the inner ring.
2. Chip "eligible" overlaps the bottom right of the Third postmark's ring. Move it clear: put it right of the "Speed Post · Reg. 133(1)" line on the card (≈ x 1640, y 760), or at least 24 px right of the ring (x ≥ 1530). Keep it at 36 px or bigger.
3. Seam with s192: the grey line "चुने हुए booking centres / post offices" jumps to a smaller font at the cut (s192 ends at the bigger size). Use s192's last size and position at 0.00 s so the cut doesn't jump.
4. Highlight on "Speed Post" (4.90 s): the band still starts in the middle of "Sp|eed" in the first frames. Aim the `highlight` at the whole "Speed Post" text span so the band covers it from its first letter. Don't leave a half band on screen from 0 to 4.9 s.

The scene lasts 9.36 s: every time in it is between 0 and 9.36.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s193.html`: one `<section class="vs-scene" id="s193" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
