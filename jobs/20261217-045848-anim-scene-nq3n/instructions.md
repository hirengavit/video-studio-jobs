# Fix animated scene s104

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s104" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s104), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s103.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s104.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The content timing is right: the highlight moves to the MiB row on "1 MiB" (0 s), "1024 KiB" is underlined at 4.3 s, and "10 लाख 48 हज़ार 576 bytes" lands at 6.9 s on its words. But the scene breaks continuity at the seam. s103 ends with the heading "सटीक technical नाम", the big white Decimal card with "kilobyte" and the white Binary card. s104 opens at 0.2 s on a different layout: the heading is gone, both cards are rebuilt as red-header tables and the rows are moved. That is a visible jump on a "Continues" cut. The push-in is also not aimed at the binary card: it scales the whole frame, so both cards run off the bottom and the binary card touches the right edge. The underline and the Hindi note snap on with no motion.

Fixes:
1. Open on exactly s103's last frame: same heading, same Decimal and Binary cards, same rows, positions and the KiB highlight. Don't rebuild the cards as red-header tables here (if that look is wanted, it belongs in s103 too).
2. Aim the push-in with `{on:'#binary-card', zoom:1.15}` from 0.6 s, over 1.0 s, ease in-out. Check that the binary card's four edges stay inside 1920×1080 at the end; lower the zoom to about 1.1 if its bottom would be cut.
3. Draw the underline under "1024 KiB" with `draw` over 0.4 s at 4.3 s, and `fade` the Hindi note "10 लाख 48 हज़ार 576 bytes" in over 0.4 s at 7.2 s (on "10 लाख"), at 40–44 px Devanagari #6f6a63 under the MiB row inside the highlight band.

The scene lasts 10.80 s: every time in it is between 0 and 10.80.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s104.html`: one `<section class="vs-scene" id="s104" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
