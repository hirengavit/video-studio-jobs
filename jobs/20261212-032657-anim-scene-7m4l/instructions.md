# Fix animated scene s008

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s008" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s008), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s007.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `chapter-title` (Chapter title stamp): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: chapter-title: part number and total; English and Hindi title; subtitle; the icon in the stamp (post box, envelope, parcel, scales, building) and the small word beside the value.

## What to change

The current file is `inputs/current/s008.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The chapter-title opener arrives by a wipe for the new part, and the "3" stamps on "तीन working units". At 6.2 s ("तीनों, table में screen पर") the scene cuts to the full table, which is right because the voice hands the table to the screen. Against screen notes Ch2 it is complete and correct: 3 of 3 rows, all three columns, the Hindi names, the TMO tag and the Postal Manual Vol. V source. The 6.45 s jump is the planned sub-shot cut, and the stills are reading holds. The problem is size: the text is smaller than planned, while the rows have room to spare.

1. Text sizes in the table are below the storyboard's (term English 52 / Hindi 40, text ≥ 44). The Hindi translations (पारवहन अनुभाग, पारवहन डाक कार्यालय, छँटाई डाक कार्यालय) render at about 32 px, and the column 2 and 3 text at about 38 px. Set the terms to 52 px bold, the Hindi translations to 40 px, and the column 2 and 3 text to 44 px (Hindi line height about 1.3).
2. Each row is about 190 px tall, but its text sits in the top ~110 px. Centre each row's text block vertically in its row (row centres y 380, 580, 780), so the bigger text fits without crowding.
3. Rebalance the columns so the longer "क्या है" text fits on two lines at 44 px: unit column x 120–640, क्या है x 640–1380, In-charge x 1380–1800 ("Head Sorting Assistant" and "Mail Agent (Mail Guard भी)" fit on two lines there).
4. The red "TMO" pill is jammed between "पारवहन डाक कार्यालय" and the column divider. Move it onto the English line, right after "Transit Mail Office" (gap 16 px), so the pill and the term read as one, inside the row's group.

The scene lasts 12.46 s: every time in it is between 0 and 12.46.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s008.html`: one `<section class="vs-scene" id="s008" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
