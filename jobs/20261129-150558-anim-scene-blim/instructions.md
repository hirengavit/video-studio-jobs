# Fix animated scene s122

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s122" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s122), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s121.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s122.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

All nine rows (1–9) are there and correct against the screen notes (17…9 years; 2,87,870 … 5,17,240). They arrive on "पहले आधी table" (3.8 s), row 1 gets its band at about 6.6 s and "2,87,870" turns amber at 10.3 s, all on the words. The stills (0.25–3.7 s, 6.7–12.4 s) are reading holds and are intended. The problem is the header row: the title, the "18 rows" kicker, the source and the three column heads are all crammed into one thin red strip. Its Hindi heads ("उम्र (age)", "18 तक बचे साल") are about 26–28 px, under the kit's 32 px minimum, and won't read on a phone.

Fixes:
1. Split the header into two bands. Title bar (y 170–240): "1/2" kicker + "Contribution table" Inter 700 44 + "· 18 rows" 40 at left, and "G.S.R. 723(E) · rates as notified" at 32 right-aligned. Column-head band (y 240–320): "उम्र (age)" | "18 तक बचे साल" | "Upfront contribution (₹)" at 36 px, Hindi in Noto Sans Devanagari, centred over each column. Then take the nine rows from y 320 to y 990 (about 74 px each) so the card ends right under row 9, with no empty white strip below it.
2. Make the "18 rows" `pulse` at 1.80 visible (scale 1.08, dur 0.6, on the enlarged "· 18 rows" text). Right now nothing moves until 3.8 s, so the voice's "18 rows" lands on a frame that doesn't change.
3. Keep this exact header and row geometry in s123, s124 (both halves) and s125, so the cuts between them don't jump.

The scene lasts 12.46 s: every time in it is between 0 and 12.46.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s122.html`: one `<section class="vs-scene" id="s122" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
