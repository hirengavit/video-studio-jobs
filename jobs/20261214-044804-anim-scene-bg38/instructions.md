# Fix animated scene s115

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s115" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s115), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s114.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s115.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Seam: cut from s114 holds the card — correct. The hold 0.5–7.15 is acceptable as a reading hold, but the scene's one new element is broken:

1. 0.00: the `computer-screen-panel` is placed on top of the account-bag-nest, covering the inner leather cash bag and its label — the exact thing the rule is about. Move it off the nest: bottom-left beside the strip as the storyboard says (left x 140, top y ≈ 820, scale 0.35), or shrink the nest to scale 0.95 and put the panel under it; no overlap with any part of the nest.
2. The panel's text ("System slips", "APT · cash bag + slip workflow") is ≈18–24 px — unreadable. Title 40 px bold, second line 36 px split over two lines ("APT ·" / "cash bag + slip workflow"), or scale the panel until its text reaches those sizes.
3. The bottom strip still ends "Cash और documents, माँग पर…" for the whole scene although the voice completes it at 0–2.8 s. `swap` it at 0.0 to "Cash और documents, माँग पर, system slips के साथ" (44 px).
4. 10.90: gist line 3 "Cash bag ≠ account bag / BO bag" sits on the card's bottom border and pushes the source line below the card. Keep it ≥24 px clear of the edge (raise rows above ~40 px), 48 px, underline on "≠".
5. Check the 1.05 push-in end frame: the card's right edge nearly touches the frame at 11.8 s; aim with `{on: '#rule-card', zoom: 1.05}` so ≥40 px margin remains.

The scene lasts 12.39 s: every time in it is between 0 and 12.39.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s115.html`: one `<section class="vs-scene" id="s115" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
