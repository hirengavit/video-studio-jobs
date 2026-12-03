# Fix animated scene s112

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s112" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s112), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s111.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s112.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The handwritten note lands on "operating व्यवस्था" (5.44 s). The cut to the Reg 166 card comes on "Regulation 166", and "foreign money orders: दो categories" writes on its words. But the arrow pulses that carry "inward देती है, outward देती है, या दोनों" barely show (the check sees 0.25–4.22 s as still). To fix:

1. Arrow pulses at 0.90 s (#arrow-in), 2.40 s (#arrow-out) and 3.90 s (both): make each one readable. Over 0.5 s, raise the stroke width from 3 px to 7 px and back, with a highlight-colour (#f2b705) glow behind the arrow. Dim the other arrow to 35 % opacity during each single pulse, and bring both to 100 % for the 3.90 s pulse.
2. Source postmark: it renders at about 180 px, so its arc text "Post Office Regulations 2024 / Reg. 166–169" can't be read on a phone. Scale it to the planned 260 px (x 1540–1800, y 200–460), and add a plain 36–40 px supporting-colour line "Post Office Regulations 2024 · Reg. 166–169" under the card at y 1000–1040, so the source is readable.
3. #reg rows 1 and 2 sit as empty boxes from 8.29 s to 12.11 s. Bring each row box in together with its badge at 12.11 s (row 2 at +0.2 s), so the card shows only the header and the "दो categories" line until then.
4. Held pills at 0.00 s: use s111's fixed sizes (Hindi 40 px, pills y 850–1000) so the seam matches. Keep the handwritten note centred between them at x 660–1260, inside y 870–980.

The scene lasts 13.45 s: every time in it is between 0 and 13.45.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s112.html`: one `<section class="vs-scene" id="s112" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
