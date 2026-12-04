# Fix animated scene s076

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s076" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s076), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s075.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:postal-ink-stamp-pad` (and `photo:postal-ink-stamp-pad-cutout`, its subject cut out): An ink stamp pad (rubber-stamp / thumb-impression ink pad) seen open from above or three-quarter, the inked felt clearly visible, no person (MEK II-394) (shown in the scene before; use it where this scene continues that frame), 1920×2051. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s076.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The scene is frozen because s075 already wrote every row cell. Here it only highlights text that is already there, so nothing is built on its word. After s075's fix (rows start hidden), build row 1 here:
1. 0.00 s: `stamp` "₹5 से कम" (140,690, 56 px bold) instead of highlighting it.
2. 2.38 s: `words` "अनपढ़ गवाह भी चलेगा" in col 2 line 1 (y 660, 44 px). The render shows only "अनपढ़ गवाह", so add "भी चलेगा" to match the voice (2.0–3.6 s).
3. 4.50 s: `type` "eMO + acknowledgement पर" (y 730, 44 px), with "eMO" and "acknowledgement" in Inter bold as postal terms. Then at 7.66 s `type` "उस गवाह का अँगूठा" on the same line.
4. Raise the thumb-impression from scale 0.35 to 0.55 (about 110×143 px) at (1380,610) and `pop` it at 8.40 s. Right now it renders as a grey dot about 30 px wide, unreadable on a phone. Keep it inside row 1 (y 600–790) and clear of col 3 (x ≥ 1500).
5. Drop the yellow highlight sweeps on text that is being written in the same beat. Keep one highlight only, on "अनपढ़ गवाह" at about 2.6 s.

The scene lasts 10.16 s: every time in it is between 0 and 10.16.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s076.html`: one `<section class="vs-scene" id="s076" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
