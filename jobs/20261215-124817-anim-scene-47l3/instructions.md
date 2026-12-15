# Fix animated scene s088

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s088" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s088), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s087.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:speed-post-barcode-label` (and `photo:speed-post-barcode-label-cutout`, its subject cut out): close view of a barcode label stuck on a postal article (envelope or parcel), the barcode clearly visible, no readable private address (RegisteredMailBarcode (cropped)) (shown in the scene before; use it where this scene continues that frame), 1257×838. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s088.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The term card is on at the start, the four kinds of mail pop on their words, and the APT 2.0 → induction · invoicing → barcode envelope chain lands on "APT 2.0 में, इसकी induction और invoicing barcode से". But the long white bottom panel sits empty from 0.2 s to 8.3 s, and the Hindi on the term card touches its edges. Three of the four kinds (अख़बार, magazines, सरकारी डाक) also share the same lined-sheet icon, so they look alike.

1. Bottom panel: don't show it at the start. Bring it in with the APT 2.0 pill at 8.30 s (`fade` 0.3 s, with the pill sliding in inside it), so no empty card waits on screen.
2. Term card: give the Hindi line "ordinary डाक · साधारण डाक" at least 32 px padding from the card edges. Either set it on two lines ("ordinary डाक" / "साधारण डाक") at 44 px, or widen the card to x 120–900.
3. Icons: draw a different ink icon for each kind (3 px ink, palette fills), each about 90 px tall: a folded newspaper with a masthead bar for अख़बार, a magazine with a cover-picture block for magazines, and an envelope with a round seal for सरकारी डाक.
4. Icon-card labels: raise them to ≥ 44 px (Hindi ≥ 44 px), and grow the 2×2 grid to y 220–660 so it matches the term card's height.

The scene lasts 13.84 s: every time in it is between 0 and 13.84.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s088.html`: one `<section class="vs-scene" id="s088" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
