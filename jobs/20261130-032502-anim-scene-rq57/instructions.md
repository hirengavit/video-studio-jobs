# Fix animated scene s343

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s343" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s343), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s342.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s343.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from s342 is invisible: the same card and tab, with row 04 in slot 1 carrying the band. Row 05 lands on "5, nomination fee हटी", and the underline under "2 अप्रैल से" makes the issue-vs-effective point. The data matches the notes (04: 28 Mar, no effective date; 05: 3 Apr / 2 Apr; 06: 4 Apr / 1 Apr). But the "TDS" highlight in row 06 comes at ~11.5 s, more than a second after the voice says "TDS" (~9.6–10 s). It lands on "बदलाव। अब", at the cut, so the point is missed. Row 06 also slides in at ~6.1 s, before "6," is said (~7.0 s). The subjects of rows 04 and 06 are set smaller than the other rows (≈ 36 px against 46), which the kit forbids ("do not shrink Hindi to fit").

Fixes:
1. Move the "TDS" highlight in row 06 from its current ~11.5 s to 9.6 s, on "Finance Act के TDS", and hold it to the cut.
2. Move the row 06 reveal and band move to 6.9 s, on "6,", instead of ~6.1 s.
3. Subjects: set the row 04 and row 06 subjects at 46 px like the other rows. Wrap row 04 in two lines ("ब्याज दरें अप्रैल–जून:" / "कोई बदलाव नहीं") with 1.3 line height inside the 165 px row. Wrap row 06 after "Finance Act:" if it doesn't fit in x 490–1180.
4. Header cell "SB Order / बचत बैंक आदेश": use the same fix as s342 (40 px / 34 px, Hindi ≥ 12 px clear of the strip's bottom edge).

The scene lasts 11.54 s: every time in it is between 0 and 11.54.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s343.html`: one `<section class="vs-scene" id="s343" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
