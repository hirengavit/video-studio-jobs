# Fix animated scene s114

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s114" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s114), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s113.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:letters-pigeonhole-rack`: Letters waiting in a pigeon-hole sorting rack at a post office, the slots and envelopes clearly visible, no identifiable faces (BR Mk1 POS W80300 - sorting racks), 1366×910. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s114.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
This is a good new picture: the drawn case, the real photo as a cut-out with its credit, and the red "Superintendent तय करता है" pill on its words (2.1 s). The cut from s113 is planned because the idea changes. The envelope goes into hole-9 on "उसी diagram के खाने में".

1. From 4.3 to 6.2 s, the "पता पढ़" label sits on the case's bottom-right corner. It overlaps the frame and ledge, it is tiny, and the word is cut off. Pop the envelope at x 1000, y 900, below the ledge and clear of the frame, at scale 0.8. Put the label "पता पढ़कर" (48 px, highlightText #8a5d00) inside a soft #fde9a6 pill to its right at x 1150, y 930. `out` the label at 6.1, before the envelope moves.
2. The hole-9 highlight at 8.26 has no "खाने में" words. Add a 48 px label "उसी खाने में" just below hole-9, or to the right of the case at row 2's height, that `fade`s in at 8.26 with the highlight.
3. The tiny letters on the hole label strips can't be read at phone size and look like noise. Either remove them, or put Caveat 36 px letters (A, B, C…) on hole-1…hole-6 only and leave the rest blank.
4. Draw the case at the planned scale 1.25 (x 120–1120, y 230–930) so it fills the left side. Right now it sits small, with empty space below it.

The scene lasts 9.94 s: every time in it is between 0 and 9.94.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s114.html`: one `<section class="vs-scene" id="s114" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
