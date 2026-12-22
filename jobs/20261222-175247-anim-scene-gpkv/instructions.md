# Fix animated scene s255

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s255" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s255), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s254.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s255.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The scene is frozen: both chips just appear, with no motion. And both chips are squeezed into the bottom-right corner of the working card, where their text is about 18–22 px (the Hindi "हर शर्त पूरी हो" and "insured claim की शर्तें भी" are far below the kit's 32 px floor). The insured chip touches the card's bottom edge, and the wax-seal box is about 30 px tall, too small to read.

1. Give the chips real space. Extend the working card down to about y 1040. Place the two chips side by side across the card's width under the working lines (about y 850–1020): chip A on the left, about 450×160; chip B on the right, about 450×160. Text: the English term at 34 px bold, and the Hindi at 34 px with a line height of 1.3.
2. Chip A "+ postage paid": `pop` it at 0.4 s, when "Postage paid" is said, and `fade` in "हर शर्त पूरी हो" beneath it at 3.4 s, when "अगर claim हर शर्त पूरी करे" is said.
3. Chip B: `pop` the `wax-seal-box-icon` at scale about 0.45 (about 100 px tall), resting on the chip's left inside edge, at 4.9 s. `type` "Insured:" and then "insured claim की शर्तें भी" from 5.4 s, finishing by 9.4 s.
4. Keep the "35 SDR" pill, the struck "49" and the declared-value box as s254 left them, with no shift at the cut.

The scene lasts 10.63 s: every time in it is between 0 and 10.63.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s255.html`: one `<section class="vs-scene" id="s255" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
