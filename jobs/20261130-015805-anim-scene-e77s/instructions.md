# Fix animated scene s091

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s091" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s091), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s090.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s091.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The trap's verdict is lost. At 0.2 s only the slate strike shows, and the cut to `#open` at 1.6 (the jump at 1.74) leaves the slate cross, "गलत" and the remember bar "supervisor की जाँच लागू रहती है" under a second on screen. Keep `#trap` until 2.3 (the voice says "अब MIS" around 2.4). Do the strike at 0.2, the cross `draw` and "गलत" `fade` at 0.6, and the remember bar `reveal` at 0.9, so the bar holds about 1.4 s.
2. The chips arrive before their names: MIS pops at 1.8, but the voice says "MIS" around 2.4. Re-time the chip `pop`s to MIS 2.4, TD 3.3, KVP 4.4 and NSC 5.6, and keep "खोलना" `fade` at 6.46.
3. The fingerprint scanner icon on row 1 is about 40 px and reads as an eye or a camera, not a scanner. Raise `fingerprint-scanner` from scale 0.25 to 0.45 and centre it on the row's height at x ≈ 1640. Do the same on row 2 in s092 so the two match.
4. The 5-row step card sits empty under the chips from 1.6 to 7.36 s. Fade the card in at 6.3, on "Data entry" (narration 6.5), with row 1's `reveal` at 6.6. Until then the four chips are the screen's one idea.

The scene lasts 10.46 s: every time in it is between 0 and 10.46.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s091.html`: one `<section class="vs-scene" id="s091" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
