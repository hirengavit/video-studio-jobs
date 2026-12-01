# Fix animated scene s015

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s015" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s015), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s014.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s015.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The beats land on their words: the "group" highlight at 0, the "3" on "तीन", and the ticks on PMSBY 1.96, PMJJBY 3.66 and APY 6.54 (narration 6.5). The check calls the scene "frozen", but the ticks and the chip are small moves, and the quiet is right for a confirming beat. The problems are carried over from s014, plus a small chip.
1. Seam with s014: the strike lines on "National Pension System" and "Pradhan Mantri Jan Arogya Yojana" run well past the text here and are longer than at s014's end. Make them exactly s014's final strikes (same length, ending at the text's end) so nothing changes on the cut.
2. Group card Hindi meanings: raise them from about 24 px to 36 px with 1.3× line height, the same as s014, so the card matches s014's new card exactly.
3. Chip "PFRDA चलाता है" (8.78): raise it from about 26 px to 36 px (PFRDA in Inter bold, the Hindi in Noto Sans Devanagari) and size the soft-yellow pill to fit. If it doesn't fit beside the tick, put it on the APY row's second line, after "बुढ़ापे की pension".
4. "group में नहीं": raise it to 44 px to match s014.

The scene lasts 11.04 s: every time in it is between 0 and 11.04.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s015.html`: one `<section class="vs-scene" id="s015" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
