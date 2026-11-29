# Fix animated scene s128

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s128" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s128), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s127.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s128.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s127 is clean. "7.4% सालाना" is added to the chip on "7.4 percent सालाना" (3.5 s), then the scene cuts to the calculation card at 6.48. "₹10,00,000 ×" fades in at 8.3 s and "7.4 ÷ 100 ÷ 12" at 10.2 s, both on their words, and the formula matches the screen notes. Problems:
- The added "7.4% सालाना" sits on the chip's bottom border and spills out of the chip (text touching its container edge).
- The calculation text is about 40 px Georgia, against the 60 px in the storyboard, and the title about 36 px. The formula line is one thin line at the top of a big white card that stays two-thirds empty for the whole scene, so on a phone the key line is small.

Fixes:
1. Make the chip tall enough for three lines (or use the s127 fix's bigger panel). Put "7.4% सालाना" in Inter 700 52 #9e1b1b inside it, at least 16 px above the bottom edge, and `pop` it at 3.52 as planned.
2. On #calc, set the formula line to Georgia 64 px, centred at x 960, y 420 ("₹10,00,000 ×" then "7.4 ÷ 100 ÷ 12" on the same line). Set the title "एक महीने का ब्याज" to Noto Sans Devanagari 700 52 at y 300.
3. Keep the card at x 200–1720, y 220–940 for s129's lines at y 580 and 720. Until they arrive, give the empty lower half a faint dashed #ead9a8 guide at y 580 and 720, or start a 3% push-in toward the formula from 8.3 s and return to zoom 1 before the scene ends, so the formula reads as the focus rather than a small line in an empty card.

The scene lasts 14.06 s: every time in it is between 0 and 14.06.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s128.html`: one `<section class="vs-scene" id="s128" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
