# Fix animated scene s034

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s034" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s034), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s033.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s034.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The trap beat breaks several rules. The rule strip "Accompaniment must match the category / सार: साथी उसी category का हो" lands on top of the banner and touches the trap line just under it. Its text is about 36 px, with the सार line about 28 px. It is also on screen for only 1.3 s (6.26–7.56) before the cut. The remember bar is a thin grey strip squeezed in under the cards, with its text at about 36 px. Its "₹5 लाख" shows from 1.5 s, but the voice reaches "₹5 लाख" only at about 4.4 s. The green "₹2 लाख" pill ends up far away at the right end of the bar instead of beside the struck amount. In the #ex half, the grey note is cramped right against the card tops, and the two cards sit empty. The jump at 7.58 s in the check notes is the planned cut to #ex.

1. Remember bar: build it in the free band under the cards (with s033's layout fix, y 920–1000, x 120–1800, height 80). Set it in 44 px bold. Type only "Accompanied GDS:" at 1.54 s and add "₹5 लाख" (slate) at 4.3 s, on its spoken word. Strike it at 4.6 s, then pop the green "₹2 लाख" pill right beside it (about 24 px gap) at 6.0 s.
2. Rule strip: take it off the banner. Put it in the empty lower part of the banner, under the trap line (inside the banner group at y 560–630, cream document strip, English in 40 px Georgia, "सार: साथी उसी category का हो" in 40 px), so it touches neither the trap line nor the cards. Bring it in at 4.6 s together with the strike, so it holds about 3 s before the cut. Fade the source line in under the remember bar.
3. #ex: move the grey note "कोई कम local limit नहीं" to the right of the title on the same baseline (x about 520, 44 px), not squeezed between the title and the cards. Start the cards at y 300 so there is at least a 30 px gap under the title.
4. Bring card 1's heading "₹1,50,000" in at 11.3 s, when the voice says it, rather than leaving both cards empty to the end. s035 should then start with the heading already shown, not counting from zero.

The scene lasts 11.30 s: every time in it is between 0 and 11.30.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s034.html`: one `<section class="vs-scene" id="s034" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
