# Fix animated scene s061

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s061" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s061), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s060.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:nsc-certificate-paper` (and `photo:nsc-certificate-paper-cutout`, its subject cut out): A National Savings Certificate (India Post) paper certificate, the whole certificate visible and readable as an NSC, no holder's personal details legible (India 1953 50R Post Office National Savings Certificate front and back) (shown in the scene before; use it where this scene continues that frame), 1388×1446. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s061.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s060 is right (same tiles). The change of shot at 2.7 s to the KYC folder and padlock is clean. "KYC जानकारी गोपनीय" lands on "गोपनीय", and the two slate-struck chips with slate crosses come in on "cross-selling" and "असंबंधित", which follows the kit's rule for rejected things.

Fixes:
1. The "Beneficial owner / लाभार्थी स्वामी" chip under tile 4 is far too small for the key term of this moment: about 36 px English and about 24 px Hindi, squeezed against the bottom of the tile. Make it a perforated key-term chip about 520 × 150 centred under tile 4 (move it left so it stays in frame, about x 1260–1780, y 880–1030), with "Beneficial owner" in Inter 44 px bold ink and "लाभार्थी स्वामी" in Noto Sans Devanagari 34 px grey beneath. If it doesn't fit, nudge the tile row up 40 px.
2. Pop the chip on "beneficial" (0.0–0.3 s) at full size: at 0.2 s it is still tiny. Use a short `pop` (about 0.3 s) so it is readable from 0.4 s.
3. Right column (after 2.7 s): make the two struck chips bigger to balance the folder: about 560 × 110, with 44 px text and the slate cross at 52 px, starting at x 1000.

The scene lasts 10.50 s: every time in it is between 0 and 10.50.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s061.html`: one `<section class="vs-scene" id="s061" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
