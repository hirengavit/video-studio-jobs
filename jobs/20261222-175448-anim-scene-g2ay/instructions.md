# Fix animated scene s258

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s258" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s258), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s257.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s258.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. Line 4's second half ("या declared value (जो कम हो) · 130 SDR ceiling + postage") is squeezed into a tiny sub-line under "Parcel: 40 SDR + 4.5 SDR/kg", at about 20 px. The Hindi is below the kit's 32 px minimum and can't be read on a phone. Make row 4 a two-line row about 130 px tall. Put line 1 "Parcel: 40 SDR/item + 4.5 SDR/kg" at 40 px and line 2 "या declared value (जो कम हो) · 130 SDR ceiling · + postage" at 36 px or more, with Hindi line-height 1.3. Use the storyboard's respacing to 120 px pitch (rows at 360/480/600/720/840), moved together at 0.00, so row 5 still fits inside the panel.
2. Add "per item" after 40 SDR so the row matches the screen notes ("40 SDR per item + 4.5 SDR per kg, or declared value, lower; ceiling 130 SDR; + postage").
3. At 3.7 s the sub-line shows a stray "13" while it types. Instead of typing it, reveal "130 SDR ceiling" whole on the word "ceiling" (about 4.3 s), and put the yellow highlight band on it at 4.5 s.
4. Put "+ postage" on line 2 of row 4 in the same size as row 3's "+ postage", not as a small grey note.

The scene lasts 9.46 s: every time in it is between 0 and 9.46.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s258.html`: one `<section class="vs-scene" id="s258" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
