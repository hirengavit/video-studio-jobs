# Fix animated scene s163

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s163" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s163), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s162.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s163.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam from s162 holds (same ladder), step 3 lands on "Sub Post Office", and the addendum shot ends strongly on "Public authority". But the grey tag runs into step 3's card, and the addendum shot leaves most of the frame empty for about 5 s.

1. The grey tag "दोनों न हों तो" overlaps step 3's top-right border once the card slides in at 1.64. Put the tag inside step 3's card, right-aligned (x ≈ 1560, vertically centred on the card), so it moves with the card's group, or put it above the card with at least 16 px clear of the card edge. Text never sits on a border.
2. Stamp the "NOV 2021" postmark (its final spot under the red card's place) at 6.1 s, when "November 2021" is spoken, not at 9.20. The left half of the frame is empty from 3.43 to 8.51 while the voice is already talking about it.
3. Don't leave the right card mostly empty for 9 s. Until 11.8, centre "District Magistrate" / "ज़िला मजिस्ट्रेट" / "के documents" vertically in the card (about y 520). At 12.0, move that group up to its top spot over 0.5 s with `place`, then fade "=" and "Public authority" in under it at 12.81 as planned.
4. Make "के documents" 44 px (it reads about 32 px now) in grey #6f6a63, since it is the topic of the line being spoken from 3.6 to 6.1.

The scene lasts 14.83 s: every time in it is between 0 and 14.83.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s163.html`: one `<section class="vs-scene" id="s163" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
