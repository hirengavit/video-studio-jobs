# Fix animated scene s298

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s298" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s298), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s297.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s298.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The cut to #cprc at 2.02 shows an empty red stamp card for 1.8 s before "CPRC" is stamped at 3.82, and the whole right half is empty. Move the #cprc shot change to 3.6 s so the carried example (with the "Transaction SOL" pill highlighted and the right building pulsed) stays up through "कुछ लेनदेन, centrally". Show the stamp card at 3.6 and stamp "CPRC" at 3.82, so a blank red block is never on screen.
2. At "इनकी list screen पर है" (7.4–9.4 s) only the header band is visible, so the viewer looks for a list that isn't there. At 7.7 s reveal (from up, stagger 0.1) five empty white row strips under the header: x 760–1800, 112 tall from y 310, thin #ead9a8 rules, grey number 1–5 at x 800, 40 px. Give them the same ids s299 uses, so that s299 only writes the text and moves the #fde9a6 band into them, without revealing them again.
3. Keep the system-screen-icon pop at 9.84 s, but start the sub-line "Automatic और दूसरे channels" words at 9.6 s so they finish by about 11.6 s ("channels वाले लेनदेन"). The icon pop then follows the words instead of landing on the same frame.

The scene lasts 13.40 s: every time in it is between 0 and 13.40.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s298.html`: one `<section class="vs-scene" id="s298" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
