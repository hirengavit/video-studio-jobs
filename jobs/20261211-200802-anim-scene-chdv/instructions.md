# Fix animated scene s315

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s315" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s315), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s314.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s315.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam is clean, S-37 comes in with its tick on the word, and the cut to envelope · 2 lands on "दूसरी बात". But the periods this scene exists to teach ("हमेशा", "5 साल") are stamped into postmarks only about 100 px across, and the words inside are about 18–20 px, unreadable on a phone.

1. Enlarge the period postmark on rows 2 and 3 to about 150 px across (one scale number). Letter "हमेशा" / "5 साल" at 36–40 px bold in #9e1b1b. Widen the row slot on the right (move the tick about 60 px left) so the stamp sits inside the row with even margins and doesn't spill over the row edge. Match the readable postmark in s320 (about 150 px, word about 36 px).
2. Make the empty postmark slots on rows 1–3 the same larger size, so nothing changes size when they are stamped. Row 1 (MS-11) has no period in the narration, so remove its empty ring (or leave it faint at 30 % opacity) instead of leaving a blank circle beside the tick.
3. On '#kp2', give the two rows the same structure as '#kp1': a mini register spine at the left, the English name in bold, and the Hindi translation beneath in grey at 32 px or more (for example "Post Office Order Book" / "डाकघर आदेश पुस्तिका", as on the s312 cards). The kit puts English terms first with the translation beneath.

The scene lasts 11.42 s: every time in it is between 0 and 11.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s315.html`: one `<section class="vs-scene" id="s315" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
