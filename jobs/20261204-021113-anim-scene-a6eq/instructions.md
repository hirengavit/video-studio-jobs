# Fix animated scene s044

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s044" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s044), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s043.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s044.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam is fine and "बताना" / "दर्ज करना" land on their words. In the #noopen shot the timing is right: "damage दिखा" at 3.06 s, "article खुद खोलना" at 6.76 s, and the strike, cross and "अधिकार नहीं" at 8.10 s on "अधिकार नहीं". The point is weak on screen, though: the rule's verdict "अधिकार नहीं" is the smallest and greyest text there, and the cross sits about 450 px away from the line it rejects.
Check note: the still stretch from 3.23 s to 6.7 s is "damage दिखा" being read while the voice reaches "article खुद खोलने". It is about 3.5 s and acceptable.

Fixes:
1. #noopen: make "अधिकार नहीं" the verdict. Set it to 56 px bold, ink #2b2622, at y 690, keeping the same left edge (x 880) as the lines above. Fade it in 0.2 s after the strike (8.30 s), not on the same frame.
2. #noopen: move the slate cross (90 px) from x 1700 to just right of the struck line, at about x 1330, y 545, so the cross clearly belongs to "article खुद खोलना". Keep the strike at 8.10 s and pop the cross at 8.10 s with it.
3. #two: "दर्ज करना" sits about 12 px above the MS-27 pill and nearly touches it. Centre that heading over the book (x ≈ 1270), not over the card, so it keeps at least 30 px of clear space from the pill on every side.
4. #noopen: the right column fills only x 880–1240 and leaves the lower third empty. Raise the text block by about 40 px (420 → 380, 560 → 520, 690 → 660) and centre the parcel vertically at y 340–760 so the group sits balanced in the content area.

The scene lasts 9.23 s: every time in it is between 0 and 9.23.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s044.html`: one `<section class="vs-scene" id="s044" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
