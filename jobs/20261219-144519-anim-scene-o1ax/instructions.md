# Fix animated scene s191

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s191" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s191), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s190.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s191.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The "not a 4th type" beat doesn't read. The storyboard asks for a dashed ghost row "4" under the table. Instead, a tiny dashed box (about 40×24 px) with "4" is squeezed inside the left end of s190's sand note, so two containers overlap. The slate cross at 2.46 s is just as small, and "चौथी type नहीं" is crammed at the note's right end in small grey text. A phone viewer won't see what was rejected.

After the cut, the #products screen shows three white rows with only icons. Rows 2 and 3 then sit empty for the rest of the scene (about 6 s) and into s192, which goes against the CRAFT rule about cards waiting for their items. The rolled-newspaper icon also reads like a battery at this size.

Fixes:
1. Draw the ghost row as a real dashed table row directly under row 3: 1640×80 at x 140, y 905, 3 px slate dashes, with "4" at 44 px in the left cell. Move the sand note down to y 1000–1056 at 0.0 s (it isn't being read now), so the two never overlap.
2. At 2.46 s ("चौथी type", at about 2.0–3.2 s), draw a slate cross about 70 px over the "4". Write "चौथी type नहीं" at 40 px in slate (#4b4f58) in the ghost row's right cell, not in supporting grey.
3. On the #products cut at 4.44 s, bring in only row 1's white row (icon tile and empty line area). Leave rows 2 and 3 for s192 to bring in, each with its text on its own word.
4. Scale the `icon-open-wrapper` newspaper tile to about 1.4× (one scale number) so the rolled paper and its wrapper read, matching the envelope icon's visual size.

The scene lasts 10.48 s: every time in it is between 0 and 10.48.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s191.html`: one `<section class="vs-scene" id="s191" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
