# Fix animated scene s143

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s143" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s143), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s142.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s143.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The fade in on the mail list with ticks reads, and the ⇄ arrows and the three amber remark lines come in around "record" and "remark" (~2.7 and ~5.8). The weak part is the scene's point, "इनकी entries total में नहीं जोड़ी जातीं" (9.0–12): it is the smallest thing on screen. The planned zoom 1.1 and the ease down to the foot at 7.14 don't show in the frames either; the sheet stays at zoom 1 and fills only about a third of the width. The stills (7.39–10.09, 10.34–12.06) are holds, which are fine once the key elements are readable.

1. Apply the planned camera: `{on:'#mail-list', zoom:1.1}` from 0, then ease to the sheet's foot (y +80) at 7.14 so that the Total box and the remark rows fill the view when the voice reaches "नीचे वाले total".
2. Raise the remark lines #rem-1..3 ("Portfolio — remark", etc.) from about 30 px to 44 px. Give the sheet room by scaling it to fill y 150–1010.
3. #skip-bracket currently reads as two stacked brackets running from the top rows down to Total. Redraw it as one amber bracket on the sheet's right edge that spans only rows 5–7, with a short arrow that curves past the Total box (not into it).
4. The struck ghost line "remarks को total में जोड़ना" is about 28 px and the strike makes it unreadable. Set it to 44 px in slate, place it inside the empty lower half of the right note card area (y ≈ 760), and strike it at 10.48 as planned, with the strike line thinner than the text height.

The scene lasts 12.11 s: every time in it is between 0 and 12.11.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s143.html`: one `<section class="vs-scene" id="s143" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
