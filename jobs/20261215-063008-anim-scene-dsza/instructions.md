# Fix animated scene s158

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s158" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s158), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s157.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s158.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The fade to two new cards fits a new screen. The title lands on "अलग-अलग खराबियों" (~3 s), and the office, crossed solid line and dashed backup line land with "Office का connection टूटे, तो दूसरा link" (5.8–7.7). The problem is the left drawing. It is tiny inside a 780×640 card: it fills about a quarter of the card's width and sits low, with a large empty area above and below. The server at the far end of the backup link is also only half drawn (faint grey) when the line reaches it.

1. Scale the left card's drawing up so it fills the card body. Set po-building-icon to scale 1.0 (from 0.6) at about (640 680), set the server to scale 1.6 at about (300 690), and lengthen the solid and dashed lines to match (solid line at y 650, dashed at y 720), with the slate cross centred on the solid line. Centre the group vertically in the body (y 400–880).
2. Bring the server in with the office at 5.04 (fade or draw, dur 0.4, full opacity), so it is solid before the dashed line is drawn to it at 6.96. At 5.4 s it is still a faint outline, so the link reads as going nowhere.
3. Give the title room. Move it to y 215 at 52 px, or move both cards down 30 px (y 290), so the title doesn't sit tight against the card headers.
4. The right (DRC) card sits empty for the whole scene, about 9 s, and that empty card is the main thing on screen. At 2.90, on "अलग-अलग खराबियों", fade in a grey keyword line in it, 40 px at y 640: "site बंद → दूसरा centre". Fade it out at the start of s159 before the buildings are drawn, so the two never overlap.

The scene lasts 8.92 s: every time in it is between 0 and 8.92.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s158.html`: one `<section class="vs-scene" id="s158" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
