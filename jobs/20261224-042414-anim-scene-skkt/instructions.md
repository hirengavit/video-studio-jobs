# Fix animated scene s266

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s266" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s266), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s265.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s266.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The table part works once s265 stops showing "7 साल" early. The bundle shot is clear, and the tie band and arrow land on their words. Problems: the stack and building are small and the lower third of the frame is empty. The CPC building is already up while the arrow is still half drawn (7.2 s).

1. Start with `#r5-val` hidden (to match s265 once it is fixed) and pop "7 साल" at 1.14 on "7". Keep the row-5 grey line "जिस tax year में मिले, उसके अंत से" at 34 px (not ~28 px), wrapped to two lines in the value cell.
2. `#bundle`: scale the stack from 0.8 to 1.15, centred at (520, 600). Scale `office-building-icon` from 1.3 to 1.8, centred at (1400, 600). Put the grey label "दिन के अंत में · अलग bundle" at 40 px, y 250. The group then fills y 230–900 with even margins.
3. Draw the arrow first at 7.05 (dur 0.5), then pop `#cpc` with its "CBS-CPC" sign at 7.6. The movement comes first, then where it arrives.
4. Set the red tie-band text "eKYC consent forms" to 34 px or more (it reads at about 30 px), and widen the band so the text has 12 px of padding at each end.

The scene lasts 8.99 s: every time in it is between 0 and 8.99.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s266.html`: one `<section class="vs-scene" id="s266" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
