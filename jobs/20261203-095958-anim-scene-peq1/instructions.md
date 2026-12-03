# Fix animated scene s020

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s020" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s020), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s019.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `key-term` (Key term): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: key-term: the term, its translation and abbreviation; the meaning line; the chips; replace the chain with an example or a rule line; drop the exam pill.

## What to change

The current file is `inputs/current/s020.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The key-term card "Broken amount / बीच की रकम" is in the right style: English bold, Hindi translation beneath. The meaning line, "जैसे ₹18" and the caption each land on their words, and the cut from s019 is right for a new idea. The check flagged the scene as "frozen", but that is a false alarm: the reveals do happen; they are just small. Problems:

1. Everything sits in the top half: the ipo-card ends near y 548 and the bottom 40 % of the frame (y 760–1000) is empty, against the kit rule that the main element fills the space under the header. Move the whole layout down and scale it up. Left column: stamp card at y 230–520, meaning line at y 560–700, pill at y 740–820. Right: ipo-card at scale 1.1 (about x 1000–1792, y 300–696), with the caption below it at y 760–830.
2. The stamps are the idea of the scene ("unused postage stamps लगाकर"), but the two tiles are tiny (scale 0.6 on a 0.8 card, so about 60 px) and read as smudges. Place them at scale 0.9 on #stamp-area, each 30 px apart, and `place` them so they drop and settle at 11.94 s and 12.24 s.
3. Give the caption a short ink `arrow` (3 px, rounded) from "unused postage stamps" up to the placed tiles at 13.2 s, so the words point at the stamps. This is the one annotation on the screen.
4. Set the meaning line "छपे मूल्यवर्गों के बीच की कोई रकम" to 44 px with a line height of 1.3, and widen its box to x 120–900 so it breaks after "बीच की" rather than after "के".

The scene lasts 15.12 s: every time in it is between 0 and 15.12.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s020.html`: one `<section class="vs-scene" id="s020" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
