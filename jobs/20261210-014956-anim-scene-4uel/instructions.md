# Fix animated scene s001

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s001" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s001), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:rms-mail-van-railway` (and `photo:rms-mail-van-railway-cutout`, its subject cut out): an Indian Railway Mail Service (RMS) mail van / postal railway coach on a train, side view, the coach clearly visible (Mail Service Coach), 1184×888. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s001.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The yellow band on "set" in the title is already on at ~1.2 s, together with "Sorting office" (the check sees no motion from 1.5 s on, and the 2.5 s frame shows both highlighted). The voice says "set" at about 3.0 s ("Sorting office और set [3.4]"). Keep the 'sorting office' highlight at 1.20 and move the 'set' highlight to 2.98, as the storyboard says. The kit says a word is highlighted when it is said, not before.
2. The bottom band (#rms-band) is an empty sand box with only "RMS" in it from about 5.4 s to 9.4 s. Size the band to fit "RMS" alone at first (about 240 px wide) and widen it to its full width (x 120–1000) as "Railway Mail Service" types in at 9.46, so the card doesn't sit mostly empty for 4 s.

Everything else holds: the anchor (emblem, title, photo cut-out with credit) is there from the first frame, the "अंदरूनी ढाँचा" note lands on its word, and the 1.5–5.2 s still stretch is fine once the "set" highlight moves into it.

The scene lasts 11.26 s: every time in it is between 0 and 11.26.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s001.html`: one `<section class="vs-scene" id="s001" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
