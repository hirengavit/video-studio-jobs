# Fix animated scene s018

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s018" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s018), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s017.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s018.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The three questions are this scene's whole idea ("कौन-सा office, कौन-सा customer, कौन-सा खाता"), but they're written in tiny two-line tags (about 28–30 px) on a small terminal. On a phone they can't be read. The terminal fills only about half the frame, and the big monitor screen stays blank for 6.7 s. The table half (SOL row, highlight at 10.24) is fine.
1. #questions: scale the `cbs-counter-terminal` up to about 1.35 (one scale number), centred under "तीन सवाल", so it fills the space between the title (y 180) and y 1000 with even margins.
2. #questions: write each question on one line at 44 px minimum ("कौन-सा office?", "कौन-सा customer?", "कौन-सा खाता?"), with 'Noto Sans Devanagari' and line height 1.3. If a tag can't hold that, also write each question big (56 px, ink) as a stacked line on the blank monitor screen when its tag pops: office 2.54, customer 3.76, खाता 5.44.
3. #questions: on each pop, give that tag a soft highlight band (#fde9a6) and fade the earlier tag's band to none, so the eye follows the spoken question. Use one highlight at a time.
4. #table: match s017's table y and title. Either keep "पहचान के 6 शब्द" above the table or drop it in both scenes, so the returning table doesn't jump.

The scene lasts 12.46 s: every time in it is between 0 and 12.46.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s018.html`: one `<section class="vs-scene" id="s018" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
