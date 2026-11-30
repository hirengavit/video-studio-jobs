# Fix animated scene s255

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s255" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s255), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s254.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s255.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam from s254 is clean. The rows arrive on time: "PPF" at 0.0 (spoken 0.0), "SSA" at 1.68, "CPDTM" at 3.42 (spoken 3.4), "या CPWTM" at 6.04, and "REVRS" at 8.92 on "ज़रूरत पर REVRS" (8.6). The table now holds every row the screen notes give for POSA, PPF and SSA. The flagged stills are reading holds. But the "+ REVRS (ज़रूरत पर)" line, one of the three facts in these rows, is printed at about 24–26 px, and the menu codes ride high in their rows, so they don't line up with "PPF" and "SSA".

1. "+ REVRS (ज़रूरत पर)": raise it to 34 px (REVRS in Inter bold, "ज़रूरत पर" in Noto Sans Devanagari) in rows 2 and 3. Make rows 2 and 3 taller (about 160 px instead of 140), or move the table's top up to y 290, so the line sits at least 10 px above each row's bottom rule.
2. Menu codes: set the baseline of "CPDTM या CPWTM" in rows 2 and 3 to match the baseline of "PPF" and "SSA" from 3.42 onward. Don't move the codes when the REVRS line arrives at 8.92, so nothing in the table changes position while it is read.
3. Underline on "ज़रूरत पर": keep it at 9.42 and widen it to the larger text.

The scene lasts 11.79 s: every time in it is between 0 and 11.79.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s255.html`: one `<section class="vs-scene" id="s255" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
