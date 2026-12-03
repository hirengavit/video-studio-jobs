# Fix animated scene s165

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s165" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s165), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s164.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s165.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s164 is fine. The scene's idea, the balance going at once in cash to the Treasurer, is weak on screen. treasurer-desk is drawn at about 0.3 scale under the envelopes, with the envelopes' lower edge running into its top. The desk's plate "Treasurer" is about 16 px and can't be read on a phone. #cash-arrow starts from the card's right border, not from #bal, so the money doesn't visibly come from the balance. The planned underline on the "account" header (6.58 s) doesn't show. The initials (#tr-init, around 5.2 s) land correctly on "initials करके".

1. At 0.0–0.6 s, before the desk draws, `move` the two envelopes and #ret-arrow up to the storyboard's placement (envelopes scale 0.35 at x 1520–1786, y 300–440). Then draw treasurer-desk at scale 0.6, x 1500–1812, y 470–698, as the storyboard asks, so the desk and envelopes don't touch.
2. Under the desk, fade in "Treasurer" (44 bold ink) and "कोषपाल" (36 grey) at y 720/760 in the desk's group, timed with the plate type at 1.08 s. Leave the 0.6-scale plate as decoration.
3. Redraw #cash-arrow from the top edge of #bal (its centre x, y about 900) up to the desk's base at y 700, not from the card border. Put "तुरंत · cash" at 44 px ink beside the arrow's middle, clear of the card edge.
4. At 6.58 s, draw the planned `underline` under the register's "account" header (highlight #f2b705, 4 px). This is the scene's one annotation, on "postage account पर initials" (4.2–6.0 s), and it is missing now.

The scene lasts 8.70 s: every time in it is between 0 and 8.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s165.html`: one `<section class="vs-scene" id="s165" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
