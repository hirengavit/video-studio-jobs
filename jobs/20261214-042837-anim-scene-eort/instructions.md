# Fix animated scene s065

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s065" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s065), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s064.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s065.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s064 works: the cards move up and the account bag arrives on 0.0, and the ticks land on bag, seal, डोरी and label as they are said. The still stretches in the check notes are reading holds that match the voice, so they are intended. The problems are lettering too small for a phone and how the cash bag comes out.

1. The "Account bag" tag on the bag's neck is about 20 px when rendered, which is unreadable. Set its text to at least 36 px Inter bold and scale the tag to fit (one scale number), or drop the tag text and put a 44 px label "Account bag" with "लेखा थैला" (32 px, supporting colour) beneath, under the bag at y 1000.
2. At 7.84 the cash bag pops on top of the account bag's tied neck, overlapping it, so it looks stuck to the cord rather than taken out. Start it hidden behind the mouth at (960, 600) and `move` it up to (960, 440) over 0.5 s on "निकालकर" (8.5). It should then sit clear above the neck, and its "Cash bag" label should be at least 40 px with "नकदी थैला" (32 px) beneath.
3. The Hindi line "कोषाध्यक्ष" under "Treasurer" is about 24 px, under the kit's 32 px minimum for Hindi. Raise it to 32 px and give the card the height it needs. Add "उप लेखा सहायक" (32 px, supporting colour) under "Sub-Account Assistant" in the same way, since the kit's key-term rule wants the official Hindi beneath.
4. The document stack is small next to the Sub-Account Assistant card. Scale it to 1.4 and `move` it out of the bag's mouth to the card on "बाकी सब" (9.6), so the eye follows it. Keep the "तुरंत" pill under the card on 10.2.

The scene lasts 12.44 s: every time in it is between 0 and 12.44.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s065.html`: one `<section class="vs-scene" id="s065" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
