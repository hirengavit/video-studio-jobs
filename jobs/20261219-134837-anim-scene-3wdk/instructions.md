# Fix animated scene s273

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s273" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s273), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s272.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s273.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea lands on time: rows 1 and 3 are still highlighted, the "Geneva Conventions" postmark stamps in on "Geneva Conventions" (1.06 s) and the bracket joins rows 1 and 3 to it on "तारीख एक ही" (2.54 s). The still stretch from 1.25 s to 3.99 s is a planned hold while the voice finishes, so it's fine. The problems are framing and readability.

1. Postmark collides with the heading badge "4": the ring's top edge touches or overlaps the badge at about (1600,310), and it covers the card's top border. Move the postmark centre from (1600,360) to (1600,395) and reduce its radius by about 10% so the ring clears the badge by at least 16 px and sits fully inside the card. Shift the bracket's end point down by 35 px to match.
2. The ring lettering "Geneva" / "Conventions" is about 24 px, which a phone can't read. Set it to at least 30 px bold and keep the centre empty for the date that types in during s274. Make the same change in s274.
3. Rows 2 and 3 are cramped: row 2's grey Hindi line "युद्ध में शामिल सैनिक (neutral देश में रखे)" nearly touches the highlighted "Civilian internees · नागरिक बंदी" under it, while row 1 has a big gap. Space the four rows evenly in y 310–890 (centres about 380 / 525 / 670 / 815) and keep at least 14 px between a sub-line and the next title. Use the same positions in s274, and in s272 so the seam doesn't jump.
4. The grey Hindi sub-lines ("सीधे, या NIB / CIA के ज़रिए" and the others) are drawn at about 24–26 px. The kit's minimum for Hindi is 32 px, so set them to 32 px with line-height about 1.3.

The scene lasts 4.04 s: every time in it is between 0 and 4.04.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s273.html`: one `<section class="vs-scene" id="s273" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
