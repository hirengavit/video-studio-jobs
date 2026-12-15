# Fix animated scene s270

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s270" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s270), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s269.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s270.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The seven bill chips are small: the English is about 26 px, the Hindi beneath about 18 px, and the icons are tiny. They fill only the top 40% of the frame, and the whole list is on screen for just 3.5 s. Enlarge the grid to fill y 200–960. Use rows of 4 + 3 chips, each about 380×300, with the icon at scale ~1.0, English at 44 px and Hindi at 34 px. All seven (mobile, broadband, water, electricity, gas, insurance premium, DTH recharge) should be readable on a phone.
2. The seam with s269 breaks: different heading ("Bills और recharge" vs "Bill payment · बिल भुगतान"), different chip size and style, and a different place. Keep s269's heading and its first three chips exactly as they were at the cut, and pop only chips 4–7 here (stagger 0.15). Match whichever of the two scenes is fixed, as long as both agree.
3. Mobile, Electricity and DTH recharge are all highlighted by 3.2 s, so three of seven chips glow at once. Highlight each chip only on its word (बिजली ~0.4 s, mobile ~1.1 s, DTH ~2.1 s). Fade the previous highlight as the next one lands so only one is yellow at a time.
4. In #dsa, the term card and two lines sit in the top 60%, which leaves y 820–1080 empty. Make the term card bigger (x 520–1400, y 180–500) and set the white card text at 48 px and the slate line at 44 px, so the group fills the frame with even margins.

The scene lasts 14.56 s: every time in it is between 0 and 14.56.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s270.html`: one `<section class="vs-scene" id="s270" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
