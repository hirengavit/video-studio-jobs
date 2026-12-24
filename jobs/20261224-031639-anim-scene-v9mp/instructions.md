# Fix animated scene s047

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s047" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s047), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s046.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s047.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Seam from s046 is exact, and the joint shot (one passbook, two depositors, "Joint खाता भी" on "joint") reads well. The problem is the scene's key point, "हर withdrawal पर: Independent witness / स्वतंत्र गवाह · लेखा कार्यालय को स्वीकार्य". It's squeezed into the thin strip at the foot of the card at about 28 px, with the Hindi line at about 24 px. That's far below the 44 px / 32 px minimums, so it's unreadable on a phone for the whole first half of the scene.

1. Take the witness line out of the thin strip and make it a proper chip below the card, or grow the strip: about 120 px tall, "हर withdrawal पर" at 40 px, "Independent witness" in bold Inter at 48 px with "स्वतंत्र गवाह" beneath at 36 px, and "लेखा कार्यालय को स्वीकार्य" at 34 px. If it doesn't fit under the card, shift the card up about 60 px or scale it to 0.9 so the chip ends above y 1020. Keep the yellow highlight on "Independent witness" at 3.95 s.
2. Joint shot: raise the labels "जमाकर्ता" and "Literate जमाकर्ता" from about 32 px to 40 px (Inter 44 for "Literate"), and scale the two figures about 1.3× so they balance the passbook.
3. Carry over the s046 fix: the "Illiterate depositor" label in the held card should be 44 px here too, so the seam matches.

The scene lasts 11.27 s: every time in it is between 0 and 11.27.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s047.html`: one `<section class="vs-scene" id="s047" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
