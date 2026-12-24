# Fix animated scene s283

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s283" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s283), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s282.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:mobile-payment-app` (and `photo:mobile-payment-app-cutout`, its subject cut out): A smartphone in a hand or on a table showing a mobile payment or banking app screen (UPI-style payment), the phone screen clearly visible, no personal details (Banca móvil) (shown in the scene before; use it where this scene continues that frame), 1920×1280. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s283.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The closure row, ₹150, + GST and Full KYC → Premium all land on their words, and every value is correct. Two problems: the cut drops the place chips, and the #prem chip is squeezed onto the red card's edge.

1. Seam: s282 ends with the "IPPB banking outlet" and "post office" chips in #bio, but at 0.0 they are already gone. Start with them visible and fade them grey (opacity 0.4) on "न" (0.0–0.4 s). Then fade them out at 1.2 s, and fade #close in at the same place as they leave, so nothing vanishes at the cut.
2. #prem "Full KYC → Premium" sits across #dname's bottom dashed border, and the yellow arrow #up is half hidden behind its left edge. Either grow #dname down to y 540 and put #prem inside it at y 470–520, or put #prem below the card in the gap (y 500) and shift #bio down by 40 px. Keep #up fully visible to the left of the chip.
3. The "closure charge" label above ₹150 is about 24 px. Raise it to 36 px, or drop it and let "₹150 + GST" stand.
4. Keep the #app photo at the enlarged size set in s281/s282 (about 500 px wide), so s284 opens without a size jump.

The scene lasts 11.70 s: every time in it is between 0 and 11.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s283.html`: one `<section class="vs-scene" id="s283" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
