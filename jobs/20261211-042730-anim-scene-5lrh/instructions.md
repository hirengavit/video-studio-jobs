# Fix animated scene s056

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s056" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s056), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s055.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s056.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The #recall → #lost cut at about 4.0 s is a fair change of beat, and the Rs 1 stamp at about 8.3 s with "नाममात्र वसूली" at about 8.9 s lands on "Rs 1 की नाममात्र वसूली" (8.6–10.2 s). Problems:

1. In #recall, the arrow from the sheet to the "Record Officer" pill hardly shows. At 2.5 s it is two specks between the sheet and the pill, so the recall has no visible direction. Draw it as a full 4 px ink arrow from the pill to the sheet (the RO calls the list back), x 1240 → 760, y 380, over 0.6 s starting at 2.0 s, so it is complete by "वापस मँगवाता" (1.8–3.9 s).
2. "वापस मँगवाता है" under the pill is pale and small (about 28 px, low contrast). Set it to 40 px in ink #2b2622, or in #6f6a63 at full opacity, at 40 px.
3. In #lost, the dashed missing sheet is a small box (about 260×340 px) in the card's top-left corner, so the card is mostly empty from 4.0 to 8.3 s. Scale the dashed sheet up to about 360×460 and centre it vertically in the card at x 300–660. Put the "गुम" label under it at 48 px. Leave the right side for the stamp, the arrow, and the new list that comes in s057.
4. The narration says "नई list देने से पहले" at 6.7–8.6 s, but nothing on screen points to it until the stamp. Pop a small faint outline of the destination slot labelled "नई list" (grey #6f6a63, dashed) at the card's right end (x 1400–1700) at 6.7 s. s057's new list can then fill that slot.

The scene lasts 11.42 s: every time in it is between 0 and 11.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s056.html`: one `<section class="vs-scene" id="s056" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
