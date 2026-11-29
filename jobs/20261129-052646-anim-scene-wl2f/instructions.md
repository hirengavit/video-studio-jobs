# Fix animated scene s189

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s189" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s189), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s188.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s189.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

This is a good closing image. It wipes into CLOSE with the NSC certificate on at 0.0, and the KVP certificate slides in at 2.20, before the voice says "KVP". The pills pop at 3.44 and 4.76 on "maturity और closure". The `तारीख` postmark stamps at 7.44 on "खाते की तारीख" (7.7), and ink lines tie it to both certificates. `तारीख पक्की` pops at 9.82 on "तारीख पक्की कर". The long still stretch to the end is the intended calm hold, with the underline at 13.08 as the last beat. The problems are size: the pills are tiny, and the layout uses only the middle third of the frame's height.

Fixes:
1. Pills `maturity / परिपक्वता` and `closure / खाता बंद`: the Hindi lines render at ~24 px and the English at ~34 px, which is unreadable on a phone. Redraw the pills at x 700–950 and 970–1220, y 600–730, with English at 48 px weight 700 and Hindi at 40 px, ink on cream as now.
2. Certificates: raise `piece:security-certificate` from scale 0.9 to 1.05 (546×378), with NSC at x 100–646 and KVP at x 1274–1820, y 270–648, so the main objects fill their side of the frame. Re-run the ink lines from x 646 to the ring's left edge (840) and from the ring's right edge (1080) to x 1274.
3. Stamp card: raise `piece:stamp-edge-card` from scale 0.55 to 0.65 (416×260), centred on x 960 at y 760–1020, and set `तारीख पक्की` to 64 px, so the closing message is the biggest text on screen.

The scene lasts 15.26 s: every time in it is between 0 and 15.26.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s189.html`: one `<section class="vs-scene" id="s189" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
