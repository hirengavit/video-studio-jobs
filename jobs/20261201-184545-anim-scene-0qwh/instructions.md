# Fix animated scene s125

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s125" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s125), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s124.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s125.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s124 holds, and the slate chip goes out as the green "दोनों लेने पर कोई रोक नहीं" chip comes in. "₹20" pops at 5.30 and "₹436" at 7.00, both on their words, and the total lands at 8.52 on "यानी ₹456". The stills the check found are reading holds, and they are intended. Problems in the total chip:

1. The total chip reads "₹20 + ₹436 =", then a wide gap, then "₹456", then "· साल का" on its own. Set it as one line with even spacing: "₹20 + ₹436 = ₹456 साल का", with ₹456 in heading red, bold and at least 56 px, and no empty gap before the result. Keep `count` on ₹456 at 9.54.
2. The rupee amounts in the chip are in a serif face (Georgia), while the amount pills on the cards use Inter. Use Inter for every amount in the chip so all the money looks the same.
3. The storyboard asks for a stamp ("stamp ₹20 + ₹436 = ₹456 · साल का"), but the total is in a plain rounded box. Draw this one chip with the perforated stamp edge in highlightSoft #fde9a6 and a #f2b705 border, since it is the key fact of the scene, and `pop` it at 8.52.
4. The "₹20" and "₹436" pills cover the middle of each card's yellow band and its perforated foot. Move each pill down by 18 px so it hangs just below the card edge, and keep the band visible above it.

The scene lasts 11.84 s: every time in it is between 0 and 11.84.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s125.html`: one `<section class="vs-scene" id="s125" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
