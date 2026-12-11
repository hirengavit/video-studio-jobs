# Fix animated scene s297

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s297" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s297), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s296.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s297.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The build matches the voice well: row 3 "Government officer की माँग पर orders" arrives at 0.0, "Circle को" pops and ticks near 3.8–4.2, and row 4's terms highlight on their words (work-papers 6.4, registers 8.6, daily report 10.6). The holds between beats are the intended read time. The seam with s296 is right in content, but the whole list re-lays out smaller over the first 2 s, and rows 1–2 end up far too small for a phone.
1. Stop shrinking the earlier rows. Keep every row at the storyboard's ~140 px pitch inside the envelope (y 180–990). Rows 1–2 currently drop to roughly 30 px terms and 20 px Hindi by 2.2 s. Keep term lines at ≥ 48 px and sub-lines at ≥ 36 px, and use the empty lower part of the card instead of compressing.
2. Lay out rows 1–4 at their final positions from frame 0 (rows 3–4 hidden, then `fade` in). That way nothing slides or rescales at 0.0–2.2 s, and the first frame matches s296's last frame exactly.
3. Put all pills in one column at x ≈ 1380–1640, right-aligned. "2 monthly" and "IO की इजाज़त" now sit further left than "Circle को".
4. Row 4's terms wrap into a 2×2 grid (work-papers / arrangement register / attendance register / daily report). Set them at ≥ 40 px and keep each highlight band behind only its own word, with 16 px gaps so the bands don't touch.

The scene lasts 10.60 s: every time in it is between 0 and 10.60.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s297.html`: one `<section class="vs-scene" id="s297" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
