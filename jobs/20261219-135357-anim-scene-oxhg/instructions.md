# Fix animated scene s288

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s288" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s288), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s287.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `rule-card` (Rule / section card): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: rule-card: the label (SECTION/RULE/ARTICLE · धारा/नियम/अनुच्छेद), the number, the act name in English and Hindi, heading, 2 to 4 Georgia lines, highlighted phrase, Hindi gist, postmark text (in-force date, notification, or act number), the two chips (definition, what it replaced, exceptions) or drop them.

## What to change

The current file is `inputs/current/s288.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The rule-card layout with the red badge fits the kit, and the heading types on "International recall और redirection" (0–2.8). Two problems:
- The left third of the screen is empty for the first 3.9 s, a weak first frame after a cut.
- The badge and the source line arrive out of step with the voice.

1. Badge timing: "4th / Amendment / 2026" slides in at 3.92, about 0.8 s before the voice says "Fourth Amendment" (4.7). The kit says nothing shows before the voice reaches it.
   - Show the red badge frame with its "REGULATIONS · विनियम" kicker from 0.00, so the first frame has its anchor.
   - Fade in "4th" and "Amendment" at 4.75 and "2026" at 7.0, each on its word.
2. Source line timing: "Post Office (Fourth Amendment) Regulations, 2026" fades in at 6.48, after most of it has been spoken (2.8–7.6). Fade it in at 2.9 on "Post Office", and keep the yellow highlight on "2026" at about 7.2.
3. The source line is about 32 px grey Inter, small for a phone, and the card below it is mostly empty.
   - Set the source to 40 px (#6f6a63) and the heading to 64 px Georgia.
   - Move the source up to sit 40 px under the divider rule.
   - Shrink the document card and badge to y 200–800 so the card isn't two-thirds blank.
   - Keep the postmark ring at the card's lower right, inside the new edge.
4. The postmark ring draws at 7.64, right on the "2026" highlight. Delay it to 8.2 so one action lands at a time.

The scene lasts 8.60 s: every time in it is between 0 and 8.60.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s288.html`: one `<section class="vs-scene" id="s288" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
