# Fix animated scene s121

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s121" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s121), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s120.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s121.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The compare half is good: the seam with s120 matches, the right band text pops at the start and "सिर्फ ज़रूरी अंतर" lands on its words with the highlight. The `#exam` half is the problem: after the cut at 5.76 s a 1640 px sand panel holds one line in its top-left corner, set at about 40 px (term) and 36 px (Hindi sub-line), with two thirds of the panel empty. On a phone that line is hard to read.
1. `#exam` lines: set the English term line to Inter bold 54 px and the Hindi/sub line to 46 px (line height 1.3). Move the number discs to match, and use these same sizes in s122 and s123 so the panel doesn't jump at the cuts. Line 1 stays at y 360, and the other lines keep the planned 140 px pitch (500, 640, 780).
2. Timing of line 1's sub-line: the voice says "खास international recall और redirection ढाँचा" from 8.4 to 11.2 s, but the sub-line is still typing at 10.7 s ("…ढाँचा (Reg.") and only finishes near 13 s. Start its word reveal at 8.4 s and finish by 11.0 s (about 0.25 s a word group), so "(Reg. 119A)" is on before the cut.
3. Bring the term "Accountable international request:" in at 6.4 s instead of 7.0 s ("Accountable" is spoken around 5.8–6.5 s), so the panel isn't empty for over a second after the cut.

The scene lasts 13.18 s: every time in it is between 0 and 13.18.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s121.html`: one `<section class="vs-scene" id="s121" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
