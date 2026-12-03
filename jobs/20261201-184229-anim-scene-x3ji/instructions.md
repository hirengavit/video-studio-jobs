# Fix animated scene s113

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s113" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s113), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s112.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `step-list` (Step list): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: step-list: 3 to 4 steps (bilingual screens hold fewer); the closing chip (a rate with its quarter, a fee, a time limit) or drop it; move the highlight to the key word, written as its own text so the band fits.

## What to change

The current file is `inputs/current/s113.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The #form beat reads, and the six checks are all there (count 6 of 6, matching the screen notes word for word), each on its own numbered card, with 1, 3 and 6 greyed on "तीन बातें खास" so 2, 4 and 5 stay ink. The still stretches from the check notes are fine: 0.75–3.72 s is the form holding while "उसी scheme का form" lands, and 7.68–10.65 s is the grid holding to be read. Two things a viewer would notice:

1. The second form's header "PMSBY" is lettered at about 20 px and can't be read on a phone, which is the whole point of the beat ("उसी scheme का form"). Letter it white Inter bold 40 px like the "PMJJBY" header.
2. The second form slides in behind and to the right, so its right edge comes up against "Enrolment /" (0.2 s and 2.2 s frames). Offset it up and left instead (about −40 x, −40 y from the first form), or end its slide with its right edge at x ≤ 760, so nothing touches the heading column at x 820.
3. From 3.78 s to 4.90 s the screen shows only the heading "Enrolment के 6 checks" (4.5 s frame). Start the cards' `pop` stagger at 4.0 s (stagger 0.2) so the grid is building while "छह checks" is said.
4. The text in the cards sits in the top-left corner and leaves the lower half of each 820×220 card empty. Raise the card text to 40 px (Hindi line-height 1.3) and centre it vertically in each card. Keep the same size in s114–s116 so the seams match.

The scene lasts 10.70 s: every time in it is between 0 and 10.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s113.html`: one `<section class="vs-scene" id="s113" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
