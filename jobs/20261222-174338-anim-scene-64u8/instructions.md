# Fix animated scene s218

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s218" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s218), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s217.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s218.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The first frame matches s217's end. Row 3 "देर हो: कारण लिखित में" builds on "देर" and "→ administrative instructions" fades on "administrative" (about 3.5–5.8 s). The cut to #good at 6.41 brings the form and the heading, and the six rows pop on "article / booking / असली परेशानी" (8.0–11.9 s). All six good-complaint items from the screen notes are there, complete and correct, and "असली परेशानी" is highlighted. The flagged stills are reading holds, so they're intended. The problems are text size and the bare row 3.

Fixes:
1. Claim card (if s217 gets bigger rows, carry that over here): row 3 "देर हो: कारण लिखित में" and "→ administrative instructions" at font-size 48 px. Give row 3 a small icon at the same x as the row 1–2 icons (for example a clock or a note icon, about 64 px), so it lines up with them instead of sitting bare at the card's bottom edge. Keep it at least 24 px above the card's bottom border.
2. #good list: the six row labels render at about 36–40 px. Set them to font-size 46 px, row height 92 px from y 300, so the list fills y 300–880 within x 760–1780. The numbered circles go up to about 40 px.
3. #good: bring the heading "अच्छी complaint में" and rows 1–2 in together at about 7.0 s, not 8.03, so the list area isn't a lone heading beside the empty form for about 1.5 s. Keep rows 3–6 on their words.

The scene lasts 11.96 s: every time in it is between 0 and 11.96.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s218.html`: one `<section class="vs-scene" id="s218" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
