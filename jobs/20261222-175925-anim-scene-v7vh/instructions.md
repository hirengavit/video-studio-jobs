# Fix animated scene s274

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s274" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s274), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s273.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s274.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Same strip held from s273 across a clean cut. The calendar, pins 3–4, the "poste restante" chip and the "लिखित" highlight each arrive on their words. The pins are the problem: they can't be read on a phone.

1. Pins 3 and 4: the text is about 20–28 px, and "गिनती अलग", "लिखित request" and the "poste restante" chip are about 18–24 px. Use the same enlarged pin size as the s273 fix (about 330×150, English 40 px bold, Hindi 36 px). Put "poste restante" inside pin 3's group as a second line at 32 px, not a tiny chip squeezed under the text.
2. Pin 3 types in very faintly first (see 0.2 s). Fade the whole pin in over 0.3 s instead, so it doesn't show a half-drawn, unreadable label.
3. The `calendar-icon` floats in the sky above the post office roof with nothing under it. Set it on the ground beside the post office (right of the building, resting on the land line, scale 0.8), or put it inside pin 3 as a mini icon.
4. The "लिखित" highlight at 9.08: keep the soft band (#fde9a6) behind the word only, and set the word to #8a5d00 so it reads at the bigger size.

The scene lasts 11.34 s: every time in it is between 0 and 11.34.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s274.html`: one `<section class="vs-scene" id="s274" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
