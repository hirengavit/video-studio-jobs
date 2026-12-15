# Fix animated scene s096

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s096" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s096), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s095.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s096.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

All six timeline events and the grey footer "1,000 ATMs — Dec 2020 and Dec 2024 reports" are present (six counted, matching the screen notes). The #vendor card lands well: postmark, label, then "AGS Transact Technologies Limited" word by word on 12.4–15.4 s. But #timeline is not the timeline viewers saw in s084–s091:

1. Continuity: #timeline uses a different layout. It has a thin track at the top (y ≈ 210) and a 3×2 grid of cards not tied to their stops. There is no "ATM & EMV timeline" title, card 4 is no longer yellow, and cards 1 and 3 are worded differently. Rebuild it as s091's final frame: same title and subtitle, track at y 560 from x 160 to 1760, six stops at x 220/520/820/1120/1420/1720. Put cards 1, 3, 5 above (y 340–510) and 2, 4, 6 below (y 610–780), with the same card texts as s091 and card 4 yellow, and the footer at y 900.
2. Card 5 ("30 Aug 2022") slides down through card 2 at 0.2 s, and its faded date overlaps card 2's bottom. In the rebuilt layout card 5 sits above stop 5 (x 1220–1620, y 340–510). Slide it down from y 300 with opacity 0→1, with its text arriving after it lands (~0.6 s).
3. The text is too small: "Thyagaraya Nagar HO, Chennai" and "DoP announcement · 20 Jan 2026" are ~24 px, the event lines ~34 px and the footer ~36 px. Use date 42 px bold, event 38 px ink, every secondary line ≥ 32 px and the footer 38 px.
4. #vendor: the document card is ~600 px tall but its content fills only the top half. Centre the postmark at y ~560, put the label at y ~520 and the name (60 px, two lines) at y ~600–700 beside it, and trim the card to y 300–820.

The scene lasts 16.06 s: every time in it is between 0 and 16.06.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s096.html`: one `<section class="vs-scene" id="s096" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
