# Fix animated scene s124

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s124" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s124), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s123.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s124.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The online rows build on their words: "एक outward NEFT" leads to ₹2,00,000 at 3.7 s, "5 लेनदेन" at 5.1 s and ₹10,00,000 on "दिन का कुल" (6.8–9.1 s). Row 4 "रात 8 PM – सुबह 8 AM" arrives with "रात 8 बजे से सुबह 8 बजे तक" (9.1–10.4 s), and its value cell is held highlighted for s125 as planned. All four online items are on screen in the end, complete and correct. The problem is the seam:

1. At the cut from s123 the counter card re-lays itself: "₹1 / से / ₹15,00,000 / तक" on four lines turns into "₹1 से / ₹15,00,000", "तक" disappears, and every element jumps up. The source line also changes from "SB Order 08/2022" to "Source: SB Order 08/2022". Start this scene with the counter card exactly as s123 ends, with both scenes on one layout: "₹1 से" / "₹15,00,000 तक", 72 px values. Same positions, same source text and position.
2. The online card body suddenly gains row lines at the cut. Keep the lines if s123 adds them (see s123 fix 1); otherwise fade them in over 0.4 s starting at 0.2 s, not on the first frame.
3. The counter card sits mostly empty below ₹15,00,000 for the whole scene. Move its content to the card's vertical centre (centre the block at y about 620) so the card doesn't look half-filled. Match this in s123.

The scene lasts 13.80 s: every time in it is between 0 and 13.80.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s124.html`: one `<section class="vs-scene" id="s124" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
