# Fix animated scene s173

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s173" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s173), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s172.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s173.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The HICHB beat and the CPCBR verify beat both land on their words: "PCB pending" chip, "HICHB" by 3.7 s, "Instant cheque" struck by 7.0 s, cut at 7.87 s, "दिन की सारी requests" by 10.4 s, CPCBR + EOD flag by 13.7 s, "Verify" tick by 17.1 s. The long still stretches (1.0–5.2 s, 8.2–12.7 s) are reading holds, so they're fine.

Fixes:
1. The green tick is placed right at the EOD flag, touching the "SOL EOD" label. The point is "verify before SOL EOD", so move the tick (and its "Verify" label) to about 70% along the day bar, about 120px left of the flag pole. A clear gap then shows "before".
2. The day bar has no start label, so it doesn't read as "the day". Add a small grey label "दिन" (34px, #6f6a63) at the bar's left end, appearing with the bar at 12.61 s.
3. The struck "Instant cheque" field text inside the screen is about 28px and slate with a strike, which is hard to read on a phone. Raise it to 36px and add the slate block icon at 1.3× scale, keeping the strike at 6.64 s.
4. The verify sub-shot leaves the bottom third empty and the monitor small. Scale the CPCBR screen up to 1.25× and move the whole group down about 60px, so the layout is centred below the header.

The scene lasts 17.19 s: every time in it is between 0 and 17.19.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s173.html`: one `<section class="vs-scene" id="s173" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
