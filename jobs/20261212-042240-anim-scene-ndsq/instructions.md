# Fix animated scene s172

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s172" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s172), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s171.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s172.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The words land on time: "सिर्फ इसलिए late fee नहीं" fades in at 1.34 s with "नहीं" underlined, the chip comes in on "अधिकृत घंटों और उपलब्ध dispatch" and "dispatch" is highlighted at 7.42 s. Two layout problems are visible:

1. Camera: the push-in `{on: '#row2', zoom: 1.12}` drives the title "चार service नियम" up under the section label. From 2.0 s the title sits about 10 px under "PART 8 · MAIL POSTED IN VAN" and the two nearly touch, which breaks the fixed frame. Aim the zoom at a point about 60 px below row 2's centre, or lower it to zoom 1.08, so the title keeps at least 40 px clear of the header strip. Keep the same end framing for s173 to ease back from.
2. The sand chip "अधिकृत घंटे + उपलब्ध dispatch पर निर्भर" and the source "Postal Manual Vol. VII" sit in the thin gap between row 2 and row 3, outside row 2's box and touching row 3's top edge. Grow row 2's box downward by about 70 px so the chip and source sit inside it. At 5.20 s, slide rows 3–4 down by the same amount (`slide`, 0.4 s) before the chip pops.
3. Source line: raise "Postal Manual Vol. VII" to 34 px as the storyboard gives. It renders at about 28 px and won't read on a phone.

The scene lasts 9.42 s: every time in it is between 0 and 9.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s172.html`: one `<section class="vs-scene" id="s172" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
