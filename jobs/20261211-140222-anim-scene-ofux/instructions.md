# Fix animated scene s041

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s041" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s041), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s040.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s041.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s040 holds (same table, same positions), and the highlights land on their words: row 1 at the start, row 9 "इसमें sorting list भी" near 3.9 s ("Due Mail List" 3.6), row 3 near 11.5 s ("service messages" 11.8). The check's "frozen" note is expected for a held table. The real problem is the new pill: it is the only new thing in the scene, and it is the smallest text on screen.

1. The pill "Service messages: 1 साझा book" is squeezed into the right end of row 3. "Service messages:" renders at about 20 px and "1 साझा book" at about 28 px, which won't read on a phone. Move the pill into the empty slot under row 11 in the right column (about x 1000–1820, y 870–990). Keep it in the table group and set it as one line: "Service messages" Inter 36 bold + "1 साझा book" Noto Sans Devanagari 36 bold, on a highlightSoft #fde9a6 pill with ink #8a5d00. Leave row 3 free so its highlight reads cleanly.
2. Move the pill's pop from 7.46 s to about 11.6 s, on "service messages" (11.8). At 7.46 s the voice is still on "Mail office या Sub-Record Office". Keep the row 3 highlight just after it at about 12.4 s, so the cause (the pill) comes first and the highlight follows on "एक ही साझा" (13.4).
3. The highlights pop on at once (see the motion strip). Give the row 1, row 9 and row 3 condition highlights a left-to-right band sweep of about 0.4 s, as the kit's "sweep a highlight band" rule asks, so each one reads as a move on its word.

The scene lasts 13.40 s: every time in it is between 0 and 13.40.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s041.html`: one `<section class="vs-scene" id="s041" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
