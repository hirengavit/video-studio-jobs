# Fix animated scene s017

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s017" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s017), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s016.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:iron-cash-chest-safe` (and `photo:iron-cash-chest-safe-cutout`, its subject cut out): An old iron cash chest or strongbox / office safe, whole box visible, front or three-quarter view (Safe, early 1800s, wood, iron - Old Colony History Museum - Taunton, Massachusetts - DSC03851), 1805×2400. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s017.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The left card builds on its words ("अधीनस्थ offices" 0.0, "HO के हिसाब में जोड़ना" 4.1–5.4, SO→HO arrow), and the Cash card waits for "Cash branch" (~6.5). The highlight on "कीमती सामान" lands on its word. The still stretches the check found (0.25–6.64, 8.11–11.31) are reading holds while the words build or land, so they're intended. The seam from s016 is fine. The Cash card is the weak part: the safe photo is a thumbnail and the card is mostly empty.

1. Enlarge the safe photo to the size the storyboard gives (about x 1100–1500, y 330–620, so roughly 400×290 instead of ~240 tall). Keep the −1° tilt, the white border and the soft shadow, and keep it inside the Cash card group.
2. Set the photo credit "Safe · Old Colony History Museum" to at least 24 px in #6f6a63 under the photo's bottom-right corner. It can't be read at the moment.
3. Raise the body lines in both cards to 40 px Noto Sans Devanagari, with line height about 1.3. Space the left card's two lines and the SO→HO arrow down the card so the lower third isn't empty. Scale the arrow labels "SO" and "HO" to at least 32 px.
4. Move "Treasurer को सौंपे cash और कीमती सामान" to sit just under the enlarged photo, centred in the card, so the card has no dead space under the text.

The scene lasts 11.36 s: every time in it is between 0 and 11.36.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s017.html`: one `<section class="vs-scene" id="s017" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
