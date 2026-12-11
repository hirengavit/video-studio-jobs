# Fix animated scene s288

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s288" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s288), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s287.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:franking-machine-photo` (and `photo:franking-machine-photo-cutout`, its subject cut out): A real desktop postage franking machine (postage meter), whole machine visible, side or three-quarter view, plain background if possible (Machine à affranchir Pitney Bowes DM400c à Lyon, France), 1920×1436. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s288.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The fade in is right for the new topic. The franking-machine photo cut-out has a caption and credit, as the kit asks. The timing works:
- The heading lands on "franking machine records".
- The FM forms card lands on "FM forms" (~4.7).
- The slate chip lands on "हर electronic franking record" (~6.3).
- The strike and cross land on "आम नियम नहीं है" (~10).

The idea reads, but the rejected chip is hard to read:

1. The chip "हर electronic franking record" has pale grey text on grey, and it wraps onto two lines. Write it in the wrong/slate colour #4b4f58 at full opacity, ≥44 px, on a single line. Either widen the chip to the card's width (x 1000–1760), or drop the font to fit one line at no less than 44 px.
2. The strike at 9.98 dims the chip text until it is nearly invisible. Pass `dim: 0.75` (or `dim: 0.8`) to `strike` so the struck words stay legible under the line, as the trap screen in s281 does.
3. The right column is top-heavy, and the bottom third of the frame (below y≈880) is empty. The FM forms card is mostly blank below its Hindi line. Choose one:
   - Size the card to its two lines (height ~220 px), then move the card and chip down so the pair is centred against the photo (which spans y 300–900).
   - Or scale the photo and the right column together by about 1.1, so they fill y 260–960 with even margins.

The scene lasts 10.64 s: every time in it is between 0 and 10.64.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s288.html`: one `<section class="vs-scene" id="s288" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
