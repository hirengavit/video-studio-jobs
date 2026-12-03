# Fix animated scene s194

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s194" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s194), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s193.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s194.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is right: "24 Aug 2026" at 0, card 3 on "Dak Sewa" at 2.5, and the three services on their words. The long still stretches in the check notes are reading holds and are intended. The problem is size. In the yellow key card, "जनता को:" renders at about 28 px and "tracking booking complaints" at about 24 px. That's the payoff of the scene, and it's the smallest text on screen while most of the card is empty white. At the seam, the "Dak Sewa App" highlight that ended s193 vanishes on the cut.

1. Card 3 (x 1240–1760, y 690–990): put "Dak Sewa upgrade" bold 40 at y 735 and "जनता को:" grey 36 at y 790. Below that, list the three services as rows, not one tiny line: "tracking" y 850, "booking" y 905, "complaints" y 960, each 40 px ink, weight 600, with a small amber #8a5d00 bullet at x 1265. Keep the `pop` times 5.20 / 6.06 / 7.50.
2. Keep the "Dak Sewa App" highlight band on card 2 from frame 0, as it was at the end of s193, and `fade` it out over 0.4 s at 0.0 s. Don't let it drop on the cut.
3. Bring card 2's text up to the same sizes as the s193 fix (lines 36–40 px, chip text 32 px), so the cut from s193 doesn't jump.
4. `pulse` card 3 at 8.48 s: amount 0.04, once. Then hold still to the end.

The scene lasts 10.30 s: every time in it is between 0 and 10.30.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s194.html`: one `<section class="vs-scene" id="s194" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
