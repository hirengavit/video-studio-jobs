# Fix animated scene s313

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s313" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s313), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s312.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s313.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea reads well: the device sits in the middle, a ring of postal icons joins it, and the closing line lands on "काम पहचानिए". The seam is fine (fade from the customer-services screen to a new summary picture). Physics: the device and icons are symbols, so nothing looks wrong. What a viewer would notice:

1. **The icon labels are too small and sit on the circles.** "डाकघर, डाक वाहन, मोबाइल, काउंटर, पत्र पेटी, डाक बैग" are about 16–18 px and overlap the bottom edge of each icon circle, so on a phone they are unreadable. The kit's minimum for Hindi is 32 px. Fix: set each label to font-size 32, font-weight 600, fill #2b2622, class `hi`. Put each label in the icon's group, 14 px below the circle's bottom edge, centred under it, so no label touches its circle. If the left and right labels get crowded, raise the ring icons from scale 0.3 to 0.36 and spread the ring about 40 px further out.
2. **The "काम" highlight is split from its sentence.** The heading reads "हर app के पीछे एक      काम", with a wide gap before the yellow pill, so it looks like two separate pieces. Fix: lay "काम" out right after "एक" with one normal word space, measuring the first part's width rather than using a fixed x. Draw the #fde9a6 band behind the word with 10 px padding, and colour the word #8a5d00 when it is highlighted. Keep the whole line centred at x 960.
3. **The heading arrives before the voice says it.** It appears at 5.78, but "हर app के पीछे" is spoken at 6.7. Fix: move the "हर app के पीछे एक काम" entrance to 6.65 (fade-up 0.4 s). Keep the "काम" highlight on its spoken word (about 8.2, just before the 8.7 "काम पहचानिए"), not after it.
4. **The opening is still for nearly 3 s.** Nothing moves from 0.25 to 2.98 while the voice says "BPM के हाथ का छोटा-सा device". Fix: start the camera ease from zoom 1.06 to 1.0 at 0.3 and run it for 4.0 s, so the slow push-out runs under the first line. Start drawing the network lines at 2.3 (stagger 0.15), so they are reaching out as the voice says "पूरे देश".
5. **The faint halo and the small device.** Remove the pale ellipse/halo behind the device: the kit says no glows and no decoration. Raise the device from scale 1.1 to 1.25, keeping it centred at (960, 640), so the main element fills more of the space between the heading and the bottom line. Check that the ring icons and their labels still clear the heading line at y 200 and the bottom line at y 960.

The still stretches from 6.2 to 8.93 and from 9.43 to 12.65 are intended reading holds, so they are fine.

The scene lasts 12.70 s: every time in it is between 0 and 12.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s313.html`: one `<section class="vs-scene" id="s313" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
