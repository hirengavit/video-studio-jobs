# Fix animated scene s086

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s086" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s086), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s085.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s086.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from s085 is clean. #k5 "RPLI" fades in with its sheaf, and the #v pill pops on "गाँव में स्थायी निवास". "या" and the #s pill come on "या POSB", and the green tick lands at 8.9 s with about a second's hold before the cut. The timing is right. But the new row is crammed against the envelope's bottom edge, and its pill text is the smallest on the card.

Fixes:
1. Raise the text in pills #v and #s from about 28 px to at least 34 px (kit minimum 32). Make each pill about 80 px tall so the two lines in #s ("सक्रिय बचत खाता" over "POSB / Scheduled Bank") fit with 1.3 line height. If #s gets too wide, keep "सक्रिय बचत खाता" on line 1 and "POSB / Scheduled Bank" on line 2, and widen the pills to fill x 560–1680.
2. Give the #k5 row room: extend the envelope's bottom to y 1000, or tighten rows #k1–#k4 by 10 px each, so the RPLI row's Hindi line "ग्रामीण डाक जीवन बीमा" sits at least 20 px above the envelope edge. Right now it touches the bottom border.
3. Raise the #k5 Hindi line "ग्रामीण डाक जीवन बीमा" to 36 px to match the other rows (s084/s085 fix 1).
4. Make the village-house and passbook icons inside the pills larger (scale about 0.2) and centre them vertically in their pills. At 0.15 they read as specks.

The scene lasts 9.84 s: every time in it is between 0 and 9.84.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s086.html`: one `<section class="vs-scene" id="s086" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
