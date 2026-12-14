# Fix animated scene s148

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s148" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s148), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s147.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s148.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

s148 is a cut continuing s147, but its first frame is a different layout. The term card goes from red-filled to a white outline. The register book is redrawn at another size and position. The HO/SO icons shrink to tiny drawings with unreadable labels. The source line at the bottom disappears. Viewers will see the whole screen jump at the cut. The pills and the file-mark swap land on their words.

1. Start from s147's final frame exactly: the same `register-book` (400, 960) scale 1.0 with "Inward" on the spine, the same red term card x 760–1780, y 200–520 (white title, yellow Hindi), the same white meaning card y 560–700, the same HO/SO `post-office-icon`s at x 1100 / 1400 with their "HO" / "SO" labels at the s147 size, and the source line at the bottom.
2. Make room for the in-charge row by moving the HO/SO icons up to base y 800 (`move` 0.4 s at 0.3 s) instead of redrawing them. Then put "in-charge:" and the three pills on one row at y 900, pills 48 px text and at least 220 px wide. "Gazetted" currently touches its outline: give it 30 px padding each side.
3. At 6.54, `swap` only the text inside the meaning card to "file marks वाले references दर्ज", keeping the card where it is. Don't replace the card with free red text.
4. Place the sand folder tag beside the register's right side (around x 640, y 860), not over its bottom edge. Keep it at scale 1.0 so it doesn't hide the book.

The scene lasts 10.02 s: every time in it is between 0 and 10.02.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s148.html`: one `<section class="vs-scene" id="s148" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
