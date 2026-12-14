# Fix animated scene s149

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s149" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s149), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s148.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s149.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut to the glossary-pills screen at 7.47 s on "RFP" is right, and "Request for Proposal" arrives at 8.6 s on the word. The long still (2.2–7.4 s) holds the end-date fact, which is fine if the fact is readable.

1. The key fact of the first half, "contract ended · 31 March 2021", is the smallest text on screen (~22 px grey line and ~20 px date in a thin oval) and is squeezed against the card's bottom edge. Make it a proper beat: "contract ended" 40 px ink, plus the date as a postmark-round (same size as the February 2011 postmark), stamped at 2.0 s on "31 March". Raise the chip block 40 px, or put the date on the right half of the card foot (y ≈ 860–940).
2. The kicker "दो और बातें" (≈ 30 px grey) sits half off the card's base at y ≈ 1000 and is easy to miss. Set it at 48 px, centred under both cards at y ≈ 990, or put it in the kicker spot top-left replacing "सलाहकार" at 5.5 s.
3. On the glossary screen, "Request for Proposal" is 52 px at the very top of a tall empty panel. Centre it vertically in the upper third (y ≈ 380) at 60 px so the panel doesn't look unfinished during the 2 s before s150 adds lines.

The scene lasts 10.41 s: every time in it is between 0 and 10.41.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s149.html`: one `<section class="vs-scene" id="s149" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
