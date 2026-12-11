# Fix animated scene s136

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s136" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s136), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s135.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s136.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The summaries shot continues from s135 and adds the screen icon with "data system में" and the source line. At 6.46 s it cuts to the SB Order doc card, and the Hindi "जाँच के लिए ज़रूरत हो तो —" fades in at about 10 s, on its words. The new elements in the first shot are too small, and the seam jumps.
1. Seam: s136 opens with a thin line through the pen, while s135 ends with a thick brush across its tip. Start s136 with exactly s135's final strike (same width, colour and position), or fix both to one style, as in the s135 fix.
2. `system-screen-icon`: now it is ~160×120 px, squeezed between the BO sheet and the pen. Scale it to about 300 px wide and place it as the main new element, for example x 1050–1350, y 420–640 between the sheets and the struck pen. Put "data system में" under it at 48 px Noto Sans Devanagari, ink. Now it sits ~36 px under the SO sheet, away from the icon.
3. Source line "revised manual · 18 May 2021": raise it from ~28 px to 36 px grey Inter, and put it at the bottom of the card on the left, clear of "CSI में हाथ से नहीं". It is the voiced fact at 2.9–4.9 s, so `fade` it on "18 May 2021" (about 2.9 s).
4. Doc card: the body is empty from 6.46 s to about 9.9 s, and the source text under the card (~28 px) repeats the header. Raise the source line to 34 px, as the doc-card standard says, and bring the sand "सार" panel's empty frame in at 6.46 s with the card, so that only its Hindi line waits for "जाँच के लिए".

The scene lasts 12.10 s: every time in it is between 0 and 12.10.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s136.html`: one `<section class="vs-scene" id="s136" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
