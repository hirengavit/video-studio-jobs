# Fix animated scene s156

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s156" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s156), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s155.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s156.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from s155 keeps the form in place, and the right column becomes the "साथ में" list. Passbook "या" certificate arrives on its words, and ₹100 and "+ लागू tax" land on "₹100" and "लागू tax". The #offices shot puts a tick on the old office at about 9.7 and a tick on the new one at 12.4 ("उस office में"), which reads well.

Fixes:
1. Row 3 (coin and "Fee / शुल्क") lands at about 5.5 s instead of 4.34 s. The check finds no motion from 2.49 to 5.47 s, and the 5.5 s frame is the first to show it. So the voice says "fee" at 4.3 over an empty row, and then the row and the ₹100 pill arrive together. Start row 3's pop at 4.34 s so that it lands about a second before the ₹100 pill at 5.48.
2. In #offices, the small form (scale 0.45) has a band "GSPR Form-5" that can't be read on a phone (about 10 px tall). Raise the form to scale 0.6 so the band text is at least about 30 px. It still sits above building A without touching the dome (keep a gap of 20 px or more).
3. The right-column Hindi "शुल्क" under "Fee" renders below 32 px. Set it to 40 px grey, the same as the other term pairs.

The scene lasts 13.22 s: every time in it is between 0 and 13.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s156.html`: one `<section class="vs-scene" id="s156" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
