# Fix animated scene s085

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s085" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s085), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s084.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s085.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The #identifier shot works on its words. The eMO form is drawn at ~1.7 s; "payee (पाने वाला) का स्थायी पता" comes with "स्थायी पता" highlighted; the term card at ~7.8 s; then the certificate, signature and "अपना पता" at 10.4–11.7 s. The problems:

1. "और कब से" never appears. The voice says it at 0.0–2.3 s, and the screen notes' row 3 ends "कैसे और कब से जानता है". On the opening table, write " और कब से" with `words` at 0.60 s, directly after "Postman पूछे: कैसे जानता है" on the 3rd line of #r3 col 2 (same bold ink, 44 px). Then `underline` "कब से" at ~1.0 s, before the shot change at 1.68 s.
2. The opening table must be the same table as the fixed s084: the s080–s082 table with header "अनजान addressee: तीन cases", col 1 bold 46 px with a 36 px gloss, the col 2 wording from s082, and #row-band on #r3. The first frame must match s084's last frame exactly.
3. The Hindi on the Identifier's Certificate stamp card ("पहचानकर्ता का प्रमाणपत्र") is ~26 px. That is under the kit's 32 px minimum and can't be read on a phone. Set it to 40 px #fde9a6 and the English term to 56 px bold white. If that needs room, drop the small document icon at the card's left, and keep the card at a single scale value.
4. Give the eMO form its planned size, x 160–860, y 290–940 (it renders narrower and shorter now), with the row text "payee (पाने वाला) का स्थायी पता" at 44 px.

The scene lasts 13.66 s: every time in it is between 0 and 13.66.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s085.html`: one `<section class="vs-scene" id="s085" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
