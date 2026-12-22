# Fix animated scene s027

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s027" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s027), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s026.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:indian-passport-cover` (and `photo:indian-passport-cover-cutout`, its subject cut out): the cover of an Indian passport (dark blue with gold lettering), closed, whole booklet visible, no personal data page (Indian Passport) (shown in the scene before; use it where this scene continues that frame), 1322×1891. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s027.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s026 holds: the same building and chips, and the chips slide down to make room for the key-term stamp. The parcel sits at the gate on "delivery वहीं", the ID chip arrives on "पहचान का सबूत", "officer in charge" highlights and "मंज़ूर" gets its underline. The still from 6.9 s to 9.8 s is a reading hold and is fine.

1. ID chip (bottom right): the icon at its right end is the national emblem / lion capital ("उदाहरण"), which the kit forbids. Remove it, or use the plain flat ID-card icon from s025, so the chip shows no emblem.
2. Key-term stamp: the narration says "office of exchange" at 0.0, but the stamp isn't on screen until about 2 s. Pop it at 0.0 (scale 0.6, 0.3 s) with the English term, then fade the Hindi "विनिमय कार्यालय" at 0.8, as the storyboard plans.
3. Right column spacing: the red line "अनुरोध पर delivery वहीं हो सकती है" sits tight under the "documents देने" chip and right on top of the ID chip. Give it 24 px more space above and below (move the ID chip down to about y 870), so the three blocks read separately on a phone.
4. The red line uses the heading colour for a sentence. Set it in ink #2b2622 at 44 px, and use the yellow highlight band only on "delivery वहीं", so red stays for headings and cards (kit colour roles).

The scene lasts 11.01 s: every time in it is between 0 and 11.01.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s027.html`: one `<section class="vs-scene" id="s027" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
