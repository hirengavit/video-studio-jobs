# Fix animated scene s148

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s148" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s148), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s147.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:branch-post-office-india` (and `photo:branch-post-office-india-cutout`, its subject cut out): a small Indian rural Branch Post Office building or room front with its post box, whole front visible, no identifiable faces (Post office-1-cauvery peak-yercaud-salem-India) (shown in the scene before; use it where this scene continues that frame), 1920×1440. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s148.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The "पहले की training" tag is in the wrong place, and that changes the meaning. At 1.6 s it appears above the DREAM card (y ≈ 255–300, just under the series pill), which says DREAM is the earlier-training name. It belongs to IMA. Move the tag inside the sand panel, top-left (about x 900, y 650, Hindi 40, highlightSoft pill), and fade it in at 2.95 s just after the panel slides in, while keeping it off the header band. Until 2.9 s, let s147's layout hold as it is.
2. The "=" disc sits on the panel's top-left corner (x ≈ 880, y ≈ 690), so it doesn't link the two names. Place it centred on the gap between the DREAM card and the IMA panel (x ≈ 1290, y ≈ 590, r ≈ 34), so it touches both edges, and pop it at 7.9 s as planned.
3. From 4.4 s to 5.9 s the sand panel shows only "IMA" in a large empty box. Bring the panel in at 2.89 s already holding "IMA" and "पहले की training" (item 1), so the box isn't empty for long, and keep "Internal Mobile Application" on its word at 5.91 s.
4. "अलग-अलग दौर के नाम" is grey and small (about 34 px). Raise it to 40 px Hindi in ink colour #2b2622 and fade it in on "नाम" at about 8.2 s (the narration says "ये नाम, Department के … अलग-अलग दौर के हैं" from 8.2 s), not at 11.41 s, so it holds long enough to read.

The scene lasts 12.52 s: every time in it is between 0 and 12.52.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s148.html`: one `<section class="vs-scene" id="s148" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
