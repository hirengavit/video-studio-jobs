# Fix animated scene s130

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s130" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s130), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s129.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:postal-ink-stamp-pad` (and `photo:postal-ink-stamp-pad-cutout`, its subject cut out): An ink stamp pad (rubber-stamp / thumb-impression ink pad) seen open from above or three-quarter, the inked felt clearly visible, no person (MEK II-394) (shown in the scene before; use it where this scene continues that frame), 1920×2051. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s130.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The strike lands on "ज़रूरी सामान मत मानिए" and the cut to the memo at 3.5 is planned (that is the jump at 3.69). The still from 6.4 to 8.8 is fine because the term card is being read. What needs fixing: the struck line is small, the blank-form strike is a heavy black band that doesn't match the thin slate diagonal that s131 opens on, and "OFFICIAL INSTRUCTION" is a small plain pill instead of the planned stamp.
1. #all-sections "हर section का ज़रूरी सामान": raise to 52 px slate and enlarge the #not-all card to x 360–1560, y 300–800 (title 72 px) so it fills the frame. Keep the strike at 1.24 in slate #4b4f58.
2. Blank form strike at 9.24: replace the thick black band with a thin slate (#4b4f58, 4 px) diagonal line corner to corner, the same mark s131 starts with, so the seam matches. Make #blank-form larger (about 260×220) in the document's top-right, clear of the document's grey lines (hide or shorten the lines it covers).
3. #pm-official: use the `stamp` move as planned, as an ink/red rectangular postmark "OFFICIAL INSTRUCTION", Inter 700 at 56 px, rotated -3°, centred in the document at y ≈ 620, not a small fade-in pill at the top.
4. Push 1→1.04 from 8.66: make sure the document's right edge stays inside the frame with a ≥ 60 px margin at 1.04.

The scene lasts 11.84 s: every time in it is between 0 and 11.84.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s130.html`: one `<section class="vs-scene" id="s130" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
