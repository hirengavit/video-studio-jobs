# Fix animated scene s082

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s082" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s082), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s081.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s082.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s081 is clean. Problems:
- "Parcel SA: तुरंत जाँच" only appears around 2.5–3 s, although the voice says "Parcel Sorting Assistant उन्हें तुरंत जाँचे" from 0 to 1.7 s (the storyboard says 0.36 s). It also sits in small type at y ≈ 960, at the very bottom of the safe area.
- After the cut to the outward card (~4 s), the card is small. Its title "Outward insured bag" runs into the bag panel inside the card, the "outward" arrow label is about 16 px, and the card stays mostly empty until 6.3 s.
- The card's text is 28–34 px, too small for a phone.
- "कोई छेड़छाड़ नहीं" is already on screen at 11.1 s, before the voice reaches "छेड़छाड़" (~11.5 s).

Fixes:
1. Move "Parcel SA: तुरंत जाँच" to 0.36 s at y ≈ 880, 40 px (bold "Parcel SA", Hindi ≥ 36 px), left-aligned with the column. Fade the earlier HSA and LSG chips to grey at the same moment.
2. Make the outward card fill the right column: x 960–1780, y 300–900. Put the title "Outward insured bag" at 48 px across the top (y ≈ 360). Put the bag (scale 0.8 → 1.1) on the right at x ≈ 1560, y ≈ 600, with an arrow from x 1180 to 1440 at y 600 and the label "outward" at 32 px above it. Nothing overlaps the title.
3. Text stack on the left of the card (x 1000–1400): the yellow chip "उसके सामने बंद + seal" at y ≈ 560, 38 px; the tick "Contents सही" at y ≈ 680; the tick "कोई छेड़छाड़ नहीं" at y ≈ 790, both 38 px.
4. Retime "Contents सही" to 8.9 s (on "Contents") and "कोई छेड़छाड़ नहीं" to 11.6 s (on "छेड़छाड़"). Keep the seal pulse at 7.6 s on "seal".

The scene lasts 13.89 s: every time in it is between 0 and 13.89.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s082.html`: one `<section class="vs-scene" id="s082" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
