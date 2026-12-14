# Fix animated scene s011

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s011" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s011), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s010.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s011.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Matches the storyboard and screen-notes Part 1 (a). SO slip row with "हमेशा ज़रूरी" and a green tick on "SO slip" (4.0 s). The five "may contain" rows are all present, complete and correct (count 5: cash bag; IPOs for sale; passbooks/SB warrants/other SB documents, SB slip; returned BO DTRs; remarks-column documents), and they reveal on "बाकी पाँच चीज़ें" and are readable by about 9.5 s. The stills are the planned reading holds. Problem: row 3's text has been shrunk to fit and reads about 34–36 px, clearly smaller than the other rows (about 44 px). This list is held through s014, and row 3 is the focus of s013.

1. Row 3 ("Passbooks, SB warrants of payment, बाकी SB documents (SB slip में)"): set it to the same 44 px as rows 1, 2, 4 and 5. Don't shrink to fit. Let it wrap onto two lines inside a 130 px row and trim rows 1, 2, 4 and 5 to 92 px each, so the five rows still span y 430–960 inside the card. Hindi line height 1.3, not touching the band edge.
2. Row text overall: the card runs x 160–1760 but most rows end near x 1300. Raise all five rows from 44 px to 46 px (stays inside the row bands) so the list reads better on a phone.

The scene lasts 10.76 s: every time in it is between 0 and 10.76.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s011.html`: one `<section class="vs-scene" id="s011" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
