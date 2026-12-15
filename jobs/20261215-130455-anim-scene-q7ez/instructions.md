# Fix animated scene s152

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s152" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s152), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s151.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s152.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Seam break: at 0.0 s the signature row just drawn in s151 shrinks, and its squiggle vanishes. Keep the signature row exactly as s151 left it (same size, squiggle visible) for the first frame. Then, at 0.0–0.4 s, move and shrink it as a single move (move to the top slot, compact height, squiggle kept as a small mark at the row's right end) before "Real-time delivery update" pops in, or keep all three rows tall by making the features card taller (y 260–1000).
2. The QR row is too small: "dynamic QR code से payment" is about 32 px and the qr-code-icon (scale 0.5) is an unreadable smudge on a phone. Set the row text to 40 px (Hindi with 1.3 line height), raise the qr-code-icon to scale 1.0 (about 80 px), and use the same sand row style as the other two rows, not a yellow fill. Kit: yellow only for highlights or added material.
3. Pop the QR row on "dynamic QR" (about 3.0 s), not later, and draw the icon over 0.6 s after the row lands.
4. "doorstep सेवाएँ" appears at about 7.8 s, before "doorstep" is spoken (about 9.0–9.7 s). Fade it in at 9.0 s. The planned highlight isn't visible: at 9.7 s, sweep a soft #fde9a6 band behind "doorstep सेवाएँ" and set the text in deep amber #8a5d00.
5. In #dss the red "DSS" label on the phone sticks out past the left edge of the phone screen. Centre it inside the screen (label width at most 80% of the screen width, Inter 44). Grow the "DSS app" stamp card down to y 700, so the card and the phone fill the lower half rather than leaving it empty.

The scene lasts 10.96 s: every time in it is between 0 and 10.96.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s152.html`: one `<section class="vs-scene" id="s152" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
