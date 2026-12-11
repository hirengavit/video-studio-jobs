# Fix animated scene s230

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s230" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s230), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s229.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s230.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The band on "ACG-3 SO Summary" and "ACG-3(a) BO Summary" follows the voice, the "18 महीने" pills land on "दोनों 18 महीने", and the cut to "Sub Accounts · 2/2" comes on "ACG-1 HO Summary". Its row and "3 साल" pill arrive on the words.

1. Rows 2–4 of the 2/2 table (SO Account (Pa-17(a)), BO Account, ACG-4 HO Cash Book) are fully shown with red "3 साल" pills from 6.32 s, although the voice reaches them only in s231. s231 then blanks and re-types them. Keep their names, but show their period as plain red "3 साल" text, the way the 1/2 table did, and leave the pills to pop in s231 when the voice says "3 साल वाले बाकी records".
2. The "3 साल" postmark is stamped inside the empty rows at the bottom-left of the table, across the grid lines. Move it to the right end of the red header bar, beside "अवधि" (just above the card's top-right corner, about 150 px across). The storyboard puts it by the header, and it should not sit on table lines.
3. Size the 2/2 card for its four rows (cut the two empty rows) so it doesn't carry an empty block at the bottom.

The scene lasts 10.62 s: every time in it is between 0 and 10.62.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s230.html`: one `<section class="vs-scene" id="s230" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
