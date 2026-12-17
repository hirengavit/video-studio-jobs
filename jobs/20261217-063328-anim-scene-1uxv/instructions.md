# Fix animated scene s252

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s252" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s252), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s251.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s252.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is right: the green pill lands on "GUP चालू रखिए", the stamp on "सीमा है 10 से ज़्यादा", and the Hindi strip on "11 या उससे ऊपर". There are two visible problems: a jump at the seam, and an empty card.

1. Seam: s251 ends with pill-style labels ("central server" at the left of the server, "updates download" on a white pill, "10 से ज़्यादा systems" on yellow), the yellow outline on the big office and the zoomed framing. s252 opens with every label restyled and moved, and with the outline and the "10 से ज़्यादा" label gone. Start the #on shot exactly as s251's last frame (same labels, positions, outline and camera), and only add the green "GUP चालू रखें" pill at 1.90 s.
2. Size: in the s252 restyle, "updates download" is about 24 px and "उसी subnet में बाँटना" about 28 px, which is under the kit's 32 px minimum for Hindi. Keeping s251's labels (fix 1) solves this. Otherwise set them to at least 36 px.
3. Empty card: from 4.98 s to 8.42 s (about 3.5 s) the fact-stamp card is a blank red card with an empty white strip. On "Exam का trap गिनती में है" (about 5.8 s), write a heading "Exam trap: गिनती" (48 px, white) in the card. Then `swap` it to "GUP: more than 10" at 8.42 s.
4. Keep the white strip hidden until 10.28 s, and fade it in together with "10 से ज़्यादा = 11 या ऊपर", so the strip never sits empty.

The scene lasts 12.00 s: every time in it is between 0 and 12.00.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s252.html`: one `<section class="vs-scene" id="s252" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
