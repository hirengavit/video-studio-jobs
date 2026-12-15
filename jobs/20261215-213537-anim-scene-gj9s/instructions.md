# Fix animated scene s118

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s118" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s118), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s117.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s118.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The #acno chips land on their words ("नाम सही" at 0 s, "गलत account number" at 1.9 s, the cross at about 3.4 s). The cut to #inward at 4.42 s is the planned sub-shot change, so the "jump" is intended. The arrows to POSA, PPF and SSA draw on "Inward NEFT, eligible PPF और SSA". The problem is the seam with s119, which continues this layout: s119 opens on a different picture. Its Inward NEFT card is filled red with "आने वाला NEFT", the account cards are shorter and higher, the arrows are thin grey, and the "eligible" label is gone. The viewer sees the whole diagram jump at the cut.

1. Build #inward to s119's layout, so s119's first frame equals this scene's last frame:
   - the "Inward NEFT" card is filled red (#9e1b1b) with white "Inward NEFT" 56 px and "आने वाला NEFT" 36 px beneath, at x 120–600, y 380–700 as s119 draws it;
   - the POSA, PPF and SSA cards are left-aligned at x 1080–1760, stacked y 300–480 / 500–680 / 700–880 (the sizes s119 uses), leaving room for s119's banner;
   - the arrows use the same stroke as s119.
2. Attach "eligible" to what it qualifies. Place the pill just left of the PPF and SSA cards, on the arrows near x 900, y 690, or as a small label above PPF. Right now it floats alone at the bottom left, about x 680, y 900. Keep it 44 px.
3. Make the #acno chips 44 px text (now about 36 px) and centre the pair under the banner at y 960, so "account number गलत" reads on a phone.

The scene lasts 10.16 s: every time in it is between 0 and 10.16.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s118.html`: one `<section class="vs-scene" id="s118" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
