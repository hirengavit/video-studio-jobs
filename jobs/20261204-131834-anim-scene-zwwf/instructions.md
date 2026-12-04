# Fix animated scene s187

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s187" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s187), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s186.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s187.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The close works: the doorstep hand-over and beat line come back from the overview, with the three dots lit, the three words under them and the red final line "हर eMO, भरोसे के साथ घर", which is underlined on "घर". It fades in from the summary card as planned, and the words line up with the voice ("साफ़ हिसाब" at about 4.2 s, the final line at about 6.3 s, the underline as "घर" is said). The motion is the problem. The planned slow 5% push-in doesn't happen: the door and dots are in the same place and at the same size at 0.2 s and at 10.8 s. The check also found the screen fully still from 0.5 to 4.2 s and from 7.4 to 10.8 s, so the closing words sit on a frozen slide.

1. Add the push-in from the storyboard: camera [[0, zoom 1], [10.89, zoom 1.05, y 20, 'inOut']], centred so the final line at y 930 and the house icons at x 1760 stay in frame at 1.05.
2. Bring "सही क्रम" in on its word: fade at 1.85 (voice "सही क्रम" 1.9 s), not before 0.5 s. Then pulse dot 2 at 2.0 with amount 0.25, so the bump is visible (the current pulse doesn't show in the motion strip).
3. Pulse dot 3 (amount 0.25) at 4.1, together with "साफ़ हिसाब", to match dot 2, so each stage of the beat lights up as it is named.
4. Add a soft glow or pulse on the rupee halo of the hand-over at about 8.6 s (voice "भरोसे के साथ"). This ties the final line back to the picture and breaks up the still stretch from 7.4 to 9.8 s before the underline.

The scene lasts 10.89 s: every time in it is between 0 and 10.89.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s187.html`: one `<section class="vs-scene" id="s187" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
