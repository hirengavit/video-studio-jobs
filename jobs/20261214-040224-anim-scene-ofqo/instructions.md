# Fix animated scene s031

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s031" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s031), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s030.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s031.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

All 14 rows are present, numbered 1–3 / 4–8 / 9–14, and they match the screen-notes Part 2 table word for word. The source sits at top right, and the group headers carry the kit's term style. Group 1's and group 2's yellow borders land on "पहला group" and "दूसरा", and "vouchers" and "receipts" are underlined on their words. The long stills are the intended read-hold (the layout must not change during the read).

Fixes:
1. In the "बाकी records" card (x 1300–1820), rows 10 and 11 ("Signed receipts for inward…", "Daily transaction reports of…") run to the card's right edge or past it. Keep every row's text box inside the card with 24 px inner padding on both sides (text width ≤ 472 px). Rewrap as "Daily transaction reports / of BOs in direct account / with the SO", and the same for row 10.
2. Rows are about 32 px and packed tight. Group 1 uses only the top half of its card while groups 2 and 3 are crammed. Set row text to 36 px with about 1.25 line height, and spread each group's rows evenly down its card (y 260–970) so all three columns fill their height. The 6-row group 3 gets about 115 px per row, group 1 about 230 px per row.
3. The group 1 yellow border at 2.9 s is hard to see on the sand tint. Use stroke-width 6 for the active-group border (#f2b705) in both group 1 and group 2 states, so the "पहला group / दूसरा" pointing reads on a phone.

The scene lasts 12.74 s: every time in it is between 0 and 12.74.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s031.html`: one `<section class="vs-scene" id="s031" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
