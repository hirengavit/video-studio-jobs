# Fix animated scene s110

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s110" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s110), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s109.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s110.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The self-attestation beat is clear: the copy shows from frame one and the signature and "self-attestation" arrive on the words. The cut to the illiterate-customer screen lands on "Illiterate". "Gazetted Officer" and "Sarpanch" ink on their words, and all four attesters from the screen notes are listed. Readability is the problem: several Hindi texts are well under the kit's 32 px minimum. The Sarpanch line also wraps into a cramped block that its Hindi translation is squeezed against.

1. Raise the Hindi translation under "Sarpanch of the Gram Panchayat" ("ग्राम पंचायत का सरपंच") to at least 32 px. Set it in 'Noto Sans Devanagari' at 1.3 line height, with a clear gap below the English. Do the same for "ग्रामीण डाक सेवक" (currently about 28 px). Grow the row heights of the right card (it has room down to y 990) instead of shrinking anything.
2. Shorten the wrapped English to one line, "Gram Panchayat Sarpanch" (keep its 40 px+ size), so the row isn't three tight lines. Or keep the two lines and give the row about 40 px more height.
3. Raise the small Hindi labels on the left receipt card ("अंगूठे का निशान", "सत्यापन", "सांकेतिक चित्र") to 32 px, or drop "सत्यापन" and "सांकेतिक चित्र" if they don't fit. The thumb mark and the header carry the idea.
4. On the first beat, scale the document-copy card up about 1.3× around its centre, so it fills more of the space below the heading (it now covers well under half the width) and the signature reads clearly on a phone.

The scene lasts 10.22 s: every time in it is between 0 and 10.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s110.html`: one `<section class="vs-scene" id="s110" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
