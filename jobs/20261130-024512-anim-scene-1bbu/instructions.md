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

## What to change

The current file is `inputs/current/s223.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea reads: INOP is the reason, the count starts at maturity (green), and the last transaction is struck in slate. The timings match the voice. But the INOP stamp is crowded. It sits right on the end of the track and against the PPF labels above, its top edge touching "बिना extension के". "Inoperative more than 3 years" is squeezed to about 32 px on two lines. The Hindi line "3 साल से ज़्यादा निष्क्रिय" sits on the stamp's bottom perforated edge, so it is cut off and hard to read. The slate "आख़िरी लेनदेन" pin also hangs below the track without touching it, so it doesn't read as a point on the timeline.

1. Move and enlarge the INOP stamp to x 1360–1820, y 700–1000, below the track's right end, under "अब भी बंद नहीं". Keep its entrance at 0.24 s and "INOP" (110) typed at 2.02 s. It then no longer covers the track or touches the PPF labels.
2. In the bigger stamp, put "Inoperative more than 3 years" on one line at 40 px (y offset +150), and "3 साल से ज़्यादा निष्क्रिय" at 40 px (pale yellow) a full line below it. Keep at least 24 px clear of the perforated edge.
3. Extend the slate pin's stem up to the track line (y 600, or 680 if s222's track moves), so the pin stands on the timeline at x 900. Keep the "आख़िरी लेनदेन" label under it at Hindi 48. Keep the strike and slate cross at 8.98 s.
4. If s222's timeline moves down 80 px, shift every s223 element (pins, "गिनती यहीं से", stamp) by the same amount so the first frame matches s222's last.

The scene lasts 9.96 s: every time in it is between 0 and 9.96.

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
