# Fix animated scene s250

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s250" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s250), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s249.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s250.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The timing follows the voice: Gazetted Postmaster at 0.58, "SO / non-Gazetted HO" at 3.32 (spoken 2.6–4.3), Divisional Head at 6.7, and the footer at 7.86 just before "Order में" at 9.2. The seam with s249 is clean. The two stills (0.25–7.7 and 8.2–13.9) are reading holds, but the second is long with only one highlight in it, which is acceptable. The real problem is card 4. Four lines and two Hindi glosses are squeezed into the right part of the card at about 26–32 px, so "Gazetted Postmaster" and "Divisional Head" (the answer to "who approves") can't be read on a phone.

1. Card 4 layout: make it two clear rows, one per case. Top row at y≈620: "HO / GPO" (bold 44), then "→ Gazetted Postmaster" (bold 44) on the same line. Under it, "राजपत्रित पोस्टमास्टर" at 34 px in #6f6a63. Bottom row at y≈760: "SO / non-Gazetted HO" (bold 44) and "→ Divisional Head" (bold 44), with "मंडल प्रमुख" at 34 px beneath. Drop the "eligible cases" line, or fade it to #6f6a63 at 34 px, when the first row's words arrive at 0.58.
2. The Hindi glosses "राजपत्रित पोस्टमास्टर" and "मंडल प्रमुख" are about 24 px now. Raise them to at least 34 px, and keep at least 10 px between them and the card's bottom edge.
3. Footer strip (y 915–995): raise "मंज़ूरी order में: principal और ब्याज सुधार की सही रकम" to 44 px, as the storyboard asks. It reads at about 36 px now.
4. Move the "सही रकम" highlight from 11.6 s to 12.4 s, when the voice says "सही रकम", so the highlight doesn't come before the word.

The scene lasts 13.95 s: every time in it is between 0 and 13.95.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s250.html`: one `<section class="vs-scene" id="s250" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
