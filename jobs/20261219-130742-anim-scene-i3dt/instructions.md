# Fix animated scene s185

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s185" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s185), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s184.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s185.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats land on their words (row 3 "+ postage" at 0.84, the EMS document band at 2.03, the slate line at 3.81, the green pill at 7.03, ITPS at 9.6), and the seam with s184 matches. The stills in the check notes are intended: these are reading holds between table beats. The problem is size. In the value column most text renders around 28–32 px, and the Hindi in it ("सामग्री की कीमत: अलग भुगतान नहीं", "दिया गया postage", the "जो कम हो" pills) goes below the kit's 32 px floor for Hindi, so on a phone it can't be read.

1. Value column (x 680–1800), all rows: set the first line to font-size 40 (English bold 40) and the Hindi second lines to at least 36, with line height 1.3. Each row is 130 px tall, so two lines fit. The table carries on into s186, so use the same sizes there.
2. Row 4: make the slate line "सामग्री की कीमत: अलग भुगतान नहीं" font-size 38 (Noto Sans Devanagari). Make the green pill "सिर्फ दिया गया postage" 36 px text with a pill height of about 52, and put it at the left of the value column under the slate line, not squeezed against it.
3. Row 5: the "International Tracked Packet Service" line under "ITPS" is about 22 px. Set it to 32 px warm grey #6f6a63. If it doesn't fit in the 520 px label column, break it into two lines ("International Tracked" / "Packet Service").
4. Row 3: "+ postage" sits on its own in the middle of the row (about x 1030). Put it on the second line straight after "या 130 SDR" (the same x as the value text plus the width of that text, with a gap of 24), so it reads as part of the value. Do the same for row 2's "+ postage".
5. "जो कम हो" pills: set the text to 34 px with a pill height of about 50, and keep them right-aligned at x 1780.

The scene lasts 12.00 s: every time in it is between 0 and 12.00.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s185.html`: one `<section class="vs-scene" id="s185" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
