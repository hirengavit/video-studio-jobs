# Fix animated scene s126

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s126" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s126), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s125.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s126.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The form slides up and its name types as the voice says "NEFT and RTGS Mandate Form" (1.3–4.6 s). The beneficiary card shows all six rows from the screen notes, complete and correct: नाम · account number + दोबारा पुष्टि · पता · bank और branch · IFSC · रकम अंकों और शब्दों में. The sign mark and the "authorise" pill land on "Remitter … दोनों" (6.2–8.5 s). Readability is the problem:

1. The form's header "NEFT / RTGS MANDATE FORM" is the scene's key term but reads at about 28 px in #formtitle and about 16 px in #benef. Show the name as a key-term heading as well: in #formtitle put "NEFT / RTGS Mandate Form" 64 px bold red beside the form (left of it at x 120–600, centred on the form), with "NEFT और RTGS mandate form" 40 px grey beneath. Type it on the voice's 1.3–4.6 s and keep the 34 px header on the sheet.
2. The pill "लेनदेन + charges authorise ✓" under the form is about 22 px, below the kit's 32 px Hindi minimum. Make the pill text 44 px. Widen the pill to about 560 px and place it under the form at y 930–990, keeping it inside the frame and off the form.
3. The "Remitter" label on the form's signature line is about 18 px. Raise it to 40 px and put it just above the signature line, inside the form.
4. In #formtitle the form fills only the centre third of the frame for 5 s. Scale it to 2.0 (y about 160–1000) and move it right of the new heading, so the screen fills the space below the header with even margins.

The scene lasts 9.68 s: every time in it is between 0 and 9.68.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s126.html`: one `<section class="vs-scene" id="s126" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
