# Fix animated scene s135

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s135" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s135), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s134.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s135.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea lands: the chips turn green, "छोटी रकमें" goes, and the family and "परिवार का बड़ा सहारा" arrive on "बड़ा सहारा" (by 3.0 s) and hold to the end. Two problems a viewer will see:
1. The family figures inside the PMJJBY card's umbrella icon vanish at the cut and come back only at ~1.7 s. At the end of s134 they are there; at 0.2 s and 1.0 s of s135 only the bare umbrella is left. This is a selector clash: the scene's fade on `#guardian` / `#child` for the new person-icons also catches the same ids inside the PMJJBY icon. Give the new group its own id (e.g. `#close-family`) and aim the fade at `#close-family` (or `#close-family #guardian`, `#close-family #child`) so that the card's icon is never touched.
2. The family the scene ends on is tiny (about 120 px tall at scale 0.5) and its feet touch the top edge of the PMSBY card, so it looks perched on the card. Raise it to scale 0.65. Keep it at top left (x 300–560), with its feet on an ink ground line at y 280, which leaves a 20 px gap above the cards at y 300. Keep "परिवार का बड़ा सहारा" (red 64) beside it, vertically centred on the figures at about y 220.

The scene lasts 3.76 s: every time in it is between 0 and 3.76.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s135.html`: one `<section class="vs-scene" id="s135" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
