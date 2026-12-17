# Fix animated scene s120

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s120" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s120), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s119.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s120.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The #net part works: the far server pops and its dashed link draws on "दूर के server", and the cut to #coverage lands on "इलाके के हिसाब से". The coverage screen has three problems. From the cut, LAN, MAN and WAN show their terms, full forms and Hindi, while plate 1 sits empty until 7.23 s. So when the voice says "चार नाम, screen पर" (4.5–6.1 s), only three names are there, and the empty plate looks like a missing item. The Hindi lines ("कमरा, office, building", "शहर या कस्बा") render in a serif fallback, not Noto Sans Devanagari. And the type is small: full forms about 36 px (storyboard: 44) and Hindi about 28 px (kit floor: 32).

1. Show all four names from the cut (3.11 s): put "PAN", "Personal Area Network" and "व्यक्ति के आसपास" on panel 1 in the same quiet grey/white state as the other three. At 7.23 s light it (lit-1 fades, plate-1 turns highlightSoft and the term turns heading red), and at 7.85 s / 9.43 s recolour its full form and Hindi to ink. Don't pop them in from nothing. Keep LAN/MAN/WAN grey until s121 lights them.
2. Set font-family "'Noto Sans Devanagari', Inter, sans-serif" on every Hindi line under the panels and on the heading, so "कमरा, office, building" etc. stop rendering in serif.
3. Sizes per the storyboard: full forms in Inter 44 px (two lines), Hindi meanings 40 px at y 860, plate terms 64 px. If they collide, widen the gaps between panels or scale the whole network-coverage-icons group up (one scale value, e.g. 1.1, it has room below), rather than shrinking the text.
4. "Personal Area Network" and its Hindi are lighter than the other panels' labels while being the lit one (9.6 s frame). Make the lit panel's text the darkest on screen (ink #2b2622), and keep the others supporting grey.

The scene lasts 12.12 s: every time in it is between 0 and 12.12.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s120.html`: one `<section class="vs-scene" id="s120" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
