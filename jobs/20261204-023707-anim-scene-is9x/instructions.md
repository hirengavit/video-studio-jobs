# Fix animated scene s134

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s134" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s134), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s133.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s134.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. #trap (0.64): the slate "दोनों गलत" badge is squeezed into the thin gap between the banner and the option cards, touching both. It is also small (about 40 px). Move it to the centre of the gap between the two cards, at about (960, 600), above the strikes. Make it 52, with its slate cross.
2. #trap (2.16–4.61): the sand bar grows much taller than its single pill, and the Hindi "जवाबदेह वस्तु: दो प्रयास" has to fit inside it. Size the bar for the pill plus that line (y 840–1000). Put the Hindi at 40 directly under the pill so the bar isn't half empty.
3. #insured: the envelope (about 390 px) and the right column use only the top half of the frame, which leaves a big empty lower area. Scale `envelope-icon` to 2.4 at about (160, 360) and make its "Insured" tag 40 (the current tag is unreadable on a phone). Move the right column so the term sits at y 300, the chip at y 470 and the line at y 680.
4. #insured (9.29): the key line "किसी Postman को आम delivery के लिए नहीं" is only 48 px and wraps awkwardly ("के लिए नहीं" alone on line 2). Set it to 56 in a column wide enough to break as "किसी Postman को" / "आम delivery के लिए नहीं". Keep the underline on "नहीं" at 11.97.

The scene lasts 13.37 s: every time in it is between 0 and 13.37.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s134.html`: one `<section class="vs-scene" id="s134" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
