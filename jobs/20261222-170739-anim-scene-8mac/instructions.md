# Fix animated scene s083

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s083" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s083), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s082.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `chapter-title` (Chapter title stamp): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: chapter-title: part number and total; English and Hindi title; subtitle; the icon in the stamp (post box, envelope, parcel, scales, building) and the small word beside the value.

## What to change

The current file is `inputs/current/s083.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The scene opens Part 4 well. It has the PART 4 pill, two big perforated key-term stamps, and the route strip beneath. "Redirection" and its arrow to the new house land on "किसी दूसरे पते पर" (about 7.3–9.3 s). The chip "Accountable international items" slides up on its words at 10.6 s.

Two things hurt the point. First, the recall arrow points the wrong way: it curves from the parcel at sea onward to the globe (the foreign side). That reads as "deliver it", not "bring it back". Second, the recall arrow and the Redirection stamp both land in the same 3.5–4.2 s window. So the recall picture comes about 1.5 s after "वापस मँगवाना" (1.4–2.7 s), and it competes with the second stamp.

Fixes:
1. Reverse the recall arrow so it starts at the parcel (mid-sea) and ends with its arrowhead at the post-office icon (post-right): the item goes back to the sender's side. Keep the red curved arrow, and make it dashed (as the storyboard says) so it differs from the solid redirection arrow.
2. Draw the recall arrow at 1.9 s (on "वापस मँगवाना"), over 0.7 s.
3. Keep the Redirection stamp pop at 3.6 s, on its word, so the two beats are about 1.7 s apart and don't stack.
4. Scale the route-strip icons (globe, parcel, post office, house) up 1.3× in place, so the return and redirect arrows read on a phone. They are about 70 px now.

The scene lasts 13.52 s: every time in it is between 0 and 13.52.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s083.html`: one `<section class="vs-scene" id="s083" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
