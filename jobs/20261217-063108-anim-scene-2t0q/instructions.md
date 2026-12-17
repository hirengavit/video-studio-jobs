# Fix animated scene s248

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s248" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s248), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s247.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s248.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The "servers" label (2.46 s) sits on the central manager, the box that becomes SEPM at 6.16 s. Viewers will read the manager as "servers", a client. Put "servers" with its gist on a client office instead (for example beside the left office, with "desktops" moved to sit under it), so all three clients are labelled away from the manager.
2. The Hindi gists under the labels ("डेस्कटॉप", "लैपटॉप", "सर्वर") are about 20 px, far below the kit's 32 px minimum. Set them to 34 px, and the English labels to 48 px.
3. The full name in the SEPM card ("Symantec Endpoint Protection Manager", 8.14 s) is about 36 px. Set it to 44 px on one or two lines, and size the card for SEPM plus the name from the start (it sits mostly empty from 6.16 s to 8.14 s), or bring the name in at 7.4 s, when "SEPM मतलब" begins.
4. The shields drawn on the PCs at 3.76 s are only small green dots. Draw them as i-shield marks at least 40 px, or draw one larger shield on each office box, so "security" reads on a phone.
5. The caption "client-server security solution" sits about 60 px under the series pill. Move it down to y 210 at 48 px so it doesn't crowd the header.

The scene lasts 10.92 s: every time in it is between 0 and 10.92.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s248.html`: one `<section class="vs-scene" id="s248" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
