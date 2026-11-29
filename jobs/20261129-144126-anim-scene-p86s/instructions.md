# Fix animated scene s056

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s056" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s056), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s055.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s056.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam matches s055. Chip 1 "Income-tax Act, 2025" comes on its words (0–4.8), and chip 2 "Income-tax Rules, 2026" comes at 4.82 s on its words. The postmark and strip stay, as planned.
Fixes:
1. The source line is cut off: by the scene's end (6.9 s) it only reads "Source: SB Order 06/2025". The ", SB Order 02/2026" from the screen notes never appears. Start the source `type` at 5.2 s with cps 60 (or use `fade` 0.4 at 6.0), so the whole line "Source: SB Order 06/2025, SB Order 02/2026" is on screen by ~6.0 s and holds to the end.
2. At 0.2 s chip 1 slides up through the TDS card while it is still fading out, so the two overlap ("Income-tax…" text over "स्रोत पर कर कटौती"), which looks like a glitch. Make the TDS card `out` 0.25 s from 0.0 and start chip 1's `slide` at 0.3 s, so they never share the screen.
3. The chips are small for the main element: chip text about 36 px Georgia, while the storyboard asks for Georgia 700 44 in chips x 520–1130 / 1170–1780, y 260–560. Draw the chips at that full size with the text at 44 px (wrap "Income-tax Act," / "2025" onto two lines if needed) and the document icon at scale ~1.3.
4. Keep the postmark's "1 April 2026 से" readable here too: use the same larger postmark as fixed in s055 (scale ≥0.6, text 36 px), clear of chip 1's left edge at x 520.

The scene lasts 7.44 s: every time in it is between 0 and 7.44.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s056.html`: one `<section class="vs-scene" id="s056" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
