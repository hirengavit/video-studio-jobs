# Fix animated scene s192

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s192" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s192), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s191.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `compare-cards` (Compare cards): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: compare-cards: question (English + Hindi), the two names, full names and Hindi names, two labelled facts per card (dates, who, limit, rule), the takeaway; which band is red or yellow; no right/wrong colours unless one is actually wrong (then slate strike, green tick).

## What to change

The current file is `inputs/current/s192.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam matches s191. The five steps are complete as the screen notes give them: 1 'To Send Money' form, रकम और charges; 2 Receipt पर MTCN; 3 Beneficiary को विवरण; 4 Post office: 'To Receive Money' form और ID; 5 जाँच, rupees में payment, receipt. The compare cards follow the plan: Western Union red, eMO yellow, the struck slate line with a slate cross on "allowed नहीं था" (5.9–7.7), and eMO on "eMO के नियम" (7.7–9.5).

1. The finished five-step list (with "receipt" and the green badge 5) shows for only about 1.1 s (0.72–1.88) before #mix replaces it. Write "receipt" at 0.35 (on "receipt", ≈0.5) and turn badge 5 green at the same time. Move the #mix shot to 2.3 (on "इस प्रक्रिया"), and shift the left card's title to 2.3 and its text to 3.4, so the complete list holds about 2 s.
2. "मत मिलाइए" under the "≠" is about 32 px tall and wrapped into two lines in the 80 px gap, so it is unreadable on a phone. Make the "≠" 80 px tall in ink, and put "मत मिलाइए" on one line, 40 px, grey #6f6a63, centred under both cards at y ≈ 950 (x 960). Or put it in the eMO card's top text line. Keep it popping at 9.48.
3. The struck line "Messenger या agent से पैसा लेना" sits at about 44 px in the top fifth of a card that runs from y 220 to 900, with the cross below and the bottom half empty. Raise the text to 52 px and centre the text and cross block vertically in the card body (text centre ≈ y 520, cross ≈ y 660), so the card doesn't look mostly empty.

The scene lasts 10.88 s: every time in it is between 0 and 10.88.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s192.html`: one `<section class="vs-scene" id="s192" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
