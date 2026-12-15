# Fix animated scene s278

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s278" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s278), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s277.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:ledger-cash-book-open` (and `photo:ledger-cash-book-open-cutout`, its subject cut out): an old handwritten account ledger or cash book lying open, columns of handwritten figures visible, no readable personal names (Книжка сберегательная № 880054 польской почтово-сберегательной кассы. Записи по счёту--moneymuseum-by), 1920×1452. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s278.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The Supervisor pill and "enquiry" on the screen land on their words. The cut to the form and rule card at 6.95 fits "SB-eKYC-AOF में एक नियम है". The problems are the passbook and the picture used for it:

1. Passbook placement (physics): from 4.6 the photo sits past the desk's right end. Its right half overhangs empty floor and its base hovers at ledge height, with nothing under it. Place it fully on the ledge, with its right edge at least 20 px inside the desk's right end (about x 1380 instead of 1500), base on the ledge top. Use `place` so it lands rather than sliding in mid-air.
2. Wrong item: the picture is credited "Ledger · MoneyMuseum" and shows an old ledger page, not a post office passbook, while the voice says "passbook". Use the posb-passbook piece (the storyboard's fallback), or a real POSB passbook cut-out, and keep the red attest ring on it.
3. Rule card: from 6.95 to 11.3 the card shows only "एक नियम" (4.3 s of empty white card). At 10.4, on "नियम है", swap in the card's first line "सभी खाते मिलाकर" so the card isn't empty for the whole hold. s279 then starts with it already in place.

The scene lasts 11.35 s: every time in it is between 0 and 11.35.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s278.html`: one `<section class="vs-scene" id="s278" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
