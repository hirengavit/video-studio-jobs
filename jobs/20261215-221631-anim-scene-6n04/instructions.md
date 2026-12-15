# Fix animated scene s248

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s248" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s248), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s247.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s248.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The grey note "System अपने-आप verify करे, तब भी" is squeezed into the narrow gap between the CIF tag and the form at about 28 px. That is under the 32 px Hindi floor and unreadable on a phone. Move it out of that gap to a row under the form (centre about (1380, 1000)) or under the ECMRC screen. Set it on one line, Noto Sans Devanagari 40 px, #6f6a63.
2. The green "document जाँच ✓" pill wraps onto two lines in tiny text. Make it one line, about 380×80 with 44 px white text, on the same row as the note from fix 1. Keep the pop at 10.86 s.
3. The "enquiry" caption sits up beside the CIF tag, far from the ECMRC screen it describes, and its text is small. Put it at 40 px just right of the mini screen's "ECMRC" menu, at about (800, 800), so "ECMRC enquiry" reads as one thing.
4. The e-KYC status pill turns slate grey at about 2 s. In this kit slate means wrong or rejected, so it now looks as if the e-KYC status was rejected. Keep the pill green, or fade the whole tag, pill included, to 60% opacity so it reads as stepping back.
5. The "Supervisor" pill sits right under the fixed series pill, almost touching it. Put it to the left of the form header instead (right edge 12 px from the form, centred on the header bar). Or lower the form about 30 px so at least 24 px stays clear below the series pill.

The scene lasts 13.17 s: every time in it is between 0 and 13.17.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s248.html`: one `<section class="vs-scene" id="s248" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
