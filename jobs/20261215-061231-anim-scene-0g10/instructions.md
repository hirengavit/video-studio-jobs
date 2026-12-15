# Fix animated scene s103

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s103" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s103), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s102.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s103.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The 'capacity' highlight, the Hindi सार and the "data rate · bits per second" chip all land on their words (0.76 s, 1.0 s, 2.04 s). But the payoff line at 8.2–10.1 s ("ज़्यादा bandwidth, हर second ज़्यादा data") is shown by two tiny pipes at the bottom right, and the "thick" pipe is drawn with the same line weight as the thin one. A viewer can't see the difference. The check finds nothing moving from 2.24 s to 11.21 s apart from that small draw. (The text reflow at the seam is fixed in s102.)

1. Make the two pipes big and different: about 360 px long each, thin pipe 14 px tall and thick pipe 48 px tall (two parallel ink lines with a highlightSoft #fde9a6 fill), stacked at x 1080–1440, y 900–1010. Label them "कम bandwidth" and "ज़्यादा bandwidth" at 32 px grey.
2. Make the dots carry "more data each second": the thin pipe gets 2 dots and the thick one 5, 12 px dots in heading red. Pop them with stagger 0.08 at 8.18 s, then `pulse` the thick pipe at 10.1 s on "ज़्यादा data".
3. Raise the Hindi सार "तय समय में data ले जाने की क्षमता" to 40 px in ink (it's about 30 px grey) and move it to sit 24 px under the source line.

The scene lasts 11.26 s: every time in it is between 0 and 11.26.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s103.html`: one `<section class="vs-scene" id="s103" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
