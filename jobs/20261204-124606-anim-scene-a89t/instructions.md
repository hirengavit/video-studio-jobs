# Fix animated scene s096

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s096" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s096), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s095.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s096.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The #route3 cards carry s095's mismatched rebuild ("1/2/3" headers, no title, no icons, paraphrased lines). Rebuild them to the same s092 layout as the s095 fix (title "Minor · तीन रास्ते", "रास्ता 1/2/3" headers, person icons, s092 lines and pills greyed) so the three routes look the same from s089 to here.
2. The slate note "parent मौजूद ≠ रास्ता 1" (#k3n) grows from a sliver and settles outside card 3 (spanning under cards 2–3) at ≈36 px grey. Place it inside card 3 below the green pill as planned: x 1290–1770, y 860–960, 44 px ink #2b2622 on the slate, popped on "Parent मौजूद हो" (2.2 s); the underline on '≠' at 6.8 s must be visible before the cut at 8.1 s.
3. In #duty the paper is unnamed, so "indemnity पर stamp duty" doesn't tie to it: scale #ip2 to 1.25 and add "Agreement of indemnity" 44 px red bold under it (x 160–700, y 960), shown with the cut at 8.10 s.
4. The right column uses only its top third: "स्टाम्प शुल्क" ≈28 px, #law ≈36 px, with x 900–1800, y 450–960 empty. Set "Stamp duty" 80 px (y 320), "स्टाम्प शुल्क" 48 px (y 400), and #law 52 px over two lines ("लागू stamp-duty" / "कानून के हिसाब से", y 540–620), centring the column beside the paper.

The scene lasts 14.56 s: every time in it is between 0 and 14.56.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s096.html`: one `<section class="vs-scene" id="s096" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
