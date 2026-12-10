# Fix animated scene s045

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s045" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s045), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s044.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s045.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing matches the voice: the Division head chip arrives on "RMS Division का प्रमुख", and "Superintendent / Sr. Superintendent" on 2.2–5.5 s with its small tick. Row 2 comes at 5.5 s, the pill "Sorting · Transit" on "दो तरह के" with its tick, and the sub-line at 8.3 s. The seam with s044 is exact. The problems are size and the kit's language rule:
1. The flap chip is tiny: "RMS Division का प्रमुख" is about 30 px and "Superintendent / Sr. Superintendent" about 32 px. Make the chip about 640×120 (x 1100–1740, y 190–310), with the Hindi label at 34 px and "Superintendent / Sr. Superintendent" at 40 px bold. Shift the flap title left to make room if needed.
2. Row 2 has no Hindi line under "2 kinds of mail office". Every other row has one, and the kit puts the English term first with its translation beneath. Add "mail office के 2 प्रकार" at 34 px in the row's Hindi slot and move the "Sorting Mail Office →" sub-line below it, or onto its own line in the pill's lower half.
3. The sub-line "Sorting Mail Office →" renders at about 26 px. Set it at 34 px, and limit its width so that its s046 continuation ("closed forward bags भी") ends at least 24 px before the pill's left edge (see s046).
4. Apply the s044 sizes (rows 124 px, row English 44 px, Hindi 34 px, pill words 36 px or more) so the card reads on a phone.

The scene lasts 9.94 s: every time in it is between 0 and 9.94.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s045.html`: one `<section class="vs-scene" id="s045" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
