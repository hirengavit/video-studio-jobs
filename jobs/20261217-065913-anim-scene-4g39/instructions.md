# Fix animated scene s333

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s333" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s333), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s332.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s333.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

This scene is meant to build row 2 on its words. Instead, row 2's name, its number 1800 425 2440 and its "9 AM–6 PM, Sundays और gazetted holidays छोड़कर" cell are all on screen from 0 s. Rows 3–4 and both footer lines are there too. Only the highlight moves (about 0.5 s) and the underline lands (about 9.8 s). The voice spends 0–6.5 s listing "ATM, debit card, mobile, Internet या SMS banking", and nothing builds to match. The hours are said in s334, but they are already shown here.

1. Start the scene with only row 1 complete (name, 1800 266 6868). Fade "toll-free" into row 1's time cell at 0.0.
2. Row 2: at 0.54 slide the icon and the name container in from the left. Bring the name words in with the voice: "ATM," 0.6, "debit card," 1.4, "mobile," 2.5, "Internet or SMS banking" 4.6. Type the number "1800 425 2440" from 6.52 (cps 4). Then underline it at 9.8 as now.
3. Keep row 2's time cell empty for the whole scene (s334 fades "9 AM–6 PM" at 0.46).
4. Keep the content of rows 3 and 4 and both footer lines hidden for the whole scene. That way s334's first frame (row 3 empty) and s335's first frame (row 4 and the footer empty) match this scene's last frame.

The scene lasts 11.56 s: every time in it is between 0 and 11.56.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s333.html`: one `<section class="vs-scene" id="s333" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
