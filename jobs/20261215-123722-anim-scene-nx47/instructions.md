# Fix animated scene s046

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s046" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s046), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s045.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s046.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The fade on the change of section is right. The heading is on at 0, and the strip "अलग-अलग काम → अलग-अलग bodies" arrives at about 3.7, on "अलग-अलग bodies के पास". The five cards pop on their spoken words (Approval about 5.2, Technical advice about 5.9, Implementation about 7.4, Evaluation about 8.7, Payment about 10).
1. "Implementation" has been auto-shrunk to about 20 px while the other labels are about 44 px, so it is unreadable on a phone and the row looks uneven. Widen the cards to 330×300 (gap 25, x 110–1810), or set every English label to one size that fits "Implementation" (40 px), so all five match.
2. The Hindi lines under the icons (मंज़ूरी, तकनीकी सलाह, लागू करना, मूल्यांकन, भुगतान) are about 28 px grey, under the 32 px minimum. Make them 36 px with 1.3 line height, and put "Technical advice" on one line, or two lines at the same size, so its Hindi doesn't touch the card's bottom edge.
3. From 0.25 to 3.5 s only the heading sits at the top of an empty canvas. Fade the strip in at 2.3 (on "अलग-अलग काम") instead of 3.66, and fade the five empty card outlines in at 0.0, with icons and words popping on their words as now, so the frame has its anchor from the start.

The scene lasts 10.68 s: every time in it is between 0 and 10.68.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s046.html`: one `<section class="vs-scene" id="s046" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
