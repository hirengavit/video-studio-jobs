# Fix animated scene s170

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s170" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s170), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s169.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s170.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. Seam: s169 ends on the address strip (blocks with labels "local part / @ का निशान / domain" and the sand band). At 0.0 s170 cuts to a differently drawn "Email address" card with yellow chips, which is a visible jump. Open on s169's #address exactly as it ends (strip at y 380–560, labels at y 640, "domain के अंदर mailbox", band at y 820–920), and only `pop` the slate chip "≠ password" at 1.72. Put the chip between the strip labels and the band (around y 720), 52 px, so it doesn't cover the band.
2. The row highlights at 6.80 / 7.36 / 8.14 / 9.02 hardly show, because every label already sits on the same soft-yellow chip (the motion strip is flat from 3.2 s to 11.35 s). Draw the label chips in surface #f3ead6 (or no chip). Make `highlight` a full-row band #fde9a6 behind label and value, with the label text in #8a5d00, so From, To, Subject and Body each visibly light up on their words.
3. Readability: the field rows fill only the top 60% of the window and the text is small. Raise the row pitch to about 92 px so the seven rows fill the compose pane down to the attach/send bar. Set the labels to Inter Bold 44 px and the Hindi values to 38–40 px. Draw "Attachment" at the same size as the other labels (it is shrunk now). Widen the label column instead of shrinking the label.
4. Keep the window's left sidebar dimmed (supporting #6f6a63 at about 40% opacity) so the eye goes to the field table.

The scene lasts 11.40 s: every time in it is between 0 and 11.40.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s170.html`: one `<section class="vs-scene" id="s170" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
