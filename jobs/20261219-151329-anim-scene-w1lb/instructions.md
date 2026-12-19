# Fix animated scene s276

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s276" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s276), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s275.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s276.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The myth and its slate strike and cross read well, and the strike lands on "नहीं है" (about 3.9 s). The #sender sub-shot has a framing problem: a big empty white panel sits from 5.0 s to 7.2 s while its items wait, and the myth card floats in the top third with the lower half of the frame empty.
1. #sender: stop showing the right-hand white panel (the box behind "मना सामान" and "दूसरी डाक") from 5.01 s. Give it its own entrance, `pop` at 7.21 together with the parcel, and put the parcel inside the panel's group so the panel arrives with its first item, not 2 s before it.
2. #myth: centre the card in the content area, for example translate it so it spans y 380–700 rather than y 180–420, and raise its text to about 80 px for "हर prohibited article" and 64 px for "→ sender को वापसी", so it fills the frame instead of floating at the top.
3. #sender: close the large gap between the heading (y 220) and the picture row (y about 800–1000). Move the row up to about y 380–820 and scale the post box, parcel and envelope icons up about 1.4× so the damage picture is the main element and fills the space below the heading.
4. Make the slate damage marks at 9.57 s thicker (stroke 4–5 px) and about 1.5× longer so the damage to "दूसरी डाक" reads on a phone. Draw them on "नुकसान" (about 9.6 s), as now.

The scene lasts 10.61 s: every time in it is between 0 and 10.61.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s276.html`: one `<section class="vs-scene" id="s276" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
