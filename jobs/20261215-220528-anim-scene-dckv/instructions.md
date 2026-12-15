# Fix animated scene s206

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s206" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s206), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s205.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s206.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The bottom strip slides up over the bottom edge of both cards, and the "जैसे doorstep सेवा book करना" line touches it: an overlap a viewer will notice. The cheque icon is squashed to a thin line once struck, and the slate cross sits at the far right end of the strip, not on the cheque icon.
1. Shorten both cards so they end at y ≈ 850 (left and right cards, y 300–850), and keep the strip at y 880–980, so there is a clear ~30 px gap. Do the same in s205 so the seam is unchanged.
2. Doorstep example under "service requests": 40 px in supporting grey #6f6a63, with a 12 px gap below "service requests". It now renders ~32 px and crowds the card's bottom edge.
3. The cheque-leaf icon at the strip's left must stay a cheque: one uniform scale (~0.35, never scale(a b)), ~70 px tall, filling the strip's height.
4. Draw the slate strike across the cheque icon at 5.52 s and the slate cross centred on the cheque icon at 6.88 s, not at the strip's right end.
5. Strip text "Phone पर: instrument देना/पहुँचाना नहीं" at 44 px in slate #4b4f58, starting right after the icon.

The scene lasts 7.97 s: every time in it is between 0 and 7.97.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s206.html`: one `<section class="vs-scene" id="s206" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
