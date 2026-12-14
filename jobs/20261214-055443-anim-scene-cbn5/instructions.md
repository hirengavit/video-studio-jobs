# Fix animated scene s218

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s218" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s218), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s217.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s218.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Row 4 ("Seals & BO slip") holds three stacked sub-pills inside one 170 px row. Their text is about 26–30 px, below the kit's 32 px floor for Hindi and far below the storyboard's 40 px. The seal dots are pinpricks, unreadable on a phone. The money line also shows before it is spoken.

1. Resize, don't cut: shrink rows 1–3 (already ticked) to 135 px each and move their labels, pills and ticks up. That gives row 4 about 300 px (y ~690–990 inside the envelope). Draw three sub-pills of 80 px height, each with its text at 42 px: "● बाहर insurance seal · ● अंदर cash seal", "BO slip: 2 copies", "भुगतान: ₹1 लाख से कम ₹30". Make the seal dots 18 px in diameter.
2. "₹30" is on screen at 9.40, but the voice says "₹30" only at ~1.0 s of s219 (kit: nothing before the voice). Split the third sub-pill: here, fade the pill with "भुगतान: ₹1 लाख से कम" at 10.6 (on "भुगतान"). Write "₹30" as its own `<text>`, hidden in this scene; s219 types it at 0.9.
3. "BO slip: 2 copies" fades at 6.82, about 0.6 s before "BO slip" is said (~7.4–7.7). Move it to 7.45.

The scene lasts 12.20 s: every time in it is between 0 and 12.20.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s218.html`: one `<section class="vs-scene" id="s218" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
