# Fix animated scene s062

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s062" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s062), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s061.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s062.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Timing is good, and the cut to the train at 10.07 s (the "jump" in the check notes) is an intended change of shot for "एक और बात". The sorting-case emblem fades in beside the wagon, and the slate cross and caption "Trains में sorting नहीं" land on "sorting का काम नहीं", in slate, which is correct. The problem is in the first 10 s: the details of who the Mail SA is and what they do are almost unreadable. The superscript "senior SA या SA" is about 20 px, and the chips "receipt + dispatch" and "bags खोलना-बंद करना" are about 24 px, squeezed into the bottom of the #c3 result box. The screen notes list these three duties for case 3 (receipt, dispatch, bags खोलना-बंद करना), so they have to read.

Fixes:
1. #c3 "senior SA या SA": move it off the superscript position and put it as its own line under "Mail Sorting Assistant", at about 36–40 px in supporting grey. Bring it in at 0.56 s with a fade, replacing "बनाया जाता है" (swap) so the two texts never share the spot.
2. #c3 chips "receipt + dispatch" and "bags खोलना-बंद करना": raise them to at least 36 px (Hindi 40 px) with pills about 56 px tall. To make room, grow #c3 downward (y 770–1010, stopping above the frame edge). Alternatively, fade #c1 and #c2 to supporting grey and shift them up 20 px. Keep the timing at 3.78 s and 6.66 s.
3. Train shot: enlarge the sorting-case emblem to scale 0.8 (it reads as a smudge at 0.5) so the slate cross over it at 12.95 s is clearly a crossed-out sorting case.

The scene lasts 14.01 s: every time in it is between 0 and 14.01.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s062.html`: one `<section class="vs-scene" id="s062" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
