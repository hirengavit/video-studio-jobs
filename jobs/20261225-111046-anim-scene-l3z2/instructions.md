# Fix animated scene s067

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s067" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s067), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s066.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s067.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. This scene continues s066, but at the cut the whole slide is replaced: the heading "सही भुगतान का असर" and the cheque vanish and a new "Nomination / नामांकन" card appears that the voice doesn't mention. Start from s066's last frame instead: heading in red at top left (x 124); sand tile x 124–644, y 320–784 with the ticked cheque; white card x 716–1796, y 320–784 with "Act के हिसाब से भुगतान", the divider, "सरकार: आगे की ज़िम्मेदारी से मुक्त" (मुक्त highlighted, green tick), then "nomination में लिखी हैसियत:" with the owner and trustee pills. All of it is on at 0.00 with no entrance actions. Remove the "Nomination / नामांकन" card.
2. Keep s066's bottom band in place too: x 124–1796, y 860–980, red bar at its left edge, "Post office: सिर्फ savings का claim" bold at the same position with "सिर्फ savings" already highlighted (a static #f2b705 rect at low opacity behind the words, matching s066).
3. Put the new idea in the band's right half: a thin divider at x 960, then "पूरी जायदाद का बँटवारा" (bold, 44 px, x 1000, baseline about y 908), `fade` at 0.44.
4. At 3.52 `pop` the slate cross with "post office तय नहीं करता" as one group beneath it (x 1000, baseline about y 962). Make it 40 px, weight 600, #4b4f58, so the scene's main point isn't its faintest line.
5. Use `font-family="'Noto Sans Devanagari', Inter, sans-serif"` on all the mixed Hindi and English text, so nothing falls back to a serif.

The scene lasts 5.18 s: every time in it is between 0 and 5.18.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s067.html`: one `<section class="vs-scene" id="s067" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
