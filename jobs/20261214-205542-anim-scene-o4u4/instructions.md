# Fix animated scene s083

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s083" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s083), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s082.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Not found:** post-office-atm (An India Post (post office) ATM kiosk, the machine front clearly visible, no identifiable faces). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s083.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Seam/continuity: the table was full at the end of s082, but at 0.0 s row 3 is blanked and retyped ("Mobile banking", then "15 Octobe…" at 2.0 s). Start with row 3's text and date already shown. Drop the row-3 words and the `type` on "15 October 2019".
2. Mark the spoken row instead. Fade `#row-2-band` out at 0.0 s and sweep `#row-3-band` in at 0.0–0.5 s (on "Mobile banking"). `pulse` (0.08) the "15 October 2019" date at 2.1 s, and hold until the 4.85 s cut.
3. #interop (after 4.85 s) works: the term types on "Interoperable", the Hindi line comes on "दोनों तरफ़ से" and the arrows draw after it. Raise the Hindi line "दोनों तरफ़ से लेन-देन" to 48 px, because it reads at about 40 px and it is the definition the voice gives. Move both buildings and the arrows down about 60 px so the group is centred in y 380–900 and the bottom strip isn't left empty.

The scene lasts 8.75 s: every time in it is between 0 and 8.75.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s083.html`: one `<section class="vs-scene" id="s083" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
