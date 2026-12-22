# Fix animated scene s081

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s081" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s081), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s080.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s081.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Timing matches the voice: the row 2 pill lands on "गिनती", its tick at about 4.2 s; the row 3 pill lands on "Air parcel" at about 4.8 s, its tick at 10.9 s. The long still stretches (0.25–4.7 s, 5.0–11.9 s) are reading holds, which is fine for a recap. The seam with s080 is clean.

The problem is text size. The recap rows are too small for a phone. The Hindi sub-labels (मुक्त दिन, गिनती, हवाई पार्सल, the two-line Poste restante translation) are about 20–24 px, and the pill text ("आम: पेश करने से · PR: पहुँचने से", "₹1/दिन · ₹24.50 · PR ₹40") is about 24 px. The kit says Hindi is never under 32 px and CRAFT asks for at least 44 px. There is room: the 1400 px card leaves wide gaps between the labels and the pills.

Fixes (make the same change in s080 and s082 so the three recap scenes stay identical at the cuts):
1. Row labels: English term (Free days, Count, Air parcel, Poste restante (विदेश)) to 46 px bold; Hindi translation beneath to 34 px, line-height 1.3.
2. Pills: text to 36 px, pill height to 64 px, pill width to fit the text (about 640 px for row 2). Keep them right-aligned before the tick circle.
3. Row pitch: use the card's whole body. Spread the four rows evenly from the bottom of the flap (about y 420) to y 920, about 125 px apart, so the bigger text doesn't touch the row lines.
4. Tick circles to r 26 with a 4 px green tick, so each tick can be seen when it draws on its word.

The scene lasts 11.94 s: every time in it is between 0 and 11.94.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s081.html`: one `<section class="vs-scene" id="s081" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
