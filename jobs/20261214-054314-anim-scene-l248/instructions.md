# Fix animated scene s205

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s205" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s205), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s204.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s205.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The signature scribble and date-name-stamps land on top of the copy cards' Hindi lines ("लेखा कार्यालय", "शाखा डाकघर"), so text overlaps. Make each copy card taller: copy 1 at x 1380–1820, y 330–600; copy 2 at y 640–910. Keep the name lines at the top, and place the scribble and stamp in a separate bottom strip of each card (y +170 to +250 inside the card).
2. The copy cards are too small for a phone: "Account office" is about 36 px and the Hindi about 30 px. In the larger cards, set the English to 48 px bold and the Hindi to 40 px, with the "Copy 1"/"Copy 2 · BO" bands at 40 px. Shift the "2 copies" pill to y 220 to make room. Copy 1 must start this scene exactly where s204 left it, so the seam stays the same.
3. The "system से बनती slip" monitor is tiny (about 70 px wide, text about 26 px). Enlarge the computer-screen-panel to about 440×300 at x 1380–1820, y 700–1000 and write "system से बनती slip" at 40 px. If space is short, move copy 2 up so the three items stack without touching. Bring it in on "system workflow" (≈7.2 s).
4. Copy 2 pops near 2 s; put it on "एक BO को" at 0.0–0.5 s, so the second copy lands on its words.

The scene lasts 10.53 s: every time in it is between 0 and 10.53.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s205.html`: one `<section class="vs-scene" id="s205" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
