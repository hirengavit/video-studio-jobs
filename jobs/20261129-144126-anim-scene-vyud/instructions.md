# Fix animated scene s052

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s052" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s052), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s051.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s052.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam matches s051. The beats land on the voice: pill 2 at 1.0 s ("दूसरी, deposit पर"), the strike on "deduction" at 3.0 s ("tax deduction नहीं"), pill 3's icon at 4.0 s ("तीसरी"), "MPKBY या SAS agents" at 6.9 s, "के ज़रिए नहीं" + cross at 11.8 s, and the source at 12.4 s. The screen notes' three items are all there with the source "SB Order 10/2023, 5 April 2023".
Check notes: the stills (1.49–4.23, 4.47–6.96, 7.21–12.42) are reading holds. The last one (5 s) is long but holds a list the voice is still reading. Intended.
Fixes:
1. Pill 3: "MPKBY या SAS agents" runs almost to the pill's left and right borders (it touches the edge on a phone). Break it into two centred lines, "MPKBY या" / "SAS agents" (Inter 700, 44, line height 1.3), and move "× के ज़रिए नहीं" down to a third line at 40 px.
2. Pill 2: "deposit पर 80C" / "deduction नहीं" renders at about 36 px with the strike making "deduction" hard to read. Set both lines to 44 px. Keep the slate `strike` on "deduction" but make "नहीं" slate #4b4f58 bold 44 so the "no" is what the eye lands on.
3. Pill 3's icon is a generic clipboard, while the storyboard asks for an agent badge. Swap it for a small ink ID-badge icon (rounded rectangle with a head-and-shoulders mark and a clip slot, 3 px ink), the same size as the other two icons.

The scene lasts 13.22 s: every time in it is between 0 and 13.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s052.html`: one `<section class="vs-scene" id="s052" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
