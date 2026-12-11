# Fix animated scene s223

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s223" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s223), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s222.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:iron-cash-chest-safe` (and `photo:iron-cash-chest-safe-cutout`, its subject cut out): An old iron cash chest or strongbox / office safe, whole box visible, front or three-quarter view (Safe, early 1800s, wood, iron - Old Colony History Museum - Taunton, Massachusetts - DSC03851), 1805×2400. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s223.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. At the cut to #cash-a (7.32), all five rows and all their period pills appear at once. So ACG-8, TR-4, ACG-13 and ACG-14 show before the voice names them, which the kit forbids. Keep rows 2–5 and their pills hidden. In this scene, only row 1 comes on: `reveal` from left at 9.22, with the band on row 1 and its "10 साल" pill `fade` at 9.6. Rows 2–4 reveal in s224, and row 5 in s225.
2. The "10 साल" postmark is only ~130 px across, and its text spills over the inner ring. Set it to scale 0.8 (~210 px) with 36 px field text, so "10 साल" sits inside the inner ring. Centre it in the gap column (x ~1040–1250) beside rows 1–3 (y ~290–500), not on the line between rows 1 and 2.
3. `stamp` the "10 साल" postmark at 7.7 ("10 साल वाले तीन") rather than 7.32, so it lands on its word.
The opening (#open) is good: the photo cut-out has its caption and credit, "Cash Branch" tracks in on 3.8, and "नौ records" lands on its word.

The scene lasts 12.02 s: every time in it is between 0 and 12.02.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s223.html`: one `<section class="vs-scene" id="s223" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
