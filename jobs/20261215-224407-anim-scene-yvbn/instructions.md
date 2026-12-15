# Fix animated scene s337

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s337" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s337), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s336.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s337.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The recap envelope, flap title and seal are there from the first frame, which is the right anchor for "आगे बढ़ने से पहले… दोहरा लेते हैं". The row 1 term arrives at about 5.8 s, and the ₹50,000 and ₹20,000 pills land on their words (about 7.5 s and 10 s). The "frozen" note only means the pops are short. The empty rows from 0 to 5.8 s are fine, because the voice is only announcing the recap. The wipe in from s336 (a new section) is correct.

The row layout is shared with s338–s340. It has to be fixed here too, or the cuts will jump:

1. The rows are not evenly spaced. Rows 1–3 sit about 110 px apart. In s339/s340, row 4 sits only about 88 px under row 3, on top of the divider, and row 5 sits on the envelope's bottom border (text baseline about y 975, border about y 984). Put all five rows on one 90 px pitch, with term/pill centres at y 540, 630, 720, 810 and 900 and the tick circles on the same centres. Cover the piece's own divider lines with a white rect (x 300–1620, y 585–975), placed above the piece and below the row texts. Then draw your own 2 px #ead9a8 dividers at y 585, 675, 765 and 855. Use exactly these y values in s337, s338, s339 and s340.
2. Row 1 is too wide. Its term, two pills, "/ खाता / दिन" and tick fill the whole row, and in s338 the tick touches "दिन". Start row 1's pills at x 700 instead of about 840, and cut the pill padding to 16 px each side, so the row ends at least 60 px left of tick-1. Keep the same x in s338.

The scene lasts 10.82 s: every time in it is between 0 and 10.82.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s337.html`: one `<section class="vs-scene" id="s337" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
