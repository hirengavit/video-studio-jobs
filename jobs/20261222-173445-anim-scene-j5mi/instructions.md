# Fix animated scene s190

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s190" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s190), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s189.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Not found:** insured-parcel-wax-seals (an insured or value-declared postal packet or box closed with red wax seals and string, the seals clearly visible). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s190.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The beats are timed well against the voice. The Hindi words build from 0.4 s, the tick draws on "delivery हो गई" (about 2.5 s), the fresh-fee stamp pops on "fresh insurance fee" (4.5 s), the insured-box picture slides in near "Insured international parcel" (6.6 s), and "redirection के बाद" fades in near 8 s. The composition is the weak point. For the first 4.4 s the only thing on screen is a small sand panel in the top-left corner, with about 75% of the frame empty, and the panel text is about 40 px.
1. Sand panel: enlarge it to x 120–980, y 200–420 as the storyboard asks. It currently ends near x 980 but is only about 220 px tall and starts around y 290. Set "sender को पक्की खबर: delivery हो गई" to 52 px (weight 700), and scale the envelope icon to about 160 px wide with the green tick drawn 6 px thick.
2. Fresh-fee stamp: centre it in the left half, below the panel (x 140–960, y 480–880), and set "Fresh insurance fee" to 60 px and "नया बीमा शुल्क" to 44 px.
3. Picture caption "Insured packet with wax seals": raise it from about 28 px to 34 px. Raise "redirection के बाद" to 48 px and place it 30 px under the picture card, centred on it.

The scene lasts 9.74 s: every time in it is between 0 and 9.74.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s190.html`: one `<section class="vs-scene" id="s190" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
