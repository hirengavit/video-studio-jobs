# Fix animated scene s095

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s095" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s095), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s094.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:customs-declaration-label` (and `photo:customs-declaration-label-cutout`, its subject cut out): a customs declaration label (CN 22 or CN 23) stuck on an international postal parcel, the label readable as a customs form, no private address readable (People's Republic of China — Customs Declaration (parcel)), 1641×1680. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s095.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The exception card holds while "इससे खत्म नहीं होती" finishes. The cut to #customs falls on "अब customs duty", and R1 builds on "sender या addressee से customs duty और दूसरी fees". The words are timed well, but the new slide reads as empty:

1. The cut to #customs at 2.31 shows a bare ruled card on an empty canvas, and the title only arrives at 2.49+ (frame 2.5 s: card only). Bring the anchor in on the cut: title "Customs duty" `fade` at 2.31 (dur 0.3), and "सीमा शुल्क" at 2.55 instead of 3.00.
2. The #rules card (x 760–1800, y 320–990) shows four ruled row slots from the start but holds only row 1 for the whole scene. That is about two-thirds of an empty white card for 9 s, against "a card doesn't sit mostly empty". Don't draw the empty separators at y 635 and 855 at the start. Leave them out of this sub-shot (s096/s097 draw each one when its row arrives), and keep only the line at y 505 under R1.
3. Bring the kicker "Regulations" in on its word (3.3 s) and R1 l1 at 5.0 s ("post office को sender…" starts at 5.0; currently 6.39, so "sender" arrives a second late): `[5.0, 'words', '#r1-l1', {gap: 0.3}]`.

The scene lasts 11.25 s: every time in it is between 0 and 11.25.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s095.html`: one `<section class="vs-scene" id="s095" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
