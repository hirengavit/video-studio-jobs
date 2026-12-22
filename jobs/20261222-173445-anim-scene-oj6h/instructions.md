# Fix animated scene s191

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s191" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s191), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s190.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Not found:** insured-parcel-wax-seals (an insured or value-declared postal packet or box closed with red wax seals and string, the seals clearly visible). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s191.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The route strip and the three-step row carry the idea well. Card 1 pops on "extra सफ़र" (4.5 s), card 2 on "नई insurance fee" (6.9 s) and card 3 on "delivery पर … postage due" (8.3–10.3 s). The still stretches are holds after each reveal, which is right. There are two physical and layout faults:
1. Physics: after the `place` at 2.26 s, the insured box ends on top of the post office's front wall and covers its door, as if stuck to the building. Place it on the land beside the building instead: its base on the land's top edge, about 140 px left of the post office's centre (`place` to the post-right base with x offset -140), so it rests on the ground and the door stays visible.
2. The t-stamp mark (the "T" circle) overlaps the end of "postage due की तरह" and touches card 3's right border. Move it to card 3's top-right corner (centre about 30 px inside the corner), or make card 3 about 90 px wider so there is a 24 px gap after the text.
3. "postage due" highlight at 9.9 s: it barely shows. Sweep a highlight-soft (#fde9a6) band behind the words "postage due" in card 3, about 8 px taller than the text, before the stamp lands.
4. The push to 1.06 on card 3 at 7.82 s is hard to see. Aim it with {on: '#card3', zoom: 1.06} over 2 s, and check that card 1's left edge stays in frame at the end.

The scene lasts 12.20 s: every time in it is between 0 and 12.20.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s191.html`: one `<section class="vs-scene" id="s191" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
