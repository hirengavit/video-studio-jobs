# Fix animated scene s104

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s104" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s104), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s103.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s104.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is right: the postmark stamps in at 0.28 on "18 June 2024 से लागू", the card comes in at 3.38 on "2023 के Act में", "detention" at 5.54, "false return" at 6.74, the penalty line at 8.14 and "नहीं" at 10.60 on "नहीं हैं". The still stretches are reading holds. Readability is the problem: the chips' Hindi ("रोकना", "झूठी वापसी") and the "सार (gist)" label are under 32 px, the date touches the postmark ring, and the key "नहीं" sits far from its line.

1. Term chips: make each about 520×130 (x 160–680 and x 720–1240, y 720–850), with the English ("detention", "false return") at 48 px bold and the Hindi beneath at 36 px in #6f6a63. Right now the Hindi renders at about 26 px, and the chips sit small in a wide empty card.
2. Postmark at (1450, 350): set "18 June 2024" to 38 px, or raise r 150 → 170. The date now runs edge to edge inside the ring. Keep "लागू" at 48 px, above a divider line.
3. Put "नहीं" right after "…प्रावधान:", about 20 px after the line ends, at 52 px weight 700 slate #4b4f58, with the slate cross r 22 just before it. Now it floats about 450 px to the right, away from the words it completes.
4. "सार (gist)": make the label 32 px (now about 28 px), and the source "Post Office Act 2023" at y 990 32 px grey.
5. The white picture slot on the Act stamp card (carried from s103) needs the same icon fill as in s103, so the two scenes match.

The scene lasts 11.34 s: every time in it is between 0 and 11.34.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s104.html`: one `<section class="vs-scene" id="s104" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
