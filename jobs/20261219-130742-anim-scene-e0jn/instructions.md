# Fix animated scene s186

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s186" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s186), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s185.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s186.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The ITPS row is complete and correct (₹1,000 / या असली declared value / जो कम हो / postage नहीं जुड़ता), and the reveals follow the voice. The "frozen" note only means the motion is small (fades on one row); it doesn't need movement. All five rows end readable, as planned. The problem again is size. The Hindi value line "या खोई/खराब सामग्री की असली declared value" is about 28 px and the slate "postage नहीं जुड़ता" about 26 px, both under the kit's 32 px Hindi floor, at the very moment the screen is meant to hold the whole table for reading.

1. Row 5 value: "₹1,000" bold 44. Put "या खोई/खराब सामग्री की असली declared value" at 36 px (Noto Sans Devanagari, line height 1.3) on two lines under it: "या खोई/खराब सामग्री की" / "असली declared value". Keep it to x 680–1400 so it doesn't run into the pill.
2. "postage नहीं जुड़ता": 34 px slate #4b4f58. Place it at x 1420–1780 on the row's second line, under the "जो कम हो" pill, not floating mid-row at about x 1160.
3. "जो कम हो" pill in row 5: 34 px text, pill height about 50, right-aligned at x 1780 like rows 1–3.
4. Use the same value-column sizes as s185 (first lines 40, Hindi lines 36 or more) so the table doesn't change size at the cut.

The scene lasts 12.43 s: every time in it is between 0 and 12.43.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s186.html`: one `<section class="vs-scene" id="s186" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
