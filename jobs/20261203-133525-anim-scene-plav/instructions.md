# Fix animated scene s115

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s115" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s115), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s114.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s115.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The Direct Post row works: the term, the pill "सरकारी काम; निजी पर्चे मना" and its tick. The automatic "still" from 1.48 to 10.33 s is only the detector missing the small text fades, and the row 3 terms do arrive on their words (eMO 5.5, insured 6.4, registered 7.6, कोई भी parcel 9.3). The problem is how row 3 reads. The four terms are set as one run of plain bold text, "eMO insured registered कोई भी parcel", with no separators. On a phone it reads as a single phrase rather than a list of four kinds of article, and it is smaller than the other rows' terms. In s112, just before the recap, the same four items appeared as sand pills.

Fixes:
1. Row 3 term cell: put each of the four terms in its own small sand (#f3ead6) pill with a 3 px ink outline, as in s112's loss table ("eMO" · "insured" · "registered" · "कोई भी parcel"). Use 40 px bold (Hindi in Noto Sans Devanagari), a 14 px gap between pills, x 220–1180, y 815–875. Each pill `fade`s in on its existing time (5.52 / 6.38 / 7.60 / 9.26), with the text inside the pill's group.
2. Move "खोए" to 40 px ink (#2b2622, not grey), directly under the pill row at y 925, `fade` at 9.78 as now. It is the condition the whole row hangs on, so it must read.
3. Keep row 3's right-hand pill zone (x 1250–1600) clear: if the four pills run past x 1200, step the pill text down to 38 px rather than letting them crowd the s116 pill "तुरंत लौटकर report". Don't shrink below 36 px.

The scene lasts 10.38 s: every time in it is between 0 and 10.38.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s115.html`: one `<section class="vs-scene" id="s115" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
