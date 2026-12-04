# Fix animated scene s130

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s130" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s130), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s129.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s130.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s129 is good: "20(a)" is typed after "M.O." on the band. The card head and the Rule 101 source line are correct. Column 1 builds on the voice: eMOs ≈6.4 s, Pay order ≈7.5 s, Duplicate list + "list की दूसरी copy" ≈10.6 s. That matches the screen notes ("Postman देता है — eMOs, pay order, duplicate list").

Problem: from the moment the columns fade in (≈2.8 s), columns 2 and 3 are already full of their items ("Acknowledgements / पावती, Pay order, List receipt" and "Coupons, VP MO intimation, Duplicate list"). The voice only talks about what the Postman gives, so the viewer reads ahead into two columns that aren't explained yet. Column 2's wording here ("Pay order", "List receipt") also differs from the version s131 builds ("eMO Acknowledgements", "duplicate list के साथ लगा form", "Receipt · pay order और list की"). At the s131 seam, column 2 empties and comes back with different items, which looks like a glitch.

Fixes:
1. In the "fade #col1, #col2, #col3" action at 2.77 s, fade in only the three column panels and their grey head bands. Keep every column 2 item (#c2-*) and every column 3 item (#c3-*) out of the scene, or at opacity 0, for the whole scene. They pop in s131 (column 2) and s133 (column 3).
2. Bring "Duplicate list" + "list की दूसरी copy" in earlier: pop #c1-dup at 9.0 s instead of 10.57 s, on "list या lists की duplicate copy" (voice 7.8–9.8 s), so it doesn't arrive after the line has ended.
3. Break up the long 3.69–10.57 s still: pop #c1-emos at 5.8 s (instead of 6.35 s), so the first item lands on "देता है: eMOs".

The scene lasts 11.85 s: every time in it is between 0 and 11.85.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s130.html`: one `<section class="vs-scene" id="s130" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
