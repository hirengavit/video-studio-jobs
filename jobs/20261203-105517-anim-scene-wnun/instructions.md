# Fix animated scene s117

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s117" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s117), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s116.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s117.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

A cut to a new screen is right (a new idea), and the heading is on screen from the first frame. The left panel arrives at 2.54 with "operating और general शर्तें" on its words, and the right panel at 7.82 on "बाकी बातें". Problems a viewer would notice:

1. The left band's "Central Government" starts typing at 4.72, about a second before the voice says it (5.8). Move the band text to 5.85 and its Hindi to 6.3 (kit: nothing appears before the voice reaches it).
2. The right panel's band is thinner and its lettering smaller than the left's: "Administrative instructions" is about 36 px and "प्रशासनिक निर्देश" about 24 px (under the kit's 32 px). Make the yellow band the same height as the red band (the two panels are a pair), with "Administrative instructions" at 44 px bold and "प्रशासनिक निर्देश" at 34 px beneath, matching the left band's layout.
3. "बाकी बातें" is squeezed into the band's top-right corner at about 28 px and almost touches the end of "Administrative instructions". Write it as its own line inside the panel just below the band (x 980, y ≈ 470, 44 px, ink, Noto Sans Devanagari), and shift the four list slots down so row 1 starts at y ≈ 540 (keep the same slots in s118).
4. Match the left panel too: the Hindi "केंद्र सरकार" under "Central Government" is also under 32 px. Set it to 34 px.

The scene lasts 12.28 s: every time in it is between 0 and 12.28.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s117.html`: one `<section class="vs-scene" id="s117" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
