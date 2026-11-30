# Fix animated scene s234

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s234" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s234), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s233.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s234.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats are on their words: "ब्याज credit" at 0.59, the "नहीं" underline at 2.81, Revival at 4.11, application at 7.05 and identity at 9.53. The long hold from 4.4 to 11 s is the reading time for those lines, so it is fine. The problem is again the right card. By 11 s it holds six text lines packed into the bottom of the card, and most of them are below the kit's 32 px floor for Hindi (about 26–28 px), so they won't read on a phone. Meanwhile the left card's lower half (y ≈ 520–850) stays empty.

1. Start from the s233 fixes so the cut matches: right-card facts at 40–44 px in 64 px pills, with "कोई जमा या निकासी नहीं" on its own line.
2. Fact 3 "ब्याज credit = लेनदेन नहीं" is in a thin strip at about 28 px. Give it a 64 px pill like the other facts, at font-size 40, at y ≈ 560. Keep the underline on "नहीं" at 2.81, but redraw it to the new text's width.
3. The Revival block crams "Revival / फिर से चालू", "खाताधारक की application" and "+ पहचान की प्रक्रिया" into about 90 px, at about 26 px each. Make it a pill from y 610 to 840. Put "Revival" in Inter Bold 44 with "फिर से चालू" at 34 beside it (y ≈ 655). Put "खाताधारक की application" at 38 on y ≈ 725 and "+ पहचान की प्रक्रिया" at 38 on y ≈ 790, keeping their fade times 7.05 and 9.53.
4. If it still doesn't fit at those sizes, extend both cards' bottoms equally to y 870 (the s235 takeaway band starts at 890). Don't shrink the Hindi.

The scene lasts 11.06 s: every time in it is between 0 and 11.06.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s234.html`: one `<section class="vs-scene" id="s234" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
