# Fix animated scene s076

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s076" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s076), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s075.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s076.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The rule this scene teaches is "the entries do not add to the total" (voice 4.3–7.4 s). In the 5.4 s frame the mail list still shows only the remark, with no arrow, no strike and no "total में नहीं". That beat is drawn so late before the 7.44 cut that it barely reads. The mail list is also small: about a quarter of the frame wide, with remark text around 36 px.
1. Start the remark→Total arrow `draw` at 4.6 s (on "mail list के नीचे वाले total"). `strike` it in slate at 5.5 s, and `fade` "total में नहीं" in at 44 px slate beside the Total line at 5.6 s. It then holds about 1.8 s before the cut at 7.44.
2. Make the mail list bigger: invoice-sheet scale 1.8 → 2.4, centred at x 860, with its foot near y 980. Set the header "Mail list" at 52 px and the remark line at 44 px (wrap it onto 2 lines inside the sheet). Set "Total" at 48 px, so the total line is clearly the sheet's foot.
3. In #stationery, set "लेखन सामग्री" at 44 px in ink-grey (#6f6a63) at full opacity. It currently fades to a near-invisible tint. Fade it in by 8.0 s.
4. Make the rate-list card fit what it holds and read on a phone: "Superintendent की" 44 px red and "stationery rate list" 44 px ink. Width about 640, placed under the key term at y 620, and `slide` it up at 10.7 s on "Superintendent".

The scene lasts 13.34 s: every time in it is between 0 and 13.34.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s076.html`: one `<section class="vs-scene" id="s076" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
