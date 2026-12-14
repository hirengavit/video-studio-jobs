# Fix animated scene s242

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s242" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s242), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s241.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s242.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
Continues s241 by cut, and the seam matches. But by 3.7 s the whole Postmaster → items → official row and the book chips have vanished while the banner stays, so the screen loses the picture it was building on. The two locks, the key idea of the first line, can't be read on a phone.
1. Don't remove the s241 row: the storyboard asks for the s241 layout plus a camera move to the lower half. Remove whatever `out`/hide acts on the role row, items, arrow and book chips at about 2.5–3.5 s. Let the camera `[2.56, {on: '#doc-card', zoom: 1.15}]` (or y +180) do the framing instead, and check that the card's edges stay in frame.
2. The "2 ताले" text is written on top of the tiny safe, white on slate and yellow, so it can't be read. At 0.38, put "2 ताले" beside the safe (left of it, font-size 48, ink on the cream) and `pulse` the safe (amount 0.2) as the padlocks draw. Also draw the two padlocks bigger (≥ 40 px each) on the door at lock-1 and lock-2.
3. The document card writes its row "cash + stamps balance" first and the title "Daily subsidiary account · दैनिक सहायक लेखा" below it. Swap them: the title is the heading on the card's top line (bold 52, Hindi 40 under it), the row "cash + stamps balance" sits under the title, and the two signature lines go at the bottom. The title still types on "daily subsidiary account" (5.4).
4. Make the card fit what it holds: width about 1100 (x 700–1800), with the row text ≥ 44 px. Right now it is mostly white space at small text.

The scene lasts 9.62 s: every time in it is between 0 and 9.62.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s242.html`: one `<section class="vs-scene" id="s242" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
