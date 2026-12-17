# Fix animated scene s004

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s004" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s004), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s003.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s004.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The two numbered band cards are a clear "two lines" picture. The chips pop on their words: हिस्से 2.00, software 2.64, memory 3.70, units 4.48, जुड़ना 6.42, सुरक्षा 7.68, postal काम 8.70. Two problems:
- The Hindi meanings under "software / memory / units" (सॉफ्टवेयर, याददाश्त, इकाइयाँ) are about 24 px, below the kit's 32 px minimum, and unreadable on a phone.
- The chips are small and use only the left 40% of 1680-wide bands, so each band is mostly empty. Band 2 also sits completely empty for 6 s.

Fixes:
1. Make the term chips 360×140 (sand #f3ead6, radius as now). Inside each, put the English term in Inter Bold 48 ink at the top, and the Hindi meaning in Noto Sans Devanagari 36, #6f6a63, under it with 1.3× line height. Make the Hindi-only chips (हिस्से, सुरक्षा, postal काम) the same height, with text at 52 px.
2. Spread band 1's four chips evenly across the band (x ≈ 300 / 700 / 1100 / 1500), so the band reads as full.
3. Band 2: have its card `fade` in together with its heading "जुड़ना" at 6.42, instead of showing an empty card from 0.00. Band 1 likewise appears with its heading at 0.42.
4. Scale the heading icons (#i-chip, #i-globe) up to match the 56 px heading text height. Scale the chip icons (#i-padlock, #i-envelope) to about 52 px.

The scene lasts 9.82 s: every time in it is between 0 and 9.82.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s004.html`: one `<section class="vs-scene" id="s004" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
