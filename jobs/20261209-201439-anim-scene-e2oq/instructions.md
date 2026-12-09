# Fix animated scene s016

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s016" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s016), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s015.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s016.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The postmark "16 DEC 2024" (0.0 s) is about 100 px across, with a date of about 16 px, which can't be read. Its cancel lines also run into the Regulations book's edge. The date is the scene's key fact. Scale `round-postmark` to about 1.1 (around 330 px) and place it in the empty upper-right of the card (centre about x 1480, y 380), clear of the books. Write "16 DEC 2024" at 52 px bold red, then `stamp` at 0.0 s.
2. The book titles are as small as in s015. Apply the same fix: books at scale 1.4, with labels "Post Office Rules 2024" / "Post Office Regulations 2024" in Inter bold 48 under each book, so the cut from s015 matches.
3. The Act line (1.88 s) is about 32 px grey across two lines. Raise it to 40 px #6f6a63 and keep it in two lines inside the card at y 800–900: "Post Office Act 2023, section 16(2) · Post Office Rules 2024 and Regulations 2024" / "in force 16 December 2024".
4. The "+" signs (6.04 s) sit at different heights; the one between the books is about 20 px lower. One "+" appears at the far right 2.4 s before anything follows it. Put all three "+" at the books' vertical centre, 56 px bold red, evenly spaced between items. Pop the last "+" together with the "बाद के विभागीय orders" pill at 8.46 s.
5. The side cards are cramped. "RMS के अंदरूनी निर्देश" and the "बाद के विभागीय orders" pill are about 34 px text, and the orders pill touches the card's right border. Make both about 260×140 sand panels with Hindi 40 px bold ink, at least 40 px inside the card edge. If the row is too wide, shift the books, using the space freed by moving the postmark (fix 1).

The scene lasts 9.76 s: every time in it is between 0 and 9.76.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s016.html`: one `<section class="vs-scene" id="s016" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
