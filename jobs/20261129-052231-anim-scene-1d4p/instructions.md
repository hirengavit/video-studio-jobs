# Fix animated scene s181

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s181" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s181), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s180.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s181.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The storyboard says screen B redraws the s179 board identically. This scene uses a different board instead: an English heading, a shifted grid, serif type, white tag pills and ticks at the bottom-right. So the cut from s180 visibly jumps, and s184 jumps back. The timing is right: 10 साल, then the minor lines, then Joint A · Joint B, "3 adults तक" and Joint A.

1. Heading: replace "Key Points" with `याद रखने वाली बातें` in red #9e1b1b, 52 px, at x 380, y 240. Put the pills back at `NSC` x 1180–1330 and `KVP ×2` x 1350–1540, y 186–250, as in s179 and s180.
2. Grid: place the cards at s179's coordinates: TL x 380–924, y 280–620; TR x 996–1540, y 280–620; BL x 380–924, y 660–1000. TL now sits about 80 px too far left, and BL butts against TL with no gap. Use `piece:stamp-edge-card` at a single scale of 0.85.
3. Card type as in s179:
   - Tags: cream Inter 34 px plain text at the top-left, not a white mini-pill.
   - Main facts: "10 साल" in Inter 700 at 80 px; "Joint A · Joint B" in Inter 700 at 64 px.
   - Hindi lines: "पूरे कर चुका minor / खुद खाता खोले", "3 adults तक" and "सबको साथ में" in white Inter/Noto Devanagari, 40 px, line height 1.3.
   - Use no serif anywhere.
4. Ticks: move each tick disc to the card's top-right (green #2e7d4f, r 30, white 4 px ring). Keep the pop times at 4.42 and 8.06.
5. BL card: at 9.66, put "सबको साथ में" at 40 px on its own line under the bold "Joint A" (56 px). It now sits beside Joint A at about 24 px, too small for a phone.

The scene lasts 10.94 s: every time in it is between 0 and 10.94.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s181.html`: one `<section class="vs-scene" id="s181" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
