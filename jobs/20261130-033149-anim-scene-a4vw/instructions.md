# Fix animated scene s365

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s365" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s365), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s364.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s365.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The upper tier carries over cleanly from s364, and the two order cards arrive on their words: 03/2020 at 1.22 s and 01/2021 at 4.26 s. The trap pill stamps at 9.13 s, on "एक trap". The problem is readability: the new lower-tier cards are the point of this scene, and their keywords are too small for a phone.
1. sb-order-card keywords "fees" and "Schedule II fees · Finacle": they render at about 34–36 px. Set them to 46 px in ink #2b2622, and move them up so they sit right under the number line. Raise the number line "SB ORDER 03/2020" / "SB ORDER 01/2021" from about 44 px to 52 px Inter Bold.
2. The grey filler bar under each keyword (y ≈ 960–975) leaves each card looking half empty, and the bar reads as unfinished text. Hide the piece's placeholder line, or replace it with real content (for example the year "2020" / "2021" in the supporting grey #6f6a63, at 36 px).
3. The trap pill "EXAM TRAP · परीक्षा का जाल" is tiny: its text is about 28 px, tucked under the POSB pill. Keep it at x 1360–1800, y 145–215, but set its text to Inter Bold 38 px. Fill it with the highlight colour #f2b705 and use dark text #8a5d00 so it pops as the trap cue. Keep the stamp move at 9.13 s and hold it to the cut.
4. The label "साथ पूछा जाता है" (y 700) nearly touches the Pledging card's bottom edge. Move the label to y 712. Raise it to 46 px, still in grey #6f6a63, so it reads as the lower tier's label and not as a caption of the Pledging card.

The scene lasts 10.29 s: every time in it is between 0 and 10.29.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s365.html`: one `<section class="vs-scene" id="s365" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
