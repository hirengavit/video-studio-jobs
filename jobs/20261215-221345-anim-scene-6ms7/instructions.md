# Fix animated scene s237

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s237" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s237), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s236.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s237.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The cut to the forms sub-shot is clean and "local भाषा" highlights on its word. But from 2.3 s to 8.6 s the screen is only two small lines at the top of an empty canvas. The forms and their tags are also small.
1. Top line "Designated PA सहमति समझाता है / customer की local भाषा में": from 2.28 s to 8.4 s show it centred at y 480 at 64 px. Then move it up to y 200 at 52 px over 0.5 s just before the left form pops at 8.64, so the screen isn't empty for six seconds.
2. Form pieces: scale them from 1.3 to 1.7 (one scale number), centres at (560, 640) and (1360, 640), so they fill the space below the top line. Raise the header text "SB-eKYC-1" / "SB-eKYC-AOF" to 44 px bold.
3. Tag "जहाँ ज़रूरी हो": now ~32 px grey on grey between the forms. Make it 44 px in ink on the cream panel and place it directly above the right form's header (y ≈ 380), so it clearly belongs to SB-eKYC-AOF.
4. Labels under the forms ("सहमति form", "खाता खोलने का form"): set them to 48 px.
5. Check that the strike and cross on "Minor का e-KYC CIF" at 0.78 are drawn across the note text in slate and held at least 1 s before the cut at 2.28.

The scene lasts 15.46 s: every time in it is between 0 and 15.46.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s237.html`: one `<section class="vs-scene" id="s237" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
